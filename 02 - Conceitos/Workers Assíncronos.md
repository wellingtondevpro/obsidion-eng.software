---
title: "Workers Assíncronos"
aliases:
  - "Worker Assíncrono"
  - "Background Jobs"
  - "Processamento Assíncrono"
  - "Consumidores de Fila"
  - "ThreadPoolTaskExecutor"
tags:
  - workers-assincronos
  - mensageria
  - processamento-assincrono
  - spring-boot
  - java
  - engenharia-de-software
tipo: conceito
status: em-estudo
criado: 2026-11-27
---

# Workers Assíncronos

> [!abstract] Resumo
> **Workers Assíncronos** são *threads* ou processos dedicados à execução de tarefas demoradas, sujeitas a falhas externas ou intensivas em I/O/CPU fora do ciclo síncrono da requisição HTTP. Eles desacoplam a ingestão da execução, reduzem latência percebida, absorvem picos de tráfego (*load leveling*) e aumentam a resiliência do sistema por meio de filas, *retries* e *Dead Letter Queues* (DLQ).

Parte de: [[Spring Boot (MOC)]]

## Objetivos de aprendizagem

Ao estudar este material, você deverá ser capaz de:
- Descrever a arquitetura **Produtor → Outbox/Broker → Worker → Retry/DLQ** e o motivo de desacoplar tarefas pesadas do fluxo HTTP.
- Comparar execução assíncrona *in-process* (`@Async` / `ThreadPoolTaskExecutor` / Virtual Threads) com mensageria distribuída (RabbitMQ, Kafka, SQS).
- Configurar `ThreadPoolTaskExecutor` com fila limitada, política de *backpressure*, *graceful shutdown* e `AsyncUncaughtExceptionHandler`.
- Aplicar **Transactional Outbox**, **idempotência** e **DLQ** para evitar perda ou duplicação de mensagens em produção.
- Testar workers assíncronos com JUnit 5, Mockito, `Awaitility` e cenários de entrega duplicada ou falha.

## Conceito e Funcionamento

Em uma API síncrona, a *thread* do servidor web permanece bloqueada do início ao fim da operação. Se o endpoint gera PDFs, envia e-mails, chama APIs lentas de terceiros ou processa lotes, o *pool* HTTP esgota rapidamente e o sistema sofre *timeouts* em cascata. Com **Workers Assíncronos**, a API valida, persiste o trabalho de forma durável e devolve `202 Accepted`, enquanto consumidores independentes processam os *jobs* em seu próprio ritmo.

### Arquitetura resiliente com Outbox, Broker, Workers e DLQ

```mermaid
flowchart LR
    C["Cliente / Webhook"] -->|"HTTP POST"| API["Controller + UseCase"]
    API -->|"1. Salva pedido + Outbox (mesma tx)"| DB["Banco de Dados"]
    API -->|"2. 202 Accepted"| C
    DB -->|"3. Relay publica"| Q["Fila / Broker (RabbitMQ, Kafka, SQS)"]
    Q -->|"4. Consome (Ack/Nack)"| W1["Worker 1 (Idempotente)"]
    Q -->|"4. Consome (Ack/Nack)"| W2["Worker 2 (Idempotente)"]
    W1 -->|"Erro temporário"| R["Fila de Retry (Backoff)"]
    R -->|"Reentrega"| Q
    W1 -->|"Erro permanente / max retries"| DLQ["Dead Letter Queue (DLQ)"]
```

### Comparativo: *In-Process* (`@Async`) vs. Mensageria Externa (Broker)

| Critério | *In-Process* (`@Async` / Pool JVM) | Mensageria Externa (RabbitMQ / SQS / Kafka) |
| :--- | :--- | :--- |
| **Durabilidade** | **Volátil**: se a JVM cair, tarefas na fila em memória se perdem | **Durável**: mensagens persistem em disco no *broker* |
| **Escalabilidade** | Limitada aos recursos de uma única instância | Escala horizontalmente adicionando réplicas de *workers* |
| **Tratamento de falhas** | Manual (sem DLQ nativa) | `Ack`/`Nack`, *backoff*, *retries* e **DLQ** nativos |
| **Complexidade operacional** | Baixa (apenas Spring Boot) | Média/Alta (infraestrutura de *broker*, monitoramento) |
| **Casos ideais** | Logs assíncronos, métricas, tarefas descartáveis | Pagamentos, emissão de NF, webhooks, e-mails transacionais |

