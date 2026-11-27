---
title: "Níveis de Isolamento e Concorrência"
aliases:
  - "Isolamento ACID"
  - "Níveis de Isolamento"
  - "MVCC"
  - "Controle de Concorrência"
  - "Lock Otimista e Pessimista"
tags:
  - isolamento
  - concorrencia
  - mvcc
  - acid
  - banco-de-dados
  - java
  - spring-boot
  - engenharia-de-software
tipo: conceito
status: em-estudo
criado: 2026-11-27
---

# Níveis de Isolamento e Concorrência

> [!abstract] Resumo
> O **Isolamento** (o **I** do [[Transações e ACID|ACID]]) controla o quanto alterações em andamento de uma transação ficam visíveis para outras transações concorrentes. Escolher corretamente o nível de isolamento e a estratégia de bloqueio (**MVCC**, *Lock Otimista* ou *Lock Pessimista*) equilibra vazão (*throughput*) contra anomalias sutis como *Dirty Read*, *Lost Update* e *Write Skew*.

Parte de: [[Banco de Dados e Persistência (MOC)]]

## Objetivos de aprendizagem

Ao estudar este material, você deverá ser capaz de:
- Identificar e reproduzir mentalmente as principais anomalias de concorrência (*Dirty Read*, *Non-Repeatable Read*, *Phantom Read*, *Lost Update* e *Write Skew*).
- Comparar os 4 níveis de isolamento do padrão SQL-92 com a implementação real em SGBDs modernos (PostgreSQL MVCC/SSI e MySQL InnoDB).
- Escolher entre **Lock Otimista (`@Version`)**, **Lock Pessimista (`SELECT ... FOR UPDATE`)** e níveis de isolamento mais rígidos em **Java 21 + Spring Boot 3**.
- Tratar falhas de serialização (`SQLSTATE 40001`), conflitos otimistas e *deadlocks* com segurança em produção.
- Escrever testes de concorrência determinísticos usando `ExecutorService`, `CountDownLatch` e **Testcontainers**.

## Conceito e Funcionamento

### Principais anomalias de concorrência

1. **Dirty Read (Leitura Suja)**: a transação $T_2$ lê um valor escrito por $T_1$ antes do `COMMIT` de $T_1$; se $T_1$ sofrer `ROLLBACK`, $T_2$ operou sobre um dado que nunca existiu.
2. **Non-Repeatable Read (Leitura Não Repetível)**: $T_1$ lê a mesma linha duas vezes e recebe valores diferentes porque $T_2$ fez `UPDATE` + `COMMIT` no intervalo.
3. **Phantom Read (Leitura Fantasma)**: $T_1$ executa a mesma consulta com predicado (`WHERE`) duas vezes e vê surgirem ou desaparecerem linhas devido a `INSERT`/`DELETE` comitado por $T_2$.
4. **Lost Update (Atualização Perdida)**: $T_1$ e $T_2$ leem o mesmo saldo (`100`), ambos calculam em memória (`100 - 30 = 70` e `100 - 20 = 80`) e sobrescrevem a linha — uma das alterações desaparece silenciosamente.
5. **Write Skew (Desvio de Escrita)**: $T_1$ e $T_2$ leem o mesmo *snapshot* para validar uma invariante distribuída em linhas distintas (ex.: "pelo menos 1 médico deve ficar de plantão") e atualizam linhas diferentes sem conflito direto, violando a regra de negócio após ambos os `COMMIT`s.

### Fluxo de *Lost Update* e proteção via Lock Otimista (`@Version`)

