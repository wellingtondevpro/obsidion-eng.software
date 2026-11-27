---
title: "Transações e ACID"
aliases:
  - "ACID"
  - "Transações de Banco de Dados"
  - "Controle Transacional"
  - "Transactional no Spring"
tags:
  - transacoes
  - acid
  - banco-de-dados
  - java
  - spring-boot
  - engenharia-de-software
tipo: conceito
status: em-estudo
criado: 2026-11-27
---

# Transações e ACID

> [!abstract] Resumo
> Uma **transação** agrupa múltiplas operações de leitura e escrita em uma unidade lógica indivisível de trabalho: ou todas são efetivadas de forma permanente (`COMMIT`), ou todas são revertidas sem deixar efeitos parciais (`ROLLBACK`). O modelo **ACID** (*Atomicity, Consistency, Isolation, Durability*) estabelece as garantias formais que sustentam a [[Integridade]] e a [[Confiabilidade]] em bancos de dados relacionais.

Parte de: [[Banco de Dados e Persistência (MOC)]]

## Objetivos de aprendizagem

Ao estudar este material, você deverá ser capaz de:
- Explicar profundamente cada propriedade do acrônimo **ACID** e os mecanismos internos do SGBD (WAL, *undo/redo logs*, *constraints*, locks/MVCC) que as viabilizam.
- Traçar o ciclo de vida completo de uma transação (`BEGIN`, `SAVEPOINT`, `COMMIT`, `ROLLBACK`) mediada pelo proxy AOP do Spring.
- Aplicar `@Transactional` em **Java 21 + Spring Boot 3**, configurando propagação (`REQUIRED`, `REQUIRES_NEW`), `readOnly` e `rollbackFor`.
- Identificar e evitar armadilhas clássicas de produção: *self-invocation*, transações longas com chamadas HTTP externas e *deadlocks*.
- Escrever testes de integração com **Testcontainers + PostgreSQL** comprovando atomicidade e *rollback* real.

## Conceito e Funcionamento

### As quatro propriedades ACID

| Propriedade | Garantia central | Mecanismo interno no SGBD | Falha típica se violada |
| :--- | :--- | :--- | :--- |
| **Atomicidade (A)** | "Tudo ou nada": falhas no meio desfazem todas as escritas parciais | *Undo logs* / descarte de versão MVCC no `ROLLBACK` | Débito efetuado na origem sem crédito no destino |
| **Consistência (C)** | Transição de um estado válido para outro estado válido | *Constraints* (`PK`, `FK`, `UNIQUE`, `CHECK`), *triggers* + regras da aplicação | Saldo negativo ou pedido referenciando cliente inexistente |
| **Isolamento (I)** | Transações concorrentes não corrompem umas às outras | *Locks* e **MVCC** ([[Níveis de Isolamento e Concorrência]]) | Leitura suja, *lost update* ou contagem duplicada |
| **Durabilidade (D)** | Após `COMMIT`, os dados sobrevivem a quedas de energia ou *crash* | **WAL (*Write-Ahead Logging*)** gravado em disco com `fsync` e replicação | Transação confirmada ao cliente desaparece após reinício |

### Ciclo de vida de uma transação com proxy Spring

No Spring Boot, a anotação `@Transactional` não altera o código da classe diretamente: o container envolve o bean em um **proxy dinâmico** (AOP) que intercepta a chamada, obtém uma conexão do pool (HikariCP), desativa `autoCommit` e decide entre `COMMIT` ou `ROLLBACK` ao término do método.

```mermaid
sequenceDiagram
    participant C as Controller
    participant P as Proxy AOP (@Transactional)
    participant S as TransferenciaService
    participant DB as PostgreSQL (WAL + Tabelas)

    C->>P: transferir(origem, destino, valor)
    P->>DB: Obtém conexão HikariCP + BEGIN
    P->>S: Executa método de negócio
    S->>DB: UPDATE contas SET saldo = saldo - valor (origem)
    S->>DB: UPDATE contas SET saldo = saldo + valor (destino)
    alt Sucesso sem exceção
        P->>DB: Flush no WAL (fsync) + COMMIT
        P-->>C: Retorno OK (conexão devolvida ao pool)
    else Exceção disparada (RuntimeException ou rollbackFor)
        P->>DB: ROLLBACK (desfaz todas as alterações)
        P-->>C: Propaga exceção
    end
```

### Modos de propagação mais usados no Spring

| Propagação | Comportamento | Uso típico |
| :--- | :--- | :--- |
| `REQUIRED` *(padrão)* | Reutiliza a transação ativa; se não houver, abre uma nova | Maioria dos casos de uso e repositórios |
| `REQUIRES_NEW` | Suspende a transação atual e abre uma **nova conexão/transação independente** | Gravar log de auditoria mesmo se a transação principal sofrer `ROLLBACK` |
| `MANDATORY` | Exige que já exista uma transação ativa (lança exceção caso contrário) | Métodos internos que nunca devem rodar sem contexto transacional |
| `SUPPORTS` | Participa se houver transação; executa sem transação caso contrário | Leituras simples sem requisito de *snapshot* |

