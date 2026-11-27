---
title: "Interfaces e Polimorfismo em Java"
aliases:
  - "Interfaces em Java"
  - "Polimorfismo"
  - "Contratos em Java"
  - "Sealed Interfaces"
  - "Default Methods"
tags:
  - interfaces
  - polimorfismo
  - poo
  - java
  - arquitetura-de-software
  - engenharia-de-software
tipo: conceito
status: em-estudo
criado: 2026-11-27
---

# Interfaces e Polimorfismo em Java

> [!abstract] Resumo
> Uma **interface** em Java define um **contrato comportamental** desacoplado de qualquer hierarquia de classes, permitindo **polimorfismo**, herança múltipla de tipos e evolução segura de APIs. Em **Java 21**, recursos como métodos `default`/`private`, interfaces funcionais e `sealed interfaces` com *pattern matching* tornam o polimorfismo ainda mais expressivo e seguro em tempo de compilação.

Parte de: [[Arquitetura e Design de Software (MOC)]]

## Objetivos de aprendizagem

Ao estudar este material, você deverá ser capaz de:
- Diferenciar polimorfismo de **subtipo** (*dynamic dispatch*), **sobrecarga** (*compile-time*) e **paramétrico** (*Generics*).
- Projetar contratos coesos com `interface`, utilizando corretamente métodos `default`, `static` e `private`.
- Aplicar `sealed interfaces` combinadas com `record` e *pattern matching* exaustivo em Java 21.
- Resolver conflitos de herança múltipla de métodos `default` (*Diamond Problem*) segundo as regras da JLS.
- Escrever **testes de contrato** para garantir que todas as implementações honrem a interface (LSP).

## Conceito e Funcionamento

### Tipos de polimorfismo em Java

1. **Polimorfismo de Subtipo (Inclusão)**: uma referência do tipo abstrato (`GatewayPagamento`) aponta para qualquer implementação concreta. Em tempo de execução, a JVM resolve o método real via despacho dinâmico (*virtual method table / vtable*).
2. **Polimorfismo Ad-hoc (Sobrecarga / *Overloading*)**: métodos com o mesmo nome e listas de parâmetros diferentes, resolvidos em **tempo de compilação**.
3. **Polimorfismo Paramétrico (*Generics*)**: tipos parametrizados (`Repositorio<T>`) que garantem segurança de tipo sem duplicar código.

### Anatomia moderna de uma `interface` (Java 8 a 21)

- **Métodos abstratos**: definem o contrato obrigatório (`public abstract` implícito).
- **Métodos `default` (Java 8+)**: fornecem implementação padrão para evoluir interfaces existentes sem quebrar implementações antigas (ex.: `List.sort`, `Collection.stream`).
- **Métodos `private` (Java 9+)**: compartilham lógica auxiliar entre métodos `default` sem poluir a API pública.
- **Métodos `static`**: fábricas e utilitários associados ao contrato (`Comparator.comparing(...)`).
- **`@FunctionalInterface`**: interface com exatamente um método abstrato (*SAM — Single Abstract Method*), implementável por expressões *lambda* ou *method references*.
- **`sealed interface ... permits` (Java 17+)**: restringe exatamente quais tipos podem implementar o contrato, habilitando modelagem algébrica de dados (*ADTs*) e `switch` exaustivo.

### Resolução de conflitos de `default` methods (*Diamond Problem*)

Quando uma classe implementa duas interfaces com o mesmo método `default`, o compilador aplica três regras estritas:
1. **Classes sempre vencem interfaces**: um método definido na classe ou superclasse tem prioridade.
2. **Sub-interfaces vencem super-interfaces**: a interface mais específica prevalece.
3. **Conflito de mesmo nível gera erro de compilação**: a classe deve sobrescrever o método e, se desejar, delegar explicitamente via `InterfaceA.super.metodo()`.

```mermaid
classDiagram
    class GatewayPagamento {
        <<interface>>
        +cobrar(BigDecimal valor) ResultadoPagamento
        +suporta(String moeda) boolean
    }
    class GatewayPix {
        +cobrar(BigDecimal valor) ResultadoPagamento
    }
    class GatewayCartao {
        +cobrar(BigDecimal valor) ResultadoPagamento
    }
    class ResultadoPagamento {
        <<sealed interface>>
    }
    class Aprovado {
        <<record>>
        +String transacaoId
    }
    class Recusado {
        <<record>>
        +String motivo
    }
    class Pendente {
        <<record>>
        +String protocolo
    }

    GatewayPagamento <|.. GatewayPix
    GatewayPagamento <|.. GatewayCartao
    GatewayPagamento ..> ResultadoPagamento : "retorna"
    ResultadoPagamento <|.. Aprovado : "permits"
    ResultadoPagamento <|.. Recusado : "permits"
    ResultadoPagamento <|.. Pendente : "permits"
```

### Comparativo: `interface` vs `abstract class` vs `sealed interface`

