---
title: "Spring Beans"
aliases:
  - "Bean no Spring"
  - "ApplicationContext"
  - "IoC Container"
  - "Container IoC do Spring"
  - "BeanDefinition"
tags:
  - spring-boot
  - spring-beans
  - ioc
  - java
  - arquitetura-de-software
  - engenharia-de-software
tipo: conceito
status: em-estudo
criado: 2026-11-27
---

# Spring Beans

> [!abstract] Resumo
> Um **Spring Bean** é qualquer objeto Java instanciado, configurado, conectado e gerenciado pelo container de Inversão de Controle (IoC) do Spring (`ApplicationContext`). Em vez de acoplar o código à criação manual de objetos com `new`, a aplicação descreve metadados (`BeanDefinition`) e delega ao container o gerenciamento completo de dependências, proxies e ciclo de vida.

Parte de: [[Spring Boot (MOC)]]

## Objetivos de aprendizagem

Ao estudar este material, você deverá ser capaz de:
- Explicar o que é um Spring Bean e diferenciar `BeanFactory`, `ApplicationContext` e `BeanDefinition`.
- Descrever o fluxo interno do container IoC, incluindo `BeanPostProcessor` e a criação de proxies dinâmicos (JDK e CGLIB).
- Escolher corretamente entre registro via estereótipos (`@Component`, `@Service`, `@Repository`, `@RestController`) e métodos `@Bean` em `@Configuration`.
- Identificar riscos de produção como estado mutável em `singleton`, *self-invocation* em proxies e `NoUniqueBeanDefinitionException`.
- Validar o registro e a montagem de beans com testes unitários puros, `ApplicationContextRunner` e `@SpringBootTest`.

## Conceito e Funcionamento

No Spring Framework, o **IoC Container** é o motor responsável por transformar classes comuns em componentes gerenciados. O container lê metadados de configuração (anotações, classes `@Configuration` ou XML), constrói um catálogo interno de **`BeanDefinition`** e, a partir dele, instancia, injeta dependências e envolve os beans com capacidades transversais (como transações, cache, segurança e execução assíncrona).

### `BeanFactory` vs. `ApplicationContext`

| Aspecto | `BeanFactory` | `ApplicationContext` |
| :--- | :--- | :--- |
| **Papel** | Interface raiz do container IoC (fornece registro e resolução básica de beans) | Subinterface corporativa usada no Spring Boot (estende `BeanFactory`) |
| **Inicialização de Singletons** | Preguiçosa (*lazy*) por padrão — cria o bean só no primeiro `getBean()` | Antecipada (*eager*) por padrão — detecta erros de configuração no *startup* |
| **Recursos corporativos** | Apenas DI básica | Eventos (`ApplicationEventPublisher`), [[Internacionalização (i18n) e LocaleResolver no Spring\|i18n]] (`MessageSource`), `Environment`/Profiles e auto-registro de `BeanPostProcessor` |
| **Uso na prática** | Cenários extremamente restritos de memória | Padrão absoluto em aplicações Spring Boot |

### Pipeline interno do Container IoC e Proxies

```mermaid
flowchart TD
    A["Metadados (@ComponentScan, @Configuration, @Bean)"] --> B["BeanDefinitionRegistry (Catálogo de BeanDefinition)"]
    B --> C["BeanFactoryPostProcessor (Resolve placeholders e propriedades)"]
    C --> D["Instanciação e Injeção de Dependências"]
    D --> E["BeanPostProcessor (Antes e Depois da Inicialização)"]
    E --> F{"Precisa de AOP (@Transactional, @Async, @Cacheable)?"}
    F -- "Sim (Interface ou Classe)" --> G["Proxy Dinâmico (CGLIB padrão no Spring Boot / JDK)"]
    F -- "Não" --> H["Instância Direta do Bean"]
    G --> I["Bean Pronto no ApplicationContext"]
    H --> I
```