> [!warning] Visão de Mentor — A armadilha do *Self-Invocation* no Spring
> Se um método `A()` dentro da classe `TransferenciaService` chamar `this.B()` onde apenas `B()` tem `@Transactional`, a anotação será **silenciosamente ignorada**! A chamada interna não passa pelo proxy AOP do Spring. Solução: extraia `B()` para outro bean ([[Spring Beans]]) ou anote o ponto de entrada público.

> [!important] Consistência (C) é responsabilidade compartilhada
> Como observa Martin Kleppmann, **A, I e D** são propriedades do banco de dados, mas **C** (invariantes de negócio) depende da colaboração entre o SGBD (*constraints* como `CHECK (saldo >= 0)`) e o código da aplicação. Nunca deixe a integridade financeira depender apenas de `if` em memória na JVM.

## Exemplo prático na Engenharia de Software

Transferência bancária em **Java 21 + Spring Boot 3** usando `BigDecimal`, bloqueio ordenado por ID (prevenção de *deadlock*), `rollbackFor` explícito para *checked exception* e auditoria independente com `REQUIRES_NEW`.

### 1. Tabela com *constraint* de consistência (PostgreSQL)

```sql
CREATE TABLE contas (
    id      BIGINT PRIMARY KEY,
    titular VARCHAR(120)   NOT NULL,
    saldo   NUMERIC(15, 2) NOT NULL CHECK (saldo >= 0)
);
```

### 2. Serviço de auditoria independente (`REQUIRES_NEW`)

```java
package com.exemplo.banco.application;

import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Propagation;
import org.springframework.transaction.annotation.Transactional;

@Service
public class AuditoriaTransacaoService {

    private final JdbcTemplate jdbc;

    public AuditoriaTransacaoService(JdbcTemplate jdbc) {
        this.jdbc = jdbc;
    }

    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void registrarTentativa(Long origemId, Long destinoId, String status) {
        // Commita em conexão própria mesmo que a transferência sofra ROLLBACK
        jdbc.update(
            "INSERT INTO auditoria_transferencias (origem_id, destino_id, status) VALUES (?, ?, ?)",
            origemId, destinoId, status
        );
    }
}
```

### 3. Serviço transacional com atomicidade e ordenação de locks

```java
package com.exemplo.banco.application;

import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.math.BigDecimal;
import java.util.Objects;

public class SaldoInsuficienteException extends Exception {
    public SaldoInsuficienteException(String message) { super(message); }
}

@Service
public class TransferenciaService {

    private final JdbcTemplate jdbc;
    private final AuditoriaTransacaoService auditoria;

    public TransferenciaService(JdbcTemplate jdbc, AuditoriaTransacaoService auditoria) {
        this.jdbc = jdbc;
        this.auditoria = auditoria;
    }

    @Transactional(rollbackFor = SaldoInsuficienteException.class)
    public void transferir(Long origemId, Long destinoId, BigDecimal valor)
            throws SaldoInsuficienteException {
        if (Objects.equals(origemId, destinoId) || valor.signum() <= 0) {
            throw new IllegalArgumentException("Parâmetros de transferência inválidos");
        }

        // Ordena a aquisição de locks pelo menor ID para eliminar risco de deadlock entre A->B e B->A
        Long primeiroLock = Math.min(origemId, destinoId);
        Long segundoLock = Math.max(origemId, destinoId);
        jdbc.queryForList("SELECT id FROM contas WHERE id IN (?, ?) ORDER BY id FOR UPDATE",
                          Long.class, primeiroLock, segundoLock);

        int debitados = jdbc.update(
            "UPDATE contas SET saldo = saldo - ? WHERE id = ? AND saldo >= ?",
            valor, origemId, valor
        );
        if (debitados == 0) {
            auditoria.registrarTentativa(origemId, destinoId, "SALDO_INSUFICIENTE");
            throw new SaldoInsuficienteException("Saldo insuficiente na conta " + origemId);
        }

        jdbc.update("UPDATE contas SET saldo = saldo + ? WHERE id = ?", valor, destinoId);
        auditoria.registrarTentativa(origemId, destinoId, "CONCLUIDA");
    }

    @Transactional(readOnly = true)
    public BigDecimal consultarSaldo(Long contaId) {
        // readOnly = true otimiza dirty-checking no Hibernate e permite roteamento a réplicas
        return jdbc.queryForObject("SELECT saldo FROM contas WHERE id = ?", BigDecimal.class, contaId);
    }
}
```

## Segurança, Confiabilidade e Boas Práticas

