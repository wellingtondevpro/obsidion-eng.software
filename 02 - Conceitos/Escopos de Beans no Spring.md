---
title: "Escopos de Beans no Spring"
aliases:
  - "Bean Scopes"
  - "Singleton vs Prototype no Spring"
  - "RequestScope e SessionScope"
  - "ScopedProxyMode"
  - "ObjectProvider"
tags:
  - spring-boot
  - spring-beans
  - escopos
  - concorrencia
  - java
  - engenharia-de-software
tipo: conceito
status: em-estudo
criado: 2026-11-27
---

# Escopos de Beans no Spring

> [!abstract] Resumo
> Os **Escopos de Beans no Spring** determinam quantas instâncias de um [[Spring Beans|bean]] o `ApplicationContext` cria, como elas são compartilhadas e qual é o seu tempo de vida (`singleton`, `prototype` e os escopos web `request`, `session`, `application` e `websocket`). Escolher o escopo errado compromete diretamente a concorrência, o uso de memória e a segurança entre requisições.

Parte de: [[Spring Boot (MOC)]]

## Objetivos de aprendizagem

Ao estudar este material, você deverá ser capaz de:
- Diferenciar todos os 6 escopos nativos do Spring (`singleton`, `prototype`, `request`, `session`, `application` e `websocket`).
- Distinguir o **padrão Singleton (GoF)** do **escopo `singleton` do Spring**.
- Explicar o **problema do escopo estreito dentro de um `singleton`** e resolvê-lo corretamente com `ObjectProvider<T>`, `ScopedProxyMode` ou `@Lookup`.
- Prevenir falhas graves de produção: vazamento de dados entre usuários em `singleton` mutável, *memory leak* em `prototype` e `ScopeNotActiveException` em fluxos `@Async`.
- Testar isolamento de escopos e *thread-safety* com `ApplicationContextRunner`, `MockMvc` e testes concorrentes em JUnit 5.

## Conceito e Funcionamento

Quando você registra um bean sem especificar `@Scope`, o Spring assume **`singleton`**. Porém, aplicações reais combinam serviços compartilhados (*stateless*) com objetos temporários ou vinculados a uma requisição/sessão HTTP (*stateful*).

### Os 6 escopos nativos do Spring

| Escopo | Anotação / Constante | Tempo de vida da instância | Gerencia `@PreDestroy`? | Uso típico |
| :--- | :--- | :--- | :--- | :--- |
| **`singleton`** (padrão) | `@Scope("singleton")` | 1 instância por `BeanDefinition` por `ApplicationContext` | **Sim** | `@Service`, `@Repository`, `@RestController` (*stateless*) |
| **`prototype`** | `@Scope("prototype")` | Nova instância a cada solicitação ao container | **Não** | Objetos *stateful* temporários, *builders* com estado de processamento |
| **`request`** (Web) | `@RequestScope` | 1 instância por requisição HTTP | **Sim** (ao fim da requisição) | Contexto de rastreamento (`traceId`), metadados do chamador |
| **`session`** (Web) | `@SessionScope` | 1 instância por `HttpSession` | **Sim** (ao invalidar sessão) | Carrinho de compras ou preferências de sessão em apps MVC *stateful* |
| **`application`** (Web) | `@ApplicationScope` | 1 instância por `ServletContext` (compartilhada entre contextos Spring na mesma web app) | **Sim** | Metadados globais do container servlet |
| **`websocket`** (Web) | `@Scope("websocket")` | 1 instância por sessão WebSocket ativa | **Sim** | Estado de conversa/assinatura em tempo real |

> [!important] Singleton GoF ≠ `singleton` do Spring
> No padrão clássico de [[Padrões de Projeto Criacionais (Singleton, Factory, Builder)]], há **1 única instância por `ClassLoader`/JVM** (controlada por construtor privado e campo `static`). No Spring, o escopo `singleton` garante **1 instância por definição de bean (`BeanDefinition`) dentro de um `ApplicationContext`**. Se você declarar dois `@Bean` da mesma classe com nomes diferentes, existirão duas instâncias `singleton` distintas no mesmo container.

### O problema clássico: escopo estreito dentro de `singleton`