| Critério | `interface` aberta | `abstract class` | `sealed interface` (Java 17+) |
| :--- | :--- | :--- | :--- |
| **Estado de instância** | Não possui campos mutáveis | Possui campos e construtores | Não possui campos mutáveis |
| **Implementação múltipla** | Sim (`implements A, B`) | Não (`extends` único) | Sim (respeitando cláusula `permits`) |
| **Extensibilidade** | Aberta a qualquer módulo | Controlável por visibilidade/pacote | Fechada aos tipos declarados em `permits` |
| **Pattern Matching em `switch`** | Exige `default` | Exige `default` | **Exaustivo** sem `default` (erro de compilação se faltar caso) |
| **Uso ideal** | Pontos de extensão (gateways, repositórios, estratégias) | Reúso estrutural com estado interno comum | Resultados tipados, estados de domínio, eventos fechados |

> [!tip] Convenção idiomática em Java
> Evite prefixar nomes de interface com `I` (`IGatewayPagamento`, `IVeiculo`). Na comunidade Java e na JDK (`List`, `Comparable`, `Runnable`), interfaces recebem nomes naturais de papel ou capacidade, enquanto implementações descrevem a tecnologia ou estratégia (`GatewayPix`, `ArrayList`).

> [!warning] Não transforme interfaces em "classes base disfarçadas"
> Usar métodos `default` em excesso para simular herança múltipla de estado ou criar interfaces gigantes viola o princípio **ISP** do [[Princípios SOLID|SOLID]] e torna implementações difíceis de testar e evoluir.

## Exemplo prático na Engenharia de Software

Combinando **interface aberta** (para extensibilidade de gateways), **`sealed interface` + `record`** (para modelar resultados sem `null` nem exceções de fluxo) e **polimorfismo** em um serviço de checkout:

```java
package com.exemplo.pagamentos;

import java.math.BigDecimal;
import java.util.Objects;

// 1. Hierarquia fechada de resultados (ADT em Java 21)
public sealed interface ResultadoPagamento
        permits ResultadoPagamento.Aprovado,
                ResultadoPagamento.Recusado,
                ResultadoPagamento.Pendente {

    record Aprovado(String transacaoId) implements ResultadoPagamento {}
    record Recusado(String codigoErro, String motivo) implements ResultadoPagamento {}
    record Pendente(String protocolo) implements ResultadoPagamento {}
}

// 2. Contrato aberto e coeso com método default + helper privado
public interface GatewayPagamento {

    ResultadoPagamento cobrar(BigDecimal valor, String moeda);

    default boolean suportaMoeda(String moeda) {
        return "BRL".equalsIgnoreCase(normalizar(moeda));
    }

    private static String normalizar(String moeda) {
        return moeda == null ? "" : moeda.trim();
    }
}

// 3. Implementações independentes
public class GatewayPix implements GatewayPagamento {
    @Override
    public ResultadoPagamento cobrar(BigDecimal valor, String moeda) {
        if (!suportaMoeda(moeda)) {
            return new ResultadoPagamento.Recusado("MOEDA_INVALIDA", "PIX aceita apenas BRL");
        }
        return new ResultadoPagamento.Aprovado("PIX-" + System.nanoTime());
    }
}

// 4. Cliente desacoplado usando polimorfismo + switch exaustivo
public class CheckoutService {
    private final GatewayPagamento gateway;

    public CheckoutService(GatewayPagamento gateway) {
        this.gateway = Objects.requireNonNull(gateway);
    }

    public String finalizar(BigDecimal valor, String moeda) {
        ResultadoPagamento resultado = gateway.cobrar(valor, moeda);

        // Sem cláusula default: se um novo subtipo for adicionado a permits, o compilador avisa!
        return switch (resultado) {
            case ResultadoPagamento.Aprovado(var id) -> "Pagamento confirmado: " + id;
            case ResultadoPagamento.Recusado(var cod, var motivo) -> "Recusado [" + cod + "]: " + motivo;
            case ResultadoPagamento.Pendente(var proto) -> "Aguardando confirmação: " + proto;
        };
    }
}
```

**Decisões arquiteturais:**
- `GatewayPagamento` é aberta: novos meios de pagamento entram sem alterar `CheckoutService` (OCP).
- `ResultadoPagamento` é `sealed`: os desfechos possíveis de uma cobrança são finitos e conhecidos; o compilador garante que `CheckoutService` trate todos os casos.
- A lógica auxiliar de normalização fica em `private static`, sem expor detalhes desnecessários ao contrato.

## Segurança, Confiabilidade e Boas Práticas

