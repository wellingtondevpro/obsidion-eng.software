---
title: "Confiabilidade"
aliases:
  - "Reliability"
  - "Confiabilidade de Software"
  - "Tolerância a Falhas"
  - "Resiliência de Sistemas"
tags:
  - engenharia-de-software
  - qualidade-de-software
  - seguranca-da-informacao
  - resiliencia
  - tolerancia-a-falhas
  - java
  - spring-boot
tipo: conceito
status: em-estudo
criado: 2026-11-27
---

# Confiabilidade

> [!abstract] Resumo
> Na Engenharia de Software, **Confiabilidade (*Reliability*)** é a capacidade de um sistema executar suas funções corretamente, de forma previsível e sem corrupção de estado, durante um período de tempo e sob condições especificadas — mesmo quando ocorrem defeitos de hardware, software ou erros humanos.

Parte de: [[Segurança da Informação (MOC)]] | [[Testes e Qualidade de Software (MOC)]]

## Objetivos de aprendizagem

Ao estudar este material, você deverá ser capaz de:
- Diferenciar **Confiabilidade (*Reliability*)** de **[[Confidencialidade]]** e **[[Disponibilidade]]**, bem como **Defeito (*Fault*)** de **Falha (*Failure*)**.
- Interpretar métricas operacionais essenciais: **MTBF**, **MTTR**, **Error Rate** e latência de cauda (**p95/p99**).
- Escolher e combinar padrões de tolerância a falhas: *Timeout*, *Retry com Exponential Backoff + Jitter*, *Circuit Breaker*, *Bulkhead* e *Fallback*.
- Implementar chamadas resilientes, idempotentes e testáveis em **Java 21**.
- Aplicar práticas de observabilidade e testes de falha para reduzir regressões e acelerar a recuperação em produção.

## Conceito e Funcionamento

Segundo Martin Kleppmann (*Designing Data-Intensive Applications*) e a norma **ISO/IEC 25010**, um sistema confiável continua funcionando corretamente mesmo na presença de adversidades. Para projetá-lo bem, é fundamental distinguir dois conceitos:

- **Defeito (*Fault*)**: um componente específico foge da sua especificação (ex.: um disco estraga, uma API externa retorna `503`, um pacote se perde na rede).
- **Falha (*Failure*)**: o sistema como um todo deixa de entregar o serviço esperado ao usuário.

O objetivo da engenharia de confiabilidade não é criar componentes que nunca apresentem defeitos — o que é impossível —, mas construir **arquiteturas tolerantes a falhas (*fault-tolerant*)** que impeçam que um *fault* isolado se transforme em uma *failure* sistêmica.

> [!important] Confiabilidade ≠ Confidencialidade ≠ Disponibilidade
> - **[[Confidencialidade]]**: proteger segredos contra acesso não autorizado.
> - **[[Disponibilidade]]**: estar acessível no momento em que o usuário precisa.
> - **Confiabilidade**: entregar o **comportamento correto e previsível** ao longo do tempo (um sistema pode estar disponível 100% do tempo e, ainda assim, ser não confiável se cobrar pedidos em duplicidade ou perder eventos).

### Métricas fundamentais de confiabilidade

- **MTBF (*Mean Time Between Failures*)**: tempo médio entre falhas — quanto maior, mais estável o sistema.
- **MTTR (*Mean Time To Recovery*)**: tempo médio para detectar, diagnosticar e recuperar uma falha — quanto menor, menor o impacto no usuário.
- **Taxa de erro (*Error Rate*)**: percentual de operações que resultam em erro (`5xx`, exceções não tratadas ou mensagens enviadas para DLQ).
- **Latência de cauda (*p95 / p99*)**: em sistemas distribuídos, a média esconde lentidões críticas; *timeouts* mal calibrados no p99 disparam falhas em cascata.

### Máquina de estados do padrão *Circuit Breaker*

```mermaid
stateDiagram-v2
    state "Fechado (Normal)" as Fechado
    state "Aberto (Falha Rápida)" as Aberto
    state "Meio-Aberto (Teste)" as MeioAberto

    [*] --> Fechado
    Fechado --> Aberto: Taxa de falha excede limite
    Aberto --> MeioAberto: Janela de espera expira
    MeioAberto --> Fechado: Requisicoes de teste com sucesso
    MeioAberto --> Aberto: Requisicao de teste falha
```