```mermaid
sequenceDiagram
    participant T1 as Transação 1 (Pedido A)
    participant T2 as Transação 2 (Pedido B)
    participant DB as PostgreSQL (estoque = 1, versao = 5)

    T1->>DB: SELECT quantidade, versao FROM estoque WHERE id = 10
    DB-->>T1: quantidade = 1, versao = 5
    T2->>DB: SELECT quantidade, versao FROM estoque WHERE id = 10
    DB-->>T2: quantidade = 1, versao = 5
    T1->>DB: UPDATE estoque SET quantidade = 0, versao = 6 WHERE id = 10 AND versao = 5
    DB-->>T1: 1 linha afetada (COMMIT OK)
    T2->>DB: UPDATE estoque SET quantidade = 0, versao = 6 WHERE id = 10 AND versao = 5
    DB-->>T2: 0 linhas afetadas -> OptimisticLockingFailureException!
```

### Tabela comparativa: Níveis de Isolamento SQL vs. Anomalias

| Nível SQL | Dirty Read | Non-Repeatable Read | Phantom Read | Lost Update | Write Skew | Comportamento em SGBDs reais |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `READ UNCOMMITTED` | Possível* | Possível | Possível | Possível | Possível | No PostgreSQL equivale a `READ COMMITTED` |
| `READ COMMITTED` | Evita | Possível | Possível | Possível | Possível | **Padrão no PostgreSQL e Oracle** |
| `REPEATABLE READ` | Evita | Evita | Possível* | Evita (PG)* | Possível | **Padrão no MySQL InnoDB**; no PostgreSQL usa *Snapshot Isolation* e evita *Phantom* |
| `SERIALIZABLE` | Evita | Evita | Evita | Evita | Evita | Máxima correção (SSI no PostgreSQL); requer *retry* em conflitos |

### Mecanismos internos: Locking vs. MVCC

- **Two-Phase Locking (2PL / Pessimista)**: adquire bloqueios compartilhados (*shared*) para leitura e exclusivos (*exclusive*) para escrita; leitores e escritores podem bloquear uns aos outros.
- **MVCC (*Multi-Version Concurrency Control*)**: mantém múltiplas versões de cada linha marcadas por IDs de transação. Leitores enxergam um *snapshot* consistente sem bloquear escritores, e escritores não bloqueiam leitores.
- **SSI (*Serializable Snapshot Isolation*)**: usado pelo PostgreSQL em `SERIALIZABLE`; detecta ciclos de dependência de leitura/escrita sem travar leituras e aborta uma das transações com erro `40001`.

> [!important] Cuidado com a falsa sensação de segurança em `READ COMMITTED`
> O nível padrão do PostgreSQL (`READ COMMITTED`) **não impede *Lost Update*** em ciclos *read-modify-write* feitos na aplicação! Para proteger estoque ou saldo, use uma atualização atômica no SQL (`UPDATE ... SET qtd = qtd - ? WHERE qtd >= ?`), **Lock Otimista (`@Version`)** ou **Lock Pessimista (`SELECT ... FOR UPDATE`)**.

> [!warning] `SERIALIZABLE` sem *retry* quebra a experiência em produção
> Ao elevar uma transação para `Isolation.SERIALIZABLE`, o banco pode abortar transações legítimas lançando erro `SQLSTATE 40001` (*could not serialize access*). A aplicação precisa interceptar essa exceção e **retentar a operação** (com *backoff* curto e limite de tentativas), exigindo que o bloco seja idempotente.

## Exemplo prático na Engenharia de Software

Comparação prática em **Java 21 + Spring Boot 3** aplicando: (1) `REPEATABLE_READ` para relatório contábil consistente, (2) Lock Otimista com `@Version` (JPA) e (3) Lock Pessimista (`FOR UPDATE`) para contenção alta.

