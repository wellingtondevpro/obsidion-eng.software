---
title: "Kanban"
aliases:
  - "Método Kanban"
  - "Fluxo Contínuo"
  - "Sistema Puxado"
  - "Limites de WIP"
  - "Kanban Method"
tags:
  - kanban
  - otimizacao-de-processos
  - metodologias-ageis
  - lean
  - engenharia-de-software
tipo: conceito
status: em-estudo
criado: 2026-11-27
---

# Kanban

> [!abstract] Resumo
> **Kanban** é um método evolucionário de gestão de fluxo baseado em **sistemas puxados** (*pull systems*) que torna o trabalho visível em um quadro, limita o trabalho em progresso (*WIP*) e utiliza métricas estatísticas de fluxo para eliminar gargalos, reduzir o tempo de entrega e aumentar a previsibilidade.

Parte de: [[Agilidade e Otimização de Processos (MOC)]]

## Objetivos de aprendizagem

Ao estudar este material, você deverá ser capaz de:
- Explicar as 6 práticas centrais do Método Kanban e o funcionamento de um sistema puxado.
- Diferenciar e calcular **Lead Time**, **Cycle Time**, **WIP** e **Throughput**.
- Aplicar a **Lei de Little** e seus pressupostos para diagnosticar e destravar gargalos.
- Definir **políticas explícitas** e **Classes de Serviço** para equilibrar urgências e dívida técnica.
- Utilizar métricas percentílicas (p85) e experimentos de fluxo para previsibilidade sem estimativas frágeis.

## Conceito e Funcionamento

### Fundamento teórico: sistema empurrado vs. sistema puxado
Em um sistema empurrado (*push*), novas tarefas são jogadas para o time independentemente da capacidade de absorção, criando filas invisíveis, alternância constante de contexto e prazos imprevisíveis. Adaptado ao trabalho do conhecimento por David J. Anderson, o **Kanban** implementa um **sistema puxado (*pull*)**: um novo item só entra em uma etapa quando a etapa seguinte libera uma vaga abaixo do limite de **WIP (*Work in Progress*)**.

### As 6 Práticas Gerais do Kanban
1. **Visualizar o fluxo**: refletir as etapas reais do processo (incluindo filas explícitas de espera, como *Pronto para Review*).
2. **Limitar o WIP**: estabelecer teto máximo de itens simultâneos por coluna — força o lema *"pare de começar e comece a terminar"*.
3. **Gerenciar o fluxo**: monitorar bloqueios, idade dos cartões (*Work Item Age*) e suavizar a passagem entre etapas.
4. **Tornar as políticas explícitas**: definir critérios claros de entrada e saída entre colunas (*Pull Criteria*).
5. **Implementar ciclos de feedback**: reuniões curtas focadas nos itens bloqueados/envelhecidos (olhando o quadro **da direita para a esquerda**, priorizando o que está mais perto de ir para produção).
6. **Melhorar colaborativamente**: evoluir o processo com base em dados reais de fluxo.

### Fluxo puxado e limites de WIP

```mermaid
flowchart LR
    B["Backlog Priorizado"] -. "Puxa quando há vaga" .-> D["Em Dev (WIP: 3)"]
    D --> R["Code Review (WIP: 2)"]
    R --> T["Validação e CI (WIP: 2)"]
    T --> C["Produção (Concluído)"]
    R -. "Coluna cheia: time faz swarming" .-> D
```

### Métricas de Fluxo e Lei de Little
- **WIP (*Work in Progress*)**: quantidade de itens iniciados e ainda não concluídos.
- **Throughput (Vazão)**: número de itens concluídos por unidade de tempo (ex.: itens/semana).
- **Cycle Time**: tempo decorrido desde o início do trabalho efetivo até a conclusão.
- **Lead Time**: tempo total desde a solicitação do cliente no backlog até a entrega em produção.
- **Work Item Age**: tempo que um item **ainda aberto** já permanece no fluxo (principal indicador preventivo).

$$\text{Cycle Time médio} = \frac{\text{WIP médio}}{\text{Throughput médio}}$$

> [!tip] Lei de Little na prática e seus pressupostos
> A Lei de Little é válida quando o sistema está em equilíbrio aproximado (taxa média de entrada ≈ taxa média de saída), as unidades de tempo são consistentes e itens não ficam abandonados indefinidamente. Reduzir o **WIP** pela metade — mantendo o *Throughput* — reduz o **Cycle Time** pela metade sem exigir horas extras.

### Classes de Serviço

