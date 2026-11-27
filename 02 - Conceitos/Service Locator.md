---
title: "Service Locator"
aliases:
  - "Padrão Service Locator"
  - "Localizador de Serviços"
  - "Anti-padrão Service Locator"
tags:
  - service-locator
  - design-patterns
  - arquitetura-de-software
  - ioc
  - spring-boot
  - java
  - engenharia-de-software
tipo: conceito
status: em-estudo
criado: 2026-11-27
---

# Service Locator

> [!abstract] Resumo
> **Service Locator** é um padrão arquitetural que centraliza a obtenção de dependências em um registro global consultado sob demanda pelas classes consumidoras (*pull*). Embora desacopla o cliente da classe concreta, na Engenharia de Software moderna é frequentemente tratado como **anti-padrão** em favor da [[Injeção de Dependências no Spring]] (*push*), pois oculta dependências, acopla o domínio ao registro e fragiliza testes automatizados.

Parte de: [[Spring Boot (MOC)]] · [[Arquitetura e Design de Software (MOC)]]

## Objetivos de aprendizagem

Ao estudar este material, você deverá ser capaz de:
- Descrever os componentes e o mecanismo de registro e busca (*pull*) do padrão *Service Locator*.
- Comparar **Service Locator** e **Injeção de Dependências (DI)** quanto a acoplamento, clareza de contrato, detecção de erros e testabilidade.
- Reconhecer formas disfarçadas de *Service Locator* no Spring (`ApplicationContext.getBean(...)`, `ApplicationContextAware`) e substituí-las por alternativas idiomáticas (`Map<String, T>`, `ObjectProvider<T>`).
- Avaliar os raros cenários legítimos onde um localizador controlado ainda faz sentido (ex.: integração com frameworks legados ou JNDI).
- Refatorar uma classe acoplada a um registro global para DI por construtor, eliminando interferência entre testes unitários.

## Conceito e Funcionamento

Catalogado em detalhes por Martin Fowler no mesmo ensaio clássico em que popularizou o termo *Dependency Injection*, o **Service Locator** busca resolver o mesmo problema da DI: evitar que uma classe dê `new` diretamente em implementações concretas. A diferença fundamental está em **quem toma a iniciativa**:

- No **Service Locator (*Pull*)**: a classe consumidora sabe da existência de um registro central (geralmente apoiado em uma [[Tabelas Hash (HashMap e HashSet)|tabela hash]]) e **pede** a dependência quando precisa.
- Na **Injeção de Dependências (*Push*)**: a classe declara suas necessidades no construtor e o container **empurra** as instâncias prontas sem que a classe conheça o container.

### Comparação visual: Pull (Service Locator) vs. Push (DI)

```mermaid
sequenceDiagram
    participant C as "Cliente (UseCase)"
    participant SL as "ServiceLocator (Registro Global)"
    participant IO as "ApplicationContext (Container DI)"
    participant S as "AuthService (Implementação)"

    Note over C,S: Modelo Service Locator (Pull)
    C->>SL: "getService(AuthService.class)"
    SL-->>C: "Retorna instância (ou null/erro em runtime)"
    C->>S: "authenticate(usuario, senha)"

    Note over C,S: Modelo Injeção de Dependências (Push)
    IO->>S: "Instancia AuthService"
    IO->>C: "new UseCase(authService)"
    C->>S: "authenticate(usuario, senha)"
```

### Service Locator vs. Injeção de Dependências (DI)

| Critério | Service Locator (*Pull*) | Injeção de Dependências (*Push*) |
| :--- | :--- | :--- |
| **Visibilidade das dependências** | **Ocultas** dentro do corpo dos métodos (construtor vazio mente sobre o que a classe precisa) | **Explícitas** na assinatura do construtor |
| **Acoplamento** | A classe de domínio depende da API do `ServiceLocator` (ou `ApplicationContext`) | A classe de domínio depende **apenas** de suas interfaces colaboradoras |
| **Detecção de erro (serviço ausente)** | Apenas em **tempo de execução** (quando aquela ramificação de código é executada) | No **startup** da aplicação (*fail-fast*) ou até em compilação |
| **Testabilidade unitária** | Exige manipular registro estático global (*setup/teardown*), quebrando testes em paralelo | Instanciação direta com `new Classe(mock)` — 100% isolada e paralelizável |
| **Reutilização da classe** | Difícil: quem importa a classe precisa descobrir e popular o registro global | Trivial: o compilador diz exatamente quais dependências fornecer |

> [!important] Quando o Service Locator aparece disfarçado no Spring?
> Mesmo usando Spring Boot, é comum desenvolvedores recriarem um *Service Locator* ao injetar `ApplicationContext` em um `@Service` (ou criar um `SpringContextHolder` estático via `ApplicationContextAware`) para chamar `context.getBean(MeuServico.class)` dentro de regras de negócio. Isso anula os maiores benefícios da DI.

> [!tip] Quando o Service Locator ainda é aceitável?
> Em fronteiras estritas de **infraestrutura legada** onde o framework controla a instanciação sem suportar DI (ex.: certos *converters* JPA antigos, deserializadores sem integração com Spring, ou *lookup* JNDI em servidores Java EE clássicos). Nesses casos, isole o *lookup* em uma única classe adaptadora na borda do sistema — **nunca** no núcleo de domínio.

