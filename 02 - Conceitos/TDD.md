---
title: "TDD (Test-Driven Development)"
aliases:
  - "TDD"
  - "Desenvolvimento Guiado por Testes"
  - "Test-Driven Development"
  - "Red-Green-Refactor"
tags:
  - tdd
  - testes-de-software
  - qualidade-de-software
  - java
  - junit
  - engenharia-de-software
tipo: conceito
status: em-estudo
criado: 2026-11-27
---

# TDD

> [!abstract] Resumo
> **TDD (*Test-Driven Development*)** é uma disciplina de engenharia em que o teste automatizado é escrito **antes** do código de produção, guiando o design de software em ciclos curtos de **Red-Green-Refactor** com feedback imediato e baixo acoplamento.

Parte de: [[Testes e Qualidade de Software (MOC)]] | [[Agilidade e Otimização de Processos (MOC)]]

## Objetivos de aprendizagem

Ao estudar este material, você deverá ser capaz de:
- Explicar por que o TDD é principalmente uma técnica de **design emergente**, e não apenas de verificação.
- Executar com disciplina as três fases do ciclo **Red-Green-Refactor** e as **Três Leis do TDD**.
- Diferenciar a **Escola Clássica (Detroit)** da **Escola Mockista (London)** e escolher a abordagem adequada.
- Aplicar TDD em **Java 21 + JUnit 5** usando o padrão **AAA**, testes parametrizados e `BigDecimal`.
- Evitar armadilhas comuns como testes frágeis acoplados à implementação e *over-mocking*.

## Conceito e Funcionamento

Popularizado por Kent Beck dentro do [[Extreme Programming (XP)]], o TDD inverte o fluxo tradicional de programação. Em vez de escrever todo o código e depois "provar que funciona", você define **um pequeno comportamento esperado em forma de teste** e escreve apenas o código necessário para satisfazê-lo.

### Ciclo Red-Green-Refactor

```mermaid
flowchart LR
    R["1. RED (Escreve teste pequeno que falha)"] -->|"Confirma que o teste falha pelo motivo certo"| G["2. GREEN (Código mínimo para passar)"]
    G -->|"Todos os testes verdes"| RF["3. REFACTOR (Melhora design e testes)"]
    RF -->|"Mantém suíte verde"| R
```

1. **Red (Vermelho)**: escreva um teste pequeno descrevendo um comportamento que ainda não existe. Execute-o e **confirme que ele falha pelo motivo esperado** (evita falsos positivos).
2. **Green (Verde)**: escreva a implementação **mais simples possível** para fazer o teste passar — sem otimizações prematuras.
3. **Refactor (Refatorar)**: com a rede de segurança verde, elimine duplicações, melhore nomes, extraia abstrações e limpe tanto o código de produção quanto os testes.

### As Três Leis do TDD (Robert C. Martin)
1. Você não pode escrever código de produção até ter escrito um teste unitário que falha.
2. Você não pode escrever mais de um teste unitário do que o suficiente para falhar (erros de compilação contam como falha).
3. Você não pode escrever mais código de produção do que o suficiente para fazer o teste falhando passar.

> [!tip] O teste como primeiro cliente do seu código
> Começar pelo teste força você a projetar uma **API pública limpa** (nomes claros, poucos parâmetros, dependências explícitas via construtor) antes de se perder nos detalhes internos. Código difícil de testar quase sempre revela alto acoplamento e violação dos [[Princípios SOLID]].

### Escola Clássica (Detroit) vs. Escola Mockista (London)

| Aspecto | Escola Clássica (Detroit / *Inside-Out*) | Escola Mockista (London / *Outside-In*) |
| :--- | :--- | :--- |
| **Unidade testada** | Comportamento de uma classe ou grupo coeso de objetos reais | Uma única classe isolada de todos os colaboradores |
| **Uso de Mocks** | Mínimo (apenas para fronteiras externas: banco, HTTP, relógio) | Frequente (mocka colaboradores internos via interfaces) |
| **Fluxo de design** | Começa pelo domínio interno e sobe até os controllers | Começa pela borda (controller/use case) e descobre colaboradores |
| **Vantagem** | Testes mais resistentes a refatoração interna | Facilita descobrir contratos em integrações complexas |
| **Risco principal** | Falha em classe base pode quebrar vários testes | *Over-mocking* acopla o teste à estrutura interna do código |