```java
package com.exemplo.estoque;

import jakarta.persistence.*;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Lock;
import org.springframework.data.jpa.repository.Query;
import org.springframework.orm.ObjectOptimisticLockingFailureException;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Isolation;
import org.springframework.transaction.annotation.Transactional;

import java.util.Optional;

@Entity
public class ProdutoEstoque {
    @Id
    private Long id;
    private int quantidade;

    @Version // Lock Otimista: Hibernate gera WHERE id = ? AND versao = ?
    private long versao;

    public void baixar(int qtd) {
        if (qtd <= 0 || this.quantidade < qtd) {
            throw new IllegalStateException("Estoque insuficiente");
        }
        this.quantidade -= qtd;
    }

    public int getQuantidade() { return quantidade; }
}

public interface ProdutoEstoqueRepository extends JpaRepository<ProdutoEstoque, Long> {

    // Lock Pessimista: gera SELECT ... FOR UPDATE, enfileirando concorrentes na linha
    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @Query("SELECT p FROM ProdutoEstoque p WHERE p.id = :id")
    Optional<ProdutoEstoque> buscarParaAtualizacao(Long id);
}

@Service
public class EstoqueService {

    private final ProdutoEstoqueRepository repository;

    public EstoqueService(ProdutoEstoqueRepository repository) {
        this.repository = repository;
    }

    // 1. Lock Otimista: ideal quando conflitos são raros (alta vazão)
    @Transactional
    public void baixarComLockOtimista(Long produtoId, int qtd) {
        ProdutoEstoque estoque = repository.findById(produtoId).orElseThrow();
        estoque.baixar(qtd);
        // Ao fazer flush/commit, lança ObjectOptimisticLockingFailureException se outra tx alterou a linha
    }

    // 2. Lock Pessimista: ideal em "hot rows" (ex.: ingresso de show, flash sale)
    @Transactional
    public void baixarComLockPessimista(Long produtoId, int qtd) {
        ProdutoEstoque estoque = repository.buscarParaAtualizacao(produtoId).orElseThrow();
        estoque.baixar(qtd);
    }

    // 3. Snapshot consistente: múltiplas consultas enxergam o mesmo instante no tempo
    @Transactional(isolation = Isolation.REPEATABLE_READ, readOnly = true)
    public int auditarEstoqueConsistente(Long produtoId) {
        return repository.findById(produtoId).map(ProdutoEstoque::getQuantidade).orElse(0);
    }
}
```

## Segurança, Confiabilidade e Boas Práticas

- **Escolha consciente entre Lock Otimista e Pessimista**: use **Lock Otimista (`@Version`)** quando a contenção é baixa ou média (não segura locks durante o processamento); use **Lock Pessimista (`FOR UPDATE`)** em linhas extremamente disputadas (*hot rows*) onde *retries* otimistas desperdiçariam CPU.
- **Prevenção e mitigação de *Deadlocks***: sempre bloqueie múltiplos registros em ordem canônica (ex.: `ORDER BY id`) e configure `lock_timeout` / `statement_timeout` no PostgreSQL para evitar filas infinitas de requisições travadas.
- **Evite *race conditions* de segurança (*TOCTOU — Time-of-Check to Time-of-Use*)**: vulnerabilidades de gasto duplo em cupons, carteiras digitais e saques nascem exatamente quando a verificação de saldo e o débito não são protegidos por isolamento/lock adequado.
- **Atenção ao `NOWAIT` e `SKIP LOCKED`**: em filas construídas sobre PostgreSQL ([[Workers Assíncronos]]), `SELECT ... FOR UPDATE SKIP LOCKED` permite que múltiplos *workers* processem registros distintos em paralelo sem bloquear uns aos outros.
- **Retentativas idempotentes**: ao tratar `ObjectOptimisticLockingFailureException` ou `CannotAcquireLockException` / `SQLSTATE 40001`, execute o *retry* **fora** da transação abortada (em um wrapper/orquestrador ou `@Retryable`).

## Testes

- **Teste real de concorrência com `ExecutorService` + `CountDownLatch` + Testcontainers**:

```java
@Test
void deveImpedirVendaDuplicadaSobConcorrenciaReal() throws Exception {
    int threads = 10;
    ExecutorService pool = Executors.newFixedThreadPool(threads);
    CountDownLatch prontos = new CountDownLatch(threads);
    CountDownLatch largada = new CountDownLatch(1);
    AtomicInteger sucessos = new AtomicInteger();
    AtomicInteger falhas = new AtomicInteger();

    for (int i = 0; i < threads; i++) {
        pool.submit(() -> {
            prontos.countDown();
            try {
                largada.await(); // Libera todas as threads no mesmo milissegundo
                estoqueService.baixarComLockOtimista(PRODUTO_COM_1_UNIDADE, 1);
                sucessos.incrementAndGet();
            } catch (ObjectOptimisticLockingFailureException | IllegalStateException ex) {
                falhas.incrementAndGet();
            } catch (InterruptedException ignored) {
                Thread.currentThread().interrupt();
            }
        });
    }

    prontos.await();
    largada.countDown();
    pool.shutdown();
    pool.awaitTermination(10, TimeUnit.SECONDS);

    assertEquals(1, sucessos.get());
    assertEquals(9, falhas.get());
}
```

- **Teste de *Snapshot* (`REPEATABLE READ`)**: abra uma transação de leitura, comite um `UPDATE` em outra conexão paralela e valide que a segunda leitura dentro da primeira transação ainda enxerga o valor original.

## Checklist

- [ ] Nível de isolamento padrão do SGBD de produção conhecido e documentado pela equipe.
- [ ] Entidades sujeitas a concorrência protegidas com `@Version` (Lock Otimista) ou `UPDATE` atômico no SQL.
- [ ] *Hot rows* avaliadas para uso de `SELECT ... FOR UPDATE` com ordenação determinística de IDs.
- [ ] Timeouts de lock (`lock_timeout`) configurados para impedir bloqueios prolongados no pool.
- [ ] Política de *retry* (fora da transação falha) implementada para `SERIALIZABLE` (`40001`) e conflitos otimistas.
- [ ] Testes concorrentes com `CountDownLatch` sobre banco real (Testcontainers) validando ausência de *Lost Updates*.

## Glossário

- **MVCC (*Multi-Version Concurrency Control*)**: técnica em que o SGBD mantém versões simultâneas de registros para que leituras não bloqueiem escritas.
- **Snapshot Isolation**: garantia de que todas as leituras de uma transação enxergam um retrato consistente do banco no instante de seu início.
- **Lost Update**: anomalia em que duas transações leem o mesmo valor e uma sobrescreve a atualização da outra sem perceber.
- **Write Skew**: anomalia em que duas transações leem dados sobrepostos e atualizam linhas distintas, violando uma invariante global.
- **Deadlock**: impasse circular em que duas ou mais transações aguardam indefinidamente por bloqueios retidos umas pelas outras.
- **Lock Otimista**: estratégia de controle concorrente que valida uma coluna de versão (`@Version`) apenas no `UPDATE`, sem travar a linha durante a leitura.

## Conexões

- [[Transações e ACID]] — o isolamento é o pilar **I** do modelo ACID.
- [[JDBC]] — permite configurar o isolamento em baixo nível via `Connection.setTransactionIsolation(...)`.
- [[Teorema CAP e BASE]] — compara isolamento forte em nó/cluster síncrono com consistência eventual distribuída.
- [[Workers Assíncronos]] — utiliza `SELECT ... FOR UPDATE SKIP LOCKED` para consumir tarefas sem disputa.
- [[Confiabilidade]] e [[Integridade]] — prevenções de *Lost Update* e *TOCTOU* protegem dados críticos sob carga.
- [[TDD]] — testes de concorrência automatizados evitam regressões difíceis de reproduzir manualmente.

## Referências

- **PostgreSQL Global Development Group.** *Concurrency Control & Transaction Isolation* — https://www.postgresql.org/docs/current/mvcc.html
- **Kleppmann, Martin.** *Designing Data-Intensive Applications* (Capítulo 7: *Weak Isolation Levels & Serializability*). O'Reilly Media, 2017.
- **Berenson, Hal et al.** *A Critique of ANSI SQL Isolation Levels* (SIGMOD, 1995).
- **Spring Framework.** *Declarative Transaction Management & Isolation* — https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/annotations.html
