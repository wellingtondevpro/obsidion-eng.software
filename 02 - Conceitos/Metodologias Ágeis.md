---
tags:
  - metodologias-ageis
  - otimizacao-de-processos
  - engenharia-de-software
tipo: conceito
status: em-estudo
criado: 2026-11-27
---

# Metodologias Ágeis

**Metodologias Ágeis** são abordagens de desenvolvimento baseadas no *Manifesto Ágil* (2001) que priorizam entregas incrementais, colaboração contínua com quem usa o produto e adaptação rápida a mudanças, em vez de planos rígidos e longos ciclos sem validação.

Parte de: [[Agilidade e Otimização de Processos (MOC)]]

## Como funciona / Pontos-chave

Os quatro valores centrais do Manifesto Ágil:
- **Indivíduos e interações** mais que processos e ferramentas.
- **Software em funcionamento** mais que documentação abrangente.
- **Colaboração com o cliente** mais que negociação de contratos.
- **Responder a mudanças** mais que seguir um plano.

Na prática, frameworks e métodos ágeis (como Scrum, [[Kanban]] e [[Extreme Programming (XP)]]) operam com:
- **Ciclos curtos de feedback**: validar hipóteses em dias ou semanas, não meses.
- **Fatiamento vertical**: entregar pequenas fatias funcionais de ponta a ponta (UI + API + banco) em vez de camadas isoladas.
- **Melhoria contínua**: retrospectivas frequentes para ajustar o processo da equipe.

## Exemplo prático na Engenharia de Software

Em vez de passar 4 meses construindo um sistema de pagamentos completo antes de mostrar ao usuário:
1. **Iteração 1**: entrega pagamento via PIX com confirmação simples em produção para um grupo piloto.
2. **Feedback**: descobre que usuários abandonam a tela por falta de botão "copiar código PIX".
3. **Iteração 2**: corrige a UX do PIX e adiciona cartão de crédito.

O time evita construir funcionalidades desnecessárias e corrige o rumo cedo.

## Conexões

- [[Lean Software Development]] — compartilha o foco em entregar valor rápido e reduzir desperdício.
- [[Kanban]] — método ágil focado em fluxo contínuo e visibilidade sem exigir iterações fixas (*sprints*).
- [[Extreme Programming (XP)]] — traz a disciplina técnica necessária para que entregas rápidas não virem dívida técnica.
