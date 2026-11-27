---
title: "Agilidade e Otimização de Processos (MOC)"
tags:
  - metodologias-ageis
  - otimizacao-de-processos
  - lean
  - kanban
  - xp
  - engenharia-de-software
  - moc
tipo: mapa-de-conteudo
---

# Agilidade e Otimização de Processos

A **Agilidade e Otimização de Processos** na Engenharia de Software busca entregar valor contínuo, reduzir desperdícios, encurtar ciclos de feedback e aumentar a previsibilidade do fluxo de trabalho. Enquanto o [[Lean Software Development|Lean]] fornece os princípios para eliminar desperdícios sistêmicos, abordagens como [[Metodologias Ágeis]], [[Kanban]] e [[Extreme Programming (XP)|XP]] traduzem esses princípios em práticas de gestão de fluxo e excelência técnica.

> [!info] Como essas abordagens se complementam
> - [[Metodologias Ágeis]] — mentalidade, valores e princípios do Manifesto Ágil para lidar com incerteza e entregas iterativas.
> - [[Lean Software Development]] — foco em eliminar os 7 desperdícios e otimizar o fluxo de valor (*value stream*) de ponta a ponta.
> - [[Lean Six Sigma]] — combinação do fluxo enxuto (Lean) com controle estatístico de variabilidade e defeitos (DMAIC / 3,4 DPMO).
> - [[Kanban]] — gestão visual do fluxo de trabalho, limite de *WIP*, Lei de Little e métricas de fluxo (*Lead Time*, *Cycle Time*, *Throughput*).
> - [[Extreme Programming (XP)]] — disciplina técnica rigorosa ([[TDD]], *pair programming*, integração contínua e refatoração) para sustentar velocidade com qualidade.

## Visão visual das conexões

```mermaid
graph TD
    AOP["Agilidade e Otimização de Processos"] --> MA["Metodologias Ágeis"]
    AOP --> LEAN["Lean Software Development"]
    AOP --> LSS["Lean Six Sigma (DMAIC / DPMO)"]
    AOP --> KB["Kanban"]
    AOP --> XP["Extreme Programming (XP)"]
    LEAN -->|"Inspira fluxo puxado"| KB
    LEAN -->|"Fundamenta valores"| MA
    LEAN -->|"Une fluxo à estatística em"| LSS
    XP -->|"Prática central"| TDD["TDD"]
    MA -->|"Alinhamento de negócio"| BDD["BDD"]
    LSS -->|"Reduz variabilidade e eleva"| CONF["Confiabilidade"]
    TDD -->|"Eleva"| CONF
```

## Trilha de estudo sugerida

1. Comece por [[Metodologias Ágeis]] para compreender os valores, princípios e trade-offs frente ao modelo em cascata.
2. Avance para [[Lean Software Development]] para aprender a enxergar gargalos e desperdícios no ciclo de entrega.
3. Aprofunde no controle estatístico de processos e qualidade orientada a dados em [[Lean Six Sigma]].
4. Estude [[Kanban]] para dominar métricas de fluxo (*Lead Time*, *Cycle Time*, *Throughput*) e limite de *WIP*.
5. Feche com [[Extreme Programming (XP)]], [[TDD]] e [[BDD]] para conectar agilidade de processo à excelência de engenharia.

## Notas conectadas

- [[Metodologias Ágeis]] — Manifesto Ágil, entregas incrementais, feedback curto, Scrum vs. fluxo contínuo e armadilhas do *Cargo Cult Agile*.
- [[Lean Software Development]] — os 7 princípios do Lean aplicados ao software, os 7 desperdícios e mapeamento de fluxo de valor.
- [[Lean Six Sigma]] — sinergia Lean + Six Sigma, ciclo DMAIC/DMADV, DPMO, escala Sigma, cartas de controle e aplicação prática em TI/SRE.
- [[Kanban]] — visualização do fluxo, limite de *Work in Progress* (WIP), Lei de Little e diagnóstico de gargalos.
- [[Extreme Programming (XP)]] — valores, ciclos de feedback e práticas técnicas ([[TDD]], *pair programming*, CI e refatoração contínua).
- [[TDD]] — prática técnica central do XP para manter design limpo e seguro em ciclos curtos.
- [[BDD]] — alinhamento entre negócio, QA e desenvolvimento por meio de cenários executáveis.
- [[Confiabilidade]] — qualidade sustentável que impede que a velocidade de entrega degrade o sistema em produção.