> [!important] O problema do *Dual-Write* e o padrão Transactional Outbox
> Salvar no banco de dados e, na linha seguinte, publicar diretamente no RabbitMQ/Kafka **não é atômico**: se a rede falhar após o `COMMIT`, a mensagem nunca sai; se o banco sofrer *rollback* após publicar, o *worker* processa um registro inexistente. O padrão **Transactional Outbox** resolve isso gravando o evento em uma tabela `outbox_event` **na mesma transação ACID** do domínio, enquanto um *relay* (ou CDC como Debezium) publica no *broker*.

> [!warning] Visão de Mentor — Nunca confie no executor padrão nem em filas ilimitadas
> Sem configuração explícita, um pool com `queueCapacity = Integer.MAX_VALUE` acumula milhões de tarefas na heap até derrubar a JVM com `OutOfMemoryError`, enquanto `SimpleAsyncTaskExecutor` cria *threads* ilimitadas. Sempre defina **tamanho máximo de pool, fila limitada e política de rejeição** (*backpressure*).

## Exemplo prático na Engenharia de Software

Implementação em **Java 21 + Spring Boot 3** cobrindo configuração segura de `ThreadPoolTaskExecutor` + `AsyncUncaughtExceptionHandler`, gravação de tarefa no `UseCase` e consumo idempotente com encaminhamento à DLQ:

### 1. Configuração do Executor, *Graceful Shutdown* e Tratamento de Erros

```java
package com.exemplo.workers.config;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.aop.interceptor.AsyncUncaughtExceptionHandler;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.scheduling.annotation.AsyncConfigurer;
import org.springframework.scheduling.annotation.EnableAsync;
import org.springframework.scheduling.concurrent.ThreadPoolTaskExecutor;
import java.util.concurrent.Executor;
import java.util.concurrent.ThreadPoolExecutor;

@Configuration
@EnableAsync
public class AsyncWorkerConfig implements AsyncConfigurer {

    private static final Logger log = LoggerFactory.getLogger(AsyncWorkerConfig.class);

    @Bean(name = "workerExecutor")
    @Override
    public Executor getAsyncExecutor() {
        var executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(4);
        executor.setMaxPoolSize(8);
        executor.setQueueCapacity(100); // fila limitada aplica backpressure
        executor.setThreadNamePrefix("worker-");
        executor.setRejectedExecutionHandler(new ThreadPoolExecutor.CallerRunsPolicy());
        executor.setWaitForTasksToCompleteOnShutdown(true);
        executor.setAwaitTerminationSeconds(30); // graceful shutdown (SIGTERM)
        executor.initialize();
        return executor;
    }

    @Override
    public AsyncUncaughtExceptionHandler getAsyncUncaughtExceptionHandler() {
        return (ex, method, params) ->
            log.error("Falha não tratada no worker async {}.{} com params={}",
                method.getDeclaringClass().getSimpleName(), method.getName(), params, ex);
    }
}
```

### 2. Controller, UseCase (Outbox) e DTO `record`

```java
package com.exemplo.workers.application;

import com.exemplo.workers.domain.OutboxEvent;
import com.exemplo.workers.domain.OutboxRepository;
import com.exemplo.workers.domain.Pedido;
import com.exemplo.workers.domain.PedidoRepository;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import java.util.UUID;

@Service
public class SolicitarFaturamentoUseCase {

    private final PedidoRepository pedidoRepository;
    private final OutboxRepository outboxRepository;

    public SolicitarFaturamentoUseCase(PedidoRepository pedidoRepository, OutboxRepository outboxRepository) {
        this.pedidoRepository = pedidoRepository;
        this.outboxRepository = outboxRepository;
    }

    @Transactional
    public UUID solicitar(UUID pedidoId) {
        Pedido pedido = pedidoRepository.findById(pedidoId).orElseThrow();
        pedido.marcarEmFaturamento();
        UUID eventId = UUID.randomUUID();
        // Persiste evento na mesma transação do pedido (Transactional Outbox)
        outboxRepository.save(OutboxEvent.pendente(eventId, "FATURAMENTO_SOLICITADO", pedidoId.toString()));
        return eventId;
    }
}
```

