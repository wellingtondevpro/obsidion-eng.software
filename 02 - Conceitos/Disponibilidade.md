---
tags:
  - seguranca-da-informacao
  - triade-cid
tipo: conceito
---

# Disponibilidade

**Disponibilidade** é a garantia de que sistemas, serviços e informações estejam acessíveis e utilizáveis no momento em que usuários autorizados precisarem deles.

Parte de: [[Segurança da Informação (MOC)]]

## Principais ameaças
- **Ataques de Negação de Serviço (DoS / DDoS):** sobrecarga proposital para derrubar o sistema.
- **Falhas de infraestrutura:** queda de energia, disco corrompido, falha de rede.
- **Ponto único de falha (SPOF):** quando um único componente derruba toda a aplicação.

## Mecanismos de proteção na Engenharia de Software
- **Redundância e alta disponibilidade:** múltiplas instâncias e réplicas de banco de dados.
- **Balanceamento de carga (*Load Balancing*):** distribuição de tráfego entre servidores.
- **Backups testados e planos de recuperação (*Disaster Recovery*):** RTO e RPO definidos.
- **Rate limiting e WAF:** contenção de tráfego abusivo.

## Conexões com outros pilares
- Um sistema indisponível muitas vezes reflete baixa [[Confiabilidade]] de arquitetura.
- Durante uma restauração de backup para recuperar a [[Disponibilidade]], é essencial validar a [[Integridade]] dos dados restaurados e manter a [[Confidencialidade]] das cópias.
