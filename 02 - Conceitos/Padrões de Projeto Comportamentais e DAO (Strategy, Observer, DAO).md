---
title: "Padrões de Projeto Comportamentais e DAO (Strategy, Observer, DAO)"
aliases:
  - "Strategy"
  - "Observer"
  - "DAO"
  - "Data Access Object"
  - "Padrões Comportamentais"
  - "DAO vs Repository"
tags:
  - design-patterns
  - padroes-comportamentais
  - strategy
  - observer
  - dao
  - java
  - engenharia-de-software
tipo: conceito
status: em-estudo
criado: 2026-11-27
---

# Padrões de Projeto Comportamentais e DAO (Strategy, Observer, DAO)

> [!abstract] Resumo
> **Strategy** encapsula algoritmos intercambiáveis em tempo de execução via polimorfismo, **Observer** desacopla produtores e consumidores de eventos em uma relação um-para-muitos, e **DAO (*Data Access Object*)** isola o acesso à camada de persistência para proteger o domínio de detalhes de banco de dados.

Parte de: [[Arquitetura e Design de Software (MOC)]]

## Objetivos de aprendizagem

Ao estudar este material, você deverá ser capaz de:
- Aplicar o padrão **Strategy** em Java/Spring para substituir cadeias rígidas de `if/else` respeitando OCP.
- Projetar fluxos com **Observer** mitigando riscos clássicos (*memory leaks*, bloqueio de thread e inconsistência transacional).
- Diferenciar **DAO** de **Repository** e evitar *leaky abstractions* na camada de persistência.
- Integrar Strategy, Observer e DAO de forma idiomática com Spring Boot (`Map`/`List` de beans, `@TransactionalEventListener` e `@Repository`).
- Testar estratégias, eventos e DAOs isoladamente com JUnit 5, *fakes* e testes de integração.

## Conceito e Funcionamento

### 1. Strategy (Comportamental — GoF)
Define uma família de algoritmos, encapsula cada um por trás de um contrato (`interface`) e os torna intercambiáveis em *runtime*. O contexto recebe a estratégia por composição/injeção, eliminando condicionais extensas e aplicando **OCP** e **SRP**.

### 2. Observer (Comportamental — GoF)
Estabelece uma dependência um-para-muitos: quando um emissor (*Subject/Publisher*) muda de estado ou emite um evento, todos os interessados (*Observers/Listeners*) são notificados automaticamente sem que o emissor conheça suas implementações.
- **Atenção operacional**: observadores executados de forma síncrona na mesma thread aumentam a latência da requisição principal; falhas não tratadas podem derrubar o fluxo principal; registros manuais sem remoção (*unsubscribe*) causam *Lapsed Listener Problem* (*memory leak*).

### 3. DAO — *Data Access Object* (Persistência — Core J2EE Patterns)
Abstrai e encapsula todo o acesso a uma fonte de dados ([[JDBC]], SQL, JPA, API legada), oferecendo operações limpas ao restante da aplicação.
- **DAO vs. Repository (DDD)**: o **DAO** costuma refletir operações CRUD próximas às tabelas do banco; o **Repository** representa uma coleção em memória de **agregados de domínio**, usando vocabulário de negócio. Ambos protegem o domínio da infraestrutura de persistência.

```mermaid
classDiagram
    class PedidoService {
        -PedidoDao pedidoDao
        -Map~TipoFrete, FreteStrategy~ estrategias
        -ApplicationEventPublisher publisher
        +fecharPedido(NovoPedidoCmd cmd) Pedido
    }
    class FreteStrategy {
        <<interface>>
        +tipo() TipoFrete
        +calcular(BigDecimal pesoKg) BigDecimal
    }
    class FreteNormal {
        +calcular(BigDecimal pesoKg) BigDecimal
    }
    class FreteExpresso {
        +calcular(BigDecimal pesoKg) BigDecimal
    }
    class PedidoDao {
        <<interface>>
        +salvar(Pedido pedido) Pedido
        +buscarPorId(Long id) Optional~Pedido~
    }
    class JdbcPedidoDao {
        +salvar(Pedido pedido) Pedido
        +buscarPorId(Long id) Optional~Pedido~
    }
    class NotaFiscalListener {
        +aoCriarPedido(PedidoCriadoEvent evento) void
    }

    PedidoService --> FreteStrategy : "seleciona (Strategy)"
    PedidoService --> PedidoDao : "persiste (DAO)"
    PedidoService ..> NotaFiscalListener : "notifica evento (Observer)"
    FreteStrategy <|.. FreteNormal
    FreteStrategy <|.. FreteExpresso
    PedidoDao <|.. JdbcPedidoDao
```

