---
tags:
  - tdd
  - testes-de-software
  - engenharia-de-software
tipo: conceito
status: em-estudo
criado: 2026-11-27
---

# TDD

**TDD** (*Test-Driven Development*, ou Desenvolvimento Guiado por Testes) é uma prática de engenharia de software em que você escreve o teste automatizado **antes** do código de produção. O objetivo não é apenas testar, mas usar o teste como ferramenta de design para criar código mais simples, desacoplado e confiável.

Parte de: [[Testes e Qualidade de Software (MOC)]]

## Como funciona / Pontos-chave

O TDD segue um ciclo curto e contínuo chamado **Red-Green-Refactor**:

1. **Red (Vermelho)**: escreva um pequeno teste para um comportamento que ainda não existe e execute-o para confirmar que ele falha.
2. **Green (Verde)**: escreva o código mínimo necessário para fazer o teste passar — sem se preocupar ainda com elegância.
3. **Refactor (Refatorar)**: melhore a estrutura do código (e dos testes, se necessário) mantendo todos os testes passando.

> [!tip] Por que começar pelo teste?
> Escrever o teste primeiro força você a pensar na **interface pública** (entradas, saídas e casos de borda) antes de se perder nos detalhes de implementação.

## Exemplo prático na Engenharia de Software

Imagine implementar uma função `calcular_desconto(valor, cupom)` com duas regras:
- Cupom `PROMO10` aplica 10% de desconto.
- Valores negativos devem lançar `ValueError`.

### Passo 1 — Red (teste falha porque a classe ainda não existe)

```java
// CalculadoraDescontoTest.java (JUnit 5)
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

class CalculadoraDescontoTest {

    @Test
    void deveAplicar10PorCentoComCupomValido() {
        var calculadora = new CalculadoraDesconto();
        assertEquals(90.0, calculadora.calcular(100.0, "PROMO10"));
    }

    @Test
    void deveRejeitarValorNegativo() {
        var calculadora = new CalculadoraDesconto();
        assertThrows(IllegalArgumentException.class,
            () -> calculadora.calcular(-10.0, "PROMO10"));
    }
}
```

Ao rodar `mvn test` (ou `./gradlew test`), a compilação/teste falha porque `CalculadoraDesconto` ainda não existe.

### Passo 2 — Green (implementação mínima para passar)

```java
// CalculadoraDesconto.java
public class CalculadoraDesconto {

    public double calcular(double valor, String cupom) {
        if (valor < 0) {
            throw new IllegalArgumentException("O valor não pode ser negativo.");
        }
        if ("PROMO10".equals(cupom)) {
            return valor * 0.9;
        }
        return valor;
    }
}
```

Ao rodar `mvn test`, os dois testes passam.

### Passo 3 — Refactor (melhorando o design sem quebrar os testes)

```java
// CalculadoraDesconto.java
import java.util.Map;

public class CalculadoraDesconto {

    private static final Map<String, Double> CUPONS = Map.of(
        "PROMO10", 0.10
    );

    public double calcular(double valor, String cupom) {
        if (valor < 0) {
            throw new IllegalArgumentException("O valor não pode ser negativo.");
        }

        double percentual = CUPONS.getOrDefault(cupom, 0.0);
        return Math.round(valor * (1.0 - percentual) * 100.0) / 100.0;
    }
}
```

O `Map` `CUPONS` facilita adicionar novos cupons no futuro, e o arredondamento evita imprecisões de ponto flutuante — tudo validado imediatamente pelos testes já existentes.

## Conexões

- [[BDD]] — enquanto o TDD foca na unidade e no design interno do código, o BDD foca no comportamento esperado pelo negócio.
- [[Confiabilidade]] — suítes criadas com TDD reduzem regressões e aumentam a confiança em refatorações.