### Princípios F.I.R.S.T. para bons testes unitários
- **F**ast (rápidos: milissegundos), **I**ndependent (não dependem da ordem de execução), **R**epeatable (determinísticos em qualquer máquina), **S**elf-Validating (passa ou falha sem inspeção manual) e **T**imely (escritos no momento certo — antes da produção).

## Exemplo prático na Engenharia de Software

Implementação passo a passo de uma `CalculadoraDesconto` em **Java 21 + JUnit 5** usando `BigDecimal` (obrigatório para regras monetárias), estruturada com **AAA (*Arrange-Act-Assert*)**:

### Passo 1 — Red (especificando comportamentos e casos de borda)

```java
package com.exemplo.desconto;

import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.CsvSource;

import java.math.BigDecimal;

import static org.junit.jupiter.api.Assertions.*;

class CalculadoraDescontoTest {

    private final CalculadoraDesconto calculadora = new CalculadoraDesconto();

    @ParameterizedTest
    @CsvSource({
        "100.00, PROMO10, 90.00",
        "200.00, VIP20,   160.00",
        "100.00, INVALIDO, 100.00",
        "0.00,   PROMO10, 0.00"
    })
    @DisplayName("Deve aplicar percentual de desconto conforme o cupom informado")
    void deveCalcularDescontoCorretamente(String valor, String cupom, String esperado) {
        // Arrange
        BigDecimal totalOriginal = new BigDecimal(valor);

        // Act
        BigDecimal totalFinal = calculadora.calcular(totalOriginal, cupom);

        // Assert
        assertEquals(new BigDecimal(esperado), totalFinal);
    }

    @Test
    @DisplayName("Deve rejeitar valores negativos ou nulos")
    void deveRejeitarValorInvalido() {
        assertThrows(IllegalArgumentException.class,
            () -> calculadora.calcular(new BigDecimal("-0.01"), "PROMO10"));
        assertThrows(IllegalArgumentException.class,
            () -> calculadora.calcular(null, "PROMO10"));
    }
}
```

### Passo 2 — Green (implementação mínima para passar)

```java
package com.exemplo.desconto;

import java.math.BigDecimal;
import java.math.RoundingMode;

public class CalculadoraDesconto {

    public BigDecimal calcular(BigDecimal valor, String cupom) {
        if (valor == null || valor.compareTo(BigDecimal.ZERO) < 0) {
            throw new IllegalArgumentException("O valor deve ser informado e não pode ser negativo.");
        }
        if ("PROMO10".equals(cupom)) {
            return valor.multiply(new BigDecimal("0.90")).setScale(2, RoundingMode.HALF_UP);
        }
        if ("VIP20".equals(cupom)) {
            return valor.multiply(new BigDecimal("0.80")).setScale(2, RoundingMode.HALF_UP);
        }
        return valor.setScale(2, RoundingMode.HALF_UP);
    }
}
```

### Passo 3 — Refactor (design limpo, extensível e testes ainda verdes)

```java
package com.exemplo.desconto;

import java.math.BigDecimal;
import java.math.RoundingMode;
import java.util.Map;

public class CalculadoraDesconto {

    private static final BigDecimal CEM_POR_CENTO = BigDecimal.ONE;
    private static final Map<String, BigDecimal> CUPONS_ATIVOS = Map.of(
        "PROMO10", new BigDecimal("0.10"),
        "VIP20",   new BigDecimal("0.20")
    );

    public BigDecimal calcular(BigDecimal valor, String cupom) {
        validarValor(valor);
        BigDecimal percentualDesconto = obterPercentual(cupom);
        BigDecimal fatorFinal = CEM_POR_CENTO.subtract(percentualDesconto);
        return valor.multiply(fatorFinal).setScale(2, RoundingMode.HALF_UP);
    }

    private void validarValor(BigDecimal valor) {
        if (valor == null || valor.compareTo(BigDecimal.ZERO) < 0) {
            throw new IllegalArgumentException("O valor deve ser informado e não pode ser negativo.");
        }
    }

    private BigDecimal obterPercentual(String cupom) {
        if (cupom == null) {
            return BigDecimal.ZERO;
        }
        return CUPONS_ATIVOS.getOrDefault(cupom.trim().toUpperCase(), BigDecimal.ZERO);
    }
}
```

## Segurança, Confiabilidade e Boas Práticas