### Comparativo: Strategy vs. Observer vs. DAO

| Aspecto | **Strategy** | **Observer** | **DAO** |
| :--- | :--- | :--- | :--- |
| **Categoria** | Comportamental (GoF) | Comportamental (GoF) | Arquitetural / Persistência |
| **Intenção principal** | Trocar algoritmo em *runtime* | Reagir a eventos com baixo acoplamento | Isolar detalhes de armazenamento de dados |
| **Cardinalidade** | 1 contexto → 1 estratégia ativa por vez | 1 emissor → N observadores independentes | 1 serviço → 1 contrato de acesso a dados |
| **Risco clássico** | Excesso de classes para variações triviais | *Memory leak*, latência e evento sem *commit* | *Leaky abstraction* (vazar SQL/`ResultSet`) |
| **Idioma no Spring** | `Map<K, Strategy>` / `List<Strategy>` | `ApplicationEventPublisher` + `@EventListener` | `@Repository` (`JdbcClient` / Spring Data) |

> [!warning] Cuidado com *Leaky Abstractions* no DAO
> Se a interface `PedidoDao` lançar `SQLException`, receber `ResultSet` ou exigir fragmentos de SQL como parâmetro, a abstração "vazou": trocar o mecanismo de persistência ou criar um *fake* em memória passa a exigir dependências do banco. Traduza exceções técnicas para exceções de domínio ou hierarquia neutra (`DataAccessException`).

> [!important] Observer + Banco de Dados: use `AFTER_COMMIT`
> Em aplicações transacionais ([[Transações e ACID]]), disparar e-mail ou webhook dentro da transação antes do *commit* causa inconsistência se ocorrer *rollback* logo em seguida. No Spring, prefira `@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)`.

## Exemplo prático na Engenharia de Software

Fluxo de fechamento de pedido em **Java 21 + Spring Boot 3** unindo **Strategy**, **DAO** e **Observer**:

### 1. Strategy: cálculo de frete extensível

```java
package com.exemplo.checkout;

import org.springframework.stereotype.Component;
import java.math.BigDecimal;

public enum TipoFrete { NORMAL, EXPRESSO }

public interface FreteStrategy {
    TipoFrete tipo();
    BigDecimal calcular(BigDecimal pesoKg);
}

@Component
class FreteNormal implements FreteStrategy {
    @Override public TipoFrete tipo() { return TipoFrete.NORMAL; }
    @Override public BigDecimal calcular(BigDecimal pesoKg) {
        return pesoKg.multiply(new BigDecimal("5.00"));
    }
}

@Component
class FreteExpresso implements FreteStrategy {
    @Override public TipoFrete tipo() { return TipoFrete.EXPRESSO; }
    @Override public BigDecimal calcular(BigDecimal pesoKg) {
        return pesoKg.multiply(new BigDecimal("12.50")).add(new BigDecimal("15.00"));
    }
}
```

### 2. DAO: contrato limpo sem vazar detalhes de [[JDBC]]

```java
package com.exemplo.checkout;

import org.springframework.jdbc.core.simple.JdbcClient;
import org.springframework.stereotype.Repository;
import java.math.BigDecimal;
import java.util.Optional;

public record Pedido(Long id, String clienteEmail, BigDecimal valorTotal, BigDecimal frete) {}

public interface PedidoDao {
    Pedido salvar(Pedido pedido);
    Optional<Pedido> buscarPorId(Long id);
}

@Repository
class JdbcPedidoDao implements PedidoDao {
    private final JdbcClient jdbc;

    JdbcPedidoDao(JdbcClient jdbc) {
        this.jdbc = jdbc;
    }

    @Override
    public Pedido salvar(Pedido pedido) {
        // Uso de parâmetros nomeados previne SQL Injection
        Long idGerado = jdbc.sql("""
                INSERT INTO pedidos (cliente_email, valor_total, frete)
                VALUES (:email, :total, :frete) RETURNING id
                """)
                .param("email", pedido.clienteEmail())
                .param("total", pedido.valorTotal())
                .param("frete", pedido.frete())
                .query(Long.class)
                .single();
        return new Pedido(idGerado, pedido.clienteEmail(), pedido.valorTotal(), pedido.frete());
    }

    @Override
    public Optional<Pedido> buscarPorId(Long id) {
        return jdbc.sql("SELECT id, cliente_email, valor_total, frete FROM pedidos WHERE id = :id")
                .param("id", id)
                .query(Pedido.class)
                .optional();
    }
}
```

