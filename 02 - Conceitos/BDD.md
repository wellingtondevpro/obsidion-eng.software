---
title: "BDD (Behavior-Driven Development)"
aliases:
  - "BDD"
  - "Desenvolvimento Guiado por Comportamento"
  - "Behavior-Driven Development"
  - "Gherkin"
  - "Specification by Example"
tags:
  - bdd
  - testes-de-software
  - qualidade-de-software
  - gherkin
  - cucumber
  - java
  - engenharia-de-software
tipo: conceito
status: em-estudo
criado: 2026-11-27
---

# BDD

> [!abstract] Resumo
> **BDD (*Behavior-Driven Development*)** é uma prática colaborativa de engenharia que alinha negócio, QA e desenvolvimento por meio de **exemplos concretos do comportamento esperado**, formalizados em linguagem natural estruturada (**Gherkin**) e automatizados como **documentação viva**.

Parte de: [[Testes e Qualidade de Software (MOC)]] | [[Agilidade e Otimização de Processos (MOC)]]

## Objetivos de aprendizagem

Ao estudar este material, você deverá ser capaz de:
- Explicar as três fases do BDD (**Descoberta**, **Formulação** e **Automação**) e o papel dos **Três Amigos**.
- Diferenciar **BDD** de **[[TDD]]** em propósito, linguagem, público e granularidade, integrando ambos no fluxo *Outside-In*.
- Escrever especificações Gherkin **declarativas** (`Contexto`, `Cenário`, `Esquema do Cenário` e `Exemplos`) sem acoplamento à UI.
- Conectar arquivos `.feature` a *Step Definitions* e código de domínio em **Java 21 + Cucumber**.
- Reconhecer e evitar antipadrões comuns como cenários imperativos, BDD pós-implementação e estado vazado entre cenários.

## Conceito e Funcionamento

Proposto por Dan North (2006) como uma evolução comunicacional do [[TDD]], o BDD ataca uma das maiores causas de desperdício em projetos de software: **construir perfeitamente a coisa errada** por ruído de comunicação entre negócio e engenharia.

### As três fases do ciclo BDD

1. **Discovery (Descoberta)**: antes de escrever código, os **Três Amigos** (Negócio/PO, QA e Dev) realizam conversas estruturadas — frequentemente com *Example Mapping* — para levantar regras de negócio, exemplos concretos e ambiguidades ocultas.
2. **Formulation (Formulação)**: os exemplos acordados são redigidos em arquivos `.feature` usando **Linguagem Ubíqua** do domínio na sintaxe **Gherkin**:
   - **Dado (*Given*)**: pré-condição / estado inicial do sistema.
   - **Quando (*When*)**: evento ou ação principal executada pelo ator.
   - **Então (*Then*)**: resultado observável e verificável esperado.
3. **Automation (Automação)**: ferramentas como **Cucumber** vinculam cada frase do `.feature` a métodos Java (*Step Definitions*), executando a especificação no pipeline de CI como **Documentação Viva (*Living Documentation*)**.

### Integração *Outside-In* (BDD + TDD)

```mermaid
flowchart LR
    D["1. Discovery (Três Amigos + Exemplos)"] --> F["2. Formulation (Arquivo .feature Gherkin)"]
    F --> CR["3. Cucumber RED (Cenário de aceite falha)"]
    CR --> T["4. Ciclo interno TDD (Red - Green - Refactor)"]
    T --> CG["5. Cucumber GREEN (Comportamento entregue)"]
    CG --> LV["6. Documentação Viva no CI"]
```

### Comparativo: TDD vs. BDD

