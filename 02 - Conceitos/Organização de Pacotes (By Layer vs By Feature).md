---
title: "Organização de Pacotes (By Layer vs By Feature)"
aliases:
  - "Package by Layer"
  - "Package by Feature"
  - "Package by Component"
  - "Screaming Architecture"
  - "Monólito Modular"
tags:
  - organizacao-de-pacotes
  - arquitetura-de-software
  - monolito-modular
  - java
  - spring-boot
  - engenharia-de-software
tipo: conceito
status: em-estudo
criado: 2026-11-27
---

# Organização de Pacotes (By Layer vs By Feature)

> [!abstract] Resumo
> A **Organização de Pacotes** define o eixo estrutural de um projeto Java/Spring: agrupar classes por **camadas técnicas** (*Package by Layer*: `controller`, `service`, `repository`) ou por **funcionalidades de negócio** (*Package by Feature*: `pedido`, `cliente`, `pagamento`). Essa escolha impacta diretamente a coesão, o encapsulamento via `package-private`, a velocidade de times paralelos e a evolução para um monólito modular.

Parte de: [[Arquitetura e Design de Software (MOC)]] e [[Spring Boot (MOC)]]

## Objetivos de aprendizagem

Ao estudar este material, você deverá ser capaz de:
- Comparar **Package by Layer**, **Package by Feature** e **Package by Component** (Monólito Modular) sob a ótica de coesão e acoplamento.
- Aplicar o conceito de ***Screaming Architecture*** para tornar o domínio visível logo na raiz do projeto.
- Aproveitar a visibilidade **`package-private`** do Java como barreira de encapsulamento arquitetural no *Package by Feature*.
- Posicionar corretamente a classe `@SpringBootApplication` e evitar ciclos entre módulos usando eventos.
- Automatizar regras de dependência entre pacotes com testes arquiteturais (**ArchUnit**).

## Conceito e Funcionamento

### As três abordagens principais

1. **Package by Layer (por camada técnica)**: agrupa classes pelo seu papel técnico (`controllers`, `services`, `repositories`, `models`). Funciona bem em projetos pequenos ou protótipos, mas gera **baixa coesão funcional** à medida que o sistema cresce: alterar uma única funcionalidade exige editar 5 pastas diferentes (*Shotgun Surgery*) e força quase todas as classes a serem `public`.
2. **Package by Feature (por funcionalidade de negócio)**: reúne tudo que pertence ao mesmo caso de negócio no mesmo pacote (`pedido`, `cliente`, `autenticacao`). Aplica o *Common Closure Principle* (classes que mudam juntas ficam juntas) e a ***Screaming Architecture*** (Robert C. Martin): ao abrir o projeto, você enxerga o domínio do negócio, não o framework.
3. **Package by Component / Monólito Modular (Simon Brown)**: evolução do *By Feature* em que cada módulo expõe apenas uma **fachada pública** (interface ou serviço de entrada) e mantém controladores, repositórios e lógica interna ocultos como *package-private*, comunicando-se com outros módulos via fachada ou [[Eventos e Listeners no Spring|eventos internos]].

```mermaid
graph TD
    subgraph "Package by Layer (Acoplamento Difuso)"
        L1["controller/ (PedidoCtrl, ClienteCtrl)"] --> L2["service/ (PedidoSvc, ClienteSvc)"]
        L2 --> L3["repository/ (PedidoRepo, ClienteRepo)"]
    end

    subgraph "Package by Feature (Fronteiras Modulares)"
        F1["pedido/ (PedidoFacade PUBLIC; Ctrl, Service, Repo package-private)"]
        F2["cliente/ (ClienteFacade PUBLIC; Ctrl, Service, Repo package-private)"]
        F3["notificacao/ (Listener package-private)"]
        F1 -->|"usa API publica"| F2
        F1 -.->|"publica evento"| F3
    end
```

### Comparativo das estratégias

