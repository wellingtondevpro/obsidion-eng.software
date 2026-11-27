---
title: "Injeção de Dependências no Spring"
aliases:
  - "Dependency Injection"
  - "DI no Spring"
  - "Inversão de Controle"
  - "IoC"
  - "Injeção por Construtor"
tags:
  - spring-boot
  - injecao-de-dependencias
  - ioc
  - solid
  - arquitetura-de-software
  - java
  - engenharia-de-software
tipo: conceito
status: em-estudo
criado: 2026-11-27
---

# Injeção de Dependências no Spring

> [!abstract] Resumo
> A **Injeção de Dependências (DI)** no Spring materializa a **Inversão de Controle (IoC)** e o Princípio da Inversão de Dependência (DIP): em vez de uma classe instanciar ou buscar suas colaboradoras, ela declara explicitamente o que precisa e o `ApplicationContext` fornece os [[Spring Beans]] adequados no momento da montagem.

Parte de: [[Spring Boot (MOC)]] · [[Arquitetura e Design de Software (MOC)]]

## Objetivos de aprendizagem

Ao estudar este material, você deverá ser capaz de:
- Explicar a diferença entre Inversão de Controle (IoC) e Injeção de Dependências (DI), conectando DI ao DIP dos [[Princípios SOLID]].
- Comparar injeção por **Construtor**, **Setter**, **Campo** e **Interface**, justificando tecnicamente por que o construtor é o padrão da indústria.
- Resolver ambiguidades e implementar polimorfismo no Spring usando `@Primary`, `@Qualifier`, coleções (`List`/`Map`) e `ObjectProvider<T>`.
- Diagnosticar e eliminar dependências circulares (`BeanCurrentlyInCreationException`) e `NoUniqueBeanDefinitionException` sem recorrer a gambiarras.
- Escrever testes unitários isolados (sem Spring) e testes de *wiring* de contexto com `ApplicationContextRunner` e `@SpringBootTest`.

## Conceito e Funcionamento

A **Inversão de Controle (IoC)** segue o *Princípio de Hollywood*: *"Não nos ligue, nós ligamos para você"*. O controle de instanciação e encadeamento de objetos sai do código de domínio e passa para o container (`DefaultListableBeanFactory` dentro do `ApplicationContext`). A **Injeção de Dependências (DI)** é a técnica concreta pela qual o container entrega (*push*) essas colaboradoras, respeitando contratos definidos por [[Interfaces e Polimorfismo em Java|interfaces]].

### Fluxo de resolução e desambiguação no Container

```mermaid
flowchart LR
    A["Construtor de PedidoService solicita Notificador"] --> B["DefaultListableBeanFactory busca beans do tipo Notificador"]
    B --> C{"Quantos candidatos encontrados?"}
    C -- "0 candidatos" --> D["Falha no startup: NoSuchBeanDefinitionException"]
    C -- "1 candidato" --> E["Injeta o bean diretamente"]
    C -- "Múltiplos candidatos" --> F{"Existe @Qualifier explícito?"}
    F -- "Sim" --> G["Seleciona o bean qualificado"]
    F -- "Não" --> H{"Existe único bean @Primary?"}
    H -- "Sim" --> I["Seleciona o bean @Primary"]
    H -- "Não" --> J["Falha no startup: NoUniqueBeanDefinitionException"]
```

### Comparação dos tipos de Injeção

| Tipo de Injeção | Mecanismo | Quando usar | Prós e Contras |
| :--- | :--- | :--- | :--- |
| **Construtor (Recomendado)** | Passagem de argumentos no construtor (`@Autowired` opcional se houver único construtor) | **Todas as dependências obrigatórias** (padrão oficial do Spring) | Garante imutabilidade (`private final`), impede objeto em estado inválido, expõe acoplamento excessivo e dispensa Spring em testes unitários |
| **Setter / Método** | Método `setX(...)` anotado com `@Autowired` | Dependências verdadeiramente **opcionais** ou reconfiguráveis | Permite criar o objeto parcialmente inicializado; campos não podem ser `final` |
| **Campo (*Field Injection*)** | `@Autowired` diretamente no atributo `private` | **Evitar** em código de produção | Depende de *reflection*, oculta dependências, impede `final`, viola encapsulamento e dificulta testes unitários puros |
| **Interface** | Classe implementa interface de injeção (ex.: `ApplicationContextAware`) | Apenas em extensões de infraestrutura do próprio framework | Acopla o domínio diretamente às APIs do Spring |

> [!important] Por que *Field Injection* é considerado anti-padrão?
> Quando uma classe tem 9 campos `@Autowired`, o acoplamento excessivo fica disfarçado. Com injeção por construtor, um construtor com 9 parâmetros salta aos olhos imediatamente como um *code smell* de violação do Princípio da Responsabilidade Única (SRP), incentivando a refatoração da classe.

### Estratégias avançadas de resolução no Spring

