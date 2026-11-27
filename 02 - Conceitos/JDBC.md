---
title: "JDBC (Java Database Connectivity)"
aliases:
  - "JDBC"
  - "Java Database Connectivity"
  - "JdbcTemplate"
  - "JdbcClient"
  - "HikariCP"
tags:
  - jdbc
  - hikaricp
  - java
  - spring-boot
  - banco-de-dados
  - engenharia-de-software
tipo: conceito
status: em-estudo
criado: 2026-11-27
---

# JDBC

> [!abstract] Resumo
> **JDBC (*Java Database Connectivity*)** é a especificação padrão do Java para comunicação com bancos de dados relacionais, fornecendo abstrações de conexão (`DataSource`/`Connection`), execução segura de SQL parametrizado (`PreparedStatement`) e leitura de cursores (`ResultSet`). No ecossistema Spring Boot, **HikariCP**, `JdbcTemplate` e `JdbcClient` eliminam *boilerplate* mantendo controle total sobre o SQL executado.

Parte de: [[Banco de Dados e Persistência (MOC)]] e [[Spring Boot (MOC)]]

## Objetivos de aprendizagem

Ao estudar este material, você deverá ser capaz de:
- Explicar a arquitetura em camadas do JDBC (`DataSource` / **HikariCP**, Driver Tipo 4, `Connection`, `PreparedStatement` e `ResultSet`).
- Escrever código seguro contra **SQL Injection** com `PreparedStatement` e gerenciar recursos sem vazamentos via `try-with-resources`.
- Comparar JDBC puro, `JdbcTemplate` / `JdbcClient` e JPA/Hibernate para escolher a abstração certa em cada projeto.
- Dimensionar e configurar o pool de conexões **HikariCP** no Spring Boot evitando *pool exhaustion* e *connection leaks*.
- Testar repositórios SQL nativos com `@JdbcTest` e **Testcontainers (PostgreSQL)**.

## Conceito e Funcionamento

### Arquitetura em camadas e ciclo de vida da consulta

O JDBC desacopla o código Java do protocolo binário de cada SGBD por meio de interfaces padronizadas (`java.sql.*`) implementadas por **Drivers Tipo 4** (100% Java, comunicação direta via TCP com PostgreSQL, Oracle, MySQL etc.).

```mermaid
sequenceDiagram
    participant App as Repository (Spring Boot)
    participant JT as JdbcTemplate / JdbcClient
    participant Pool as DataSource (HikariCP)
    participant Drv as JDBC Driver (Tipo 4)
    participant DB as PostgreSQL

    App->>JT: query("SELECT ... WHERE email = ?", email)
    JT->>Pool: getConnection() (reutiliza conexão aberta)
    Pool-->>JT: Connection (proxy do pool)
    JT->>Drv: prepareStatement + bind parâmetro (?)
    Drv->>DB: Protocolo de rede (SQL separado dos dados)
    DB-->>Drv: Tuplas retornadas
    Drv-->>JT: ResultSet -> RowMapper mapeia para Record Java
    JT->>Pool: close() (devolve conexão ao pool, não encerra TCP)
    JT-->>App: Optional<Usuario>
```

### Componentes centrais da API JDBC

- **`DataSource` (e HikariCP)**: substitui `DriverManager`; mantém um conjunto (*pool*) de conexões TCP já autenticadas e prontas para reuso, evitando o alto custo de *handshake* TCP/TLS + autenticação a cada requisição.
- **`Connection`**: representa uma sessão transacional com o banco (`setAutoCommit`, `commit`, `rollback`, `setTransactionIsolation`).
- **`PreparedStatement`**: pré-compila a estrutura do comando SQL e envia os argumentos (`?`) separadamente no protocolo do banco — base da prevenção contra **SQL Injection** e do *batching* (`addBatch`/`executeBatch`).
- **`ResultSet`**: cursor de leitura linha a linha; deve sempre ser fechado para liberar buffers no cliente e no SGBD.
- **Tradução de exceções no Spring**: o `JdbcTemplate` converte `SQLException` (checada e dependente de código de erro do fabricante) em hierarquia não checada (`DataAccessException`, ex.: `DuplicateKeyException`).

### Comparação: JDBC Puro vs. `JdbcTemplate` / `JdbcClient` vs. Spring Data JPA