| Critério | **Package by Layer** | **Package by Feature** | **Monólito Modular (By Component)** |
| :--- | :--- | :--- | :--- |
| **Eixo de agrupamento** | Papel técnico (`service`, `repo`) | Funcionalidade/Domínio (`pedido`) | Módulos de negócio com API explícita |
| **Visibilidade Java** | Quase tudo precisa ser `public` | Permite `package-private` nos detalhes | Encapsulamento estrito + verificação automática |
| **Coesão funcional** | Baixa em sistemas médios/grandes | Alta (tudo da feature no mesmo lugar) | Muito alta (fronteiras garantidas) |
| **Conflitos de merge** | Frequentes (times editam os mesmos pacotes) | Reduzidos (times atuam em pacotes distintos) | Mínimos (contratos explícitos) |
| **Melhor cenário** | Microsserviços minúsculos ou CRUDs simples | Maioria dos sistemas Spring Boot em crescimento | Sistemas corporativos médios/grandes e vários squads |

> [!tip] Visão de Mentor — `package-private` é encapsulamento grátis do compilador
> No *Package by Feature*, remover `public` de `PedidoRepository` e `PedidoService` faz o próprio compilador Java impedir que o pacote `cliente` consulte tabelas do módulo `pedido` diretamente. No *Package by Layer*, como `service` e `repository` estão em pacotes distintos, tudo vira `public` e a arquitetura depende apenas de boa vontade.

> [!warning] Duas armadilhas clássicas em *Package by Feature*
> 1. **Pacote `common`/`shared`/`utils` virando lixeira**: coloque lá apenas primitivos de domínio estáveis (ex.: `Dinheiro`, exceções base), nunca regras de negócio acopladas.
> 2. **Subpacotes quebram `package-private` em Java**: em Java, `com.app.pedido.internal` **não** tem acesso *package-private* a `com.app.pedido` — pacotes não são hierárquicos para controle de acesso. Mantenha a feature plana sempre que possível.

## Exemplo prático na Engenharia de Software

### 1. Estrutura de diretórios (Spring Boot 3 — By Feature)

```text
src/main/java/com/example/ecommerce/
├── EcommerceApplication.java       (@SpringBootApplication na raiz para escanear tudo abaixo)
├── pedido/
│   ├── PedidoFacade.java           (public -> porta de entrada oficial do módulo)
│   ├── PedidoConfirmadoEvent.java  (public -> evento de integração interna)
│   ├── PedidoController.java       (package-private -> Spring detecta normalmente!)
│   ├── PedidoService.java          (package-private -> oculto de outros módulos)
│   ├── PedidoRepository.java       (package-private -> impede acesso cruzado ao banco)
│   └── Pedido.java                 (package-private ou public conforme contrato)
├── cliente/
│   ├── ClienteFacade.java          (public -> API para outros módulos consultarem clientes)
│   ├── ClienteController.java      (package-private)
│   ├── ClienteService.java         (package-private)
│   └── ClienteRepository.java      (package-private)
└── notificacao/
    └── PedidoNotificacaoListener.java (package-private -> escuta PedidoConfirmadoEvent)
```

### 2. Encapsulamento real com `package-private` e comunicação por evento

```java
// Arquivo: com/example/ecommerce/pedido/PedidoFacade.java
package com.example.ecommerce.pedido;

import java.math.BigDecimal;

// Única API pública de serviço exposta pelo módulo pedido
public interface PedidoFacade {
    Long criarPedido(Long clienteId, BigDecimal valor);
}
```

```java
// Arquivo: com/example/ecommerce/pedido/PedidoConfirmadoEvent.java
package com.example.ecommerce.pedido;

import java.math.BigDecimal;

public record PedidoConfirmadoEvent(Long pedidoId, Long clienteId, BigDecimal valor) {}
```

