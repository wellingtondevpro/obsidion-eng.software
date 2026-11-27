---
title: "Banco de Dados e Persistência (MOC)"
tags:
  - banco-de-dados
  - persistencia
  - sql
  - arquitetura-de-software
  - engenharia-de-software
  - moc
tipo: mapa-de-conteudo
---

# Banco de Dados e Persistência

A área de **Banco de Dados e Persistência** trata de como os dados são modelados, armazenados, protegidos e consultados com consistência, desempenho e escala — desde os fundamentos de [[Dados Estruturados vs Não Estruturados]] até garantias transacionais ([[Transações e ACID]], [[Níveis de Isolamento e Concorrência]]), trade-offs distribuídos ([[Teorema CAP e BASE]]) e integração com aplicações Java via [[JDBC]].

> [!info] Relacional (ACID) vs. Não Relacional (BASE)
> - **Bancos Relacionais (SQL)**: esquema rígido, foco em integridade referencial e transações [[Transações e ACID|ACID]] (tendem a **CP** no [[Teorema CAP e BASE|Teorema CAP]]).
> - **Bancos Não Relacionais (NoSQL)**: esquema flexível, escala horizontal e modelo **BASE** / consistência eventual (tendem a **AP** no [[Teorema CAP e BASE|Teorema CAP]]).

## Visão visual das conexões

```mermaid
graph TD
    BD["Banco de Dados e Persistência"] --> DADOS["Dados Estruturados vs Não Estruturados"]
    BD --> ACID["Transações e ACID"]
    ACID --> ISO["Níveis de Isolamento e Concorrência"]
    BD --> CAP["Teorema CAP e BASE"]
    CAP -->|"Contrasta garantias"| ACID
    BD --> JDBC["JDBC (Java + Spring JdbcTemplate)"]
    JDBC -->|"Integra com"| SB["Spring Boot (MOC)"]
    BD -->|"Índices B-Tree"| ARV["Árvores (Árvore Binária e BST)"]
    ACID -->|"Garante"| INT["Integridade"]
    ACID -->|"Sustenta"| CONF["Confiabilidade"]
    DADOS -->|"LGPD / sigilo"| SEG["Confidencialidade"]
```

## Trilha de estudo sugerida

1. Comece por [[Dados Estruturados vs Não Estruturados]] para entender modelagem, governança e conformidade (LGPD/GDPR).
2. Domine transações locais em [[Transações e ACID]] e os fenômenos de concorrência em [[Níveis de Isolamento e Concorrência]].
3. Expanda para sistemas distribuídos com [[Teorema CAP e BASE]].
4. Conecte à prática em Java/Spring estudando [[JDBC]] e revisando índices em [[Árvores (Árvore Binária e BST)]].

## Notas conectadas

- [[Dados Estruturados vs Não Estruturados]] — dados estruturados, semiestruturados e não estruturados, governança, qualidade e conformidade legal (LGPD/GDPR).
- [[Transações e ACID]] — Atomicidade, Consistência, Isolamento e Durabilidade em SQL e armadilhas do `@Transactional` no Spring.
- [[Níveis de Isolamento e Concorrência]] — *Dirty Read*, *Non-Repeatable Read*, *Phantom Read*, níveis ANSI SQL, *Locking* pessimista/otimista e MVCC.
- [[Teorema CAP e BASE]] — Consistência, Disponibilidade e Tolerância a Partições; trade-offs CP, AP e extensão PACELC.
- [[JDBC]] — arquitetura Java para bancos relacionais, prevenção de SQL Injection com `PreparedStatement`, *pool* HikariCP e `JdbcTemplate`.
- [[Árvores (Árvore Binária e BST)]] — fundamento das estruturas *B-Tree* que aceleram índices e buscas em bancos de dados.
- [[Integridade]] — restrições, chaves, transações e auditoria para impedir corrupção de dados.
- [[Confiabilidade]] — consistência e recuperação segura mesmo diante de falhas e alta concorrência.
- [[Confidencialidade]] — criptografia em repouso/trânsito e proteção de dados pessoais armazenados.