- **Teste comportamento observável, nunca detalhes privados**: se você extrair um método `private` e seus testes quebrarem, eles estão acoplados à implementação e impedem refatoração.
- **Não pule o passo de *Refactor***: parar no *Green* produz código duplicado e testes bagunçados, destruindo o principal benefício do TDD no médio prazo.
- **Evite subir o Spring em testes unitários**: use [[Injeção de Dependências no Spring]] via construtor para instanciar serviços diretamente com `new`, mantendo o ciclo Red-Green-Refactor abaixo de 1 segundo.
- **Quando NÃO forçar TDD estrito**: em protótipos exploratórios (*spikes*), layouts de UI ou código puramente de configuração/cola, explore primeiro para aprender o problema e, depois de validar a ideia, implemente a versão definitiva guiada por testes.

> [!warning] Cobertura de 100% não garante qualidade
> Uma suíte pode executar 100% das linhas sem fazer nenhuma asserção útil. Valorize **qualidade das asserções**, cobertura de casos de borda (`null`, `0`, arredondamento, concorrência) e, em domínios críticos, valide a força dos testes com *Mutation Testing* (ex.: PITest).

## Testes

- **Execução contínua**: rode `mvn test` ou `./gradlew test` a cada micro-passo (Red, Green e Refactor).
- **Dublês de teste (*Test Doubles*)**: saiba diferenciar *Stub* (retorna valor fixo), *Fake* (implementação funcional em memória, como um `HashMap` simulando repositório), *Mock* (verifica interações esperadas) e *Spy* (registra chamadas em um objeto real).
- **Complementaridade na Pirâmide de Testes**: o TDD constrói uma base sólida e rápida de testes unitários; combine-o com testes de integração seletivos (`@DataJpaTest`, `MockMvc`, Testcontainers) e cenários de negócio com [[BDD]].

## Checklist

- [ ] Escrevi o teste antes da implementação e confirmei que ele falhou pelo motivo certo (Red).
- [ ] Implementei o mínimo necessário sem código especulativo para passar o teste (Green).
- [ ] Refatorei código de produção e testes mantendo a suíte 100% verde (Refactor).
- [ ] Testes seguem o padrão AAA (*Arrange-Act-Assert*) e os princípios F.I.R.S.T.
- [ ] Cobri caminhos felizes, valores limite (`0`, `null`, negativos, casas decimais) e exceções.
- [ ] Dependências externas são injetadas por construtor/interface, sem necessidade de subir o Spring nos unitários.
- [ ] Os testes verificam comportamentos públicos e resistem a refatorações internas.

## Glossário

- **Red-Green-Refactor**: ciclo iterativo do TDD que alterna entre escrever teste falhando, fazê-lo passar e melhorar o design.
- **Padrão AAA**: organização clara de um teste em três blocos — *Arrange* (preparação), *Act* (ação) e *Assert* (verificação).
- **Baby Steps**: prática de avançar em incrementos mínimos e verificáveis para reduzir risco e facilitar depuração.
- **Test Double**: termo genérico para objetos substitutos em testes (*Dummy*, *Stub*, *Fake*, *Spy* e *Mock*).
- **Over-Mocking**: uso excessivo de mocks que acopla os testes à implementação interna e gera falsos negativos em refatorações.
- **Mutation Testing**: técnica que introduz pequenas alterações no código de produção (mutantes) para verificar se os testes realmente os detectam.

## Conexões

- [[BDD]] — complementa o TDD definindo o comportamento sob a perspectiva do negócio em linguagem natural (*Outside-In*).
- [[Extreme Programming (XP)]] — metodologia ágil na qual o TDD nasceu como prática central de engenharia.
- [[Princípios SOLID]] — escrever testes antes induz naturalmente coesão (SRP) e inversão de dependências (DIP).
- [[Injeção de Dependências no Spring]] — injeção via construtor viabiliza testes unitários rápidos sem iniciar o contexto do Spring.
- [[Interfaces e Polimorfismo em Java]] — permite substituir gateways e repositórios por *fakes* ou *mocks* determinísticos.
- [[Confiabilidade]] — suítes criadas via TDD funcionam como rede de proteção contra regressões em produção.
- [[Webhook]] — exemplo prático onde TDD valida idempotência, assinatura HMAC e eventos fora de ordem.

## Referências

- **Beck, Kent.** *Test-Driven Development: By Example*. Addison-Wesley.
- **Freeman, Steve; Pryce, Nat.** *Growing Object-Oriented Software, Guided by Tests*. Addison-Wesley.
- **Khorikov, Vladimir.** *Unit Testing Principles, Practices, and Patterns*. Manning Publications.
- **JUnit 5.** *JUnit 5 User Guide* — https://junit.org/junit5/docs/current/user-guide/
