---
tags:
  - metodologias-ageis
  - otimizacao-de-processos
  - engenharia-de-software
  - moc
tipo: mapa-de-conteudo
---

# Agilidade e Otimização de Processos

A **Agilidade e Otimização de Processos** na Engenharia de Software busca entregar valor contínuo, reduzir desperdícios, encurtar ciclos de feedback e melhorar a previsibilidade do fluxo de trabalho. Enquanto o [[Lean Software Development|Lean]] fornece os princípios para eliminar desperdícios, abordagens como [[Metodologias Ágeis]], [[Kanban]] e [[Extreme Programming (XP)|XP]] traduzem esses princípios em práticas de gestão de fluxo e engenharia.

> [!info] Como essas abordagens se complementam
> - [[Metodologias Ágeis]] — mentalidade e valores para lidar com incerteza e entregas iterativas.
> - [[Lean Software Development]] — foco em eliminar desperdícios e otimizar o todo (*value stream*).
> - [[Kanban]] — gestão visual do fluxo de trabalho, limite de WIP e melhoria contínua.
> - [[Extreme Programming (XP)]] — práticas técnicas rigorosas (como [[TDD]] e programação em par) para sustentar entregas rápidas com qualidade.

## Visão visual das conexões

```mermaid
graph TD
    AOP["Agilidade e Otimização de Processos"] --> MA["Metodologias Ágeis"]
    AOP --> LEAN["Lean Software Development"]
    AOP --> KB["Kanban"]
    AOP --> XP["Extreme Programming (XP)"]
    LEAN -->|Inspira| KB
    LEAN -->|Inspira| MA
    XP -->|Usa| TDD["TDD"]
    TDD --> CONF["Confiabilidade"]
```

## Notas conectadas

- [[Metodologias Ágeis]] — Manifesto Ágil, entregas incrementais, feedback curto e adaptação a mudanças.
- [[Lean Software Development]] — os 7 princípios do Lean aplicados ao software e eliminação dos 7 desperdícios.
- [[Kanban]] — visualização de fluxo, limite de *Work in Progress* (WIP), *lead time* e *cycle time*.
- [[Extreme Programming (XP)]] — valores e práticas técnicas ([[TDD]], *pair programming*, integração contínua e refatoração).
- [[TDD]] — prática central do XP para manter o design limpo e seguro em ciclos curtos.