| Critério | **JDBC Puro (`java.sql`)** | **`JdbcTemplate` / `JdbcClient`** | **Spring Data JPA / Hibernate** |
| :--- | :--- | :--- | :--- |
| **Controle sobre o SQL** | Total | Total (SQL explícito) | Indireto (ORM gera SQL, risco de N+1) |
| **Boilerplate** | Alto (`try-with-resources`, loops) | Baixo (especialmente `JdbcClient`) | Muito baixo para CRUD padrão |
| **Performance / Memória** | Máxima (zero cache de 1º nível) | Muito alta | Boa, mas com custo de *dirty-checking* |
| **Integração transacional** | Manual (`setAutoCommit(false)`) | Automática com `@Transactional` | Automática com `@Transactional` |
| **Melhor uso** | Ferramentas/drivers de baixíssimo nível | Consultas complexas, relatórios, *batch*, microsserviços enxutos | Domínios ricos com mapeamento objeto-relacional |

> [!important] Dimensionamento do HikariCP: menos conexões costuma ser mais rápido!
> Configurar `maximum-pool-size: 200` em uma API com banco de 4 vCPUs **piora** drasticamente a latência por *context switching* e disputa de disco/CPU no SGBD. A referência clássica do HikariCP é começar com pools pequenos (`10` a `20` conexões por instância, considerando o total somado de todas as réplicas no [[Kubernetes]]) e medir sob teste de carga.

## Exemplo prático na Engenharia de Software

### 1. JDBC puro com `try-with-resources` e controle transacional manual

```java
package com.exemplo.jdbc.raw;

import javax.sql.DataSource;
import java.sql.*;
import java.util.Optional;

public class UsuarioJdbcPuroDao {

    private final DataSource dataSource;

    public UsuarioJdbcPuroDao(DataSource dataSource) {
        this.dataSource = dataSource;
    }

    public Optional<String> buscarNomePorEmail(String email) throws SQLException {
        String sql = "SELECT nome FROM usuarios WHERE email = ?";
        try (Connection conn = dataSource.getConnection();
             PreparedStatement ps = conn.prepareStatement(sql)) {
            ps.setQueryTimeout(5);
            ps.setString(1, email); // Parametrização segura contra SQL Injection
            try (ResultSet rs = ps.executeQuery()) {
                return rs.next() ? Optional.of(rs.getString("nome")) : Optional.empty();
            }
        }
    }
}
```

### 2. Repositório de produção em Spring Boot 3 (`JdbcTemplate` + *Batch Insert*)

```java
package com.exemplo.jdbc.repository;

import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.jdbc.core.RowMapper;
import org.springframework.stereotype.Repository;

import java.util.List;
import java.util.Optional;

public record Usuario(long id, String nome, String email) {}

@Repository
public class UsuarioRepository {

    private static final RowMapper<Usuario> USUARIO_MAPPER =
        (rs, rowNum) -> new Usuario(rs.getLong("id"), rs.getString("nome"), rs.getString("email"));

    private final JdbcTemplate jdbc;

    public UsuarioRepository(JdbcTemplate jdbc) {
        this.jdbc = jdbc;
    }

    public void salvar(String nome, String email) {
        jdbc.update("INSERT INTO usuarios (nome, email) VALUES (?, ?)", nome, email);
    }

    public Optional<Usuario> buscarPorEmail(String email) {
        List<Usuario> resultado = jdbc.query(
            "SELECT id, nome, email FROM usuarios WHERE email = ?",
            USUARIO_MAPPER,
            email
        );
        return resultado.stream().findFirst();
    }

    public void salvarEmLote(List<Usuario> usuarios) {
        jdbc.batchUpdate(
            "INSERT INTO usuarios (nome, email) VALUES (?, ?)",
            usuarios,
            500, // Tamanho do lote: reduz round-trips de rede drasticamente
            (ps, u) -> {
                ps.setString(1, u.nome());
                ps.setString(2, u.email());
            }
        );
    }
}
```

### 3. Configuração recomendada do HikariCP (`application.yaml`)

```yaml
spring:
  datasource:
    url: ${DB_URL:jdbc:postgresql://localhost:5432/app_db}
    username: ${DB_USER}
    password: ${DB_PASSWORD}
    hikari:
      pool-name: AppHikariPool
      maximum-pool-size: 15
      minimum-idle: 5
      connection-timeout: 5000        # Falha rápido (5s) se o pool saturar
      max-lifetime: 1800000           # 30 min (menor que o timeout do firewall/banco)
      leak-detection-threshold: 10000 # Loga stacktrace se conexão ficar presa > 10s
```

## Segurança, Confiabilidade e Boas Práticas

