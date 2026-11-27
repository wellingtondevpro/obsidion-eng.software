---
title: "Anotações de Beans e Injeção no Spring"
aliases:
  - "Anotações Spring"
  - "@Autowired e @Qualifier"
  - "Estereótipos Spring"
  - "@ConfigurationProperties vs @Value"
  - "@Required no Spring"
tags:
  - spring-boot
  - anotacoes
  - spring-beans
  - injecao-de-dependencias
  - java
  - engenharia-de-software
tipo: conceito
status: em-estudo
criado: 2026-11-27
---

# Anotações de Beans e Injeção no Spring

> [!abstract] Resumo
> As **Anotações de Beans e Injeção no Spring** formam a linguagem declarativa (que substituiu os antigos arquivos XML `<bean>`) usada para instruir o `ApplicationContext` sobre como descobrir, registrar, configurar condicionalmente e conectar os [[Spring Beans]] da aplicação.

Parte de: [[Spring Boot (MOC)]]

## Objetivos de aprendizagem

Ao estudar este material, você deverá ser capaz de:
- Explicar a hierarquia de meta-anotações dos estereótipos (`@Component`, `@Service`, `@Repository`, `@Controller`, `@RestController`) e como o *Component Scanning* funciona.
- Escolher corretamente entre `@Value` e `@ConfigurationProperties` para injeção de configurações externas.
- Combinar `@Configuration`, `@Bean`, `@Autowired`, `@Qualifier`, `@Primary`, `@Lazy`, `@DependsOn`, `@Profile` e `@ConditionalOnProperty`.
- Compreender o contexto histórico da anotação **`@Required`** (depreciada no Spring 5.1 e removida no Spring 6) e por que a injeção por construtor a tornou obsoleta.
- Validar propriedades, condicionais e falhas de configuração com `ApplicationContextRunner` e `@TestPropertySource`.

## Conceito e Funcionamento

No Spring Boot, o ponto de entrada `@SpringBootApplication` combina três meta-anotações centrais: `@SpringBootConfiguration` (especialização de `@Configuration`), `@EnableAutoConfiguration` e `@ComponentScan`. Durante o *startup*, o `ClassPathBeanDefinitionScanner` varre os pacotes a partir da classe principal, enquanto o `ConfigurationClassPostProcessor` processa classes `@Configuration` e métodos `@Bean`.

### Hierarquia de Estereótipos e Processamento

```mermaid
flowchart TD
    A["@SpringBootApplication (@ComponentScan + @EnableAutoConfiguration)"] --> B["ClassPathBeanDefinitionScanner"]
    A --> C["ConfigurationClassPostProcessor"]
    B --> D["@Component (Meta-anotação raiz)"]
    D --> E["@Service (Regra de negócio)"]
    D --> F["@Repository (Persistência + DataAccessException)"]
    D --> G["@Controller (Camada MVC)"]
    G --> H["@RestController (@Controller + @ResponseBody)"]
    C --> I["@Configuration (Proxy CGLIB Full Mode)"]
    I --> J["@Bean (Bibliotecas externas e montagem condicional)"]
    E & F & H & J --> K["BeanDefinition registrado no ApplicationContext"]
```

### Mapa das principais anotações de Beans e Injeção

| Categoria | Anotação | Finalidade e comportamento interno |
| :--- | :--- | :--- |
| **Estereótipos** | `@Component`, `@Service`, `@Repository`, `@Controller`, `@RestController` | Registram classes próprias via *component scan*; `@Repository` ativa tradução de exceções de persistência e `@RestController` serializa retornos diretamente no corpo HTTP ([[RestController e APIs REST no Spring]]) |
| **Configuração explícita** | `@Configuration`, `@Bean` | Registram beans programaticamente (ideal para classes de terceiros ou regras condicionais) |
| **Injeção e desambiguação** | `@Autowired`, `@Qualifier`, `@Primary` | Resolvem colaboradores no construtor/método e desambiguam múltiplas implementações da mesma interface |
| **Propriedades** | `@Value`, `@ConfigurationProperties` | Injetam valores de `application.yml`, variáveis de ambiente ou expressões SpEL |
| **Ciclo de vida e ordem** | `@Lazy`, `@DependsOn` | Adiam a criação até o primeiro uso (`@Lazy`) ou impõem ordem explícita de inicialização (`@DependsOn`) |
| **Condicionais** | `@Profile`, `@ConditionalOnProperty`, `@ConditionalOnMissingBean` | Ativam ou omitem beans conforme ambiente (`dev`, `prod`), propriedades ou presença de outros beans |