### 3. Orquestração + Observer com `AFTER_COMMIT` e processamento assíncrono

```java
package com.exemplo.checkout;

import org.springframework.context.ApplicationEventPublisher;
import org.springframework.scheduling.annotation.Async;
import org.springframework.stereotype.Component;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import org.springframework.transaction.event.TransactionPhase;
import org.springframework.transaction.event.TransactionalEventListener;
import java.math.BigDecimal;
import java.util.*;

public record PedidoCriadoEvent(Long pedidoId, String clienteEmail, BigDecimal total) {}

@Service
public class CheckoutService {
    private final PedidoDao pedidoDao;
    private final Map<TipoFrete, FreteStrategy> estrategias;
    private final ApplicationEventPublisher publisher;

    public CheckoutService(PedidoDao pedidoDao, List<FreteStrategy> lista, ApplicationEventPublisher publisher) {
        this.pedidoDao = pedidoDao;
        this.publisher = publisher;
        this.estrategias = new EnumMap<>(TipoFrete.class);
        lista.forEach(s -> this.estrategias.put(s.tipo(), s));
    }

    @Transactional
    public Pedido fecharPedido(String email, BigDecimal subtotal, BigDecimal pesoKg, TipoFrete tipoFrete) {
        FreteStrategy strategy = Optional.ofNullable(estrategias.get(tipoFrete))
                .orElseThrow(() -> new IllegalArgumentException("Tipo de frete inválido: " + tipoFrete));

        BigDecimal frete = strategy.calcular(pesoKg);
        Pedido salvo = pedidoDao.salvar(new Pedido(null, email, subtotal.add(frete), frete));

        publisher.publishEvent(new PedidoCriadoEvent(salvo.id(), salvo.clienteEmail(), salvo.valorTotal()));
        return salvo;
    }
}

@Component
class AuditoriaENotificacaoListener {

    @Async
    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    public void aoCriarPedido(PedidoCriadoEvent evento) {
        // Executa apenas após commit confirmado e fora da thread HTTP principal
    }
}
```

**Decisões arquiteturais:**
- `CheckoutService` não conhece SQL nem os ouvintes secundários (auditoria, e-mail, nota fiscal).
- `JdbcPedidoDao` encapsula totalmente o `JdbcClient` e usa *bind parameters* contra *SQL Injection*.
- `@TransactionalEventListener(phase = AFTER_COMMIT)` combinado com `@Async` evita notificações fantasmas em caso de *rollback* e libera a thread HTTP rapidamente.

## Segurança, Confiabilidade e Boas Práticas

- **Prevenção a *SQL Injection* no DAO**: jamais concatene strings em queries; utilize sempre `PreparedStatement` ou parâmetros nomeados (`JdbcClient` / JPQL parametrizado).
- **Garantia de entrega em eventos críticos**: eventos em memória do Spring se perdem se a JVM cair antes do processamento assíncrono. Para efeitos críticos (faturamento, integração externa), combine com o padrão **Transactional Outbox** e [[Workers Assíncronos]].
- **Ordem e isolamento de observadores**: não crie dependência implícita de ordem entre *listeners*; trate exceções individualmente para que um observador defeituoso não impeça os demais.
- **Evite *Strategy* para variações fictícias**: se existe apenas uma fórmula estável sem previsão de mudança, uma função simples é preferível a uma hierarquia de interfaces.

## Testes

