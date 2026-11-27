---
title: "Programação Orientada a Objetos (POO) em Java"
aliases:
  - "POO"
  - "OOP"
  - "Programação Orientada a Objetos"
  - "Pilares da POO"
  - "Composição sobre Herança"
tags:
  - poo
  - orientacao-a-objetos
  - java
  - arquitetura-de-software
  - engenharia-de-software
tipo: conceito
status: em-estudo
criado: 2026-11-27
---

# Programação Orientada a Objetos (POO) em Java

> [!abstract] Resumo
> **Programação Orientada a Objetos (POO)** é um paradigma que estrutura sistemas em torno de **objetos** coesos, unindo estado privado e comportamento que protege regras de negócio. Em **Java 21**, os quatro pilares — **Abstração, Encapsulamento, Herança e Polimorfismo** — combinados a `record`, `sealed` e **Composição sobre Herança** permitem criar domínios expressivos, seguros e evolutivos.

Parte de: [[Arquitetura e Design de Software (MOC)]]

## Objetivos de aprendizagem

Ao estudar este material, você deverá ser capaz de:
- Explicar com rigor os quatro pilares da POO e como o Java os operacionaliza em tempo de compilação e execução.
- Proteger **invariantes de domínio** usando encapsulamento e o princípio *Tell, Don't Ask*, evitando modelos anêmicos.
- Aplicar **Composição sobre Herança** para prevenir o problema da *classe base frágil*.
- Escolher adequadamente entre `class`, `abstract class`, `interface`, `record` e `sealed` em Java 21.
- Escrever testes unitários focados em invariantes de domínio e colaboradores polimórficos.

## Conceito e Funcionamento

### Os quatro pilares na prática

1. **Abstração**: destacar apenas o comportamento essencial de um conceito para seus clientes, ocultando detalhes de implementação por trás de contratos (`interface` ou `abstract class`).
2. **Encapsulamento**: esconder a representação interna (`private`) e expor operações de negócio que preservam **invariantes** (condições que devem permanecer sempre verdadeiras). Segue o princípio *Tell, Don't Ask*: diga ao objeto o que fazer (`conta.debitar(valor)`), em vez de perguntar seus dados e manipular o estado de fora (`conta.setSaldo(conta.getSaldo() - valor)`).
3. **Herança (`extends`)**: mecanismo de reutilização e especialização (*relação "é-um"*). Em Java, uma classe herda de apenas uma superclasse. Embora útil em hierarquias estáveis, cria acoplamento forte à implementação da classe pai (*Fragile Base Class Problem*).
4. **Polimorfismo**: capacidade de tratar diferentes implementações de forma uniforme por meio de um tipo abstrato comum. Em Java, a chamada de método é resolvida dinamicamente em *runtime* (*dynamic dispatch*) conforme o tipo concreto da instância.

### Composição sobre Herança

```mermaid
classDiagram
    class Dinheiro {
        <<record>>
        +BigDecimal valor
        +String moeda
        +somar(Dinheiro outro) Dinheiro
        +subtrair(Dinheiro outro) Dinheiro
    }
    class PoliticaTarifa {
        <<interface>>
        +calcular(Dinheiro quantia) Dinheiro
    }
    class TarifaPadrao {
        +calcular(Dinheiro quantia) Dinheiro
    }
    class TarifaIsenta {
        +calcular(Dinheiro quantia) Dinheiro
    }
    class ContaBancaria {
        -String numero
        -Dinheiro saldo
        -PoliticaTarifa politicaTarifa
        +debitar(Dinheiro quantia) void
        +creditar(Dinheiro quantia) void
        +saldoAtual() Dinheiro
    }

    PoliticaTarifa <|.. TarifaPadrao
    PoliticaTarifa <|.. TarifaIsenta
    ContaBancaria *-- Dinheiro : "compoe saldo"
    ContaBancaria o-- PoliticaTarifa : "delega tarifa"
```

