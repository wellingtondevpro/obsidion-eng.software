---
title: "Testes e Qualidade de Software (MOC)"
tags:
  - testes-de-software
  - qualidade-de-software
  - tdd
  - bdd
  - engenharia-de-software
  - moc
tipo: mapa-de-conteudo
---

# Testes e Qualidade de Software

A área de **Testes e Qualidade de Software** reúne práticas de verificação, validação e design orientado a testes que garantem que o código cumpra as regras de negócio, evolua sem regressões e opere com alta [[Confiabilidade]] em produção. Abordagens complementares como [[TDD]] e [[BDD]] conectam o design técnico do código ao comportamento esperado pelo negócio.

> [!info] Complementaridade entre TDD e BDD
> - [[TDD]] (*Test-Driven Development*) foca em **como o código é projetado e verificado** (ciclo *Red-Green-Refactor* e feedback rápido em unidade).
> - [[BDD]] (*Behavior-Driven Development*) foca em **o que o sistema deve entregar** (especificação executável em linguagem ubíqua com *Dado / Quando / Então*).

## Visão visual das conexões

```mermaid
graph TD
    TQS["Testes e Qualidade de Software"] --> TDD["TDD (Design e Unidade)"]
    TQS --> BDD["BDD (Comportamento e Negócio)"]
    TQS --> LSS["Lean Six Sigma (Controle Estatístico)"]
    BDD -->|"Especifica cenários que guiam"| TDD
    LSS -->|"Reduz variabilidade de defeitos"| R["Confiabilidade (Reliability)"]
    XP["Extreme Programming (XP)"] -->|"Adota como disciplina"| TDD
    SOLID["Princípios SOLID"] -->|"Facilita test doubles em"| TDD
    DI["Injeção de Dependências no Spring"] -->|"Permite testes rápidos sem container"| TDD
    TDD -->|"Eleva"| R
    BDD -->|"Garante valor e reduz falhas"| R
```

## Trilha de estudo sugerida

1. Comece por [[TDD]] para dominar o ciclo *Red-Green-Refactor*, pirâmide de testes e design orientado a testabilidade.
2. Avance para [[BDD]] para aprender a especificar requisitos executáveis com Gherkin (*Dado / Quando / Então*) e evitar testes frágeis.
3. Conecte com [[Princípios SOLID]], [[Injeção de Dependências no Spring]] e [[Extreme Programming (XP)]] para entender como arquitetura limpa viabiliza testes rápidos.
4. Explore qualidade orientada a dados e redução de defeitos em processos com [[Lean Six Sigma]].
5. Consolide o impacto em produção estudando [[Confiabilidade]].

## Notas conectadas

- [[TDD]] — desenvolvimento guiado por testes, ciclo *Red-Green-Refactor*, pirâmide de testes, *test doubles* e exemplo completo em Java/JUnit 5.
- [[BDD]] — desenvolvimento guiado por comportamento, sintaxe Gherkin (*Dado / Quando / Então*), Cucumber com Java e colaboração entre negócio, QA e dev.
- [[Lean Six Sigma]] — ciclo DMAIC/DMADV, DPMO, escala Sigma, cartas de controle e *Poka-Yoke* aplicados à qualidade de software e SRE.
- [[Confiabilidade]] — atributo de qualidade fortalecido por suítes automatizadas, observabilidade e tolerância a falhas.
- [[Extreme Programming (XP)]] — metodologia ágil que institucionalizou o TDD, a refatoração contínua e a integração contínua.
- [[Princípios SOLID]] — baixo acoplamento e inversão de dependência (DIP) que tornam classes fáceis de isolar em testes.
- [[Injeção de Dependências no Spring]] — injeção por construtor que permite testar serviços em Java puro sem inicializar o contexto Spring.
