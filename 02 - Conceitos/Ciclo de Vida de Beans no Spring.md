---
title: "Ciclo de Vida de Beans no Spring"
aliases:
  - "Ciclo de Vida Spring"
  - "Bean Lifecycle"
  - "@PostConstruct e @PreDestroy"
  - "CommandLineRunner"
  - "ApplicationRunner"
tags:
  - spring-boot
  - spring-beans
  - ciclo-de-vida
  - java
  - engenharia-de-software
tipo: conceito
status: em-estudo
criado: 2026-11-27
---

# Ciclo de Vida de Beans no Spring

> [!abstract] Resumo
> O **Ciclo de Vida de Beans no Spring** define a sequência determinística executada pelo `ApplicationContext` desde a leitura da `BeanDefinition`, instanciação e injeção de dependências até a aplicação de `BeanPostProcessor`, *callbacks* de inicialização (`@PostConstruct`), criação de proxies AOP, uso e encerramento gracioso (`@PreDestroy`).

Parte de: [[Spring Boot (MOC)]]

## Objetivos de aprendizagem

Ao estudar este material, você deverá ser capaz de:
- Descrever a ordem exata das etapas do ciclo de vida de um bean, destacando onde atuam `BeanFactoryPostProcessor` e `BeanPostProcessor`.
- Escolher corretamente entre Construtor, `@PostConstruct`, `InitializingBean`, `initMethod`, `CommandLineRunner`/`ApplicationRunner` e `ApplicationReadyEvent`.
- Explicar por que `@Transactional` e `@Async` falham quando invocados dentro de `@PostConstruct`.
- Controlar inicialização tardia (`@Lazy`) e ordenação (`@DependsOn`), reconhecendo seus *trade-offs* em produção.
- Evitar *memory leaks* sabendo por que o container **não** executa `@PreDestroy` em beans `prototype` e validar o ciclo de vida com testes automatizados.

## Conceito e Funcionamento

Entender a ordem exata do ciclo de vida evita alguns dos bugs mais sutis em Spring Boot (como transações ignoradas na inicialização ou recursos nunca liberados no desligamento). O processo segue 10 etapas bem definidas no `AbstractAutowireCapableBeanFactory`:

```mermaid
flowchart TD
    S1["1. BeanDefinition carregada + BeanFactoryPostProcessor"] --> S2["2. Instanciação (Construtor / @Bean)"]
    S2 --> S3["3. Injeção de Dependências (@Autowired / @Value)"]
    S3 --> S4["4. Interfaces *Aware (BeanNameAware, ApplicationContextAware)"]
    S4 --> S5["5. BeanPostProcessor.postProcessBeforeInitialization (@PostConstruct)"]
    S5 --> S6["6. InitializingBean.afterPropertiesSet()"]
    S6 --> S7["7. Custom initMethod (@Bean(initMethod = ...))"]
    S7 --> S8["8. BeanPostProcessor.postProcessAfterInitialization (Proxies AOP/CGLIB)"]
    S8 --> S9["9. Bean Pronto no Contexto (+ CommandLineRunner / ApplicationReadyEvent)"]
    S9 --> S10{"Escopo é prototype?"}
    S10 -- "Sim" --> S11["Container libera controle (SEM @PreDestroy!)"]
    S10 -- "Não (singleton)" --> S12["10. Shutdown: @PreDestroy → DisposableBean.destroy() → destroyMethod"]
```

> [!important] Por que `@Transactional` dentro de `@PostConstruct` NÃO funciona?
> Observe as etapas **5** e **8** no diagrama acima: o `@PostConstruct` é disparado pelo `CommonAnnotationBeanPostProcessor` durante `postProcessBeforeInitialization` (**antes** da criação dos proxies AOP). O proxy transacional (`AnnotationAwareAspectJAutoProxyCreator`) só envolve o bean na etapa **8** (`postProcessAfterInitialization`). Portanto, para executar operações transacionais na subida da aplicação, use `ApplicationRunner` ou um listener de `ApplicationReadyEvent` (veja [[Eventos e Listeners no Spring]]).