| Aspecto | [[TDD]] | **BDD** |
| :--- | :--- | :--- |
| **Pergunta respondida** | "Estou construindo o código *corretamente*?" | "Estou construindo o software *certo*?" |
| **Foco principal** | Design interno, coesão e unidade de código | Comportamento externo e valor de negócio |
| **Linguagem** | Código da linguagem do projeto (Java/JUnit) | Linguagem natural estruturada (Gherkin) |
| **Público-alvo** | Pessoas desenvolvedoras | Negócio/PO, QA e pessoas desenvolvedoras |
| **Granularidade** | Micro-comportamentos de classes e métodos | Fluxos e regras de negócio ponta a ponta ou de serviço |
| **Artefato vivo** | Suíte unitária rápida | Especificação executável legível por não técnicos |

### Estilo Imperativo vs. Estilo Declarativo no Gherkin

| Estilo Imperativo (Antipadrão — evitar) | Estilo Declarativo (Recomendado) |
| :--- | :--- |
| "Quando eu preencho o input `#txtCupom` com `PROMO10` e clico no botão verde `Aplicar`" | "Quando eu aplico o cupom `PROMO10` ao carrinho" |
| Quebra sempre que o layout ou seletor HTML muda | Permanece estável mesmo mudando de Web para API ou Mobile |
| Esconde a regra de negócio no meio de cliques | Evidencia claramente a intenção e a regra do domínio |

> [!important] BDD não é sinônimo de Cucumber
> Usar Cucumber para automatizar cliques no navegador depois que o código já foi escrito **não é BDD** — é apenas automação de testes com uma camada extra de manutenção. O maior retorno do BDD acontece na fase de **Discovery**, eliminando dúvidas antes da codificação.

## Exemplo prático na Engenharia de Software

Implementação de regras de cupom de desconto no checkout com **Gherkin (`.feature`)**, **domínio Java 21 puro** e ***Step Definitions* com Cucumber**:

### 1. Especificação executável (`src/test/resources/features/checkout_cupom.feature`)

```gherkin
# language: pt
Funcionalidade: Aplicação de cupom de desconto no checkout
  Como um cliente em finalização de compra
  Quero aplicar cupons promocionais válidos no meu carrinho
  Para obter o desconto correspondente às regras comerciais

  Contexto:
    Dado que existem os cupons cadastrados:
      | codigo   | percentual | expirado |
      | PROMO10  | 10         | nao      |
      | VIP20    | 20         | nao      |
      | NATAL20  | 20         | sim      |

  Esquema do Cenário: Aplicar cupom válido ao carrinho
    Dado que meu carrinho tem subtotal de R$ <subtotal>
    Quando eu aplico o cupom "<cupom>"
    Então o total final do pedido deve ser R$ <totalEsperado>

    Exemplos:
      | subtotal | cupom   | totalEsperado |
      | 100.00   | PROMO10 | 90.00         |
      | 250.00   | VIP20   | 200.00        |

  Cenário: Recusar cupom expirado preservando o subtotal
    Dado que meu carrinho tem subtotal de R$ 100.00
    Quando eu tento aplicar o cupom "NATAL20"
    Então o sistema deve recusar com a mensagem "Cupom expirado"
    E o total final do pedido deve ser R$ 100.00
```

### 2. Domínio desacoplado do Cucumber (Java 21)

```java
package com.exemplo.checkout;

import java.math.BigDecimal;
import java.math.RoundingMode;
import java.util.Map;

public class CarrinhoCheckout {

    public record Cupom(String codigo, int percentualDesconto, boolean expirado) {}

    private final Map<String, Cupom> catalogoCupons;
    private final BigDecimal subtotal;
    private BigDecimal totalFinal;

    public CarrinhoCheckout(BigDecimal subtotal, Map<String, Cupom> catalogoCupons) {
        this.subtotal = subtotal.setScale(2, RoundingMode.HALF_UP);
        this.totalFinal = this.subtotal;
        this.catalogoCupons = Map.copyOf(catalogoCupons);
    }

    public void aplicarCupom(String codigo) {
        Cupom cupom = catalogoCupons.get(codigo);
        if (cupom == null) {
            throw new IllegalArgumentException("Cupom inexistente");
        }
        if (cupom.expirado()) {
            throw new IllegalStateException("Cupom expirado");
        }
        BigDecimal desconto = subtotal
            .multiply(BigDecimal.valueOf(cupom.percentualDesconto()))
            .divide(BigDecimal.valueOf(100), 2, RoundingMode.HALF_UP);
        this.totalFinal = subtotal.subtract(desconto);
    }

    public BigDecimal getTotalFinal() {
        return totalFinal;
    }
}
```