## Exemplo prático na Engenharia de Software

Veja o contraste direto entre o uso problemático de **Service Locator** e a refatoração idiomática em **Java 21 + Spring Boot 3** usando DI por construtor + `Map<String, AuthProvider>`:

### 1. Abordagem com Service Locator (dependência oculta)

```java
package com.exemplo.seguranca.legado;

import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;

public final class ServiceLocator {
    private static final Map<Class<?>, Object> REGISTRO = new ConcurrentHashMap<>();

    private ServiceLocator() {}

    public static <T> void register(Class<T> tipo, T instancia) {
        REGISTRO.put(tipo, instancia);
    }

    public static <T> T get(Class<T> tipo) {
        Object servico = REGISTRO.get(tipo);
        if (servico == null) {
            throw new IllegalStateException("Serviço não registrado: " + tipo.getName());
        }
        return tipo.cast(servico);
    }

    public static void clear() {
        REGISTRO.clear();
    }
}
```

```java
package com.exemplo.seguranca.legado;

public class LoginUseCaseLegado {

    // Construtor vazio ESCONDE que esta classe depende de AuthService e AuditoriaService!
    public boolean autenticar(String usuario, String senha) {
        AuthService auth = ServiceLocator.get(AuthService.class);
        AuditoriaService auditoria = ServiceLocator.get(AuditoriaService.class);

        boolean sucesso = auth.validarCredenciais(usuario, senha);
        auditoria.registrarTentativa(usuario, sucesso);
        return sucesso;
    }
}
```

### 2. Refatoração moderna em Spring Boot 3 (DI + Strategy sem Service Locator)

Quando o motivo para usar *Service Locator* era escolher dinamicamente uma implementação em tempo de execução (ex.: autenticação `LOCAL` vs `LDAP`), o Spring resolve com injeção de `Map<String, AuthProvider>` sem expor o `ApplicationContext`:

```java
package com.exemplo.seguranca.application;

import org.springframework.stereotype.Service;

import java.util.Map;

public interface AuthProvider {
    boolean validarCredenciais(String usuario, String senha);
}

@Service
public class LoginUseCase {

    private final Map<String, AuthProvider> providers;
    private final AuditoriaService auditoria;

    // Contrato 100% honesto: impossível instanciar sem fornecer todas as dependências
    public LoginUseCase(Map<String, AuthProvider> providers, AuditoriaService auditoria) {
        this.providers = Map.copyOf(providers);
        this.auditoria = auditoria;
    }

    public boolean autenticar(String metodo, String usuario, String senha) {
        AuthProvider provider = providers.get(metodo);
        if (provider == null) {
            throw new IllegalArgumentException("Método de autenticação inválido: " + metodo);
        }
        boolean sucesso = provider.validarCredenciais(usuario, senha);
        auditoria.registrarTentativa(usuario, sucesso);
        return sucesso;
    }
}
```

**Decisões arquiteturais da refatoração:**
1. **Assinatura honesta**: qualquer desenvolvedor (e o compilador) enxerga imediatamente todas as dependências de `LoginUseCase`.
2. **Remoção do estado global estático**: desaparece o `ConcurrentHashMap` estático e o risco de `IllegalStateException` tardia em produção.
3. **Resolução dinâmica segura**: o `Map<String, AuthProvider>` oferece seleção em *runtime* mantendo os princípios de [[Injeção de Dependências no Spring]].

## Segurança, Confiabilidade e Boas Práticas

- **Contrato mentiroso e falhas tardias em produção**: se um novo serviço for requisitado via `ServiceLocator.get(...)` em um fluxo pouco executado (ex.: estorno de pagamento), a falta de registro não quebra no *startup* — o sistema explode apenas quando um cliente real aciona o estorno.
- **Vazamento de estado global e *Flaky Tests***: registros estáticos (`static Map`) sobrevivem entre execuções de teste. Se um teste esquecer de limpar o registro ou se a suíte rodar em paralelo, um teste substitui o *mock* do outro.
- **Acoplamento ao container**: chamar `applicationContext.getBean(...)` espalha `org.springframework.context.ApplicationContext` por todo o domínio, violando o isolamento arquitetural.
- **Alternativas seguras no Spring para *lookup* dinâmico**:
  - Para múltiplas implementações por chave: injete `Map<String, MinhaInterface>` ou `List<MinhaInterface>`.
  - Para criação sob demanda ou beans `prototype`: injete `ObjectProvider<T>` (veja [[Escopos de Beans no Spring]]).
  - Para *factories* desacopladas em código legado: `ServiceLocatorFactoryBean` cria um proxy sobre uma interface de fábrica limpa, sem expor `ApplicationContext`.

> [!warning] Evite `StaticContextAccessor` / `SpringContext.getBean(...)`
> Criar uma classe utilitária estática que guarda o `ApplicationContext` é uma das dívidas técnicas mais caras em sistemas Spring legados. Ela permite que qualquer classe acesse qualquer bean sem controle arquitetural, transformando o grafo de dependências em uma teia impossível de rastrear.

