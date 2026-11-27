---
tags:
  - lean
  - otimizacao-de-processos
  - engenharia-de-software
tipo: conceito
status: em-estudo
criado: 2026-11-27
---

# Lean Software Development

**Lean Software Development** adapta os princípios da manufatura enxuta (Sistema Toyota de Produção) para a Engenharia de Software, com foco em **maximizar o valor entregue ao cliente** e **eliminar desperdícios** em todo o fluxo de desenvolvimento.

Parte de: [[Agilidade e Otimização de Processos (MOC)]]

## Como funciona / Pontos-chave

Os **7 princípios do Lean** aplicados a software (Mary e Tom Poppendieck):
1. **Eliminar desperdícios**: tudo que não agrega valor ao usuário final (código não usado, retrabalho, esperas, burocracia).
2. **Amplificar o aprendizado**: usar ciclos curtos de experimentação e feedback para descobrir o que realmente funciona.
3. **Decidir o mais tarde possível**: adiar decisões irreversíveis até ter mais informação (manter opções abertas).
4. **Entregar o mais rápido possível**: fluxos pequenos chegam ao usuário rápido e geram aprendizado real.
5. **Empoderar a equipe**: quem está próximo do problema toma melhores decisões técnicas.
6. **Construir integridade**: o sistema deve fazer sentido como um todo (arquitetura coesa + qualidade desde a origem).
7. **Otimizar o todo**: evitar otimizações locais (ex.: devs codando muito rápido enquanto QA e deploy ficam travados).

> [!info] Os 7 desperdícios no desenvolvimento de software
> 1. **Trabalho parcialmente feito** (código parado em branch sem ir para produção).
> 2. **Funcionalidades extras** (código construído que ninguém usa).
> 3. **Reaprendizado** (perda de conhecimento por falta de clareza ou troca excessiva de time).
> 4. **Handoffs (passagens de bastão)** (filas entre UX → Dev → QA → Ops).
> 5. **Alternância de tarefas** (*context switching* por excesso de WIP).
> 6. **Atrasos / Espera** (esperar aprovação, ambiente ou revisão de PR).
> 7. **Defeitos** (bugs encontrados tarde custam muito mais caro para corrigir).

## Exemplo prático na Engenharia de Software

Uma equipe identifica que uma feature leva **3 semanas** para ir ao ar, embora o tempo real de programação seja de apenas **2 dias**:
- **Diagnóstico (*Value Stream Mapping*)**: 5 dias esperando revisão de arquitetura, 6 dias parada em fila de QA manual e 4 dias esperando janela de deploy mensal.
- **Otimização Lean**:
  - Automatiza testes críticos (reduzindo defeitos e fila de QA).
  - Adota *feature flags* e deploy contínuo (eliminando a espera pela janela mensal).
- **Resultado**: o *lead time* cai de 3 semanas para 3 dias, eliminando estoque de código parado (*trabalho parcialmente feito*).

## Conexões

- [[Kanban]] — operacionaliza os princípios Lean de fluxo contínuo, visualização de gargalos e limite de WIP.
- [[Metodologias Ágeis]] — compartilha o objetivo de ciclos curtos e foco no cliente.
- [[Extreme Programming (XP)]] — práticas como *YAGNI* (evitar funcionalidades extras) e [[TDD]] (reduzir defeitos) são aplicações diretas do Lean.