### 3. *Step Definitions* em Java 21 + Cucumber

```java
package com.exemplo.checkout.bdd;

import com.exemplo.checkout.CarrinhoCheckout;
import com.exemplo.checkout.CarrinhoCheckout.Cupom;
import io.cucumber.datatable.DataTable;
import io.cucumber.java.pt.*;

import java.math.BigDecimal;
import java.util.HashMap;
import java.util.Map;

import static org.junit.jupiter.api.Assertions.*;

public class CheckoutSteps {

    private final Map<String, Cupom> catalogo = new HashMap<>();
    private CarrinhoCheckout carrinho;
    private Exception erroCapturado;

    @Dado("que existem os cupons cadastrados:")
    public void queExistemOsCuponsCadastrados(DataTable tabela) {
        tabela.asMaps().forEach(linha -> {
            String codigo = linha.get("codigo");
            int percentual = Integer.parseInt(linha.get("percentual"));
            boolean expirado = "sim".equalsIgnoreCase(linha.get("expirado"));
            catalogo.put(codigo, new Cupom(codigo, percentual, expirado));
        });
    }

    @Dado("que meu carrinho tem subtotal de R$ {bigdecimal}")
    public void queMeuCarrinhoTemSubtotalDe(BigDecimal subtotal) {
        this.carrinho = new CarrinhoCheckout(subtotal, catalogo);
    }

    @Quando("eu aplico o cupom {string}")
    public void euAplicoOCupom(String cupom) {
        this.carrinho.aplicarCupom(cupom);
    }

    @Quando("eu tento aplicar o cupom {string}")
    public void euTentoAplicarOCupom(String cupom) {
        try {
            this.carrinho.aplicarCupom(cupom);
        } catch (Exception e) {
            this.erroCapturado = e;
        }
    }

    @Então("o total final do pedido deve ser R$ {bigdecimal}")
    public void oTotalFinalDoPedidoDeveSer(BigDecimal esperado) {
        assertEquals(0, esperado.compareTo(this.carrinho.getTotalFinal()));
    }

    @Então("o sistema deve recusar com a mensagem {string}")
    public void oSistemaDeveRecusarComAMensagem(String mensagemEsperada) {
        assertNotNull(this.erroCapturado, "Era esperada uma exceção de negócio.");
        assertEquals(mensagemEsperada, this.erroCapturado.getMessage());
    }
}
```

## Segurança, Confiabilidade e Boas Práticas

- **Um comportamento por cenário**: evite cenários gigantes com múltiplos `Quando`/`Então` encadeados. Quando um cenário falha, a causa raiz precisa ser óbvia em segundos.
- **Isolamento total de estado**: nunca use campos `static` entre *steps* nem dependa da ordem de execução dos cenários — isso gera testes *flaky* que minam a confiança do time.
- **Equilíbrio na pirâmide de testes**: use BDD para **regras e jornadas críticas de negócio**. Não tente substituir toda a suíte unitária ([[TDD]]) por Gherkin — permutações técnicas (ex.: arredondamento, parsing, *timeouts*) pertencem a testes unitários.
- **Não escreva cenários após o código pronto**: se o `.feature` é escrito depois da implementação apenas para "cumprir tabela", perde-se o alinhamento dos Três Amigos e cria-se um fardo de manutenção.

> [!warning] Evite acoplar cenários Gherkin à interface gráfica
> Quando a regra de negócio pode ser validada diretamente contra a camada de aplicação/serviço ou via API REST (`MockMvc`), os cenários BDD executam dezenas de vezes mais rápido e com muito menos fragilidade do que via automação de navegador (Selenium/Playwright).