- **SQL Injection (OWASP Top 10)**: jamais concatene entrada do usuário em strings SQL (`"... WHERE email = '" + email + "'"`). Use sempre `?` ou parâmetros nomeados (`NamedParameterJdbcTemplate` / `JdbcClient`). Quando precisar de colunas dinâmicas em `ORDER BY` (que `PreparedStatement` não parametriza), valide contra uma **lista fixa permitida (*allowlist*)** (`Map`/`Set` de nomes válidos).
- **Prevenção de *Connection Leaks* e *Pool Exhaustion***: em JDBC puro, use sempre `try-with-resources` para `Connection`, `PreparedStatement` e `ResultSet`. No Spring, habilite `leak-detection-threshold` em homologação/produção para detectar transações lentas segurando conexões.
- **Proteção de memória em consultas grandes**: nunca carregue milhões de linhas em `List<T>`. Use paginação por cursor (*keyset pagination*) ou `jdbc.query(sql, RowCallbackHandler)` com `fetchSize` configurado e `autoCommit = false` (no PostgreSQL) para *streaming* com consumo constante de RAM.
- **Credenciais e TLS**: injete `DB_USER` e `DB_PASSWORD` via variáveis de ambiente ou cofre de segredos, e habilite criptografia na conexão JDBC (`?sslmode=verify-full`) em ambientes de produção ([[Confidencialidade]]).

## Testes

- **Testes de repositório com `@JdbcTest` + Testcontainers (PostgreSQL)**: carregue apenas a fatia JDBC do Spring Boot conectada a um container PostgreSQL real (`@ServiceConnection`) — evite banco H2 em memória quando usar dialeto SQL nativo do PostgreSQL (`JSONB`, `ON CONFLICT`, `FOR UPDATE SKIP LOCKED`).
- **Teste de neutralização de SQL Injection**: passe uma carga maliciosa como `"' OR '1'='1"` para `buscarPorEmail` e valide que retorna `Optional.empty()`, provando que o parâmetro foi tratado como dado literal.
- **Teste de tradução de exceções e *batch***: confirme que duplicidade de `email` dispara `DuplicateKeyException` e que `salvarEmLote` persiste todos os registros corretamente.

## Checklist

- [ ] Todas as consultas SQL utilizam parâmetros bind (`?` ou `:nome`), sem concatenação de entrada do usuário.
- [ ] Ordenações ou filtros dinâmicos validados contra *allowlist* estrita.
- [ ] Pool **HikariCP** dimensionado de acordo com o número de réplicas e capacidade do SGBD.
- [ ] `connection-timeout`, `max-lifetime` e `leak-detection-threshold` configurados no `application.yaml`.
- [ ] `try-with-resources` utilizado em qualquer trecho com JDBC puro.
- [ ] Operações em massa otimizadas com `batchUpdate` em vez de `INSERT`s individuais em laço.
- [ ] Repositórios cobertos por testes `@JdbcTest` rodando contra banco real via Testcontainers.

## Glossário

- **Driver JDBC Tipo 4 (*Thin Driver*)**: implementação 100% Java que traduz chamadas JDBC diretamente para o protocolo de rede nativo do SGBD.
- **DataSource**: fábrica padrão de conexões JDBC que abstrai *connection pooling* e transações distribuídas.
- **Connection Pool (HikariCP)**: estrutura que mantém conexões abertas e reutilizáveis em memória para evitar sobrecarga de criação contínua.
- **PreparedStatement**: comando SQL pré-analisado com marcadores `?` que separa sintaxe de dados, prevenindo SQL Injection.
- **ResultSet**: cursor tabular retornado por uma consulta `SELECT` que permite iterar e extrair colunas tipadas.

## Conexões

- [[Spring Boot (MOC)]] — autoconfigura `DataSource` (HikariCP), `JdbcTemplate` e `JdbcClient` como [[Spring Beans]].
- [[Injeção de Dependências no Spring]] — injeta `JdbcTemplate` via construtor nos repositórios `@Repository`.
- [[Padrões de Projeto Comportamentais e DAO (Strategy, Observer, DAO)]] — o padrão DAO encapsula detalhes de JDBC e `RowMapper` isolando a camada de domínio.
- [[Transações e ACID]] — o `@Transactional` do Spring controla `setAutoCommit`, `commit` e `rollback` sobre a `Connection` JDBC.
- [[Níveis de Isolamento e Concorrência]] — configurado na conexão JDBC via `setTransactionIsolation` ou `@Transactional(isolation = ...)`.
- [[Dados Estruturados vs Não Estruturados]] — acesso direto a dados estruturados e colunas `JSONB` em SGBDs relacionais.
- [[Confidencialidade]] — uso de TLS (`sslmode=verify-full`) e proteção de credenciais na conexão com o banco.

## Referências

- **Oracle.** *JDBC Basics — The Java Tutorials* — https://docs.oracle.com/javase/tutorial/jdbc/basics/
- **Spring Framework.** *Data Access with JDBC (`JdbcTemplate` e `JdbcClient`)* — https://docs.spring.io/spring-framework/reference/data-access/jdbc.html
- **HikariCP.** *About Pool Sizing* — https://github.com/brettwooldridge/HikariCP/wiki/About-Pool-Sizing
- **OWASP.** *SQL Injection Prevention Cheat Sheet* — https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html