> [!important] Composição sobre Herança (Joshua Bloch, Effective Java)
> Prefira **composição** (*relação "tem-um"*) em vez de **herança** (*"é-um"*), a menos que a relação de subtipagem seja verdadeira e a classe base tenha sido explicitamente projetada e documentada para extensão. Composição permite trocar comportamentos em tempo de execução e isola mudanças na implementação interna.

### Escolhendo a construção certa em Java 21

| Construção | Estado mutável | Herança múltipla | Imutabilidade padrão | Uso recomendado |
| :--- | :--- | :--- | :--- | :--- |
| **`class`** | Sim | Não (1 superclasse) | Não | Entidades com identidade, ciclo de vida e invariantes (`ContaBancaria`) |
| **`abstract class`** | Sim | Não | Não | Base compartilhada com estado comum e *Template Method* entre classes fortemente relacionadas |
| **`interface`** | Não (apenas constantes) | Sim (múltiplas) | N/A | Contratos comportamentais e pontos de extensão polimórficos (`PoliticaTarifa`) |
| **`record`** (Java 16+) | Não (campos `final`) | Não (impl. interfaces) | Sim (superficial) | Objetos de valor (*Value Objects*), DTOs e eventos imutáveis (`Dinheiro`) |
| **`sealed`** (Java 17+) | Depende do tipo | Sim em `sealed interface` | Opcional | Hierarquias fechadas conhecidas em compilação (ex.: estados ou resultados de operação) |

> [!warning] Armadilha do Modelo Anêmico
> Criar classes apenas com atributos privados, *getters* e *setters* públicos não é encapsulamento — é uma estrutura de dados disfarçada. Quando qualquer classe pode chamar `conta.setSaldo(-500)`, a invariante de negócio se quebra e as validações ficam duplicadas pela base de código.

## Exemplo prático na Engenharia de Software

### Antes: classe anêmica e vulnerável

```java
// ANTIPADRÃO: uso de double para dinheiro e setters abertos permitem estados inválidos
public class ContaAnemica {
    private double saldo;
    public double getSaldo() { return saldo; }
    public void setSaldo(double saldo) { this.saldo = saldo; } // Aceita saldo negativo!
}
```

### Depois: domínio rico em Java 21 com `record`, composição e encapsulamento

```java
package com.exemplo.banco.dominio;

import java.math.BigDecimal;
import java.math.RoundingMode;
import java.util.ArrayList;
import java.util.List;
import java.util.Objects;

// 1. Value Object imutável com validação no compact constructor
public record Dinheiro(BigDecimal valor, String moeda) {

    public Dinheiro {
        Objects.requireNonNull(valor, "Valor é obrigatório.");
        Objects.requireNonNull(moeda, "Moeda é obrigatória.");
        if (valor.compareTo(BigDecimal.ZERO) < 0) {
            throw new IllegalArgumentException("Valor monetário não pode ser negativo.");
        }
        valor = valor.setScale(2, RoundingMode.HALF_EVEN);
    }

    public static Dinheiro brl(String quantia) {
        return new Dinheiro(new BigDecimal(quantia), "BRL");
    }

    public Dinheiro somar(Dinheiro outro) {
        validarMesmaMoeda(outro);
        return new Dinheiro(this.valor.add(outro.valor), this.moeda);
    }

    public Dinheiro subtrair(Dinheiro outro) {
        validarMesmaMoeda(outro);
        return new Dinheiro(this.valor.subtract(outro.valor), this.moeda);
    }

    public boolean maiorQue(Dinheiro outro) {
        validarMesmaMoeda(outro);
        return this.valor.compareTo(outro.valor) > 0;
    }

    private void validarMesmaMoeda(Dinheiro outro) {
        if (!this.moeda.equals(outro.moeda)) {
            throw new IllegalArgumentException("Operação entre moedas distintas não permitida.");
        }
    }
}

// 2. Contrato polimórfico para regra variável (Abstração + Composição)
public interface PoliticaTarifa {
    Dinheiro calcular(Dinheiro quantia);
}

public class TarifaPercentual implements PoliticaTarifa {
    private final BigDecimal percentual;

    public TarifaPercentual(BigDecimal percentual) {
        if (percentual.compareTo(BigDecimal.ZERO) < 0) {
            throw new IllegalArgumentException("Percentual inválido.");
        }
        this.percentual = percentual;
    }

    @Override
    public Dinheiro calcular(Dinheiro quantia) {
        return new Dinheiro(quantia.valor().multiply(percentual), quantia.moeda());
    }
}

// 3. Entidade rica protegendo invariantes e fazendo cópia defensiva
public class ContaBancaria {
    private final String numero;
    private Dinheiro saldo;
    private final PoliticaTarifa politicaTarifa;
    private final List<String> historico = new ArrayList<>();

    public ContaBancaria(String numero, Dinheiro saldoInicial, PoliticaTarifa politicaTarifa) {
        this.numero = Objects.requireNonNull(numero, "Número da conta é obrigatório.");
        this.saldo = Objects.requireNonNull(saldoInicial, "Saldo inicial é obrigatório.");
        this.politicaTarifa = Objects.requireNonNull(politicaTarifa, "Política de tarifa é obrigatória.");
    }

    public void debitar(Dinheiro quantia) {
        if (quantia.valor().compareTo(BigDecimal.ZERO) == 0) {
            throw new IllegalArgumentException("Valor de débito deve ser maior que zero.");
        }
        Dinheiro tarifa = politicaTarifa.calcular(quantia);
        Dinheiro total = quantia.somar(tarifa);

        if (total.maiorQue(this.saldo)) {
            throw new IllegalStateException("Saldo insuficiente para débito + tarifa.");
        }
        this.saldo = this.saldo.subtrair(total);
        this.historico.add("DEBITO:" + total.valor());
    }

    public Dinheiro saldoAtual() {
        return saldo;
    }

    // Cópia defensiva impede que clientes modifiquem a lista interna
    public List<String> historico() {
        return List.copyOf(historico);
    }

    public String numero() {
        return numero;
    }
}
```