- **Evite o *Constant Interface Antipattern***: nunca crie interfaces apenas para agrupar `public static final` (ex.: `interface Constantes`) e implementá-las em classes — isso vaza detalhes internos na API pública. Use `enum` ou uma classe `final` com construtor privado.
- **Evite *downcasting* (`instanceof` + cast) em interfaces abertas**: checar o tipo concreto de uma implementação quebra o polimorfismo e o OCP. Reserve *pattern matching* para hierarquias fechadas (`sealed`).
- **Compatibilidade binária ao evoluir bibliotecas**: adicionar um novo método abstrato a uma interface pública quebra todos os implementadores. Prefira adicionar métodos `default` bem documentados ou segregar uma nova interface.
- **Documente pré-condições, pós-condições e nulabilidade**: contratos implícitos geram implementações divergentes que quebram quem depende da interface (violação de LSP).

## Testes

Além de usar interfaces para injetar *fakes* e *mocks* (Mockito) no cliente, aplique **testes de contrato polimórficos** para garantir que toda implementação respeite as mesmas garantias:

```java
import org.junit.jupiter.api.Test;
import java.math.BigDecimal;
import static org.junit.jupiter.api.Assertions.*;

// Teste de contrato reutilizável para qualquer implementação de GatewayPagamento
abstract class GatewayPagamentoContractTest {

    protected abstract GatewayPagamento criarGateway();

    @Test
    void deveRecusarMoedaNaoSuportadaSemLancarNullPointer() {
        GatewayPagamento gateway = criarGateway();
        ResultadoPagamento resultado = gateway.cobrar(new BigDecimal("50.00"), "XYZ");
        assertInstanceOf(ResultadoPagamento.Recusado.class, resultado);
    }

    @Test
    void deveRetornarResultadoNaoNuloParaCobrancaValida() {
        GatewayPagamento gateway = criarGateway();
        assertNotNull(gateway.cobrar(new BigDecimal("10.00"), "BRL"));
    }
}

class GatewayPixContractTest extends GatewayPagamentoContractTest {
    @Override
    protected GatewayPagamento criarGateway() {
        return new GatewayPix();
    }
}
```

Para o cliente (`CheckoutService`), um *fake* em lambda testa todos os ramos do `switch` em milissegundos:
```java
GatewayPagamento fakeRecusado = (v, m) -> new ResultadoPagamento.Recusado("E01", "Limite excedido");
CheckoutService service = new CheckoutService(fakeRecusado);
assertTrue(service.finalizar(BigDecimal.TEN, "BRL").contains("E01"));
```

## Checklist

- [ ] Interfaces nomeadas sem prefixo `I`, refletindo papel ou capacidade.
- [ ] Contratos pequenos, coesos e orientados à necessidade do cliente (ISP).
- [ ] Nenhum uso de *Constant Interface Antipattern*.
- [ ] Hierarquias fechadas modeladas com `sealed interface` + `record` quando os subtipos são finitos.
- [ ] Métodos `default` usados apenas para evolução segura ou operações derivadas do contrato principal.
- [ ] Ausência de `instanceof` / cast manual em interfaces abertas.
- [ ] Testes de contrato criados para validar implementações múltiplas da mesma interface.

## Glossário

- **Despacho Dinâmico (*Dynamic Dispatch*)**: mecanismo da JVM que seleciona em *runtime* a implementação concreta do método invocado via interface.
- **Contrato Comportamental**: conjunto de assinaturas, pré-condições, pós-condições e exceções esperadas que toda implementação deve cumprir.
- **Interface Funcional (*SAM*)**: interface com apenas um método abstrato, compatível com expressões *lambda* em Java.
- **Sealed Interface**: interface que lista explicitamente em `permits` as únicas classes ou interfaces autorizadas a implementá-la.
- **Constant Interface Antipattern**: má prática de declarar uma interface apenas para herdar constantes estáticas.

## Conexões

- [[Programação Orientada a Objetos (POO) em Java]] — apresenta os 4 pilares que fundamentam interfaces e polimorfismo.
- [[Princípios SOLID]] — interfaces sustentam diretamente OCP, LSP, ISP e DIP.
- [[Injeção de Dependências no Spring]] — utiliza interfaces, `@Primary` e `@Qualifier` para conectar implementações automaticamente.
- [[POO aplicada no Spring Boot]] — demonstra injeção de `Map`/`List` de interfaces como *Strategy* automático.
- [[Padrões de Projeto Comportamentais e DAO (Strategy, Observer, DAO)]] — padrões estruturados ao redor de contratos polimórficos.
- [[TDD]] — interfaces permitem testes isolados com *fakes*, *stubs* e *mocks*.

## Referências

- **Bloch, Joshua.** *Effective Java* (3rd ed.), Itens 20–23. Addison-Wesley, 2018.
- **Oracle.** *JEP 409: Sealed Classes & JEP 441: Pattern Matching for switch* — https://openjdk.org/jeps/409
- **Oracle.** *Interfaces — The Java Tutorials* — https://docs.oracle.com/javase/tutorial/java/IandI/createinterface.html
- **Martin, Robert C.** *Clean Architecture*. Prentice Hall, 2017.