## Testes

Compare a fragilidade do teste com `ServiceLocator` frente à simplicidade do teste com DI ([[TDD]]):

```java
// Com ServiceLocator: frágil, precisa limpar estado estático e falha em execução paralela
class LoginUseCaseLegadoTest {

    @AfterEach
    void tearDown() {
        ServiceLocator.clear(); // Esquecer isso contamina outros testes!
    }

    @Test
    void deveAutenticarComRegistroGlobal() {
        AuthService authMock = mock(AuthService.class);
        AuditoriaService auditoriaMock = mock(AuditoriaService.class);
        when(authMock.validarCredenciais("ana", "123")).thenReturn(true);

        ServiceLocator.register(AuthService.class, authMock);
        ServiceLocator.register(AuditoriaService.class, auditoriaMock);

        boolean ok = new LoginUseCaseLegado().autenticar("ana", "123");
        assertTrue(ok);
    }
}
```

```java
// Com DI por construtor: isolado, thread-safe, sem estado global e pronto para paralelismo
class LoginUseCaseTest {

    @Test
    void deveAutenticarComDependenciasExplicitas() {
        AuthProvider localMock = mock(AuthProvider.class);
        AuditoriaService auditoriaMock = mock(AuditoriaService.class);
        when(localMock.validarCredenciais("ana", "123")).thenReturn(true);

        var useCase = new LoginUseCase(Map.of("LOCAL", localMock), auditoriaMock);

        assertTrue(useCase.autenticar("LOCAL", "ana", "123"));
        verify(auditoriaMock).registrarTentativa("ana", true);
    }
}
```

- **Testes de arquitetura**: em projetos Spring Boot, combine `@SpringBootTest` com regras de revisão (ou ArchUnit) proibindo importação de `ApplicationContext` dentro dos pacotes de domínio e aplicação.

## Checklist

- [ ] Nenhuma regra de negócio ou serviço de domínio chama `ApplicationContext.getBean(...)`.
- [ ] Não existem *holders* estáticos (`SpringContextHolder`) armazenando referência global ao container.
- [ ] Seleção dinâmica de implementações usa `Map<String, Strategy>` ou `List<Strategy>` injetados por construtor.
- [ ] Obtenção sob demanda de beans `prototype` usa `ObjectProvider<T>` em vez de *lookup* manual.
- [ ] Eventuais usos legados de *Service Locator* estão isolados na camada de infraestrutura/adaptador.
- [ ] Testes unitários rodam de forma totalmente isolada e paralela, sem limpeza de mapas estáticos globais.

## Glossário

- **Service Locator**: registro centralizado do qual os objetos requisitam suas dependências em tempo de execução (*pull*).
- **Modelo *Pull* vs. *Push***: no *pull*, a classe busca suas dependências no registro; no *push* (DI), o container as entrega externamente.
- **Dependência Oculta**: colaboração exigida internamente por um método, mas invisível na assinatura pública ou construtor da classe.
- **Anti-padrão (*Anti-pattern*)**: solução recorrente que parece resolver um problema imediato, mas introduz consequências estruturais negativas a longo prazo.
- **`ObjectProvider<T>`**: interface do Spring que permite resolução segura, preguiçosa ou múltipla de beans de um tipo específico sem expor todo o `ApplicationContext`.

## Conexões

- [[Injeção de Dependências no Spring]] — alternativa moderna (*push*) que torna dependências explícitas e testáveis.
- [[Spring Beans]] — explica como o `ApplicationContext` gerencia objetos sem exigir buscas manuais.
- [[Escopos de Beans no Spring]] — mostra `ObjectProvider<T>` como substituto seguro ao `getBean()` para beans `prototype`.
- [[Tabelas Hash (HashMap e HashSet)]] — estrutura de dados usada internamente por registros de serviços (`ConcurrentHashMap`).
- [[Padrões de Projeto Criacionais (Singleton, Factory, Builder)]] — relaciona o registro global ao Singleton e alternativas como Factory.
- [[Padrões de Projeto Comportamentais e DAO (Strategy, Observer, DAO)]] — injeção de mapa de estratégias substitui *Service Locator* para despacho dinâmico.
- [[Princípios SOLID]] — analisa o impacto no Princípio da Inversão de Dependência (**DIP**).
- [[TDD]] — evidencia como a eliminação de estado estático viabiliza testes unitários rápidos e determinísticos.

## Referências

- **Fowler, Martin.** *Inversion of Control Containers and the Dependency Injection pattern* — https://martinfowler.com/articles/injection.html
- **Seemann, Mark.** *Service Locator is an Anti-Pattern* — https://blog.ploeh.dk/2010/02/03/ServiceLocatorisanAnti-Pattern/
- **Spring.** *Spring Framework Reference — `ObjectProvider` & Bean Factory* — https://docs.spring.io/spring-framework/reference/core/beans/dependencies/factory-collaborators.html
- **Walls, Craig.** *Spring in Action* (6th ed.). Manning Publications, 2022.
