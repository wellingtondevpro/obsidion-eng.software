---
title: "Eventos e Listeners no Spring"
aliases:
  - "ApplicationEventPublisher"
  - "@EventListener"
  - "@TransactionalEventListener"
  - "Eventos de Domínio no Spring"
  - "Spring Application Events"
tags:
  - spring-boot
  - eventos
  - listeners
  - java
  - arquitetura-orientada-a-eventos
  - engenharia-de-software
tipo: conceito
status: em-estudo
criado: 2026-11-27
---

# Eventos e Listeners no Spring

> [!abstract] Resumo
> O mecanismo de **Eventos e Listeners no Spring** implementa comunicação desacoplada *in-process* baseada no padrão **Observer**, permitindo que um componente publique fatos do domínio via `ApplicationEventPublisher` e múltiplos ouvintes reajam com `@EventListener` ou `@TransactionalEventListener`. Ele reduz o acoplamento entre casos de uso e efeitos colaterais (e-mail, auditoria, métricas) sem exigir, inicialmente, um *broker* externo.

Parte de: [[Spring Boot (MOC)]]

## Objetivos de aprendizagem

Ao estudar este material, você deverá ser capaz de:
- Explicar o papel de `ApplicationEventPublisher`, `ApplicationEventMulticaster`, `@EventListener` e `@TransactionalEventListener` no container Spring.
- Modelar eventos de domínio como `record` imutáveis em Java 21, representando fatos já ocorridos no passado.
- Escolher corretamente entre execução síncrona, assíncrona (`@Async`) e sincronizada com transações (`AFTER_COMMIT`, `BEFORE_COMMIT`, `AFTER_ROLLBACK`).
- Evitar armadilhas clássicas de produção envolvendo *rollback*, transações encerradas (`REQUIRES_NEW`) e perda de eventos em quedas da JVM.
- Testar publicação e consumo de eventos com JUnit 5, Mockito, `@RecordApplicationEvents` e `Awaitility`.

## Conceito e Funcionamento

No Spring Framework, o `ApplicationContext` implementa `ApplicationEventPublisher`. Quando um caso de uso publica um objeto de evento (qualquer POJO ou `record`), o container delega o despacho ao `ApplicationEventMulticaster`, que localiza todos os *beans* com métodos anotados com `@EventListener` compatíveis com o tipo do evento (respeitando herança e filtros SpEL via atributo `condition`).

### Fluxo síncrono vs. transacional (`AFTER_COMMIT`)

```mermaid
sequenceDiagram
    participant C as "Controller (HTTP)"
    participant U as "UseCase (@Transactional)"
    participant DB as "Banco de Dados"
    participant M as "EventMulticaster (Spring)"
    participant L1 as "@EventListener (Síncrono)"
    participant L2 as "@TransactionalEventListener (AFTER_COMMIT)"

    C->>U: 1. POST /api/pedidos
    U->>DB: 2. INSERT pedido (tx aberta)
    U->>M: 3. publishEvent(PedidoCriadoEvent)
    M->>L1: 4. Executa imediatamente na mesma thread e tx
    Note over M,L2: L2 aguarda na sincronização da transação
    U->>DB: 5. COMMIT da transação
    DB-->>U: 6. Commit confirmado
    M->>L2: 7. Dispara AFTER_COMMIT (seguro para e-mail / fila)
    U-->>C: 8. Retorna 201 Created
```

### Comparativo entre modos de execução de Listeners

| Mecanismo | Thread de execução | Relação com a transação do publicador | Quando usar |
| :--- | :--- | :--- | :--- |
| **`@EventListener`** | Mesma *thread* do publicador | **Participa da mesma transação**; exceção causa *rollback* total | Invariantes internos do mesmo agregado/módulo que devem falhar juntos |
| **`@EventListener` + `@Async`** | *Thread* de um `Executor` dedicado | **Sem transação do publicador**; pode rodar *antes* do `COMMIT`! | Tarefas que não dependem de dados recém-persistidos (ex.: telemetria simples) |
| **`@TransactionalEventListener(AFTER_COMMIT)`** | Mesma *thread* (ou outra com `@Async`) | Só dispara **após `COMMIT` bem-sucedido**; ignorado em *rollback* | E-mails, notificações, webhooks, publicação em fila ou auditoria pós-persistência |
| **`@TransactionalEventListener(BEFORE_COMMIT)`** | Mesma *thread* do publicador | Executa antes do `COMMIT`, ainda dentro da transação ativa | Gravar registro na tabela de *Outbox* ou auditoria atômica na mesma transação |