- **`@Primary`**: elege uma implementação padrão quando múltiplos beans implementam a mesma interface.
- **`@Qualifier("nome")`**: seleciona uma implementação específica pelo nome do bean ou por uma anotação qualificadora customizada (mais segura contra erros de digitação em *strings*).
- **Injeção de coleções (`List<T>` / `Map<String, T>`)**: o Spring injeta **todos** os beans que implementam `T` (no `Map`, a chave é o nome do bean). Essa técnica materializa o padrão *Strategy* de [[Padrões de Projeto Comportamentais e DAO (Strategy, Observer, DAO)]] com zero `if/else`.
- **`ObjectProvider<T>`**: alternativa superior ao `Optional<T>` para dependências opcionais (`ifAvailable(...)`), carregamento preguiçoso ou obtenção de múltiplas instâncias.

> [!tip] Dica de mentoria: construtor único não precisa de `@Autowired`
> Desde o Spring Framework 4.3, se uma classe possui **apenas um construtor**, o Spring realiza a injeção automaticamente sem a necessidade da anotação `@Autowired`, mantendo o código de domínio mais limpo e menos acoplado ao framework.

## Exemplo prático na Engenharia de Software

Implementação em **Java 21 + Spring Boot 3** demonstrando desambiguação com `@Primary` e `@Qualifier`, seleção dinâmica via `Map<String, Notificador>` (Strategy) e dependência opcional via `ObjectProvider`:

```java
package com.exemplo.notificacao.domain;

public interface Notificador {
    void notificar(String destino, String mensagem);
}
```

```java
package com.exemplo.notificacao.infrastructure;

import com.exemplo.notificacao.domain.Notificador;
import org.springframework.context.annotation.Primary;
import org.springframework.stereotype.Component;

@Component("EMAIL")
@Primary
public class EmailNotificador implements Notificador {
    @Override
    public void notificar(String destino, String mensagem) {
        // Integração com servidor SMTP / provedor de e-mail
    }
}

@Component("SMS")
public class SmsNotificador implements Notificador {
    @Override
    public void notificar(String destino, String mensagem) {
        // Integração com gateway SMS
    }
}
```

```java
package com.exemplo.notificacao.application;

import com.exemplo.notificacao.domain.Notificador;
import org.springframework.beans.factory.ObjectProvider;
import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.stereotype.Service;

import java.util.Map;

@Service
public class PedidoNotificacaoService {

    private final Notificador canalCritico;
    private final Map<String, Notificador> canaisDisponiveis;
    private final ObjectProvider<AuditoriaClient> auditoriaProvider;

    public PedidoNotificacaoService(
            @Qualifier("SMS") Notificador canalCritico,
            Map<String, Notificador> canaisDisponiveis,
            ObjectProvider<AuditoriaClient> auditoriaProvider) {
        this.canalCritico = canalCritico;
        this.canaisDisponiveis = Map.copyOf(canaisDisponiveis);
        this.auditoriaProvider = auditoriaProvider;
    }

    public void notificarPorCanal(String canal, String destino, String mensagem) {
        Notificador escolhido = canaisDisponiveis.get(canal);
        if (escolhido == null) {
            throw new IllegalArgumentException("Canal de notificação não suportado: " + canal);
        }
        escolhido.notificar(destino, mensagem);
        auditoriaProvider.ifAvailable(auditoria -> auditoria.registrarEnvio(canal, destino));
    }

    public void enviarAlertaCritico(String telefone, String alerta) {
        canalCritico.notificar(telefone, alerta);
    }
}
```

**Decisões arquiteturais do exemplo:**
1. **`Map.copyOf(canaisDisponiveis)`**: protege o mapa interno contra mutações acidentais em tempo de execução.
2. **`@Qualifier("SMS")` explícito**: mesmo com `EmailNotificador` marcado como `@Primary`, alertas críticos garantem o envio pelo canal SMS.
3. **`ObjectProvider<AuditoriaClient>`**: evita `NoSuchBeanDefinitionException` em ambientes onde o módulo opcional de auditoria não está habilitado.

## Segurança, Confiabilidade e Boas Práticas

- **Dependências Circulares (`BeanCurrentlyInCreationException`)**: ocorrem quando `A` exige `B` no construtor e `B` exige `A`. Desde o **Spring Boot 2.6**, referências circulares são **proibidas por padrão** para forçar boa arquitetura.
  - **Não use** `spring.main.allow-circular-references=true` nem saia espalhando `@Lazy` no construtor — ambos apenas mascaram um acoplamento bidirecional doentio.
  - **Solução definitiva**: extraia a lógica compartilhada para um terceiro serviço `C` ou desacople o fluxo publicando um evento de domínio via [[Eventos e Listeners no Spring]].
- **Falha rápida (*Fail-Fast*)**: injeção por construtor garante que qualquer dependência ausente (`NoSuchBeanDefinitionException`) ou ambígua (`NoUniqueBeanDefinitionException`) derrube a aplicação no *startup* (durante o deploy/CI), nunca no meio de uma requisição de cliente em produção.
- **Evite [[Service Locator]] disfarçado**: nunca injete `ApplicationContext` em serviços de negócio para chamar `getBean(...)` manualmente; isso reintroduz acoplamento oculto.

