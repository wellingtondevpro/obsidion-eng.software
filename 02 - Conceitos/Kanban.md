---
tags:
  - kanban
  - otimizacao-de-processos
  - metodologias-ageis
  - engenharia-de-software
tipo: conceito
status: em-estudo
criado: 2026-11-27
---

# Kanban

**Kanban** é um método de gestão e otimização de fluxo de trabalho que torna o trabalho visível em um quadro, limita a quantidade de tarefas simultâneas (*WIP — Work in Progress*) e usa métricas de fluxo para identificar gargalos e melhorar a previsibilidade das entregas.

Parte de: [[Agilidade e Otimização de Processos (MOC)]]

## Como funciona / Pontos-chave

Práticas fundamentais do Kanban:
1. **Visualizar o fluxo**: mapear as etapas reais do trabalho (ex.: `Backlog` → `Em Desenvolvimento` → `Code Review` → `Testes` → `Concluído`).
2. **Limitar o WIP (*Work in Progress*)**: definir um teto de itens por coluna para evitar sobrecarga e troca constante de contexto (*context switching*).
3. **Gerenciar o fluxo**: observar onde os cartões acumulam (gargalos) e agir para destravá-los — *"pare de começar e comece a terminar"*.
4. **Políticas explícitas**: deixar claro o critério para um item avançar de coluna (ex.: "só vai para `Testes` após aprovação no *code review*").
5. **Métricas essenciais**:
   - **Lead Time**: tempo total desde o pedido até a entrega em produção.
   - **Cycle Time**: tempo desde o início efetivo do desenvolvimento até a conclusão.
   - **Throughput**: quantidade de itens entregues por período.

> [!tip] Lei de Little na prática
> $\text{Lead Time médio} = \frac{\text{WIP}}{\text{Throughput}}$. Reduzir o WIP é a forma mais direta de acelerar entregas sem precisar trabalhar mais horas.

## Exemplo prático na Engenharia de Software

Um time de backend percebe que o *Lead Time* de suas tarefas subiu para 12 dias, mesmo com todos ocupados. Ao olhar o quadro Kanban:

```text
| Backlog | Em Dev (WIP 3) | Code Review (WIP 2) | Em Teste (WIP 2) | Concluído |
|---------|----------------|---------------------|------------------|-----------|
| 15      | 3/3            | 6/2 ⚠️ GARGALO      | 1/2              | ...       |
```

- A coluna `Code Review` estourou o limite de WIP (6 PRs parados).
- **Ação de otimização**: os desenvolvedores param de puxar novas tarefas do `Backlog` e priorizam revisar os PRs parados.
- **Resultado**: os PRs fluem para `Em Teste`, o *Cycle Time* cai e a equipe entrega mais rápido.

## Conexões

- [[Lean Software Development]] — o Kanban nasceu no Sistema Toyota de Produção e aplica diretamente a ideia de fluxo contínuo e redução de estoque (trabalho parado).
- [[Metodologias Ágeis]] — alternativa ou complemento ao Scrum para times que lidam com demandas contínuas (ex.: sustentação, SRE, plataforma).
- [[Extreme Programming (XP)]] — práticas como integração contínua reduzem o tamanho dos PRs, destravando o fluxo no quadro Kanban.
