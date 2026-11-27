---
title: "Spring Boot (MOC)"
tags:
  - spring-boot
  - java
  - arquitetura-de-software
  - engenharia-de-software
  - moc
tipo: mapa-de-conteudo
---

# Spring Boot

O **Spring Boot** acelera a construção de aplicações Java prontas para produção por meio de autoconfiguração, servidor embutido e gerenciamento automático de componentes pelo **IoC Container** (*ApplicationContext*). A base desse modelo está em como os [[Spring Beans]] são registrados, configurados e conectados via [[Injeção de Dependências no Spring]], estendendo-se para APIs REST, eventos internos, integração assíncrona e persistência.

> [!info] Blocos fundamentais deste mapa
> - **Núcleo IoC e Beans**: [[Spring Beans]], [[Injeção de Dependências no Spring]], [[Anotações de Beans e Injeção no Spring]], [[Ciclo de Vida de Beans no Spring]], [[Escopos de Beans no Spring]] e [[Service Locator]].
> - **Web, HTTP e APIs**: [[RestController e APIs REST no Spring]], [[Protocolo HTTP, URL, Headers e ETag]] e [[Internacionalização (i18n) e LocaleResolver no Spring]].
> - **Eventos, Integração e Assincronismo**: [[Eventos e Listeners no Spring]], [[Webhook]] e [[Workers Assíncronos]].
> - **Design e Dados no Spring**: [[POO aplicada no Spring Boot]], [[JDBC]] e [[Transações e ACID]].

## Visão visual das conexões

```mermaid
graph TD
    SB["Spring Boot (ApplicationContext)"] --> BEANS["Spring Beans"]
    SB --> DI["Injeção de Dependências no Spring"]
    SB --> EVT["Eventos e Listeners no Spring"]
    SB --> REST["RestController e APIs REST"]
    SB --> POOSB["POO aplicada no Spring Boot"]
    SB --> JDBC["JDBC"]
    REST --> HTTP["Protocolo HTTP, URL, Headers e ETag"]
    REST --> I18N["i18n e LocaleResolver"]
    REST --> WH["Webhook"]
    WH -->|"Delega processamento"| WA["Workers Assíncronos"]
    EVT -->|"@Async"| WA
    BEANS --> CV["Ciclo de Vida de Beans"]
    BEANS --> ESC["Escopos de Beans"]
    BEANS --> ANOT["Anotações de Beans e Injeção"]
    DI -->|"Alternativa moderna a"| SL["Service Locator"]
    DI -->|"Construtor + final facilita"| TDD["TDD"]
    JDBC -->|"Coordena"| ACID["Transações e ACID"]
    DI -->|"Evita estado inconsistente"| CONF["Confiabilidade"]
```

## Trilha de estudo sugerida

1. **Fundamentos do Container**: [[Spring Beans]] → [[Injeção de Dependências no Spring]] → [[Service Locator]] → [[Anotações de Beans e Injeção no Spring]] → [[Ciclo de Vida de Beans no Spring]] → [[Escopos de Beans no Spring]].
2. **Camada Web e Contratos HTTP**: [[Protocolo HTTP, URL, Headers e ETag]] → [[RestController e APIs REST no Spring]] → [[Internacionalização (i18n) e LocaleResolver no Spring]].
3. **Orientação a Eventos e Assincronismo**: [[Eventos e Listeners no Spring]] → [[Workers Assíncronos]] → [[Webhook]].
4. **Arquitetura e Persistência**: [[POO aplicada no Spring Boot]] → [[JDBC]] → [[Transações e ACID]].

## Notas conectadas

- [[Spring Beans]] — o que são beans, estereótipos, `@Configuration` + `@Bean`, proxies e boas práticas *stateless*.
- [[Injeção de Dependências no Spring]] — Inversão de Controle (IoC), injeção por construtor vs. setter/campo, `@Primary`, `@Qualifier` e testabilidade.
- [[Service Locator]] — padrão clássico comparado à Injeção de Dependências e por que evitar dependências ocultas.
- [[Anotações de Beans e Injeção no Spring]] — guia completo de `@Component`, `@Service`, `@Repository`, `@RestController`, `@ConfigurationProperties`, `@Value`, `@Qualifier`, `@Lazy`, `@DependsOn` e nota histórica sobre `@Required`.
- [[Ciclo de Vida de Beans no Spring]] — instanciação, `BeanPostProcessor`, `@PostConstruct`, `@PreDestroy`, `@Lazy`, `@DependsOn` e `CommandLineRunner`.
- [[Escopos de Beans no Spring]] — `singleton`, `prototype`, escopos web (`request`, `session`, `application`, `websocket`) e resolução via `ObjectProvider`/proxy.
- [[Eventos e Listeners no Spring]] — `ApplicationEventPublisher`, `@EventListener`, `@TransactionalEventListener` e execução assíncrona.
- [[RestController e APIs REST no Spring]] — `@RestController`, validação `@Valid`, `ResponseEntity`, `@RestControllerAdvice` (`ProblemDetail`) e separação de camadas.
- [[Protocolo HTTP, URL, Headers e ETag]] — verbos HTTP, idempotência, anatomia de URL, headers, cache condicional (`ETag`/`304`) e concorrência otimista (`If-Match`/`412`).
- [[Internacionalização (i18n) e LocaleResolver no Spring]] — `MessageSource`, `AcceptHeaderLocaleResolver`, fallback de idiomas e integração REST com Angular.
- [[Webhook]] — recebimento de notificações HTTP orientadas a eventos, validação HMAC-SHA256, idempotência e processamento assíncrono.
- [[Workers Assíncronos]] — processamento em background com `@Async` (`ThreadPoolTaskExecutor`), filas/brokers, idempotência, *Outbox* e DLQ.
- [[POO aplicada no Spring Boot]] — modelo rico vs. anêmico, polimorfismo com `Map`/`List` de beans e encapsulamento com `record` DTOs.
- [[JDBC]] — acesso relacional via `DataSource` (HikariCP), `PreparedStatement` e `JdbcTemplate` em `@Repository`.
- [[Transações e ACID]] — uso seguro de `@Transactional`, propagação, *rollback* e prevenção de *self-invocation*.
- [[TDD]] — como a injeção por construtor permite testar regras de negócio em Java puro (JUnit 5) sem subir o container Spring.
- [[Confiabilidade]] — dependências explícitas e imutáveis (`final`) reduzem falhas silenciosas em produção.