> [!important] Regra de ouro para persistência + eventos
> Sempre que um *listener* aciona efeitos externos (e-mail, HTTP, fila) ou lê dados que acabaram de ser salvos, use **`@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)`**. Com `@EventListener` comum + `@Async`, a outra *thread* pode consultar o banco antes do `COMMIT` e não enxergar o registro — ou enviar um e-mail de confirmação para uma compra que sofreu *rollback*.

> [!warning] Armadilha clássica: gravar no banco dentro de `AFTER_COMMIT`
> Quando o `AFTER_COMMIT` é invocado, a transação original já foi confirmada e encerrada, mas o recurso da conexão ainda pode estar vinculado à *thread*. Se o *listener* tentar salvar algo com `@Transactional` padrão (`REQUIRED`), o Spring reaproveita o contexto já finalizado e **silenciosamente não faz commit**. Para persistir em `AFTER_COMMIT`, declare **`@Transactional(propagation = Propagation.REQUIRES_NEW)`** (ou prefira `BEFORE_COMMIT`).

## Exemplo prático na Engenharia de Software

Separação limpa em **Java 21 + Spring Boot 3** (`Controller → UseCase → Repository + Event → Listeners`):

### 1. Evento imutável e DTOs (`record`)

```java
package com.exemplo.pedidos.domain.event;

import java.math.BigDecimal;
import java.time.Instant;
import java.util.UUID;

public record PedidoCriadoEvent(
    UUID pedidoId,
    String clienteEmail,
    BigDecimal valorTotal,
    Instant ocorridoEm
) {}
```

### 2. UseCase publicador (`@Transactional`) e Controller fino

```java
package com.exemplo.pedidos.application;

import com.exemplo.pedidos.domain.Pedido;
import com.exemplo.pedidos.domain.PedidoRepository;
import com.exemplo.pedidos.domain.event.PedidoCriadoEvent;
import org.springframework.context.ApplicationEventPublisher;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.math.BigDecimal;
import java.time.Instant;
import java.util.UUID;

@Service
public class CriarPedidoUseCase {

    private final PedidoRepository repository;
    private final ApplicationEventPublisher publisher;

    public CriarPedidoUseCase(PedidoRepository repository, ApplicationEventPublisher publisher) {
        this.repository = repository;
        this.publisher = publisher;
    }

    @Transactional
    public PedidoResponse executar(CriarPedidoRequest request) {
        Pedido salvo = repository.save(Pedido.novo(request.clienteEmail(), request.valorTotal()));

        // Publica fato do domínio sem acoplar o caso de uso a e-mail ou auditoria
        publisher.publishEvent(new PedidoCriadoEvent(
            salvo.getId(), salvo.getClienteEmail(), salvo.getValorTotal(), Instant.now()
        ));

        return new PedidoResponse(salvo.getId(), salvo.getClienteEmail(), salvo.getValorTotal());
    }

    public record CriarPedidoRequest(String clienteEmail, BigDecimal valorTotal) {}
    public record PedidoResponse(UUID id, String clienteEmail, BigDecimal valorTotal) {}
}
```

```java
package com.exemplo.pedidos.api;

import com.exemplo.pedidos.application.CriarPedidoUseCase;
import com.exemplo.pedidos.application.CriarPedidoUseCase.*;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/pedidos")
public class PedidoController {

    private final CriarPedidoUseCase useCase;

    public PedidoController(CriarPedidoUseCase useCase) {
        this.useCase = useCase;
    }

    @PostMapping
    public ResponseEntity<PedidoResponse> criar(@RequestBody CriarPedidoRequest request) {
        return ResponseEntity.status(HttpStatus.CREATED).body(useCase.executar(request));
    }
}
```