Durante o *bootstrap*, dois pontos de extensão moldam os beans antes de ficarem disponíveis:
- **`BeanFactoryPostProcessor`**: atua sobre as definições (`BeanDefinition`) **antes** de qualquer bean ser instanciado (ex.: resolve placeholders `${...}` e processa `@Configuration`).
- **`BeanPostProcessor`**: intercepta cada instância logo antes e logo depois dos *callbacks* de inicialização. É nessa fase que o Spring envolve beans anotados com `@Transactional`, `@Async` ou `@Repository` em **proxies dinâmicos**:
  - **Proxy JDK Dynamic Proxy**: baseado em interfaces Java (`java.lang.reflect.Proxy`); só intercepta métodos definidos na interface.
  - **Proxy CGLIB**: gera em *bytecode* uma subclasse do bean em tempo de execução; permite interceptar classes concretas sem exigir interface (padrão no Spring Boot com `spring.aop.proxy-target-class=true`), porém **não consegue interceptar métodos `final` ou `private`**.

> [!important] Regra de ouro: `@Configuration` em modo *Full* vs. *Lite*
> Em classes anotadas com `@Configuration` (com `proxyBeanMethods = true`, o padrão), o Spring gera um proxy CGLIB para a própria classe de configuração. Assim, se um método `@Bean` chama outro método `@Bean` da mesma classe, o container intercepta a chamada e retorna a instância `singleton` gerenciada, evitando criar dois objetos diferentes. Se você usar `proxyBeanMethods = false` (modo *Lite*, comum em auto-configurações para acelerar o *startup*) ou colocar `@Bean` dentro de `@Component`, chamadas diretas entre métodos `@Bean` criarão **novas instâncias não gerenciadas**.

### Formas de registrar um Bean

| Abordagem | Quando usar | Comportamento especial no Spring |
| :--- | :--- | :--- |
| **`@Component`** | Componentes genéricos da própria aplicação | Base (meta-anotação) para todos os estereótipos |
| **`@Service`** | Regras de negócio / casos de uso | Semântica clara de camada de serviço e alvo comum de AOP |
| **`@Repository`** | Camada de acesso a dados (DAO / Repositório) | Habilita tradução automática de exceções SQL/JPA para `DataAccessException` |
| **`@RestController` / `@Controller`** | Camada de entrada HTTP / MVC | Registrado pelo `RequestMappingHandlerMapping` para rotear requisições |
| **`@Configuration` + `@Bean`** | Bibliotecas externas (`Clock`, `ObjectMapper`, `RestClient`) ou construção condicional/complexa | Controle explícito de construção, `initMethod`, `destroyMethod` e parâmetros de configuração |

> [!tip] Dica de mentoria: não transforme entidades de domínio em Beans
> Objetos de dados e entidades JPA (`Pedido`, `Cliente`, DTOs `record`) **não devem** ser Spring Beans. Beans representam **serviços, componentes de infraestrutura e colaborações duradouras** (*stateless*); entidades representam dados transitórios com ciclo de vida próprio.

## Exemplo prático na Engenharia de Software

Implementação em **Java 21 + Spring Boot 3** separando configuração tipada (`@ConfigurationProperties`), registro de dependência externa via `@Configuration` + `@Bean`, serviço de negócio (`@Service`) e adaptação de persistência (`@Repository`):

```java
package com.exemplo.faturamento.config;

import jakarta.validation.constraints.NotBlank;
import org.springframework.boot.context.properties.ConfigurationProperties;
import org.springframework.validation.annotation.Validated;

@Validated
@ConfigurationProperties(prefix = "app.faturamento")
public record FaturamentoProperties(
    @NotBlank String moedaPadrao,
    @NotBlank String timezone
) {}
```

```java
package com.exemplo.faturamento.config;

import org.springframework.boot.context.properties.EnableConfigurationProperties;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

import java.time.Clock;
import java.time.ZoneId;

@Configuration
@EnableConfigurationProperties(FaturamentoProperties.class)
public class InfraestruturaConfig {

    // Bean de classe da JDK/terceiro: não podemos anotar java.time.Clock com @Component
    @Bean
    public Clock relogioSistema(FaturamentoProperties props) {
        return Clock.system(ZoneId.of(props.timezone()));
    }
}
```