Suponha que um `@Service` (`singleton`) injete diretamente no construtor um bean `prototype` (ou `request` sem proxy). Como o `singleton` é instanciado **uma única vez no *startup***, o Spring resolve a dependência naquele instante e guarda a **mesma instância** do `prototype` para sempre — anulando completamente o escopo `prototype`!

```mermaid
flowchart TD
    subgraph P["Problema (Injeção Direta)"]
        S1["PedidoService (singleton)"] -- "Injetado 1 única vez no startup" --> B1["Mesma instância do Exportador (prototype quebrado!)"]
    end

    subgraph S["Soluções Profissionais"]
        S2["PedidoService (singleton)"] --> OP["ObjectProvider de Exportador"]
        OP -- "getObject() a cada chamada" --> B2["Nova instância por execução (prototype real)"]

        S3["AuditoriaService (singleton)"] --> PX["Proxy CGLIB (ScopedProxyMode.TARGET_CLASS)"]
        PX -- "Delega via ThreadLocal da requisição atual" --> B3["Instância isolada da requisição HTTP (@RequestScope)"]
    end
```

### Comparando as soluções para injeção de escopo estreito em `singleton`

| Solução | Mecanismo interno | Quando preferir |
| :--- | :--- | :--- |
| **`ObjectProvider<T>`** | Consulta sob demanda (`getObject()`) ao `BeanFactory` sem acoplar a `ApplicationContext` | **Melhor escolha para `prototype`**: explícito, sem overhead de proxy e fácil de *mockar* |
| **`ScopedProxyMode.TARGET_CLASS`** (ou `INTERFACES`) | Injeta um proxy CGLIB/JDK que delega cada chamada à instância ativa do escopo | **Melhor escolha para `@RequestScope` e `@SessionScope`** (já vem ativado por padrão nessas meta-anotações!) |
| **`@Lookup`** | Spring gera subclasse CGLIB sobrescrevendo um método abstrato/vazio para buscar o bean | Casos raros em código legado; menos idiomático e dificulta testes unitários puros |

> [!tip] Dica de mentoria: `@RequestScope` já cria proxy automaticamente
> A meta-anotação `@RequestScope` equivale a `@Scope(value = "request", proxyMode = ScopedProxyMode.TARGET_CLASS)`. Por isso, você pode injetar um bean `@RequestScope` diretamente no construtor de um `@Service` `singleton` — o Spring injetará um proxy seguro que resolve a instância correta da requisição atual.

## Exemplo prático na Engenharia de Software

Implementação em **Java 21 + Spring Boot 3** combinando `ObjectProvider` para um bean `prototype` *stateful* e `@RequestScope` (com proxy automático) para contexto isolado de auditoria HTTP:

```java
package com.exemplo.relatorio.domain;

import org.springframework.beans.factory.config.ConfigurableBeanFactory;
import org.springframework.context.annotation.Scope;
import org.springframework.stereotype.Component;

import java.util.ArrayList;
import java.util.List;

// Bean STATEFUL: cada exportação precisa de uma instância própria
@Component
@Scope(ConfigurableBeanFactory.SCOPE_PROTOTYPE)
public class ExportadorRelatorio {

    private final List<String> linhas = new ArrayList<>();

    public void adicionarLinha(String linha) {
        linhas.add(linha);
    }

    public String gerarCsv() {
        return String.join("\n", linhas);
    }
}
```

```java
package com.exemplo.relatorio.web;

import org.springframework.stereotype.Component;
import org.springframework.web.context.annotation.RequestScope;

import java.util.UUID;

// Bean isolado por requisição HTTP (usa proxy CGLIB automaticamente)
@Component
@RequestScope
public class ContextoAuditoriaRequisicao {

    private final String correlationId = UUID.randomUUID().toString();
    private String usuarioSolicitante;

    public String getCorrelationId() {
        return correlationId;
    }

    public String getUsuarioSolicitante() {
        return usuarioSolicitante;
    }

    public void setUsuarioSolicitante(String usuarioSolicitante) {
        this.usuarioSolicitante = usuarioSolicitante;
    }
}
```