```java
package com.exemplo.workers.api;

import com.exemplo.workers.application.SolicitarFaturamentoUseCase;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;
import java.util.Map;
import java.util.UUID;

@RestController
@RequestMapping("/api/v1/pedidos")
public class FaturamentoController {

    private final SolicitarFaturamentoUseCase useCase;

    public FaturamentoController(SolicitarFaturamentoUseCase useCase) {
        this.useCase = useCase;
    }

    @PostMapping("/{id}/faturar")
    public ResponseEntity<Map<String, UUID>> faturar(@PathVariable UUID id) {
        UUID jobId = useCase.solicitar(id);
        return ResponseEntity.accepted().body(Map.of("jobId", jobId)); // 202 Accepted
    }
}
```

### 3. Worker consumidor idempotente (RabbitMQ + DLQ)

```java
package com.exemplo.workers.consumer;

import com.exemplo.workers.domain.FaturamentoService;
import com.exemplo.workers.domain.ProcessedJobRepository;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.amqp.AmqpRejectAndDontRequeueException;
import org.springframework.amqp.rabbit.annotation.RabbitListener;
import org.springframework.dao.DataIntegrityViolationException;
import org.springframework.stereotype.Component;
import org.springframework.transaction.annotation.Transactional;
import java.util.UUID;

@Component
public class FaturamentoWorker {

    private static final Logger log = LoggerFactory.getLogger(FaturamentoWorker.class);
    private final ProcessedJobRepository processedJobs;
    private final FaturamentoService faturamentoService;

    public FaturamentoWorker(ProcessedJobRepository processedJobs, FaturamentoService faturamentoService) {
        this.processedJobs = processedJobs;
        this.faturamentoService = faturamentoService;
    }

    @Transactional
    @RabbitListener(queues = "faturamento.processar")
    public void consumir(FaturamentoJob job) {
        try {
            // Constraint UNIQUE em event_id garante idempotência mesmo sob entrega duplicada
            processedJobs.registrarExecucao(job.eventId());
        } catch (DataIntegrityViolationException duplicado) {
            log.info("Job {} já processado anteriormente; ignorando duplicata.", job.eventId());
            return;
        }

        try {
            faturamentoService.emitirNotaFiscal(job.pedidoId());
        } catch (IllegalArgumentException erroNegocio) {
            // Erro permanente (poison pill): encaminha direto para DLQ sem loop infinito
            throw new AmqpRejectAndDontRequeueException("Payload/estado inválido", erroNegocio);
        }
    }

    public record FaturamentoJob(UUID eventId, UUID pedidoId) {}
}
```

## Segurança, Confiabilidade e Boas Práticas

- **Entrega *at-least-once* exige idempotência**: redes falham e *brokers* reentregam mensagens cujo `Ack` não chegou a tempo. Deduplique com chave `UNIQUE` (`event_id`) ou operações naturalmente idempotentes.
- **Backpressure e filas limitadas**: em *brokers*, configure `prefetchCount` (QoS) no consumidor para evitar que um único *worker* puxe milhares de mensagens para a memória. Em `ThreadPoolTaskExecutor`, defina `queueCapacity` finita e escolha uma `RejectedExecutionHandler` consciente (`CallerRunsPolicy` desacelera o produtor; `AbortPolicy` falha rápido para sinalizar `503`).
- **Graceful Shutdown em containers**: em [[Docker e Docker Compose]] e [[Kubernetes]], o encerramento envia `SIGTERM`. Com `setWaitForTasksToCompleteOnShutdown(true)` e `spring.lifecycle.timeout-per-shutdown-phase=30s`, o Spring para de aceitar novas mensagens e aguarda os *jobs* em andamento concluírem antes de finalizar a JVM.
- **Virtual Threads no Java 21**: no Spring Boot 3.2+, `spring.threads.virtual.enabled=true` permite usar *Virtual Threads* (Project Loom) em tarefas altamente I/O-bound, escalando milhares de operações bloqueantes com baixo custo de memória. Porém, atenção: **Virtual Threads não são um pool limitado** — controle a concorrência sobre o banco ou APIs externas com `Semaphore` ou *rate limiters*, e evite *thread pinning* (blocos `synchronized` longos fazendo I/O).
- **Observabilidade (MDC / `correlationId`)**: propagar o `correlationId` da requisição HTTP para o *worker* (via `TaskDecorator` no executor ou cabeçalhos da mensagem no *broker*) é indispensável para rastrear um pedido de ponta a ponta nos logs.
- **Política de Retry + DLQ com alertas**: diferencie erros **transitórios** (timeout de rede → *retry* com *exponential backoff* + *jitter*) de erros **permanentes** (contrato inválido → envio imediato à DLQ) e configure alertas sempre que a DLQ crescer.

## Testes