| Classe de Serviço | Perfil de Custo de Atraso | Regra de Fluxo | Limite Sugerido | Risco de Uso Indevido |
| :--- | :--- | :--- | :--- | :--- |
| **Acelerada (*Expedite*)** | Imediato e severo (ex.: incidente crítico) | Fura fila; time para para resolver | Máx. 1 item por vez | Se tudo virar *Expedite*, o sistema colapsa |
| **Data Fixa** | Alto após uma data legal/contratual | Entra na data planejada via p85 | Conforme capacidade | Iniciar tarde demais e virar *Expedite* |
| **Padrão (*Standard*)** | Crescimento linear (maioria das features) | Ordem FIFO após priorização | ~70% da capacidade | Ficar faminta se houver muitas urgências |
| **Intangível** | Longo prazo (dívida técnica, upgrade Java) | Reserva de capacidade dedicada | 15%–20% da capacidade | Ser adiada até causar falhas graves |

> [!warning] Visão de Mentor — Kanban não é apenas "um quadro com colunas"
> Usar Jira ou Trello com colunas *To Do / Doing / Done* **sem limitar o WIP** e **sem medir Cycle Time** é apenas gestão visual passiva. O poder real do Kanban surge quando uma coluna atinge o teto de WIP e obriga o time a fazer *swarming* (colaborar para desobstruir o gargalo) em vez de puxar mais tarefas.

## Exemplo prático na Engenharia de Software

Considere um time backend de 5 engenheiros **Java + Spring Boot** enfrentando lentidão nas entregas.

### Diagnóstico inicial (Sem limite de WIP)

```text
| Backlog | Em Dev (sem WIP) | Code Review (sem WIP) | Validação/CI | Concluído/sem |
|---------|------------------|-----------------------|--------------|---------------|
| 22      | 8 itens          | 6 PRs parados ⚠️      | 1 item       | 5 itens/sem   |
```

- **WIP médio total**: $8 + 6 + 1 = 15$ itens simultâneos.
- **Throughput médio**: $5$ itens/semana.
- **Cycle Time médio pela Lei de Little**: $\frac{15}{5} = \mathbf{3{,}0\text{ semanas}}$ (15 dias úteis).
- **Causa raiz**: desenvolvedores abriam novas tarefas enquanto aguardavam revisão, acumulando PRs grandes com conflitos de *merge* em `Code Review`.

### Intervenção Kanban (Limites de WIP + Políticas Explícitas)
1. **Limites de WIP definidos**: `Em Dev (3)` | `Code Review (2)` | `Validação/CI (1)` → **WIP total máximo = 6**.
2. **Políticas explícitas (*Pull Criteria*) para mover para `Code Review`**:
   - PR com no máximo 300 linhas alteradas.
   - Pipeline de CI verde (testes unitários e de integração passando).
   - Descrição objetiva com evidência de teste.
3. **Regra de *Swarming***: quando `Code Review` atinge `2/2`, ninguém inicia um cartão novo do `Backlog`; o time prioriza revisar e aprovar os PRs abertos.
4. **Resultado após 4 semanas**:
   - **WIP médio**: cai de 15 para **6 itens**.
   - **Throughput**: sobe de 5 para **6 itens/semana** (menos *context switching* e menos conflitos de *merge*).
   - **Novo Cycle Time médio**: $\frac{6}{6} = \mathbf{1{,}0\text{ semana}}$ — redução de **66%** no tempo de entrega sem contratar novas pessoas.

### Diagnóstico de gargalos via CFD (*Cumulative Flow Diagram*)

| Padrão visual no CFD | Diagnóstico no Fluxo | Ação recomendada no Kanban |
| :--- | :--- | :--- |
| **Faixa de uma coluna alargando** | Chegada maior que saída (formação de fila/gargalo) | Travar entradas anteriores e fazer *swarming* na coluna |
| **Linha superior em degraus longos** | Lotes grandes entrando ou saindo de uma só vez | Fatiar histórias e PRs em incrementos menores |
| **Linha de `Concluído` achatada (platô)** | *Throughput* zerado por bloqueio ou ambiente parado | Escalar impedimento imediatamente na reunião diária |
| **Faixas paralelas e constantes** | Fluxo estável (condição válida para Lei de Little) | Manter cadência e usar dados para previsões probabilísticas |

### Exemplo de Política Explícita de Fluxo (Acordo de Time)

```yaml
# Políticas explícitas acordadas entre Engenharia e Produto
politicas_kanban:
  em_dev:
    wip_maximo: 3
    criterio_entrada: "História refinada, fatiada verticalmente e com critérios de aceite."
  code_review:
    wip_maximo: 2
    criterio_entrada: "PR <= 300 linhas, pipeline CI verde e testes unitários incluídos."
    sla_revisao: "Primeira revisão em até 4 horas úteis."
  validacao_ci:
    wip_maximo: 1
    criterio_saida: "Testes de integração aprovados, migração de banco validada e pronto para deploy."
```