### Comparação dos mecanismos de inicialização e destruição

| Mecanismo | Quando executa | Acoplamento ao Spring | Caso de uso ideal |
| :--- | :--- | :--- | :--- |
| **Construtor** | Etapa 2 (Instanciação) | Zero (Java puro) | Receber dependências `final` e validações simples de invariantes |
| **`@PostConstruct` / `@PreDestroy`** (`jakarta.annotation`) | Etapas 5 e 10 | Baixo (padrão Jakarta EE) | Inicializar/fechar recursos locais após injeção (pools, caches, clientes) |
| **`InitializingBean` / `DisposableBean`** | Etapas 6 e 10 | Alto (interfaces Spring) | Evitar em código de negócio; usado internamente por bibliotecas do framework |
| **`@Bean(initMethod, destroyMethod)`** | Etapas 7 e 10 | Baixo (externo à classe) | Bibliotecas de terceiros cujo código-fonte você não pode anotar (por padrão, o Spring já infere métodos públicos `close()` ou `shutdown()`) |
| **`CommandLineRunner` / `ApplicationRunner`** | Pós-etapa 9 (após todos os beans e proxies prontos) | Médio (Spring Boot) | Carga inicial (*seed*), validação de conectividade com banco/APIs usando proxies completos |
| **`ApplicationReadyEvent`** | Pós-etapa 9 (contexto totalmente pronto para receber tráfego) | Médio (Eventos Spring) | Disparar aquecimento de cache ou rotinas pós-*startup* de forma desacoplada |

### Controle fino: `@Lazy` e `@DependsOn`

- **`@Lazy`**: adia a instanciação do bean `singleton` até o primeiro acesso. Pode acelerar o *startup* em desenvolvimento, mas atrasa a descoberta de erros para *runtime*.
- **`@DependsOn("outroBean")`**: força o container a inicializar `outroBean` antes do bean atual mesmo quando não há referência direta no construtor (ex.: um bean que registra drivers ou popula cache estático antes de outro iniciar).

> [!tip] Dica de mentoria: `jakarta.annotation` no Spring Boot 3
> No Spring Boot 3 (Spring Framework 6), o pacote `javax.annotation.PostConstruct` foi substituído por **`jakarta.annotation.PostConstruct`** e **`jakarta.annotation.PreDestroy`**. Usar o import antigo `javax.*` causa falha de compilação ou faz o callback ser silenciosamente ignorado.

## Exemplo prático na Engenharia de Software

Implementação em **Java 21 + Spring Boot 3** demonstrando `jakarta.annotation.PostConstruct`/`PreDestroy`, `@Bean(initMethod, destroyMethod)` para cliente externo, `@DependsOn` e `ApplicationRunner`:

```java
package com.exemplo.infra.lifecycle;

import jakarta.annotation.PostConstruct;
import jakarta.annotation.PreDestroy;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Component;

import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.TimeUnit;

@Component("poolAuditoria")
public class PoolAuditoriaComponent {

    private static final Logger log = LoggerFactory.getLogger(PoolAuditoriaComponent.class);
    private ExecutorService executor;

    @PostConstruct
    public void abrirPool() {
        this.executor = Executors.newFixedThreadPool(4);
        log.info("Pool de auditoria inicializado com 4 threads.");
    }

    public void submeter(Runnable tarefa) {
        executor.submit(tarefa);
    }

    @PreDestroy
    public void encerrarPool() throws InterruptedException {
        log.info("Encerrando pool de auditoria graciosamente...");
        executor.shutdown();
        if (!executor.awaitTermination(10, TimeUnit.SECONDS)) {
            executor.shutdownNow();
        }
    }
}
```

