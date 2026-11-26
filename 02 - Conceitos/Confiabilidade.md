---
tags:
  - engenharia-de-software
  - qualidade-de-software
  - seguranca-da-informacao
tipo: conceito
---

# Confiabilidade

Na Engenharia de Software, **Confiabilidade (*Reliability*)** é a capacidade de um sistema executar suas funções corretamente, de forma previsível e sem falhas, durante um período de tempo e sob condições especificadas.

Parte de: [[Segurança da Informação (MOC)]]

## Como se diferencia da Confidencialidade
- **[[Confidencialidade]]:** foco em **sigilo** (quem pode ver o quê).
- **[[Confiabilidade]]:** foco em **estabilidade e comportamento correto** (o sistema não cai e não falha).

## Métricas e práticas comuns
- **MTBF (*Mean Time Between Failures*):** tempo médio entre falhas.
- **MTTR (*Mean Time To Recovery*):** tempo médio para recuperar após uma falha.
- **Tolerância a falhas, testes automatizados e observabilidade** (logs, métricas, alertas).

## Conexões com a Tríade CID
- Uma alta **Confiabilidade** sustenta diretamente a [[Disponibilidade]] do serviço.
- Também exige [[Integridade]] dos dados e do estado interno para que o sistema responda sempre de forma correta.