```java
package com.exemplo.relatorio.application;

import com.exemplo.relatorio.domain.ExportadorRelatorio;
import com.exemplo.relatorio.web.ContextoAuditoriaRequisicao;
import org.springframework.beans.factory.ObjectProvider;
import org.springframework.stereotype.Service;

import java.util.List;

@Service // singleton por padrão (stateless)
public class RelatorioService {

    private final ObjectProvider<ExportadorRelatorio> exportadorProvider;
    private final ContextoAuditoriaRequisicao contextoRequisicao;

    public RelatorioService(
            ObjectProvider<ExportadorRelatorio> exportadorProvider,
            ContextoAuditoriaRequisicao contextoRequisicao) {
        this.exportadorProvider = exportadorProvider;
        this.contextoRequisicao = contextoRequisicao;
    }

    public String exportarPedidos(List<String> pedidos) {
        // Obtém uma nova instância limpa de ExportadorRelatorio a cada invocação
        ExportadorRelatorio exportador = exportadorProvider.getObject();
        exportador.adicionarLinha("correlationId=" + contextoRequisicao.getCorrelationId());
        exportador.adicionarLinha("solicitante=" + contextoRequisicao.getUsuarioSolicitante());
        pedidos.forEach(exportador::adicionarLinha);
        return exportador.gerarCsv();
    }
}
```

**Decisões arquiteturais do exemplo:**
1. **`ObjectProvider<ExportadorRelatorio>`**: garante que `exportadorProvider.getObject()` crie uma instância limpa com sua própria `List<String>`, evitando mistura de linhas entre chamadas simultâneas.
2. **`@RequestScope` com proxy implícito**: `RelatorioService` permanece `singleton`, mas `contextoRequisicao.getCorrelationId()` sempre retorna o ID exclusivo da requisição HTTP atual.
3. **Sem `ApplicationContext.getBean()`**: resolvemos escopo estreito sem cair no anti-padrão [[Service Locator]].

## Segurança, Confiabilidade e Boas Práticas

- **Vazamento de dados entre usuários (violação grave de [[Confidencialidade]])**: se um desenvolvedor declarar `private String usuarioAtual;` em um `@Service` `singleton`, a requisição do Usuário B sobrescreverá o campo enquanto a *thread* do Usuário A ainda executa — resultando no Usuário A recebendo dados financeiros/pessoais do Usuário B.
- **Memory leak em beans `prototype`**: como explicado em [[Ciclo de Vida de Beans no Spring]], o container **não chama `@PreDestroy`** em beans `prototype`. Nunca aloque conexões, *streams* ou *thread pools* em `prototype` sem fechar explicitamente no chamador.
- **Armadilha de `@RequestScope` em [[Workers Assíncronos]] (`@Async`)**: o Spring resolve escopos web via `RequestContextHolder` (baseado em `ThreadLocal`). Ao passar um bean `@RequestScope` para um método `@Async`, a nova *thread* não possui contexto HTTP e dispara `ScopeNotActiveException`. **Solução**: extraia os dados primitivos (`String correlationId`, `String usuarioId`) em um `record` imutável **antes** de despachar para a *thread* assíncrona.
- **Impacto de `@SessionScope` em escalabilidade horizontal**: sessões em memória na JVM quebram balanceamento *round-robin* sem *sticky sessions* ou replicação externa (ex.: Spring Session + Redis). Em APIs REST modernas, prefira arquitetura *stateless* (JWT).

> [!warning] Regra de ouro para beans `singleton`
> Se um `@Service`, `@Repository` ou `@RestController` tem qualquer campo não-`final` (ou uma coleção mutável como `ArrayList`/`HashMap` não sincronizada), trate isso como **bug crítico de concorrência** em *code review*.

## Testes

- **Validação de `singleton` vs. `prototype` com `ApplicationContextRunner`**:

```java
import com.exemplo.relatorio.domain.ExportadorRelatorio;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.ObjectProvider;
import org.springframework.boot.test.context.runner.ApplicationContextRunner;
import static org.assertj.core.api.Assertions.assertThat;

class EscoposBeansTest {

    private final ApplicationContextRunner runner = new ApplicationContextRunner()
        .withBean(ExportadorRelatorio.class);

    @Test
    void deveRetornarNovaInstanciaParaBeanPrototypeViaObjectProvider() {
        runner.run(context -> {
            ObjectProvider<ExportadorRelatorio> provider =
                context.getBeanProvider(ExportadorRelatorio.class);

            ExportadorRelatorio instancia1 = provider.getObject();
            ExportadorRelatorio instancia2 = provider.getObject();

            assertThat(instancia1).isNotSameAs(instancia2);
        });
    }
}
```