```java
import org.junit.jupiter.api.Test;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.CsvSource;
import org.springframework.context.ApplicationEventPublisher;
import java.math.BigDecimal;
import java.util.*;
import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.Mockito.*;

class CheckoutPatternsTest {

    @ParameterizedTest
    @CsvSource({ "2.0, 10.00", "5.5, 27.50" })
    void freteNormalDeveCalcularProporcionalAoPeso(BigDecimal peso, BigDecimal esperado) {
        assertEquals(0, esperado.compareTo(new FreteNormal().calcular(peso)));
    }

    @Test
    void devePersistirViaDaoFakeEPublicarEventoDeDominio() {
        // Fake em memória do DAO — prova que não há leaky abstraction
        Map<Long, Pedido> banco = new HashMap<>();
        PedidoDao fakeDao = new PedidoDao() {
            @Override public Pedido salvar(Pedido p) {
                Pedido salvo = new Pedido(1L, p.clienteEmail(), p.valorTotal(), p.frete());
                banco.put(1L, salvo);
                return salvo;
            }
            @Override public Optional<Pedido> buscarPorId(Long id) { return Optional.ofNullable(banco.get(id)); }
        };

        ApplicationEventPublisher publisher = mock(ApplicationEventPublisher.class);
        CheckoutService service = new CheckoutService(fakeDao, List.of(new FreteExpresso()), publisher);

        Pedido criado = service.fecharPedido("u@ex.com", new BigDecimal("100.00"), new BigDecimal("2.0"), TipoFrete.EXPRESSO);

        assertEquals(0, new BigDecimal("140.00").compareTo(criado.valorTotal()));
        verify(publisher).publishEvent(new PedidoCriadoEvent(1L, "u@ex.com", criado.valorTotal()));
    }
}
```

Para `JdbcPedidoDao`, adicione testes de integração com `@JdbcTest` (e banco real via Testcontainers) validando SQL, mapeamento e constraints.

## Checklist

- [ ] Cadeias extensas de `if/else` por algoritmo substituídas por **Strategy** polimórfico.
- [ ] Interface do **DAO** livre de tipos específicos de banco (`ResultSet`, `SQLException`).
- [ ] Queries no DAO utilizam parâmetros vinculados (*PreparedStatement* / *named parameters*).
- [ ] Observadores com efeitos externos executam somente após *commit* (`AFTER_COMMIT`).
- [ ] Tarefas pesadas em observadores delegadas para execução assíncrona (`@Async` / fila).
- [ ] Cada `Strategy` testada isoladamente com testes parametrizados.
- [ ] Eventos críticos avaliados quanto à necessidade de persistência (*Outbox*).

## Glossário

- **Leaky Abstraction**: abstração que deixa vazar detalhes internos de sua implementação, anulando o desacoplamento prometido.
- **Lapsed Listener Problem**: vazamento de memória ocorrido quando um *Subject* mantém referência forte para observadores que nunca se desinscrevem.
- **Data Access Object (DAO)**: padrão que encapsula o acesso a fontes de dados em uma interface dedicada.
- **Repository**: padrão de DDD que oferece semântica de coleção em memória para agregados de domínio, ocultando a persistência.
- **Transactional Outbox**: técnica de gravar eventos na mesma transação do banco de dados para publicação assíncrona confiável posterior.

## Conexões

- [[Eventos e Listeners no Spring]] — aprofunda `ApplicationEventPublisher`, `@EventListener` e `@TransactionalEventListener`.
- [[POO aplicada no Spring Boot]] — demonstra *Strategy* idiomático via injeção de `List`/`Map` de beans.
- [[JDBC]] — tecnologia de acesso relacional comumente encapsulada por DAOs.
- [[Transações e ACID]] — fundamenta o cuidado com `AFTER_COMMIT` e consistência no padrão Observer.
- [[Princípios SOLID]] — Strategy e DAO materializam OCP, ISP e DIP.
- [[Interfaces e Polimorfismo em Java]] — contratos que sustentam os três padrões.
- [[Workers Assíncronos]] — processam efeitos colaterais pesados disparados por eventos.

## Referências

- **Gamma, Erich et al.** *Design Patterns: Elements of Reusable Object-Oriented Software* (GoF). Addison-Wesley, 1994.
- **Fowler, Martin.** *Patterns of Enterprise Application Architecture*. Addison-Wesley, 2002.
- **Refactoring.Guru.** *Behavioral Design Patterns* — https://refactoring.guru/design-patterns/behavioral-patterns
- **Spring.** *Standard and Custom Events — Spring Framework Reference* — https://docs.spring.io/spring-framework/reference/core/beans/context-introduction.html#context-functionality-events
