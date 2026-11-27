---
tags:
  - testes-de-software
  - qualidade-de-software
  - engenharia-de-software
  - moc
tipo: mapa-de-conteudo
---

# Testes e Qualidade de Software

A área de **Testes e Qualidade de Software** reúne práticas que garantem que o código funcione conforme o esperado, evolua com segurança e entregue valor real ao negócio. Abordagens guiadas por testes e comportamento — como [[TDD]] e [[BDD]] — fortalecem diretamente a [[Confiabilidade]] dos sistemas.

> [!info] Complementaridade entre TDD e BDD
> - [[TDD]] (*Test-Driven Development*) foca em **como o código é construído** (design, unidade e ciclo *Red-Green-Refactor*).
> - [[BDD]] (*Behavior-Driven Development*) foca em **o que o sistema deve fazer** (comportamento esperado em linguagem de negócio, usando *Dado / Quando / Então*).

## Visão visual das conexões

```mermaid
graph TD
    TQS["Testes e Qualidade de Software"] --> TDD["TDD (Design e Unidade)"]
    TQS --> BDD["BDD (Comportamento e Negócio)"]
    BDD -->|Especifica cenários que guiam| TDD
    TDD --> R["Confiabilidade (Reliability)"]
    BDD --> R
```

## Notas conectadas

- [[TDD]] — desenvolvimento guiado por testes, ciclo *Red-Green-Refactor* e exemplo prático passo a passo.
- [[BDD]] — desenvolvimento guiado por comportamento, sintaxe Gherkin (*Dado / Quando / Então*) e alinhamento entre negócio, QA e dev.
- [[Confiabilidade]] — atributo de qualidade fortalecido por suítes de testes automatizados e especificações claras.