- **Exceções checadas vs. não checadas**: por padrão, o Spring executa `ROLLBACK` apenas para `RuntimeException` e `Error`. Se o método lançar *checked exceptions* de domínio (como `SaldoInsuficienteException`), declare explicitamente `rollbackFor = ...`.
- **Nunca faça I/O de rede dentro de `@Transactional`**: chamadas HTTP externas, envio de e-mails ou disparo de [[Webhook|Webhooks]] dentro de uma transação mantêm conexões do pool HikariCP e *row locks* presos durante toda a latência de rede, levando a **esgotamento do pool (*pool exhaustion*)**. Use `@TransactionalEventListener(phase = AFTER_COMMIT)` ([[Eventos e Listeners no Spring]]) ou o padrão *Transactional Outbox*.
- **Cuidado com `REQUIRES_NEW` sob alta carga**: cada `REQUIRES_NEW` abre uma **segunda conexão simultânea** enquanto a transação externa ainda segura a primeira. Se o pool estiver pequeno, todas as threads podem aguardar uma segunda conexão e causar *pool deadlock*.
- **Prevenção de *Deadlocks***: adquira bloqueios sempre em ordem determinística (ex.: por `id` crescente) e mantenha as transações curtas.
- **Durabilidade real exige Backups e PITR**: o WAL protege contra quedas do servidor, mas não contra corrupção de disco ou `DELETE` sem `WHERE`. Combine WAL archiving com backups automatizados e *Point-in-Time Recovery (PITR)*.

## Testes

- **Teste de atomicidade (`ROLLBACK`) com Testcontainers + PostgreSQL**: crie duas contas com saldo inicial conhecido, simule uma exceção entre o débito e o crédito (ou force erro na conta de destino) e verifique via consulta separada que o saldo da conta de origem permaneceu intacto.
- **Teste de `REQUIRES_NEW`**: confirme que, mesmo após a transferência falhar com `SaldoInsuficienteException` e reverter o débito, o registro na tabela `auditoria_transferencias` foi persistido.
- **Teste de *constraint* no banco**: valide que uma tentativa direta de inserir ou atualizar saldo negativo falha com `DataIntegrityViolationException`.

## Checklist

- [ ] Operações de negócio compostas agrupadas em uma única unidade `@Transactional` na camada de serviço/use case.
- [ ] Nenhuma chamada HTTP, fila externa ou operação lenta executada com transação de banco aberta.
- [ ] `rollbackFor` configurado explicitamente sempre que houver *checked exceptions*.
- [ ] Ausência de *self-invocation* ignorando o proxy `@Transactional`.
- [ ] Consultas puras anotadas com `@Transactional(readOnly = true)`.
- [ ] Valores monetários modelados com `BigDecimal` / `NUMERIC` (nunca `double`/`float`).
- [ ] Backups testados e estratégia de *Point-in-Time Recovery* configurada no ambiente de produção.

## Glossário

- **WAL (*Write-Ahead Logging*)**: registro sequencial em disco onde as alterações são gravadas antes de modificar as páginas de dados principais, garantindo durabilidade e recuperação após falhas.
- **Savepoint**: ponto intermediário dentro de uma transação que permite desfazer apenas parte das operações (`ROLLBACK TO SAVEPOINT`).
- **Self-Invocation**: invocação de um método anotado com `@Transactional` por outro método da mesma classe via `this`, contornando o proxy AOP do Spring.
- **Transactional Outbox**: padrão que persiste eventos de integração em uma tabela na mesma transação ACID do domínio para publicação assíncrona posterior.
- **PITR (*Point-in-Time Recovery*)**: técnica de restauração do banco de dados para um instante exato do passado combinando backup base e arquivos de WAL.

## Conexões

- [[Níveis de Isolamento e Concorrência]] — aprofunda o pilar **I** do ACID, anomalias concorrentes, MVCC e bloqueios.
- [[Teorema CAP e BASE]] — contrapõe transações ACID (**CP**) à consistência eventual (**AP/BASE**) em sistemas distribuídos.
- [[JDBC]] — camada de baixo nível (`Connection.setAutoCommit(false)`) usada pelo Spring por baixo de `@Transactional`.
- [[Eventos e Listeners no Spring]] — `@TransactionalEventListener(AFTER_COMMIT)` para executar efeitos colaterais só após o `COMMIT`.
- [[Spring Beans]] — explica como proxies AOP gerenciados pelo container interceptam chamadas transacionais.
- [[Confiabilidade]] e [[Integridade]] — pilares de qualidade e segurança sustentados pelo modelo ACID.

## Referências

- **Kleppmann, Martin.** *Designing Data-Intensive Applications* (Capítulo 7: *Transactions*). O'Reilly Media, 2017.
- **Spring Framework.** *Transaction Management Reference* — https://docs.spring.io/spring-framework/reference/data-access/transaction.html
- **PostgreSQL Global Development Group.** *Transactions & Write-Ahead Logging (WAL)* — https://www.postgresql.org/docs/current/wal-intro.html
- **Haerder, Theo; Reuter, Andreas.** *Principles of Transaction-Oriented Database Recovery* (ACM Computing Surveys, 1983).