**Decisões arquiteturais:**
- `Dinheiro` elimina *Primitive Obsession* e erros de ponto flutuante (`double`), validando moedas e valores negativos uma única vez.
- `ContaBancaria` não expõe `setSaldo()` nem retorna a `ArrayList` mutável diretamente (`List.copyOf` preserva o encapsulamento).
- `PoliticaTarifa` é injetada por composição em vez de criar subclasses como `ContaComTarifa` e `ContaIsenta`, evitando explosão combinatória de herança.

## Segurança, Confiabilidade e Boas Práticas

- **Imutabilidade como padrão**: prefira campos `final` e `record`s; objetos imutáveis são naturalmente *thread-safe* e imunes a alterações acidentais por referência compartilhada.
- **Cópias defensivas em coleções e objetos mutáveis**: nunca retorne coleções mutáveis internas (`return this.itens;`); exponha `List.copyOf(...)` ou `Collections.unmodifiableList(...)`, e copie listas recebidas no construtor.
- **Precisão numérica**: jamais use `float` ou `double` para valores financeiros; utilize `BigDecimal` com escala e `RoundingMode` explícitos.
- **Nunca invoque métodos sobrescrevíveis no construtor**: se uma superclasse chama um método não-`final` dentro do construtor, a subclasse executará lógica antes de seus próprios atributos serem inicializados, gerando `NullPointerException` sutil.
- **Contrato de `equals` e `hashCode`**: sempre sobrescreva ambos em conjunto; violar esse contrato quebra o comportamento em [[Tabelas Hash (HashMap e HashSet)|HashMap e HashSet]].

## Testes

Objetos bem encapsulados permitem testes unitários rápidos e determinísticos com **JUnit 5** ([[TDD]]), sem frameworks externos:

```java
import org.junit.jupiter.api.Test;
import java.math.BigDecimal;
import static org.junit.jupiter.api.Assertions.*;

class ContaBancariaTest {

    @Test
    void deveDebitarValorComTarifaQuandoSaldoSuficiente() {
        PoliticaTarifa tarifaDezPorCento = new TarifaPercentual(new BigDecimal("0.10"));
        ContaBancaria conta = new ContaBancaria("001", Dinheiro.brl("200.00"), tarifaDezPorCento);

        conta.debitar(Dinheiro.brl("100.00"));

        assertEquals(Dinheiro.brl("90.00"), conta.saldoAtual());
        assertEquals(1, conta.historico().size());
    }

    @Test
    void deveRejeitarDebitoQuandoSaldoInsuficienteParaValorMaisTarifa() {
        PoliticaTarifa tarifaFixa = q -> Dinheiro.brl("5.00"); // Fake funcional via lambda
        ContaBancaria conta = new ContaBancaria("001", Dinheiro.brl("100.00"), tarifaFixa);

        assertThrows(IllegalStateException.class, () -> conta.debitar(Dinheiro.brl("98.00")));
        assertEquals(Dinheiro.brl("100.00"), conta.saldoAtual()); // Estado preservado
    }

    @Test
    void deveImpedirMutacaoExternaDoHistorico() {
        ContaBancaria conta = new ContaBancaria("001", Dinheiro.brl("50.00"), q -> Dinheiro.brl("0.00"));
        assertThrows(UnsupportedOperationException.class, () -> conta.historico().add("FRAUDE"));
    }
}
```

## Checklist

- [ ] Atributos internos marcados como `private` (e `final` sempre que possível).
- [ ] Invariantes de negócio validados nos construtores e métodos de transição de estado.
- [ ] *Setters* desnecessários removidos em favor de métodos com intenção de domínio (*Tell, Don't Ask*).
- [ ] Composição escolhida no lugar de herança profunda para reutilização de comportamento.
- [ ] Objetos de valor e DTOs modelados como `record` imutáveis.
- [ ] Coleções internas protegidas com cópias defensivas (`List.copyOf`).
- [ ] Testes unitários cobrindo invariantes válidas, cenários de borda e falhas sem corromper o estado.

## Glossário

- **Invariante de Domínio**: regra de negócio que deve permanecer verdadeira durante todo o ciclo de vida de um objeto (ex.: saldo nunca negativo).
- **Objeto de Valor (*Value Object*)**: objeto imutável definido exclusivamente por seus atributos, sem identidade própria (ex.: `Dinheiro`, `CPF`).
- **Composição**: técnica de montar objetos complexos delegando responsabilidades a colaboradores internos (*relação "tem-um"*).
- **Despacho Dinâmico (*Dynamic Dispatch*)**: resolução, em tempo de execução, de qual implementação sobrescrita de um método será executada.
- **Classe Base Frágil (*Fragile Base Class*)**: problema em que alterações internas na superclasse quebram subclasses inesperadamente.

## Conexões

- [[Interfaces e Polimorfismo em Java]] — aprofunda contratos, métodos `default`, `sealed interfaces` e despacho dinâmico.
- [[POO aplicada no Spring Boot]] — mostra como aplicar domínio rico, `record` DTOs e polimorfismo automático no Spring Boot.
- [[Princípios SOLID]] — formaliza diretrizes de design orientado a objetos (SRP, OCP, LSP, ISP, DIP).
- [[Padrões de Projeto Criacionais (Singleton, Factory, Builder)]] — padrões para encapsular a instanciação segura de objetos.
- [[Padrões de Projeto Comportamentais e DAO (Strategy, Observer, DAO)]] — padrões que aplicam composição e polimorfismo no dia a dia.
- [[Tabelas Hash (HashMap e HashSet)]] — demonstra a importância prática do contrato `equals`/`hashCode` na JVM.
- [[TDD]] — testes unitários rápidos que validam invariantes e orientam o design orientado a objetos.

## Referências

- **Bloch, Joshua.** *Effective Java* (3rd ed.). Addison-Wesley, 2018.
- **Evans, Eric.** *Domain-Driven Design: Tackling Complexity in the Heart of Software*. Addison-Wesley, 2003.
- **Fowler, Martin.** *Anemic Domain Model* — https://martinfowler.com/bliki/AnemicDomainModel.html
- **Oracle.** *Java Language Updates — Records and Sealed Classes* — https://docs.oracle.com/en/java/javase/21/language/