### Comparativo dos padrões de tolerância a falhas

| Padrão | Problema que Resolve | Quando Aplicar | Risco se Mal Configurado |
| :--- | :--- | :--- | :--- |
| **Timeout** | Threads presas esperando respostas infinitas | **Em toda chamada** de rede, [[JDBC|banco]] ou fila | Muito curto gera falsos erros; muito longo esgota threads |
| **Retry + Backoff + Jitter** | Falhas transitórias breves de rede ou `503` | Apenas em operações **idempotentes** e erros transitórios | Sem *jitter* ou limite, causa *Retry Storm* e derruba o destino |
| **Circuit Breaker** | Falhas em cascata contra dependência já degradada | Integrações externas sujeitas a indisponibilidade | Limite sensível demais abre circuito em oscilações normais |
| **Bulkhead** | Uma dependência lenta consumir todas as threads do sistema | Isolar pools de conexão/threads por integração crítica | Subdimensionamento desperdiça ou estrangula capacidade |
| **Fallback** | Erro visível total ao usuário | Quando existe degradação graciosa aceitável (ex.: cache) | Mascarar falhas críticas em operações financeiras (evitar!) |

> [!warning] Retry sem idempotência multiplica o desastre
> Nunca aplique *retry* automático em operações de escrita não idempotentes (como criar uma cobrança sem `idempotencyKey`). Se a requisição foi processada no servidor mas a resposta se perdeu por *timeout*, o *retry* gerará cobrança duplicada.

## Exemplo prático na Engenharia de Software

Implementação em **Java 21** separando **contrato de integração** (para inversão de dependência e testes), **executor de *retry* com *exponential backoff* + *jitter*** e **serviço de consulta com *timeout* e *fallback***:

### 1. Contrato da integração externa e exceção transitória

```java
package com.exemplo.confiabilidade.cotacao;

import java.math.BigDecimal;

public interface CotacaoGateway {
    BigDecimal buscarCotacaoAtual(String moeda);
}

public class IntegracaoTransitoriaException extends RuntimeException {
    public IntegracaoTransitoriaException(String message, Throwable cause) {
        super(message, cause);
    }
}
```

### 2. Executor de *Retry* com *Exponential Backoff* e *Jitter*

```java
package com.exemplo.confiabilidade.resiliencia;

import com.exemplo.confiabilidade.cotacao.IntegracaoTransitoriaException;
import java.util.concurrent.ThreadLocalRandom;
import java.util.function.Supplier;

public class RetryExecutor {

    private final int maxTentativas;
    private final long baseDelayMs;
    private final SleepStrategy sleepStrategy;

    public RetryExecutor(int maxTentativas, long baseDelayMs, SleepStrategy sleepStrategy) {
        this.maxTentativas = maxTentativas;
        this.baseDelayMs = baseDelayMs;
        this.sleepStrategy = sleepStrategy;
    }

    public <T> T executarComRetry(Supplier<T> operacaoIdempotente) {
        RuntimeException ultimaFalha = null;
        for (int tentativa = 1; tentativa <= maxTentativas; tentativa++) {
            try {
                return operacaoIdempotente.get();
            } catch (IntegracaoTransitoriaException e) {
                ultimaFalha = e;
                if (tentativa == maxTentativas) {
                    break;
                }
                // Backoff exponencial (base * 2^(n-1)) + jitter aleatório evita tempestade de retries
                long backoff = baseDelayMs * (1L << (tentativa - 1));
                long jitter = ThreadLocalRandom.current().nextLong(0, baseDelayMs);
                sleepStrategy.aguardar(backoff + jitter);
            }
        }
        throw ultimaFalha;
    }

    @FunctionalInterface
    public interface SleepStrategy {
        void aguardar(long millis);
    }
}
```

### 3. Serviço combinando *Retry*, *Timeout* e *Fallback*