```java
// Arquivo: com/example/ecommerce/pedido/PedidoService.java
package com.example.ecommerce.pedido;

import com.example.ecommerce.cliente.ClienteFacade;
import org.springframework.context.ApplicationEventPublisher;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import java.math.BigDecimal;

@Service // Sem "public": inacessível diretamente fora do pacote pedido!
class PedidoService implements PedidoFacade {

    private final PedidoRepository repository;
    private final ClienteFacade clienteFacade; // Acessa apenas a fachada pública de cliente
    private final ApplicationEventPublisher events;

    PedidoService(PedidoRepository repository, ClienteFacade clienteFacade, ApplicationEventPublisher events) {
        this.repository = repository;
        this.clienteFacade = clienteFacade;
        this.events = events;
    }

    @Override
    @Transactional
    public Long criarPedido(Long clienteId, BigDecimal valor) {
        if (!clienteFacade.estaAtivo(clienteId)) {
            throw new IllegalStateException("Cliente inativo não pode realizar pedidos.");
        }
        Long pedidoId = repository.salvar(clienteId, valor);
        events.publishEvent(new PedidoConfirmadoEvent(pedidoId, clienteId, valor));
        return pedidoId;
    }
}
```

```java
// Arquivo: com/example/ecommerce/notificacao/PedidoNotificacaoListener.java
package com.example.ecommerce.notificacao;

import com.example.ecommerce.pedido.PedidoConfirmadoEvent;
import org.springframework.stereotype.Component;
import org.springframework.transaction.event.TransactionPhase;
import org.springframework.transaction.event.TransactionalEventListener;

@Component // package-private
class PedidoNotificacaoListener {

    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    void aoConfirmarPedido(PedidoConfirmadoEvent evento) {
        // Módulo notificacao reage sem que pedido precise conhecê-lo (zero ciclo)
    }
}
```

**Decisões arquiteturais:**
- `EcommerceApplication` fica no pacote raiz (`com.example.ecommerce`), garantindo que `@SpringBootApplication` descubra todos os [[Spring Beans]] das features sem configuração manual de `@ComponentScan`.
- `PedidoService`, `PedidoRepository` e `PedidoController` são *package-private*: o Spring instancia-os perfeitamente, enquanto o compilador protege o módulo contra acoplamento indevido.
- `pedido` não conhece `notificacao`; a comunicação acontece via evento, eliminando risco de dependência circular.

## Segurança, Confiabilidade e Boas Práticas

- **Elimine dependências cíclicas entre features**: se `pedido` depende de `cliente` e `cliente` depende de `pedido`, a modularidade colapsou. Quebre ciclos invertendo uma dependência (interface) ou publicando eventos assíncronos.
- **Nunca acesse o `Repository` de outro módulo**: cruzar diretamente para o banco de outra feature viola o encapsulamento de dados, dificulta evoluções de schema e impede uma futura extração de serviço.
- **Mantenha a estrutura de testes espelhada**: coloque os testes unitários no mesmo pacote em `src/test/java/com/example/ecommerce/pedido/` para testar classes *package-private* sem precisar torná-las `public`.
- **Evolução incremental**: em sistemas legados *By Layer*, migre gradualmente criando novas funcionalidades em *By Feature* em vez de fazer um *big-bang refactor* arriscado.

## Testes

Arquitetura sem verificação automatizada degrada com o tempo. Use **ArchUnit** (ou **Spring Modulith**) no pipeline de CI para impor fronteiras de pacotes:

```java
import com.tngtech.archunit.junit.AnalyzeClasses;
import com.tngtech.archunit.junit.ArchTest;
import com.tngtech.archunit.lang.ArchRule;
import static com.tngtech.archunit.lang.syntax.ArchRuleDefinition.noClasses;
import static com.tngtech.archunit.library.dependencies.SlicesRuleDefinition.slices;

@AnalyzeClasses(packages = "com.example.ecommerce")
class ArquiteturaPacotesTest {

    // 1. Garante ausência total de ciclos entre módulos de negócio
    @ArchTest
    static final ArchRule modulosNaoDevemTerCiclos =
            slices().matching("com.example.ecommerce.(*)..")
                    .should().beFreeOfCycles();

    // 2. Impede que um módulo acesse repositórios de outro módulo
    @ArchTest
    static final ArchRule clienteNaoPodeAcessarRepositorioDePedido =
            noClasses().that().resideInAPackage("..cliente..")
                    .should().dependOnClassesThat().haveSimpleNameEndingWith("PedidoRepository");

    // 3. Impede que controllers acessem repositórios diretamente
    @ArchTest
    static final ArchRule controllersNaoDevemAcessarRepositorios =
            noClasses().that().haveSimpleNameEndingWith("Controller")
                    .should().dependOnClassesThat().haveSimpleNameEndingWith("Repository");
}
```

## Checklist

- [ ] Classe `@SpringBootApplication` posicionada na raiz do pacote base do projeto.
- [ ] Estratégia (*By Layer* vs *By Feature*) coerente com o porte e número de times do sistema.
- [ ] Classes internas de cada feature (`Repository`, `Service`, `Controller`) declaradas como *package-private*.
- [ ] Comunicação entre features feita apenas por fachadas públicas ou eventos internos.
- [ ] Ausência de dependências cíclicas entre pacotes de negócio.
- [ ] Pacote compartilhado (`shared`/`common`) restrito a tipos estáveis e genéricos.
- [ ] Regras de fronteira arquitetural automatizadas com ArchUnit ou Spring Modulith na CI.

## Glossário

- **Screaming Architecture**: princípio de Robert C. Martin segundo o qual a estrutura de pastas e pacotes deve comunicar imediatamente o domínio do negócio, não o framework utilizado.
- **Visibilidade `package-private`**: nível de acesso padrão do Java (sem modificador explícito) que restringe o uso de uma classe ou método exclusivamente ao seu próprio pacote.
- **Common Closure Principle (CCP)**: princípio de coesão modular que recomenda agrupar no mesmo pacote classes que mudam pelas mesmas razões e no mesmo momento.
- **Dependência Cíclica**: situação em que dois ou mais pacotes dependem mutuamente entre si (`A → B → A`), impedindo evolução, reuso e compilação isolados.
- **Monólito Modular**: aplicação implantada como unidade única, porém estruturada internamente em módulos fortemente encapsulados e verificados por testes de arquitetura.

## Conexões

- [[Spring Boot (MOC)]] — `@SpringBootApplication` escaneia automaticamente subpacotes a partir da raiz.
- [[Princípios SOLID]] — *Package by Feature* eleva SRP e DIP do nível de classe para o nível de módulos.
- [[Spring Beans]] — beans anotados funcionam normalmente com visibilidade *package-private*.
- [[Anotações de Beans e Injeção no Spring]] — `@ComponentScan` e estereótipos que operam sobre a árvore de pacotes.
- [[Eventos e Listeners no Spring]] — mecanismo preferido para comunicação sem ciclos entre features.
- [[POO aplicada no Spring Boot]] — encapsulamento e fachadas limpas aplicadas no ecossistema Spring.
- [[RestController e APIs REST no Spring]] — adaptadores HTTP mantidos dentro da respectiva feature.

## Referências

- **Spring.** *Structuring Your Code — Spring Boot Reference* — https://docs.spring.io/spring-boot/reference/using/structuring-your-code.html
- **Martin, Robert C.** *Clean Architecture* (Part IV: Component Principles & Screaming Architecture). Prentice Hall, 2017.
- **Brown, Simon.** *Package by Component and Architecturally-Aligned Testing* — https://codingthearchitecture.com/
- **ArchUnit.** *User Guide — Testing Java Architecture* — https://www.archunit.org/userguide/html/000_Index.html
- **Spring.** *Spring Modulith Reference Documentation* — https://docs.spring.io/spring-modulith/reference/