### `@Value` vs. `@ConfigurationProperties`

| Critério | `@Value("${chave:default}")` | `@ConfigurationProperties(prefix = "...")` |
| :--- | :--- | :--- |
| **Escopo ideal** | Propriedade isolada e pontual | Grupo coeso de configurações de um módulo/integração |
| **Relaxed Binding** | **Não** (exige nome exato da chave) | **Sim** (`moeda-padrao`, `MOEDA_PADRAO` e `moedaPadrao` mapeiam automaticamente) |
| **Type-Safety e Validação** | Limitada; sem validação estruturada nativa | Completa com `record` imutável + Bean Validation (`@Validated`, `@NotBlank`, `@Positive`) |
| **Suporte a SpEL** | **Sim** (ex.: `#{systemProperties['user.region']}`) | **Não** (focado em binding declarativo limpo e previsível) |
| **Metadados na IDE** | Sem *autocomplete* no `application.yml` | Gera metadados com `spring-boot-configuration-processor` |

> [!important] Nota histórica: por que `@Required` foi removida?
> Introduzida no **Spring 2.0**, a anotação `@Required` era colocada em métodos *setter* (processada pelo `RequiredAnnotationBeanPostProcessor`) para exigir que uma propriedade fosse obrigatoriamente configurada no XML `<bean>`. Com a adoção da **injeção por construtor**, a obrigatoriedade passou a ser garantida diretamente pelo compilador Java e pelo container. Por isso, `@Required` foi **depreciada no Spring 5.1** e **definitivamente removida no Spring 6.0 / Spring Boot 3.0**.

> [!tip] Dica de mentoria: evite *magic strings* em `@Qualifier`
> Se um `@Qualifier("gatewayStripe")` se repete em vários serviços, crie uma meta-anotação customizada (ex.: `@Target({FIELD, PARAMETER, TYPE}) @Qualifier public @interface GatewayPrincipal {}`). Você ganha *type-safety* em tempo de compilação e refatoração segura pela IDE.

## Exemplo prático na Engenharia de Software

Implementação em **Java 21 + Spring Boot 3** combinando `@ConfigurationProperties` validado com `record`, registro condicional com `@ConditionalOnProperty` e serviço com injeção limpa:

```java
package com.exemplo.pagamento.config;

import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.Positive;
import org.springframework.boot.context.properties.ConfigurationProperties;
import org.springframework.validation.annotation.Validated;

import java.time.Duration;

@Validated
@ConfigurationProperties(prefix = "app.pagamento")
public record PagamentoProperties(
    @NotBlank String moedaPadrao,
    @NotBlank String apiKey,
    @Positive int maxTentativas,
    Duration timeout
) {}
```

```java
package com.exemplo.pagamento.config;

import com.exemplo.pagamento.domain.GatewayPagamento;
import com.exemplo.pagamento.infrastructure.GatewayProducaoClient;
import com.exemplo.pagamento.infrastructure.GatewaySandboxClient;
import org.springframework.boot.autoconfigure.condition.ConditionalOnMissingBean;
import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty;
import org.springframework.boot.context.properties.EnableConfigurationProperties;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
@EnableConfigurationProperties(PagamentoProperties.class)
public class PagamentoConfig {

    @Bean
    @ConditionalOnProperty(name = "app.pagamento.modo", havingValue = "producao")
    public GatewayPagamento gatewayProducao(PagamentoProperties props) {
        return new GatewayProducaoClient(props.apiKey(), props.timeout());
    }

    @Bean
    @ConditionalOnMissingBean(GatewayPagamento.class)
    public GatewayPagamento gatewaySandbox() {
        return new GatewaySandboxClient();
    }
}
```