## Segurança, Confiabilidade e Boas Práticas

### Antipadrões críticos em times de engenharia
- **Aumentar o limite de WIP quando a coluna enche**: mascara o gargalo real (geralmente PRs gigantes, ambiente instável ou dependência externa) e piora o *Cycle Time*.
- **Usar médias para prometer prazos**: tempos de desenvolvimento seguem distribuições assimétricas de cauda longa. Em vez de prometer "média de 5 dias", use o **percentil 85%** do *Cycle Time Scatterplot* (ex.: *"85% dos nossos itens são concluídos em até 8 dias"*).
- **Ignorar a classe Intangível**: sem reserva explícita para atualizações de segurança, refatoração e atualização de dependências, vulnerabilidades e falhas de [[Confiabilidade]] se acumulam até gerar incidentes *Expedite*.
- **Esconder filas no quadro**: mesclar "Esperando Review" com "Em Desenvolvimento" oculta onde o tempo realmente é perdido.

### Impacto em Confiabilidade
Limitar o WIP reduz a quantidade de mudanças simultâneas competindo pelos mesmos arquivos e ambientes, diminuindo conflitos de *merge*, facilitando revisões cuidadosas de segurança e isolando a causa raiz quando ocorre um erro em produção.

## Testes

Em Kanban, tanto o código quanto o próprio fluxo passam por validação contínua:
- **Experimentos controlados de fluxo**: altere um limite de WIP por vez, mantenha por 2 a 4 semanas e valide o efeito no **CFD (*Cumulative Flow Diagram*)** — faixas que se alargam revelam acúmulo de fila naquela coluna.
- **Previsão probabilística (Monte Carlo)**: execute simulações sobre o histórico de *Throughput* semanal para responder com confiança estatística quantos itens cabem até uma data-alvo.
- **Critérios de qualidade automatizados**: imponha nas políticas explícitas da coluna de revisão que cobertura mínima, testes automatizados ([[TDD]]) e checagens de segurança passem no CI antes do *merge*.

## Checklist

- [ ] Todas as etapas reais do fluxo (incluindo filas de espera) estão visíveis no quadro.
- [ ] Cada coluna de trabalho em andamento possui limite explícito de WIP respeitado pelo time.
- [ ] Políticas explícitas (*Pull Criteria*) definem quando um item pode avançar de etapa.
- [ ] Reuniões diárias inspecionam o quadro da direita para a esquerda priorizando bloqueios.
- [ ] *Work Item Age*, *Cycle Time* (com percentil 85%) e *Throughput* são acompanhados.
- [ ] Classes de Serviço definem limite rígido para itens *Expedite* e reserva para dívida técnica.
- [ ] Limites de WIP não são relaxados sob pressão sem análise da causa raiz do gargalo.

## Glossário

- **WIP (*Work in Progress*)**: conjunto de itens de trabalho já iniciados que ainda não chegaram ao estado concluído.
- **Cycle Time**: tempo decorrido entre o momento em que o time começa a trabalhar em um item e sua conclusão.
- **Throughput**: taxa de entrega do sistema, medida em quantidade de itens concluídos por período.
- **CFD (*Cumulative Flow Diagram*)**: gráfico de áreas empilhadas que mostra a estabilidade do fluxo, o WIP e a formação de gargalos ao longo do tempo.
- **Swarming**: prática colaborativa em que membros do time pausam novas demandas para resolver coletivamente um item bloqueado ou um gargalo.

## Conexões

- [[Lean Software Development]] — origem filosófica do sistema puxado, da eliminação de filas e da otimização do fluxo de valor.
- [[Metodologias Ágeis]] — complemento ou alternativa ao Scrum para equipes com fluxo contínuo de entregas.
- [[Extreme Programming (XP)]] — PRs pequenos, integração contínua e automação evitam gargalos crônicos na coluna de revisão.
- [[Filas (Queue e Deque)]] — o comportamento de filas e políticas FIFO ajuda a compreender o acúmulo de trabalho entre etapas.
- [[Confiabilidade]] — menor WIP e políticas explícitas de saída elevam a estabilidade das entregas em produção.
- [[TDD]] — reduz o retrabalho e os retornos de cartões da coluna de testes para desenvolvimento.

## Referências

- **Anderson, David J.** *Kanban: Successful Evolutionary Change for Your Technology Business*. Blue Hole Press.
- **Vacanti, Daniel S.** *Actionable Agile Metrics for Predictability*. ActionableAgile Press.
- **Kniberg, Henrik; Skarin, Mattias.** *Kanban and Scrum — Making the Most of Both*. InfoQ Enterprise Software Development Series.
- **Kanban University.** *The Official Guide to the Kanban Method* — https://kanban.university/kanban-guide/