```java
package com.exemplo.confiabilidade.cotacao;

import com.exemplo.confiabilidade.resiliencia.RetryExecutor;
import java.math.BigDecimal;
import java.util.Map;
import java.util.concurrent.*;

public class ConsultaCotacaoService {

    private final CotacaoGateway gateway;
    private final RetryExecutor retryExecutor;
    private final ExecutorService executor;
    private final Map<String, BigDecimal> cacheFallback = new ConcurrentHashMap<>();

    public ConsultaCotacaoService(
            CotacaoGateway gateway, RetryExecutor retryExecutor, ExecutorService executor) {
        this.gateway = gateway;
        this.retryExecutor = retryExecutor;
        this.executor = executor;
        this.cacheFallback.put("USD", new BigDecimal("5.05"));
    }

    public BigDecimal consultar(String moeda) {
        try {
            BigDecimal cotacao = retryExecutor.executarComRetry(() -> chamarComTimeout(moeda));
            cacheFallback.put(moeda, cotacao);
            return cotacao;
        } catch (IntegracaoTransitoriaException e) {
            BigDecimal valorEmCache = cacheFallback.get(moeda);
            if (valorEmCache != null) {
                return valorEmCache; // Degradação graciosa controlada
            }
            throw e;
        }
    }

    private BigDecimal chamarComTimeout(String moeda) {
        Future<BigDecimal> future = executor.submit(() -> gateway.buscarCotacaoAtual(moeda));
        try {
            return future.get(2, TimeUnit.SECONDS); // Timeout explícito protege o pool de threads
        } catch (TimeoutException e) {
            future.cancel(true);
            throw new IntegracaoTransitoriaException("Timeout ao consultar cotação de " + moeda, e);
        } catch (ExecutionException e) {
            if (e.getCause() instanceof IntegracaoTransitoriaException transitoria) {
                throw transitoria;
            }
            // Erro de negócio/permanente (ex.: IllegalArgumentException) NÃO dispara retry
            throw new IllegalArgumentException("Erro permanente na consulta de cotação.", e.getCause());
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            throw new IntegracaoTransitoriaException("Consulta interrompida.", e);
        }
    }
}
```

## Segurança, Confiabilidade e Boas Práticas

- **Separe erros transitórios de erros permanentes**: faça *retry* apenas em `503`, `429`, `504` e *timeouts* de rede. Nunca repita `400 Bad Request`, `401 Unauthorized` ou `422 Unprocessable Entity`.
- **Proteja contra erro humano**: estudos operacionais mostram que falhas humanas de configuração/deploy são a maior causa de incidentes. Mitigue com pipelines automatizados, suítes de testes ([[TDD]] / [[BDD]]), *feature flags*, *rollbacks* instantâneos e revisões *blameless postmortem*.
- **Idempotência ponta a ponta**: combine chaves de idempotência (`Idempotency-Key`), restrições `UNIQUE` no banco e [[Workers Assíncronos]] com *Dead Letter Queue* (DLQ) para garantir que falhas parciais possam ser reprocessadas com segurança.
- **Observabilidade voltada a MTTR**: logs estruturados com `correlationId`, métricas (taxa de erro, latência p95/p99, estado do *Circuit Breaker*) e *tracing* distribuído reduzem drasticamente o tempo de diagnóstico.
- **Em produção com Spring Boot**: prefira bibliotecas maduras como **Resilience4j** para combinar `@Retry`, `@CircuitBreaker`, `@TimeLimiter` e `@Bulkhead` com métricas exportadas para Prometheus/Micrometer.

## Testes

- **Testes unitários de falhas controladas (JUnit 5 + Mockito)**: injetando `SleepStrategy` no-op (`ms -> {}`), os testes de *retry* executam em milissegundos sem `Thread.sleep`.
- **Testes de não-repetição**: garantir que erros permanentes propagam imediatamente sem desperdiçar tentativas.
- **Testes de caos e resiliência**: simular latência alta, perda de pacotes e queda do banco em ambiente de *staging* (ex.: Toxiproxy ou Chaos Mesh) para validar *timeouts*, *fallbacks* e alertas.