```java
package com.exemplo.faturamento.application;

import com.exemplo.faturamento.config.FaturamentoProperties;
import org.springframework.stereotype.Service;

import java.math.BigDecimal;
import java.time.Clock;
import java.time.Instant;

@Service
public class EmissaoFaturaService {

    private final Clock clock;
    private final FaturamentoProperties properties;
    private final FaturaRepository repository;

    public EmissaoFaturaService(
            Clock clock,
            FaturamentoProperties properties,
            FaturaRepository repository) {
        this.clock = clock;
        this.properties = properties;
        this.repository = repository;
    }

    public FaturaEmitida emitir(String clienteId, BigDecimal valor) {
        Instant agora = Instant.now(clock);
        FaturaEmitida fatura = new FaturaEmitida(clienteId, valor, properties.moedaPadrao(), agora);
        repository.salvar(fatura);
        return fatura;
    }
}
```

**Decisões arquiteturais do exemplo:**
1. **`Clock` como `@Bean`**: desacopla o código de negócio do relógio global do SO (`Instant.now()`), tornando regras baseadas em data/hora 100% determinísticas nos testes.
2. **`@ConfigurationProperties` com `record` imutável**: substitui múltiplos `@Value` dispersos, garante validação na inicialização (`@Validated`) e falha rapidamente (*fail-fast*) se uma propriedade obrigatória faltar.
3. **Serviço *stateless***: todos os atributos de `EmissaoFaturaService` são `private final`, permitindo compartilhamento seguro entre dezenas de *threads* HTTP simultâneas.

## Segurança, Confiabilidade e Boas Práticas

- **Estado mutável em beans `singleton` (risco crítico de concorrência)**: como o Spring cria uma única instância por padrão, armazenar dados de requisição (como `usuarioLogado` ou listas acumuladoras) em campos de instância provoca *race conditions* e vazamento de dados entre usuários.
- **Armadilha de *Self-Invocation* em Proxies**: quando um método do próprio bean chama `this.outroMetodo()` anotado com `@Transactional` ou `@Async`, a chamada **não passa pelo proxy** do Spring e a anotação é silenciosamente ignorada. A solução é mover o método para outro bean dedicado (melhor coesão).
- **Conflitos de definição (`NoUniqueBeanDefinitionException` e `BeanDefinitionOverrideException`)**: declarar dois beans do mesmo tipo sem `@Primary`/`@Qualifier` interrompe a inicialização; desde o Spring Boot 2.1, sobrescrever um bean com o mesmo nome também falha por padrão para evitar substituições acidentais.
- **Impedimentos de proxy CGLIB**: classes `final` ou métodos `final`/`private` em beans que exigem AOP não podem ser sobrescritos pelo CGLIB, anulando interceptadores.

> [!warning] Cuidado com `proxyBeanMethods = false` em `@Configuration`
> Só utilize `proxyBeanMethods = false` quando os métodos `@Bean` da classe **não chamarem uns aos outros diretamente** (recebendo dependências via parâmetros do método). Caso contrário, você quebrará silenciosamente a semântica de `singleton`.

## Testes

- **Teste unitário puro (sem Spring — [[TDD]])**: instancie `EmissaoFaturaService` diretamente com `Clock.fixed(...)`, `new FaturamentoProperties("BRL", "UTC")` e um *mock* de `FaturaRepository` (JUnit 5 + Mockito). Executa em poucos milissegundos.
- **Teste de configuração com `ApplicationContextRunner`**: ideal para validar classes `@Configuration`, propriedades e condições sem subir toda a aplicação Spring Boot:

```java
import com.exemplo.faturamento.config.InfraestruturaConfig;
import org.junit.jupiter.api.Test;
import org.springframework.boot.test.context.runner.ApplicationContextRunner;
import java.time.Clock;
import static org.assertj.core.api.Assertions.assertThat;

class InfraestruturaConfigTest {

    private final ApplicationContextRunner contextRunner = new ApplicationContextRunner()
        .withUserConfiguration(InfraestruturaConfig.class);

    @Test
    void deveRegistrarClockComTimezoneConfigurado() {
        contextRunner
            .withPropertyValues(
                "app.faturamento.moeda-padrao=BRL",
                "app.faturamento.timezone=America/Sao_Paulo"
            )
            .run(context -> {
                assertThat(context).hasSingleBean(Clock.class);
                assertThat(context.getBean(Clock.class).getZone().getId())
                    .isEqualTo("America/Sao_Paulo");
            });
    }
}
```

- **Teste de integração (`@SpringBootTest` + `@MockitoBean`)**: valide o contexto completo da aplicação e substitua apenas integradores externos usando `@MockitoBean` (introduzido no Spring Boot 3.4 em substituição ao `@MockBean`).

## Checklist

- [ ] Estereótipo escolhido reflete fielmente a camada (`@Service`, `@Repository`, `@RestController`, `@Component`).
- [ ] Bibliotecas de terceiros e objetos como `Clock` ou `RestClient` são registrados via `@Configuration` + `@Bean`.
- [ ] Entidades de domínio e DTOs não são anotados como Spring Beans.
- [ ] Todos os beans `singleton` são completamente *stateless* (campos `private final` imutáveis).
- [ ] Nenhuma anotação baseada em proxy (`@Transactional`, `@Async`) depende de *self-invocation* (`this.metodo()`).
- [ ] Configurações agrupadas usam `@ConfigurationProperties` com `@Validated` em vez de muitos `@Value`.
- [ ] Registro de beans e auto-configurações cobertos por `ApplicationContextRunner` ou `@SpringBootTest`.

## Glossário

- **IoC Container**: mecanismo central do Spring que inverte o controle de instanciação e ligação de objetos da aplicação.
- **`BeanDefinition`**: metadado interno que descreve classe, escopo, dependências, *callbacks* e caráter *lazy* de um bean antes de ser instanciado.
- **`BeanPostProcessor`**: ponto de extensão que permite inspecionar, modificar ou envolver um bean em um proxy durante sua inicialização.
- **Proxy CGLIB**: subclasse gerada dinamicamente em *bytecode* que intercepta chamadas de métodos públicos para aplicar AOP.
- **Self-Invocation**: chamada de um método da mesma classe via `this`, contornando o proxy do Spring e desativando interceptadores AOP.

## Conexões

- [[Injeção de Dependências no Spring]] — explica como o container conecta os beans via construtor, `@Primary` e `@Qualifier`.
- [[Ciclo de Vida de Beans no Spring]] — detalha a ordem exata entre instanciação, `BeanPostProcessor`, `@PostConstruct` e `@PreDestroy`.
- [[Escopos de Beans no Spring]] — define a multiplicidade e duração das instâncias (`singleton`, `prototype`, `request`, `session`).
- [[Anotações de Beans e Injeção no Spring]] — aprofunda estereótipos, `@ConfigurationProperties`, `@Value` e condicionais.
- [[POO aplicada no Spring Boot]] — relaciona orientação a objetos, coesão e proxies com o desenho de beans limpos.
- [[Eventos e Listeners no Spring]] — comunicação desacoplada entre beans usando `ApplicationEventPublisher`.
- [[Transações e ACID]] — demonstra um dos principais usos práticos de proxies gerados sobre Spring Beans (`@Transactional`).
- [[Confiabilidade]] — explica como beans *stateless* e *fail-fast* evitam corrupção de dados em produção.

## Referências

- **Spring.** *Spring Framework Reference — The IoC Container* — https://docs.spring.io/spring-framework/reference/core/beans.html
- **Spring.** *Spring Framework Reference — Proxying Mechanisms (AOP)* — https://docs.spring.io/spring-framework/reference/core/aop/proxying.html
- **Spring.** *Spring Boot Reference — Testing Auto-configurations (`ApplicationContextRunner`)* — https://docs.spring.io/spring-boot/reference/features/developing-auto-configuration.html#features.developing-auto-configuration.testing
- **Walls, Craig.** *Spring in Action* (6th ed.). Manning Publications, 2022.