```java
package com.exemplo.infra.lifecycle;

import org.springframework.boot.ApplicationRunner;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.context.annotation.DependsOn;
import org.springframework.context.annotation.Lazy;

@Configuration
public class LifecycleConfig {

    // Exemplo para classe externa onde não podemos usar @PostConstruct/@PreDestroy
    @Bean(initMethod = "conectar", destroyMethod = "desconectar")
    @DependsOn("poolAuditoria")
    public ClienteExternoLegado clienteExternoLegado() {
        return new ClienteExternoLegado("https://api.parceiro.interno");
    }

    // Bean pesado carregado apenas sob demanda
    @Bean
    @Lazy
    public MotorRelatorioPesado motorRelatorioPesado() {
        return new MotorRelatorioPesado();
    }

    // Executa após TODOS os beans e proxies (@Transactional) estarem 100% prontos
    @Bean
    public ApplicationRunner verificadorStartup(ClienteExternoLegado cliente) {
        return args -> cliente.verificarSaude();
    }
}
```

**Decisões arquiteturais do exemplo:**
1. **Encerramento gracioso no `@PreDestroy`**: chama `shutdown()` seguido de `awaitTermination(...)` antes de `shutdownNow()`, evitando perda de eventos em andamento durante um *deploy* ou *scale-down*.
2. **`initMethod` e `destroyMethod`**: mantém `ClienteExternoLegado` livre de anotações de framework.
3. **`ApplicationRunner` em vez de `@PostConstruct` para checagens externas**: garante que proxies AOP, métricas e bancos já estejam prontos.

## Segurança, Confiabilidade e Boas Práticas

- **Memory Leak em beans `prototype`**: como o Spring não armazena referência a instâncias `prototype` após criá-las, **ele nunca invoca `@PreDestroy`** nesses beans. Se um `prototype` abre arquivos, conexões ou *executors*, o próprio código consumidor deve fechá-los (ex.: implementando `AutoCloseable` com `try-with-resources`).
- **Startup lento e probes do [[Kubernetes]]**: executar chamadas HTTP demoradas ou grandes cargas de banco dentro de `@PostConstruct` trava a subida do `ApplicationContext`, podendo estourar `startupProbe` / `livenessProbe` e causar *CrashLoopBackOff*. Prefira processamento assíncrono pós-subida ou *warm-up* controlado.
- ***Graceful Shutdown* em produção**: configure `server.shutdown=graceful` e `spring.lifecycle.timeout-per-shutdown-phase=30s` no `application.yml` para que o container aguarde requisições HTTP ativas terminarem antes de disparar `@PreDestroy` em *pools* e conexões de banco.
- **Exceções no construtor vs. `@Lazy`**: sem `@Lazy`, qualquer falha de inicialização derruba a aplicação imediatamente (*fail-fast*). Com `@Lazy`, o erro fica adormecido até o primeiro acesso em produção.

> [!warning] Cuidado com `destroyMethod` inferido automaticamente
> Em métodos `@Bean`, o Spring usa `destroyMethod = AbstractBeanDefinition.INFER_METHOD` por padrão, o que chama automaticamente qualquer método público `close()` ou `shutdown()` da classe retornada. Se isso não for desejado (ex.: um recurso compartilhado externamente), desative explicitamente com `@Bean(destroyMethod = "")`.

## Testes

- **Teste unitário puro (sem Spring — [[TDD]])**: quando uma classe depende de `@PostConstruct`, o container não está presente no `new MinhaClasse()`; chame o método de inicialização explicitamente no teste (ou mova inicializações leves para o construtor).
- **Teste de ciclo de vida com `ApplicationContextRunner` / `AnnotationConfigApplicationContext`**: valide a ordem exata de execução e confirme que `@PreDestroy` fecha os recursos ao encerrar o contexto:

```java
import com.exemplo.infra.lifecycle.PoolAuditoriaComponent;
import org.junit.jupiter.api.Test;
import org.springframework.context.annotation.AnnotationConfigApplicationContext;
import static org.assertj.core.api.Assertions.assertThatNoException;

class PoolAuditoriaLifecycleTest {

    @Test
    void deveInicializarEEncerrarRecursosNoCicloDeVida() {
        try (var context = new AnnotationConfigApplicationContext(PoolAuditoriaComponent.class)) {
            PoolAuditoriaComponent pool = context.getBean(PoolAuditoriaComponent.class);
            assertThatNoException().isThrownBy(() -> pool.submeter(() -> {}));
        }
        // Ao sair do try-with-resources, context.close() dispara automaticamente @PreDestroy
    }
}
```