```java
import org.junit.jupiter.api.Test;
import java.math.BigDecimal;
import java.util.concurrent.Executors;
import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.Mockito.*;

class ConsultaCotacaoServiceTest {

    @Test
    void deveRecuperarNaSegundaTentativaAposFalhaTransitoria() {
        CotacaoGateway gateway = mock(CotacaoGateway.class);
        when(gateway.buscarCotacaoAtual("USD"))
            .thenThrow(new IntegracaoTransitoriaException("503", null))
            .thenReturn(new BigDecimal("5.20"));

        var retry = new RetryExecutor(3, 50, ms -> {}); // Sem espera real no teste
        var service = new ConsultaCotacaoService(gateway, retry, Executors.newVirtualThreadPerTaskExecutor());

        assertEquals(new BigDecimal("5.20"), service.consultar("USD"));
        verify(gateway, times(2)).buscarCotacaoAtual("USD");
    }

    @Test
    void deveUsarFallbackQuandoTodasAsTentativasFalharem() {
        CotacaoGateway gateway = mock(CotacaoGateway.class);
        when(gateway.buscarCotacaoAtual("USD"))
            .thenThrow(new IntegracaoTransitoriaException("Timeout", null));

        var retry = new RetryExecutor(3, 50, ms -> {});
        var service = new ConsultaCotacaoService(gateway, retry, Executors.newVirtualThreadPerTaskExecutor());

        assertEquals(new BigDecimal("5.05"), service.consultar("USD"));
        verify(gateway, times(3)).buscarCotacaoAtual("USD");
    }
}
```

## Checklist

- [ ] Todas as integrações externas (HTTP, [[JDBC|banco]], filas) possuem *timeouts* de conexão e leitura explícitos.
- [ ] *Retries* são aplicados apenas a falhas transitórias e operações idempotentes, com *exponential backoff* e *jitter*.
- [ ] Dependências externas críticas estão protegidas por *Circuit Breaker* e estratégia clara de *fallback* ou erro controlado.
- [ ] Operações críticas de escrita usam [[Transações e ACID]] e chaves de idempotência contra duplicidade.
- [ ] Processamentos em segundo plano contam com [[Workers Assíncronos]] e *Dead Letter Queue* (DLQ).
- [ ] Logs estruturados com `correlationId`, alertas de *Error Rate* e latência p99 estão configurados.
- [ ] Suíte automatizada ([[TDD]] e [[BDD]]) cobre cenários de falha, *timeout* e regressão.

## Glossário

- **Fault vs. Failure**: *fault* é o defeito em um componente; *failure* é quando o sistema inteiro deixa de atender o usuário.
- **MTBF (*Mean Time Between Failures*)**: intervalo médio de operação correta entre duas falhas consecutivas.
- **MTTR (*Mean Time To Recovery*)**: tempo médio necessário para restaurar o funcionamento normal após uma falha.
- **Exponential Backoff com Jitter**: aumento exponencial do intervalo entre tentativas somado a uma variação aleatória para evitar colisões simultâneas.
- **Circuit Breaker**: padrão que interrompe chamadas a um serviço falhando repetidamente, evitando esgotamento de recursos.
- **Bulkhead**: isolamento de pools de threads/conexões para impedir que uma dependência lenta derrube o restante da aplicação.

## Conexões

- [[Disponibilidade]] — maior MTBF e menor MTTR resultam diretamente em maior disponibilidade operacional.
- [[Integridade]] — garante que falhas parciais e *retries* não corrompam o estado nem dupliquem dados.
- [[Confidencialidade]] — distinção terminológica essencial entre estabilidade do sistema e sigilo das informações.
- [[TDD]] — testes unitários automatizados e *design* desacoplado reduzem drasticamente defeitos em produção.
- [[Webhook]] — aplica persistência prévia, idempotência e reconciliação para tolerar entregas duplicadas ou fora de ordem.
- [[Workers Assíncronos]] — isolamento de falhas, reprocessamento assíncrono e DLQ.
- [[Interfaces e Polimorfismo em Java]] — permite abstrair gateways externos e simular falhas de forma determinística nos testes.

## Referências

- **Kleppmann, Martin.** *Designing Data-Intensive Applications*. O'Reilly Media (Capítulo 1: *Reliable, Scalable, and Maintainable Applications*).
- **ISO/IEC 25010.** *Systems and software Quality Requirements and Evaluation (SQuaRE)* — https://iso25000.com/index.php/en/iso-25000-standards/iso-25010
- **Nygard, Michael T.** *Release It!: Design and Deploy Production-Ready Software* (2ª ed.). Pragmatic Bookshelf.
- **Resilience4j.** *Resilience4j Documentation* — https://resilience4j.readme.io/