- **Testes unitários (JUnit 5 + Mockito)**: valide que o *worker* processa o *job* na primeira entrega, ignora silenciosamente uma entrega duplicada (`DataIntegrityViolationException`) e lança `AmqpRejectAndDontRequeueException` diante de *poison pills*.
- **Testes de comportamento assíncrono com `Awaitility`**: nunca use `Thread.sleep(...)` em testes; aguarde de forma determinística a condição esperada:

```java
@Test
void deveExecutarTarefaAssincronaNoPoolConfigurado() {
    notificacaoWorker.dispararAsync(pedidoId);

    await().atMost(Duration.ofSeconds(3))
        .untilAsserted(() -> verify(emailClient).enviar(pedidoId));
}
```

- **Testes de integração**: utilize **Testcontainers** com RabbitMQ/Kafka real para verificar serialização JSON, `Ack`/`Nack` e roteamento automático para a DLQ.

## Checklist

- [ ] Tarefas pesadas ou sujeitas a falhas externas desacopladas da *thread* HTTP (`202 Accepted`).
- [ ] `ThreadPoolTaskExecutor` configurado com `corePoolSize`, `maxPoolSize`, `queueCapacity` finita e `RejectedExecutionHandler`.
- [ ] `AsyncUncaughtExceptionHandler` implementado para não silenciar exceções em métodos `@Async`.
- [ ] *Graceful shutdown* ativado (`waitForTasksToCompleteOnShutdown` + `SIGTERM` alinhado ao orquestrador).
- [ ] Idempotência garantida por chave `UNIQUE` (`eventId`) diante de entregas *at-least-once*.
- [ ] Padrão *Transactional Outbox* adotado quando há persistência no banco + publicação em fila.
- [ ] Política de *retry* com *backoff* exponencial, separação de erros permanentes e monitoramento de **DLQ**.
- [ ] Testes automatizados cobrindo duplicidade, falhas permanentes e execução assíncrona com `Awaitility`.

## Glossário

- **Backpressure**: mecanismo que limita ou desacelera a entrada de trabalho quando os consumidores atingem sua capacidade máxima, evitando saturação de memória.
- **Dead Letter Queue (DLQ)**: fila auxiliar para onde mensagens que falharam repetidamente ou são inválidas (*poison pills*) são encaminhadas para inspeção e reprocessamento seguro.
- **Graceful Shutdown**: encerramento controlado no qual o processo para de aceitar novas tarefas e conclui as que já estão em execução antes de sair.
- **Poison Pill**: mensagem corrompida ou logicamente inválida que sempre falha ao ser processada e causaria *loop* infinito sem DLQ.
- **Virtual Threads (Java 21)**: *threads* leves gerenciadas pela JVM (Project Loom) projetadas para alta concorrência em operações bloqueantes de I/O.

## Conexões

- [[Webhook]] — responde `202 Accepted` rapidamente e delega o processamento pesado para *workers* assíncronos.
- [[Eventos e Listeners no Spring]] — `@TransactionalEventListener` + `@Async` para comunicação assíncrona *in-process*.
- [[Filas (Queue e Deque)]] — estrutura de dados FIFO que fundamenta `BlockingQueue`, filas de *executors* e *brokers*.
- [[Transações e ACID]] — base do padrão *Transactional Outbox* para eliminar o problema de *Dual-Write*.
- [[Confiabilidade]] — filas duráveis, idempotência, *retries* e DLQ previnem perda e corrupção de tarefas críticas.
- [[Disponibilidade]] — absorção de picos (*load leveling*) e *backpressure* impedem quedas em cascata da API.
- [[Web Workers e Service Workers no Angular]] — equivalente de execução fora da *thread* principal no navegador.
- [[Kubernetes]] — controla o ciclo de `SIGTERM` (*graceful shutdown*) e o escalonamento horizontal de réplicas de *workers*.

## Referências

- **Spring.** *Spring Framework Reference — Task Execution and Scheduling* — https://docs.spring.io/spring-framework/reference/integration/scheduling.html
- **Spring AMQP.** *Reference Documentation — Listeners, Retries & DLQ* — https://docs.spring.io/spring-amqp/reference/
- **RabbitMQ.** *Reliability Guide & Dead Letter Exchanges* — https://www.rabbitmq.com/docs/reliability
- **Apache Kafka.** *Documentation — Consumer Groups & Delivery Semantics* — https://kafka.apache.org/documentation/
- **Oracle.** *JEP 444 — Virtual Threads (Java 21)* — https://openjdk.org/jeps/444