- **Teste de integração (`@SpringBootTest`)**: garanta que todos os `ApplicationRunner` e `@PostConstruct` completam com sucesso no perfil de teste (ou desative *runners* pesados com `@Profile("!test")`).

## Checklist

- [ ] Imports de ciclo de vida usam `jakarta.annotation.PostConstruct` e `jakarta.annotation.PreDestroy` (Spring Boot 3+).
- [ ] Todo recurso aberto em `@PostConstruct` (threads, sockets, streams) possui limpeza correspondente em `@PreDestroy`.
- [ ] Nenhuma lógica que exija `@Transactional` ou `@Async` está dentro de `@PostConstruct`.
- [ ] Beans com escopo `prototype` não dependem de `@PreDestroy` para liberar memória/recursos.
- [ ] *Graceful shutdown* habilitado (`server.shutdown=graceful`) em serviços de produção.
- [ ] Uso de `@Lazy` avaliado com critério para não mascarar falhas de configuração até *runtime*.
- [ ] Testes automatizados cobrem inicialização e fechamento limpo do contexto.

## Glossário

- **`BeanPostProcessor`**: interface do Spring que intercepta a inicialização de beans antes (`postProcessBeforeInitialization`) e depois (`postProcessAfterInitialization`) dos *callbacks*.
- **`@PostConstruct`**: anotação Jakarta executada uma única vez logo após a injeção de dependências e antes da aplicação de proxies AOP.
- **`@PreDestroy`**: anotação Jakarta disparada durante o encerramento gracioso do `ApplicationContext` (apenas para beans gerenciados como `singleton`).
- **Graceful Shutdown**: desligamento ordenado no qual a aplicação para de aceitar novas requisições, conclui as em andamento e só então fecha pools e conexões.
- **`ApplicationRunner`**: interface funcional do Spring Boot executada após o contexto e todos os proxies estarem completamente prontos.

## Conexões

- [[Spring Beans]] — explica `BeanDefinition`, `BeanFactoryPostProcessor` e proxies CGLIB/JDK criados na etapa 8.
- [[Escopos de Beans no Spring]] — determina se o container gerencia a destruição (`singleton`) ou não (`prototype`).
- [[Anotações de Beans e Injeção no Spring]] — detalha `@Lazy`, `@DependsOn` e `@Bean`.
- [[Eventos e Listeners no Spring]] — apresenta `ApplicationReadyEvent` e `ContextClosedEvent` como alternativas orientadas a eventos.
- [[Transações e ACID]] — esclarece por que `@Transactional` exige que o proxy AOP já exista após o ciclo de inicialização.
- [[Kubernetes]] — relaciona tempo de inicialização e *graceful shutdown* com `startupProbe`, `readinessProbe` e `SIGTERM`.
- [[Disponibilidade]] — desligamento gracioso e *startup* rápido evitam queda de requisições em deploys contínuos.
- [[TDD]] — mostra como testar *callbacks* de ciclo de vida com `AnnotationConfigApplicationContext` e testes unitários.

## Referências

- **Spring.** *Spring Framework Reference — Lifecycle Callbacks* — https://docs.spring.io/spring-framework/reference/core/beans/factory-nature.html#beans-factory-lifecycle
- **Spring.** *Spring Framework Reference — Customizing Beans Using a `BeanPostProcessor`* — https://docs.spring.io/spring-framework/reference/core/beans/factory-extension.html#beans-factory-extension-bpp
- **Spring.** *Spring Boot Reference — Application Events, Runners and Graceful Shutdown* — https://docs.spring.io/spring-boot/reference/features/spring-application.html
- **Walls, Craig.** *Spring in Action* (6th ed.). Manning Publications, 2022.
