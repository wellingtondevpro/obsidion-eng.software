---
title: "Segurança da Informação (MOC)"
tags:
  - seguranca-da-informacao
  - triade-cid
  - engenharia-de-software
  - moc
tipo: mapa-de-conteudo
---

# Segurança da Informação

A **Segurança da Informação** protege dados, credenciais e sistemas contra acesso não autorizado, adulteração e indisponibilidade. Na prática, ela se apoia na **Tríade CID** (*CIA Triad* — [[Confidencialidade]], [[Integridade]] e [[Disponibilidade]]) e dialoga diretamente com atributos de qualidade de software como a [[Confiabilidade]].

> [!info] Os três pilares clássicos (Tríade CID) e sua relação com Confiabilidade
> - [[Confidencialidade]] — garantir que apenas identidades autorizadas acessem a informação.
> - [[Integridade]] — garantir que dados e código não sejam alterados ou corrompidos sem autorização.
> - [[Disponibilidade]] — garantir que sistemas e dados permaneçam acessíveis dentro do SLA esperado.
> - [[Confiabilidade]] — atributo de qualidade (*reliability*) que garante funcionamento consistente e previsível sem falhas silenciosas.

## Visão visual das conexões

```mermaid
graph TD
    SI["Segurança da Informação"] --> C["Confidencialidade (Sigilo)"]
    SI --> I["Integridade (Exatidão)"]
    SI --> D["Disponibilidade (Acesso)"]
    D -->|"Complementa"| R["Confiabilidade (Reliability)"]
    I -->|"Sustenta"| R
    I -->|"HMAC-SHA256 em"| WH["Webhook"]
    C -->|"Hardening e TLS em"| VPS["Configuração de VPS"]
    I -->|"PreparedStatement em"| JDBC["JDBC"]
    C -->|"LGPD e PII em"| DADOS["Dados Estruturados vs Não Estruturados"]
```

## Trilha de estudo sugerida

1. Estude os três pilares da Tríade CID em sequência: [[Confidencialidade]], [[Integridade]] e [[Disponibilidade]].
2. Esclareça definitivamente a diferença entre sigilo e estabilidade em [[Confiabilidade]].
3. Veja a aplicação prática em produção nas notas transversais: [[Webhook]] (HMAC/Replay), [[JDBC]] (SQL Injection), [[Configuração de VPS]] (SSH/TLS/UFW) e [[Dados Estruturados vs Não Estruturados]] (LGPD).

## Notas conectadas

- [[Confidencialidade]] — criptografia em trânsito/repouso, BCrypt/Argon2, autenticação, RBAC/ABAC e gestão segura de segredos.
- [[Integridade]] — hashes criptográficos (SHA-256), assinaturas digitais, HMAC, controle de alterações e consistência de dados.
- [[Disponibilidade]] — SLAs, redundância, *Circuit Breaker*, *rate limiting*, proteção contra DDoS, backups e *disaster recovery*.
- [[Confiabilidade]] — distinção entre *Confidencialidade* (sigilo) e *Confiabilidade* (*reliability*), MTBF/MTTR, idempotência e tolerância a falhas.
- [[Webhook]] — validação HMAC-SHA256 em tempo constante, proteção contra *replay attacks* e HTTPS obrigatório.
- [[Configuração de VPS]] — *hardening* Linux, autenticação SSH por chave, firewall e certificados TLS.
- [[JDBC]] — prevenção de *SQL Injection* via consultas parametrizadas (`PreparedStatement`).
- [[Dados Estruturados vs Não Estruturados]] — governança, classificação de dados sensíveis e conformidade com LGPD/GDPR.

> [!tip] Dica de navegação no Obsidian
> Pressione `Ctrl + G` para abrir a **Visualização em Grafo** e observar como a Segurança da Informação se conecta horizontalmente a Spring Boot, Banco de Dados e Infraestrutura.
