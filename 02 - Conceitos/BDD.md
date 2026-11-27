---
tags:
  - bdd
  - testes-de-software
  - engenharia-de-software
tipo: conceito
status: em-estudo
criado: 2026-11-27
---

# BDD

**BDD** (*Behavior-Driven Development*, ou Desenvolvimento Guiado por Comportamento) é uma prática que une pessoas de negócio, QA e desenvolvimento na definição de **exemplos concretos do comportamento do sistema** antes da implementação. Esses exemplos são escritos em linguagem natural estruturada e podem ser executados como testes automatizados.

Parte de: [[Testes e Qualidade de Software (MOC)]]

## Como funciona / Pontos-chave

- **Colaboração (Três Amigos)**: antes de codar, Produto/Negócio, QA e Dev alinham os critérios de aceite por meio de exemplos reais.
- **Linguagem Ubíqua**: os cenários usam os termos do domínio (ex.: *carrinho*, *cupom*, *pedido*), evitando jargão técnico de código.
- **Formato Dado / Quando / Então (Gherkin)**:
  - **Dado** (*Given*): o contexto inicial.
  - **Quando** (*When*): a ação executada pelo usuário ou sistema.
  - **Então** (*Then*): o resultado observável esperado.

> [!info] TDD vs. BDD na prática
> | Aspecto | [[TDD]] | **BDD** |
> | :--- | :--- | :--- |
> | **Foco principal** | Design e qualidade interna do código | Comportamento externo e valor de negócio |
> | **Linguagem** | Código da linguagem do projeto | Linguagem natural estruturada (Gherkin) |
> | **Público** | Pessoas desenvolvedoras | Negócio, QA e pessoas desenvolvedoras |
> | **Escopo típico** | Testes unitários / de integração | Testes de aceite / fluxo ponta a ponta |

## Exemplo prático na Engenharia de Software

Considere a regra de aplicação de cupom em um checkout de e-commerce.

### 1. Especificação executável (arquivo `.feature` em Gherkin)

```gherkin
# language: pt
Funcionalidade: Aplicação de cupom de desconto no checkout
  Como um cliente comprando na loja
  Quero aplicar um cupom válido no carrinho
  Para pagar menos pelo meu pedido

  Cenário: Aplicar cupom válido de 10%
    Dado que meu carrinho tem um total de R$ 100.00
    Quando eu aplico o cupom "PROMO10"
    Então o total do pedido deve ser R$ 90.00

  Cenário: Tentar aplicar cupom expirado
    Dado que meu carrinho tem um total de R$ 100.00
    Quando eu aplico o cupom "ANTIGO10"
    Então o total do pedido deve permanecer R$ 100.00
    E devo ver a mensagem "Cupom inválido ou expirado"
```

### 2. Ligação com o código (Steps em Java com Cucumber)

```java
// CheckoutSteps.java
import io.cucumber.java.pt.Dado;
import io.cucumber.java.pt.Quando;
import io.cucumber.java.pt.Então;
import static org.junit.jupiter.api.Assertions.assertEquals;

public class CheckoutSteps {

    private Carrinho carrinho;
    private String mensagem;

    @Dado("que meu carrinho tem um total de R$ {double}")
    public void queMeuCarrinhoTemUmTotalDe(double valor) {
        this.carrinho = new Carrinho(valor);
    }

    @Quando("eu aplico o cupom {string}")
    public void euAplicoOCupom(String cupom) {
        this.mensagem = this.carrinho.aplicarCupom(cupom);
    }

    @Então("o total do pedido deve ser R$ {double}")
    public void oTotalDoPedidoDeveSer(double esperado) {
        assertEquals(esperado, this.carrinho.getTotal());
    }
}
```

Dessa forma, o mesmo documento serve como **documentação viva** para o negócio e **teste automatizado** para a equipe de engenharia.

## Conexões

- [[TDD]] — os dois se complementam: o BDD define *o que* construir no nível de comportamento; o TDD guia *como* implementar cada parte no nível de código.
- [[Confiabilidade]] — especificações executáveis garantem que regras críticas de negócio continuem válidas a cada entrega.