```java
package com.exemplo.pagamento.application;

import com.exemplo.pagamento.config.PagamentoProperties;
import com.exemplo.pagamento.domain.GatewayPagamento;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Service;

import java.math.BigDecimal;

@Service
public class PagamentoService {

    private final GatewayPagamento gateway;
    private final PagamentoProperties properties;
    private final String nomeAplicacao;

    public PagamentoService(
            GatewayPagamento gateway,
            PagamentoProperties properties,
            @Value("${spring.application.name:pagamento-api}") String nomeAplicacao) {
        this.gateway = gateway;
        this.properties = properties;
        this.nomeAplicacao = nomeAplicacao;
    }

    public void cobrar(String pedidoId, BigDecimal valor) {
        gateway.autorizar(pedidoId, valor, properties.moedaPadrao(), nomeAplicacao);
    }
}
```

**Decisões arquiteturais do exemplo:**
1. **`PagamentoProperties` sem default para `apiKey`**: se a variável de ambiente `APP_PAGAMENTO_API_KEY` não for informada, a aplicação falha imediatamente na inicialização (`BindValidationException`) — postura *fail-fast*.
2. **`@ConditionalOnProperty` + `@ConditionalOnMissingBean`**: permite alternar o gateway por configuração sem espalhar `if (isProd)` pelo código de negócio.
3. **`@Value` apenas para valor simples e não sensível**: usado pontualmente para `${spring.application.name:pagamento-api}`, deixando o bloco de regras em `@ConfigurationProperties`.

## Segurança, Confiabilidade e Boas Práticas

- **Nunca coloque segredos em valores *default* de `@Value`**: padrões como `@Value("${app.jwt.secret:minha-chave-secreta}")` violam a [[Confidencialidade]] ao expor credenciais no repositório Git e permitem que a aplicação suba em produção com uma chave previsível caso a variável de ambiente seja esquecida.
- **Cuidado com `@Lazy` mascarando erros**: anotar um bean ou dependência com `@Lazy` impede que o Spring valide sua criação no *startup*; um erro de propriedade ou credencial só aparecerá em *runtime* quando o endpoint for acessado.
- **Evite `@ComponentScan` amplo demais**: varrer pacotes raiz genéricos (como `com` ou `br.com`) aumenta drasticamente o tempo de *startup* e pode registrar beans indesejados de bibliotecas no classpath, causando `NoUniqueBeanDefinitionException`.
- **Cuidado com SpEL em `@Value`**: nunca construa expressões SpEL com entradas dinâmicas controladas por usuários externos (risco de execução remota de código).

> [!warning] Regra de ouro para segredos em produção
> Credenciais (`apiKey`, senhas de banco, chaves HMAC/JWT) devem ser sempre **obrigatórias** (sem valor *default* em `@Value` ou `@ConfigurationProperties`) e injetadas exclusivamente via variáveis de ambiente ou cofres de segredos (*Vault*, *Kubernetes Secrets*).

## Testes

- **Teste unitário puro ([[TDD]])**: como `PagamentoProperties` é um `record` Java puro, basta instanciar `new PagamentoProperties("BRL", "test-key", 3, Duration.ofSeconds(2))` e passar ao construtor de `PagamentoService` sem subir o Spring.
- **Teste de propriedades e condicionais com `ApplicationContextRunner`**:

```java
import com.exemplo.pagamento.config.PagamentoConfig;
import com.exemplo.pagamento.domain.GatewayPagamento;
import com.exemplo.pagamento.infrastructure.GatewayProducaoClient;
import com.exemplo.pagamento.infrastructure.GatewaySandboxClient;
import org.junit.jupiter.api.Test;
import org.springframework.boot.test.context.runner.ApplicationContextRunner;
import static org.assertj.core.api.Assertions.assertThat;

class PagamentoConfigTest {

    private final ApplicationContextRunner runner = new ApplicationContextRunner()
        .withUserConfiguration(PagamentoConfig.class);

    @Test
    void deveUsarSandboxQuandoModoNaoForProducao() {
        runner.withPropertyValues(
                "app.pagamento.moeda-padrao=BRL",
                "app.pagamento.api-key=secret-dev",
                "app.pagamento.max-tentativas=3",
                "app.pagamento.timeout=2s"
            )
            .run(ctx -> assertThat(ctx.getBean(GatewayPagamento.class))
                .isInstanceOf(GatewaySandboxClient.class));
    }

    @Test
    void deveFalharStartupQuandoApiKeyEstiverAusente() {
        runner.withPropertyValues(
                "app.pagamento.moeda-padrao=BRL",
                "app.pagamento.max-tentativas=3"
            )
            .run(ctx -> assertThat(ctx).hasFailed());
    }
}
```

- **Sobrescrita em `@SpringBootTest`**: utilize `@TestPropertySource(properties = ...)` ou um perfil dedicado (`@ActiveProfiles("test")` com `application-test.yml`) para isolar configurações de teste.

## Checklist

- [ ] Estereótipos aplicados com precisão semântica (`@Service`, `@Repository`, `@RestController`).
- [ ] Múltiplas propriedades do mesmo módulo agrupadas em `@ConfigurationProperties` (`record` + `@Validated`).
- [ ] Nenhum segredo ou credencial definido como *default* em `@Value("${chave:default}")`.
- [ ] Nenhuma referência à anotação removida `@Required`.
- [ ] `@ComponentScan` restrito ao pacote base da aplicação.
- [ ] Condicionais (`@Profile`, `@ConditionalOnProperty`) cobertas por testes com `ApplicationContextRunner`.
- [ ] Uso de `@Lazy` revisado para garantir que erros críticos de configuração continuem *fail-fast*.

## Glossário

- **Estereótipo (*Stereotype Annotation*)**: especialização de `@Component` que comunica o papel arquitetural da classe e pode ativar comportamentos extras do container.
- **Meta-anotação**: anotação aplicada sobre outra anotação (ex.: `@Component` é meta-anotação de `@Service`).
- **Relaxed Binding**: capacidade do `@ConfigurationProperties` de mapear `kebab-case`, `camelCase` e `UPPER_SNAKE_CASE` para o mesmo campo Java.
- **SpEL (*Spring Expression Language*)**: linguagem de expressões avaliada pelo Spring dentro de `#{...}` em anotações como `@Value`.
- **`@Required`**: anotação histórica de obrigatoriedade de *setter*, depreciada no Spring 5.1 e removida no Spring 6.0.

## Conexões

- [[Spring Beans]] — explica como as anotações são traduzidas em `BeanDefinition` e proxies no `ApplicationContext`.
- [[Injeção de Dependências no Spring]] — aprofunda resolução de dependências, construtor, `@Primary` e `@Qualifier`.
- [[Ciclo de Vida de Beans no Spring]] — detalha o efeito prático de `@Lazy`, `@DependsOn`, `@PostConstruct` e `@PreDestroy`.
- [[Escopos de Beans no Spring]] — mostra `@Scope`, `@RequestScope` e `@SessionScope`.
- [[RestController e APIs REST no Spring]] — aprofunda o estereótipo `@RestController` e o mapeamento de endpoints HTTP.
- [[Confidencialidade]] — reforça boas práticas de gestão de segredos e variáveis de ambiente fora do código.
- [[TDD]] — explica como testar configurações tipadas e serviços sem acoplamento pesado ao framework.

## Referências

- **Spring.** *Spring Framework Reference — Annotation-based Container Configuration* — https://docs.spring.io/spring-framework/reference/core/beans/annotation-config.html
- **Spring.** *Spring Boot Reference — Externalized Configuration (`@ConfigurationProperties`)* — https://docs.spring.io/spring-boot/reference/features/external-config.html
- **Spring.** *Spring Framework 6.0 Migration Guide (Removed `@Required`)* — https://github.com/spring-projects/spring-framework/wiki/Upgrading-to-Spring-Framework-6.x
- **Walls, Craig.** *Spring in Action* (6th ed.). Manning Publications, 2022.
