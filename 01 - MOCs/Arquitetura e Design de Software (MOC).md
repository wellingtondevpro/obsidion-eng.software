---
title: "Arquitetura e Design de Software (MOC)"
tags:
  - arquitetura-de-software
  - design-patterns
  - solid
  - poo
  - java
  - engenharia-de-software
  - moc
tipo: mapa-de-conteudo
---

# Arquitetura e Design de Software

A **Arquitetura e Design de Software** reúne fundamentos de orientação a objetos, princípios de design, padrões clássicos e estratégias de modularização para construir sistemas Java/Spring flexíveis, testáveis e sustentáveis no longo prazo — conectando [[Programação Orientada a Objetos (POO) em Java]], [[Interfaces e Polimorfismo em Java]], [[Princípios SOLID]], padrões de projeto e [[Organização de Pacotes (By Layer vs By Feature)]].

> [!info] Pilares deste mapa
> - [[Programação Orientada a Objetos (POO) em Java]] e [[Interfaces e Polimorfismo em Java]] — base conceitual (encapsulamento, composição sobre herança, contratos).
> - [[POO aplicada no Spring Boot]] — tradução prática de POO em entidades ricas, `record` DTOs e polimorfismo de beans.
> - [[Princípios SOLID]] — cinco diretrizes (SRP, OCP, LSP, ISP, DIP) para controlar acoplamento e coesão.
> - [[Padrões de Projeto Criacionais (Singleton, Factory, Builder)]] e [[Padrões de Projeto Comportamentais e DAO (Strategy, Observer, DAO)]] — soluções recorrentes para problemas de instanciação, comportamento e persistência.
> - [[Organização de Pacotes (By Layer vs By Feature)]] — fronteiras modulares, visibilidade *package-private* e evolução de código.

## Visão visual das conexões

```mermaid
graph TD
    ARQ["Arquitetura e Design de Software"] --> POO["POO em Java"]
    POO --> INT["Interfaces e Polimorfismo em Java"]
    POO --> POOSB["POO aplicada no Spring Boot"]
    ARQ --> SOLID["Princípios SOLID"]
    ARQ --> PATC["Padrões Criacionais (Singleton, Factory, Builder)"]
    ARQ --> PATB["Strategy, Observer e DAO"]
    ARQ --> PKG["Organização de Pacotes (By Layer vs By Feature)"]
    INT -->|"Viabiliza contratos"| SOLID
    SOLID -->|"DIP fundamenta"| DI["Injeção de Dependências no Spring"]
    DI -->|"Contrasta com"| SL["Service Locator"]
    PATB -->|"Observer inspira"| EVT["Eventos e Listeners no Spring"]
    PATB -->|"DAO abstrai"| JDBC["JDBC"]
    SOLID -->|"Facilita doubles em"| TDD["TDD"]
    ARQ -->|"Integração por eventos"| WH["Webhook"]
```

## Trilha de estudo sugerida

1. Consolide a base em [[Programação Orientada a Objetos (POO) em Java]] e [[Interfaces e Polimorfismo em Java]].
2. Estude [[Princípios SOLID]] e veja como o DIP se concretiza em [[Injeção de Dependências no Spring]] (em contraste com [[Service Locator]]).
3. Domine os padrões essenciais em [[Padrões de Projeto Criacionais (Singleton, Factory, Builder)]] e [[Padrões de Projeto Comportamentais e DAO (Strategy, Observer, DAO)]].
4. Aplique tudo em projetos reais com [[POO aplicada no Spring Boot]] e [[Organização de Pacotes (By Layer vs By Feature)]].

## Notas conectadas

- [[Programação Orientada a Objetos (POO) em Java]] — os 4 pilares da POO, composição sobre herança, imutabilidade e encapsulamento real em Java.
- [[Interfaces e Polimorfismo em Java]] — contratos, polimorfismo em tempo de execução, *default methods*, `sealed interfaces` e baixo acoplamento.
- [[POO aplicada no Spring Boot]] — modelo rico vs. anêmico, polimorfismo com `Map<String, Interface>` / `List<Interface>` e proteção de entidades JPA com DTOs.
- [[Princípios SOLID]] — SRP, OCP, LSP, ISP e DIP com refatorações reais em Java e prevenção de *over-engineering*.
- [[Padrões de Projeto Criacionais (Singleton, Factory, Builder)]] — Singleton (vs. bean Spring e `@Entity`), Factory Method e Builder fluente em Java.
- [[Padrões de Projeto Comportamentais e DAO (Strategy, Observer, DAO)]] — Strategy, Observer e Data Access Object com exemplos práticos e trade-offs.
- [[Organização de Pacotes (By Layer vs By Feature)]] — comparação arquitetural entre *Package by Layer* e *Package by Feature*, coesão modular e `ArchUnit`.
- [[Injeção de Dependências no Spring]] — aplicação prática do **DIP** (D do SOLID) no container do Spring Boot.
- [[Service Locator]] — padrão de resolução de dependências comparado à Injeção de Dependências.
- [[Webhook]] — arquitetura orientada a eventos entre sistemas HTTP com separação Controller → UseCase → Worker.
- [[Workers Assíncronos]] — desacoplamento temporal entre requisições HTTP e processamento pesado em background.
- [[TDD]] — beneficiado diretamente por interfaces, DIP e design de baixo acoplamento.