### 3. Listeners: `AFTER_COMMIT` + `@Async` e `BEFORE_COMMIT`

```java
package com.exemplo.pedidos.infrastructure.listener;

import com.exemplo.pedidos.domain.event.PedidoCriadoEvent;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.scheduling.annotation.Async;
import org.springframework.stereotype.Component;
import org.springframework.transaction.event.TransactionPhase;
import org.springframework.transaction.event.TransactionalEventListener;

@Component
public class PedidoEventListeners {

    private static final Logger log = LoggerFactory.getLogger(PedidoEventListeners.class);

    @Async("notificacaoExecutor")
    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    public void enviarConfirmacaoPorEmail(PedidoCriadoEvent event) {
        // Só executa se o pedido foi efetivamente confirmado no banco
        log.info("Enviando e-mail de confirmação do pedido {} para {}", event.pedidoId(), event.clienteEmail());
    }

    @TransactionalEventListener(phase = TransactionPhase.AFTER_ROLLBACK)
    public void registrarFalhaDeCriacao(PedidoCriadoEvent event) {
        log.warn("Transação revertida para pedido do cliente {}", event.clienteEmail());
    }
}
```

> [!tip] Visão de Mentor — O parâmetro `fallbackExecution`
> Por padrão, `@TransactionalEventListener` tem `fallbackExecution = false`: se o evento for publicado **fora** de uma transação ativa, o *listener* simplesmente **não executa**. Só altere para `fallbackExecution = true` quando o método também puder rodar em fluxos não transacionais.

## Segurança, Confiabilidade e Boas Práticas

- **Rollback implícito no `@EventListener` síncrono**: uma exceção não tratada em qualquer *listener* síncrono interrompe os demais ouvintes e força *rollback* da transação do publicador. Avalie se a falha do efeito colateral deve mesmo abortar a operação principal.
- **Durabilidade (*In-Process* vs. Broker)**: eventos do Spring vivem **apenas em memória**. Se a JVM reiniciar enquanto um *listener* `@Async` está na fila de *threads*, o evento é perdido definitivamente. Para operações financeiras ou críticas, combine `@TransactionalEventListener(BEFORE_COMMIT)` com a tabela *Transactional Outbox* ou delegue para [[Workers Assíncronos]] com RabbitMQ/Kafka.
- **Imutabilidade e payloads enxutos**: modele eventos como `record` imutáveis carregando apenas IDs e dados essenciais — nunca passe entidades JPA gerenciadas (*lazy proxies* falham com `LazyInitializationException` em outra *thread* `@Async`).
- **Evite "arquitetura pinball"**: encadear `EventoA → ListenerA → EventoB → ListenerB → EventoC` obscurece o fluxo de negócio e dificulta depuração. Prefira eventos para desacoplar efeitos secundários ou fronteiras de módulos, mantendo a orquestração principal legível.
- **Ordenação explícita e filtros**: quando a ordem entre *listeners* síncronos importar, use `@Order(1)` / `@Order(2)`; para filtragem condicional simples, utilize `@EventListener(condition = "#event.valorTotal.doubleValue() > 1000")`.
- **Tratamento de exceções em `@Async`**: exceções lançadas em métodos `@Async` com retorno `void` não chegam ao publicador — configure um `AsyncUncaughtExceptionHandler` global para logar e alertar falhas.

## Testes

- **Teste unitário (JUnit 5 + Mockito)**: valide que o *UseCase* publica o evento esperado com os dados corretos usando `ArgumentCaptor<PedidoCriadoEvent>` sobre um mock de `ApplicationEventPublisher`.
- **Teste de integração com `@RecordApplicationEvents`**: o Spring Test captura todos os eventos publicados durante o teste sem precisar de mocks:

```java
@SpringBootTest
@RecordApplicationEvents
class CriarPedidoUseCaseIntegrationTest {

    @Autowired private CriarPedidoUseCase useCase;
    @Autowired private ApplicationEvents events;

    @Test
    void devePublicarPedidoCriadoEventAposCommit() {
        useCase.executar(new CriarPedidoRequest("ana@exemplo.com", new BigDecimal("199.90")));

        long total = events.stream(PedidoCriadoEvent.class)
            .filter(e -> "ana@exemplo.com".equals(e.clienteEmail()))
            .count();
        assertEquals(1, total);
    }
}
```

- **Teste de *listeners* assíncronos (`Awaitility`)**: combine `Awaitility.await().atMost(Duration.ofSeconds(3)).untilAsserted(...)` para verificar o efeito colateral de métodos `@Async`, e teste também o cenário de *rollback* confirmando que o `AFTER_COMMIT` não foi invocado.

## Checklist

- [ ] Eventos nomeados no passado (`PedidoCriadoEvent`) e modelados como `record` imutável.
- [ ] Nenhuma entidade JPA gerenciada enviada dentro do objeto de evento.
- [ ] `@TransactionalEventListener(phase = AFTER_COMMIT)` usado para efeitos externos pós-persistência.
- [ ] `Propagation.REQUIRES_NEW` aplicado caso um *listener* `AFTER_COMMIT` precise gravar no banco.
- [ ] Pool dedicado (`ThreadPoolTaskExecutor`) e `AsyncUncaughtExceptionHandler` configurados para `@Async`.
- [ ] Tarefas críticas protegidas por *Outbox* ou mensageria externa em vez de depender apenas de memória da JVM.
- [ ] Testes automatizados cobrindo publicação (`ApplicationEvents`), *rollback* e execução assíncrona (`Awaitility`).

## Glossário

- **`ApplicationEventPublisher`**: interface do Spring usada para publicar eventos de aplicação sem acoplamento direto aos consumidores.
- **`ApplicationEventMulticaster`**: componente interno do container que gerencia o registro e o despacho de eventos aos *listeners*.
- **Evento de Domínio**: objeto imutável que representa um fato relevante que já ocorreu no sistema (ex.: `PedidoPagoEvent`).
- **`TransactionPhase`**: enumeração do Spring (`BEFORE_COMMIT`, `AFTER_COMMIT`, `AFTER_ROLLBACK`, `AFTER_COMPLETION`) que define o instante de disparo do *listener* em relação à transação.
- **Transactional Outbox**: padrão arquitetural que persiste o evento na mesma transação do domínio para posterior publicação confiável em um *broker*.

## Conexões

- [[Padrões de Projeto Comportamentais e DAO (Strategy, Observer, DAO)]] — fundamento teórico do padrão *Observer* implementado pelo Spring Events.
- [[Transações e ACID]] — base necessária para compreender `BEFORE_COMMIT`, `AFTER_COMMIT`, *rollback* e `REQUIRES_NEW`.
- [[Workers Assíncronos]] — evolução natural quando eventos precisam sobreviver a quedas da JVM com filas, *retries* e DLQ.
- [[Spring Beans]] — publicadores e ouvintes são *beans* descobertos e orquestrados pelo container IoC.
- [[Injeção de Dependências no Spring]] — injeta `ApplicationEventPublisher` via construtor nos casos de uso.
- [[Webhook]] — frequentemente publica eventos internos após persistir o payload e responder `202 Accepted`.
- [[Princípios SOLID]] — eventos internos promovem SRP e OCP ao adicionar novos efeitos colaterais sem alterar o caso de uso original.
- [[Confiabilidade]] — explica os limites de entrega em memória e como garantir durabilidade com *Outbox*.

## Referências

- **Spring.** *Spring Framework Reference — Standard and Custom Events* — https://docs.spring.io/spring-framework/reference/core/beans/context-introduction.html#context-functionality-events
- **Spring.** *Transaction-bound Events (`@TransactionalEventListener`)* — https://docs.spring.io/spring-framework/reference/data-access/transaction/event.html
- **Spring.** *Testing Application Events (`@RecordApplicationEvents`)* — https://docs.spring.io/spring-framework/reference/testing/testcontext-framework/application-events.html
- **Richardson, C.** *Microservices Patterns — Transactional Outbox & Domain Events* — Manning, 2018.