- **Teste de concorrência em `singleton` ([[TDD]])**: dispare múltiplas *threads* simultâneas com `ExecutorService` + `CountDownLatch` chamando o mesmo `@Service` com entradas diferentes e valide que cada retorno corresponde exclusivamente à sua entrada.
- **Teste de isolamento `@RequestScope` (`MockMvc` / `@SpringBootTest`)**: envie duas requisições HTTP independentes e confirme que os `correlationId` retornados são distintos.

## Checklist

- [ ] Todos os `@Service`, `@Repository` e `@RestController` (`singleton`) são 100% *stateless*.
- [ ] Injeção de beans `prototype` em `singleton` utiliza `ObjectProvider<T>` (nunca injeção direta no construtor).
- [ ] Beans `@RequestScope` / `@SessionScope` injetados em `singleton` usam `ScopedProxyMode.TARGET_CLASS` (ou `INTERFACES`).
- [ ] Dados de beans `@RequestScope` são extraídos para DTOs/records imutáveis antes de chamadas `@Async`.
- [ ] Beans `prototype` não dependem de `@PreDestroy` para fechar recursos externos.
- [ ] Uso de `@SessionScope` avaliado quanto à escalabilidade horizontal em múltiplas réplicas.
- [ ] Testes automatizados validam distinção de instâncias (`isNotSameAs`) e ausência de estado compartilhado sob concorrência.

## Glossário

- **Bean *Stateless***: componente que não mantém estado mutável específico de cliente/requisição entre chamadas, sendo seguro para compartilhamento em `singleton`.
- **`ObjectProvider<T>`**: abstração do Spring para obtenção preguiçosa, opcional ou repetida de instâncias de um bean (como `prototype`) sem expor o `ApplicationContext`.
- **`ScopedProxyMode`**: configuração que instrui o Spring a injetar um proxy (CGLIB ou JDK) no lugar da instância real para resolver dinamicamente escopos curtos (`request`/`session`).
- **`ScopeNotActiveException`**: exceção lançada quando um bean de escopo web é acessado fora de uma *thread* vinculada a uma requisição HTTP ativa (ex.: dentro de `@Async`).
- **`ThreadLocal`**: mecanismo Java que mantém uma cópia isolada de uma variável para cada *thread*, usado internamente pelo `RequestContextHolder`.

## Conexões

- [[Spring Beans]] — explica a criação de beans e os proxies CGLIB/JDK usados por `ScopedProxyMode`.
- [[Ciclo de Vida de Beans no Spring]] — detalha por que `@PreDestroy` executa em `singleton`, mas não em `prototype`.
- [[Injeção de Dependências no Spring]] — apresenta `ObjectProvider<T>` e desacoplamento via construtor.
- [[Padrões de Projeto Criacionais (Singleton, Factory, Builder)]] — contrasta o Singleton clássico GoF com o escopo `singleton` do Spring.
- [[Workers Assíncronos]] — explica os cuidados ao cruzar fronteiras de *threads* (`@Async`) com beans `@RequestScope`.
- [[Confidencialidade]] — alerta para vazamento de dados entre sessões causado por campos mutáveis em `singleton`.
- [[Confiabilidade]] — relaciona isolamento de escopos e ausência de *race conditions* à estabilidade em produção.
- [[Níveis de Isolamento e Concorrência]] — complementa a visão de concorrência no nível de aplicação e banco de dados.

## Referências

- **Spring.** *Spring Framework Reference — Bean Scopes* — https://docs.spring.io/spring-framework/reference/core/beans/factory-scopes.html
- **Spring.** *Spring Framework Reference — Scoped Beans as Dependencies (`ScopedProxyMode`)* — https://docs.spring.io/spring-framework/reference/core/beans/factory-scopes.html#beans-factory-scopes-other-injection
- **Spring.** *Spring Framework Reference — Method Injection (`@Lookup`)* — https://docs.spring.io/spring-framework/reference/core/beans/dependencies/factory-method-injection.html
- **Walls, Craig.** *Spring in Action* (6th ed.). Manning Publications, 2022.