## Testes

- **Runner moderno com JUnit Platform (JUnit 5)**: integre o Cucumber ao `mvn test` sem depender do antigo JUnit 4:

```java
package com.exemplo.checkout.bdd;

import org.junit.platform.suite.api.*;
import static io.cucumber.junit.platform.engine.Constants.GLUE_PROPERTY_NAME;

@Suite
@IncludeEngines("cucumber")
@SelectClasspathResource("features")
@ConfigurationParameter(key = GLUE_PROPERTY_NAME, value = "com.exemplo.checkout.bdd")
public class RunCucumberTest {}
```

- **Organização por tags**: use tags como `@smoke`, `@checkout` e `@critico` nos arquivos `.feature` para filtrar execuções rápidas no pull request e suítes completas no pipeline de release.
- **Cenários negativos obrigatórios**: valide sempre fronteiras e proibições do negócio (cupom expirado, limite mínimo não atingido, usuário sem permissão).

## Checklist

- [ ] Os Três Amigos (Negócio, QA e Dev) revisaram exemplos e critérios de aceite antes do desenvolvimento.
- [ ] Os cenários estão escritos em estilo **declarativo**, usando a Linguagem Ubíqua do domínio.
- [ ] Nenhum cenário menciona detalhes de UI (cliques, CSS, XPath) ou tabelas internas do banco.
- [ ] Cada cenário valida um único comportamento observável e possui estado totalmente isolado.
- [ ] Exemplos similares estão agrupados em `Esquema do Cenário` com tabela `Exemplos`.
- [ ] Cenários negativos (exceções e restrições comerciais) estão cobertos nos `.feature`.
- [ ] A suíte Cucumber executa automaticamente no CI como documentação viva.

## Glossário

- **Três Amigos (*Three Amigos*)**: encontro curto entre Negócio/Produto, QA e Desenvolvimento para explorar regras e exemplos antes de implementar.
- **Example Mapping**: técnica visual de descoberta que organiza uma história em Regras, Exemplos concretos e Perguntas em aberto.
- **Linguagem Ubíqua**: vocabulário compartilhado sem ambiguidades entre especialistas do domínio e desenvolvedores.
- **Gherkin**: linguagem estruturada legível por humanos (`Funcionalidade`, `Dado`, `Quando`, `Então`) interpretada por ferramentas BDD.
- **Living Documentation**: documentação de requisitos executada continuamente contra o código, permanecendo sempre atualizada.
- **Step Definitions**: métodos de código (ex.: Java + Cucumber) que conectam frases Gherkin às chamadas da aplicação.

## Conexões

- [[TDD]] — BDD orienta *o que* o sistema deve fazer sob a ótica do negócio; TDD guia *como* projetar cada unidade interna.
- [[Extreme Programming (XP)]] — evolui e formaliza a prática clássica de *Customer Tests* (testes de aceitação do cliente).
- [[Metodologias Ágeis]] — alinha histórias de usuário e critérios de aceite a entregas incrementais de valor.
- [[Confiabilidade]] — especificações vivas impedem regressões silenciosas em regras críticas de negócio.
- [[RestController e APIs REST no Spring]] — camada comum onde cenários BDD executam validações ponta a ponta via `MockMvc`.
- [[Injeção de Dependências no Spring]] — facilita compartilhar contexto Spring (`cucumber-spring`) mantendo os *steps* limpos e isolados.

## Referências

- **North, Dan.** *Introducing BDD* — https://dannorth.net/introducing-bdd/
- **Adzic, Gojko.** *Specification by Example: How Successful Teams Deliver the Right Software*. Manning Publications.
- **Wynne, Matt; Hellesøy, Aslak.** *The Cucumber Book: Behaviour-Driven Development for Testers and Developers* (2ª ed.). Pragmatic Bookshelf.
- **Cucumber.** *Cucumber Documentation (Java)* — https://cucumber.io/docs/cucumber/