> [!warning] Armadilha do `@Lazy` em pontos de injeção
> Colocar `@Lazy` em um parâmetro do construtor cria um proxy que adia a resolução do bean até o primeiro método chamado. Se o bean real tiver erro de configuração ou propriedade ausente, a aplicação subirá "verde" no *health check* e só quebrará quando o primeiro usuário acionar aquela rota em produção.

## Testes

- **Teste unitário puro (sem subir o Spring — [[TDD]])**: graças à injeção por construtor, instanciamos a classe diretamente com *fakes* ou *mocks* do Mockito em milissegundos:

```java
import com.exemplo.notificacao.application.PedidoNotificacaoService;
import com.exemplo.notificacao.domain.Notificador;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.ObjectProvider;
import java.util.Map;
import static org.mockito.Mockito.*;

class PedidoNotificacaoServiceTest {

    @Test
    void deveSelecionarCanalDinamicamenteNoMapa() {
        Notificador emailMock = mock(Notificador.class);
        Notificador smsMock = mock(Notificador.class);
        @SuppressWarnings("unchecked")
        ObjectProvider<AuditoriaClient> auditoriaVazia = mock(ObjectProvider.class);

        var service = new PedidoNotificacaoService(
            smsMock,
            Map.of("EMAIL", emailMock, "SMS", smsMock),
            auditoriaVazia
        );

        service.notificarPorCanal("EMAIL", "cliente@exemplo.com", "Pedido confirmado");

        verify(emailMock).notificar("cliente@exemplo.com", "Pedido confirmado");
        verifyNoInteractions(smsMock);
    }
}
```

- **Teste de *wiring* com `ApplicationContextRunner`**: valide se `@Primary`, `@Qualifier` e ausência de ambiguidade funcionam no container real sem custo de `@SpringBootTest`.
- **Teste de integração (`@SpringBootTest` + `@MockitoBean`)**: confirme que toda a árvore de dependências da aplicação sobe sem `NoUniqueBeanDefinitionException` ou ciclos.

## Checklist

- [ ] Todas as dependências obrigatórias injetadas via construtor e armazenadas em campos `private final`.
- [ ] Nenhuma injeção por campo (`@Autowired` direto no atributo) em código de produção.
- [ ] Ambiguidades de múltiplos beans resolvidas explicitamente com `@Primary` ou `@Qualifier`.
- [ ] Estratégias múltiplas injetadas como `List<T>` ou `Map<String, T>` em vez de cadeias de `if/else`.
- [ ] Dependências opcionais tratadas com `ObjectProvider<T>` (não com `required = false` em campo).
- [ ] Nenhuma dependência circular mascarada por `allow-circular-references=true` ou `@Lazy`.
- [ ] Testes unitários instanciam serviços diretamente pelo construtor, sem subir o `ApplicationContext`.

## Glossário

- **Inversão de Controle (IoC)**: princípio arquitetural em que o controle do fluxo de criação e ligação de objetos é delegado a um container ou framework.
- **Injeção de Dependências (DI)**: forma específica de IoC na qual as dependências são fornecidas externamente ao objeto (via construtor ou setter).
- **Wiring**: processo pelo qual o container conecta os beans satisfazendo seus contratos de dependência.
- **`NoUniqueBeanDefinitionException`**: exceção lançada no *startup* quando há mais de um bean candidato para o mesmo tipo sem `@Primary` ou `@Qualifier`.
- **`BeanCurrentlyInCreationException`**: exceção causada por dependência circular entre beans durante a criação.

## Conexões

- [[Spring Beans]] — explica como os objetos injetados são registrados, configurados e envolvidos em proxies pelo container.
- [[Service Locator]] — padrão concorrente (modelo *pull*) que contrasta diretamente com a injeção explícita (modelo *push*).
- [[Anotações de Beans e Injeção no Spring]] — detalha `@Autowired`, `@Qualifier`, `@Primary`, `@Value` e `@ConfigurationProperties`.
- [[Princípios SOLID]] — DI operacionaliza o Princípio da Inversão de Dependência (**DIP**) e evidencia violações de **SRP**.
- [[Interfaces e Polimorfismo em Java]] — fundamento da linguagem que permite injetar abstrações e trocar implementações sem alterar clientes.
- [[Padrões de Projeto Comportamentais e DAO (Strategy, Observer, DAO)]] — injeção de `Map<String, Strategy>` elimina condicionais rígidas.
- [[Eventos e Listeners no Spring]] — alternativa limpa para quebrar dependências circulares entre serviços.
- [[TDD]] — construtores explícitos eliminam a necessidade de *reflection* e aceleram testes unitários.

## Referências

- **Spring.** *Spring Framework Reference — Dependency Injection* — https://docs.spring.io/spring-framework/reference/core/beans/dependencies/factory-collaborators.html
- **Fowler, Martin.** *Inversion of Control Containers and the Dependency Injection pattern* — https://martinfowler.com/articles/injection.html
- **Spring.** *Spring Boot Release Notes (2.6 — Circular References Prohibited by Default)* — https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-2.6-Release-Notes
- **Walls, Craig.** *Spring in Action* (6th ed.). Manning Publications, 2022.
