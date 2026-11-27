---
title: "Filas (Queue e Deque)"
aliases:
  - "Fila"
  - "Queue"
  - "Deque"
  - "PriorityQueue"
  - "BlockingQueue"
  - "FIFO"
tags:
  - estruturas-de-dados
  - fila
  - queue
  - deque
  - fifo
  - priority-queue
  - java
  - engenharia-de-software
tipo: conceito
status: em-estudo
criado: 2026-11-27
---

# Filas (Queue e Deque)

> [!abstract] Resumo
> **Fila (*Queue*)** é uma estrutura linear regida pela política **FIFO (*First-In, First-Out*)**, na qual os elementos saem na mesma ordem em que chegam. Suas variantes fundamentais — **`Deque`** (duas pontas), **`PriorityQueue`** (Heap Binário ordenado por prioridade em $O(\log n)$) e **`BlockingQueue`** (coordenação *thread-safe* com *backpressure*) — sustentam buffers, agendadores, busca em largura e [[Workers Assíncronos]].

Parte de: [[Estruturas de Dados (MOC)]]

## Objetivos de aprendizagem

Ao estudar este material, você deverá ser capaz de:
- Diferenciar a semântica de `Queue` (FIFO), `Deque` (fila dupla), `PriorityQueue` (Heap Binário) e `BlockingQueue` (produtor-consumidor concorrente).
- Explicar como `ArrayDeque` (array circular) e `PriorityQueue` (heap em array contíguo) operam em memória e quais são suas complexidades Big-O.
- Escolher corretamente entre os pares de métodos da API `Queue` (`add`/`remove`/`element` vs. `offer`/`poll`/`peek` vs. `put`/`take`).
- Implementar um despachante de tarefas em **Java 21** combinando priorização determinística e controle de *backpressure*.
- Evitar riscos reais de produção como `OutOfMemoryError` em filas ilimitadas, *starvation* por prioridade e perda de ordenação em itens mutáveis.

## Conceito e Funcionamento

### Variantes e funcionamento interno na JVM

- **`ArrayDeque<T>` (FIFO e Deque)**: baseada em um **array circular contíguo** sem nós intermediários. Inserções no fim (`offerLast`) e remoções no início (`pollFirst`) movem apenas ponteiros de índice em **$O(1)$ amortizado**, superando `LinkedList` em velocidade e consumo de RAM.
- **`PriorityQueue<T>` (Heap Binário)**: armazena uma árvore binária completa **dentro de um array contíguo** (`Object[] queue`), onde para o índice `i`, o pai está em `(i - 1) / 2` e os filhos em `2*i + 1` e `2*i + 2`. Por padrão é um **Min-Heap**: o menor elemento (segundo `Comparable` ou `Comparator`) permanece na raiz (`queue[0]`). Inserir (`offer`) executa *sift-up* e remover (`poll`) executa *sift-down*, ambos em **$O(\log n)$**.
- **`BlockingQueue<T>` (`ArrayBlockingQueue`, `LinkedBlockingQueue`)**: filas *thread-safe* que bloqueiam produtores quando cheias (`put`) e consumidores quando vazias (`take`). É a peça central do `ThreadPoolExecutor` da JVM e do `@Async` do Spring.

```mermaid
flowchart LR
    subgraph FIFO["Queue FIFO (ArrayDeque — Array Circular)"]
        direction LR
        IN["offer(T3) →"] --> Q3["T3 (tail)"] --> Q2["T2"] --> Q1["T1 (head)"] --> OUT["→ poll() retorna T1"]
    end

    subgraph HEAP["PriorityQueue (Min-Heap em Array)"]
        direction TB
        H0["[0] P1 — Incidente Crítico"] --> H1["[1] P2 — Erro Pagamento"]
        H0 --> H2["[2] P3 — Relatório Lento"]
        H1 --> H3["[3] P4 — Ajuste Visual"]
    end
```

### Tabela comparativa de complexidade e características

| Estrutura | Inserção (`offer`/`put`) | Remoção (`poll`/`take`) | Consulta (`peek`) | Busca/Remoção arbitrária | *Thread-Safe* |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`ArrayDeque<T>`** | $O(1)$ amortizado | $O(1)$ | $O(1)$ | $O(n)$ | Não |
| **`LinkedList<T>`** | $O(1)$ | $O(1)$ | $O(1)$ | $O(n)$ | Não |
| **`PriorityQueue<T>`** | $O(\log n)$ | $O(\log n)$ | $O(1)$ | $O(n)$ | Não |
| **`ConcurrentLinkedQueue<T>`** | $O(1)$ (*lock-free* CAS) | $O(1)$ (*lock-free* CAS) | $O(1)$ | $O(n)$ | Sim (ilimitada) |
| **`ArrayBlockingQueue<T>`** | $O(1)$ (com *lock*) | $O(1)$ (com *lock*) | $O(1)$ | $O(n)$ | Sim (**limitada**) |
| **`PriorityBlockingQueue<T>`** | $O(\log n)$ | $O(\log n)$ | $O(1)$ | $O(n)$ | Sim (ilimitada) |

### Contrato dos métodos de `Queue` e `BlockingQueue`

| Operação | Lança exceção | Retorna valor especial (`false`/`null`) | Bloqueia *thread* (`BlockingQueue`) |
| :--- | :--- | :--- | :--- |
| **Inserir** | `add(e)` | `offer(e)` | `put(e)` / `offer(e, timeout, unit)` |
| **Remover** | `remove()` | `poll()` | `take()` / `poll(timeout, unit)` |
| **Consultar** | `element()` | `peek()` | N/A |

> [!important] `PriorityQueue` NÃO garante ordem FIFO em empates
> Se dois itens tiverem a mesma prioridade, `PriorityQueue` **não preserva** a ordem de chegada. Quando precisar de desempate FIFO, inclua um número sequencial monotônico (`AtomicLong`) na chave do `Comparator`. Além disso, iterar sobre uma `PriorityQueue` com `for-each` percorre o array interno do heap — **não** a ordem ordenada (para ordenar, é preciso desenfileirar com `poll()`).

## Exemplo prático na Engenharia de Software

Cenário real: **Despachante de Tarefas com Prioridade + Buffer Limitado**, combinando:
1. Um buffer concorrente limitado (`ArrayBlockingQueue`) para aplicar ***backpressure*** na entrada (rejeitando sobrecarga antes de estourar a RAM).
2. Uma fila de triagem (`PriorityQueue`) que ordena por severidade e usa sequência monotônica para garantir desempate FIFO.

```java
package com.exemplo.tarefas;

import java.util.Comparator;
import java.util.Objects;
import java.util.Optional;
import java.util.PriorityQueue;
import java.util.concurrent.ArrayBlockingQueue;
import java.util.concurrent.BlockingQueue;
import java.util.concurrent.TimeUnit;
import java.util.concurrent.atomic.AtomicLong;

public enum Severidade { CRITICA, ALTA, NORMAL }

public record Tarefa(String id, Severidade severidade, long sequenciaChegada, String payload) {}

public class DespachanteTarefas {

    private final AtomicLong geradorSequencia = new AtomicLong();
    private final BlockingQueue<Tarefa> bufferEntrada;
    private final PriorityQueue<Tarefa> filaTriagem;

    public DespachanteTarefas(int capacidadeBuffer) {
        if (capacidadeBuffer <= 0) {
            throw new IllegalArgumentException("Capacidade do buffer deve ser maior que zero.");
        }
        this.bufferEntrada = new ArrayBlockingQueue<>(capacidadeBuffer);
        // Prioriza severidade (enum ordinal) e desempata pela ordem exata de chegada (FIFO)
        this.filaTriagem = new PriorityQueue<>(
            Comparator.comparing(Tarefa::severidade)
                      .thenComparingLong(Tarefa::sequenciaChegada)
        );
    }

    public boolean enfileirarComBackpressure(String id, Severidade severidade, String payload, long timeoutMs)
            throws InterruptedException {
        Objects.requireNonNull(id);
        Objects.requireNonNull(severidade);
        Tarefa tarefa = new Tarefa(id, severidade, geradorSequencia.incrementAndGet(), payload);
        return bufferEntrada.offer(tarefa, timeoutMs, TimeUnit.MILLISECONDS);
    }

    public int drenarBufferParaTriagem() {
        int drenadas = 0;
        Tarefa item;
        while ((item = bufferEntrada.poll()) != null) {
            filaTriagem.offer(item);
            drenadas++;
        }
        return drenadas;
    }

    public Optional<Tarefa> proximaTarefa() {
        return Optional.ofNullable(filaTriagem.poll());
    }

    public int pendentesNoBuffer() {
        return bufferEntrada.size();
    }
}
```

## Segurança, Confiabilidade e Boas Práticas

- **Sempre limite filas em produção (*Backpressure*)**: `LinkedBlockingQueue()` sem argumento cria uma fila com capacidade `Integer.MAX_VALUE` (~2,1 bilhões). Sob um pico de tráfego ou lentidão do consumidor, a fila cresce até disparar `OutOfMemoryError` e derrubar a instância inteira. Prefira `ArrayBlockingQueue(capacidade)` e rejeite ou devolva `429 Too Many Requests` / `503 Service Unavailable` quando saturar.
- **Nunca altere a prioridade de um elemento já dentro da `PriorityQueue`**: o heap só reorganiza elementos durante `offer` e `poll`. Mutar o campo usado pelo `Comparator` corrompe o invariante do heap silenciosamente — prefira chaves imutáveis (`record`).
- **Previna inanição (*Starvation*)**: em filas de prioridade sob carga constante de itens críticos, tarefas de baixa prioridade podem nunca ser executadas. Em sistemas reais, aplique *aging* (aumentar prioridade com o tempo de espera) ou reserve cotas de *workers* por fila.
- **Durabilidade**: filas em memória da JVM **perdem todos os dados** em caso de reinício ou queda do container. Para tarefas críticas de negócio (ex.: processamento pós-[[Webhook]]), use *brokers* duráveis ou persistência transacional antes de delegar para [[Workers Assíncronos]].
- **Cuidado com `ConcurrentLinkedQueue.size()`**: diferente de `ArrayDeque`, o método `size()` em `ConcurrentLinkedQueue` percorre toda a lista em **$O(n)$** e pode ser impreciso sob concorrência; evite chamá-lo em laços críticos.

> [!warning] Armadilha clássica de `ThreadPoolExecutor` / `@Async`
> No Spring Boot, configurar um `ThreadPoolTaskExecutor` sem definir `queueCapacity` cria uma fila praticamente infinita — fazendo o pool nunca escalar além do `corePoolSize` e acumulando tarefas na memória até o *crash*.

## Testes

Testes unitários em **JUnit 5** cobrindo fila vazia, prioridade com desempate FIFO, *backpressure* quando o buffer atinge capacidade máxima e publicação concorrente:

```java
import org.junit.jupiter.api.Test;
import java.util.concurrent.*;
import static org.junit.jupiter.api.Assertions.*;

class DespachanteTarefasTest {

    @Test
    void deveRetornarVazioQuandoFilaEstiverVazia() {
        var despachante = new DespachanteTarefas(4);
        assertTrue(despachante.proximaTarefa().isEmpty());
        assertEquals(0, despachante.drenarBufferParaTriagem());
    }

    @Test
    void deveOrdenarPorSeveridadeEDesempatarPorOrdemDeChegada() throws InterruptedException {
        var despachante = new DespachanteTarefas(10);
        despachante.enfileirarComBackpressure("T1", Severidade.NORMAL, "relatorio", 50);
        despachante.enfileirarComBackpressure("T2", Severidade.CRITICA, "queda-api-1", 50);
        despachante.enfileirarComBackpressure("T3", Severidade.CRITICA, "queda-api-2", 50);
        despachante.enfileirarComBackpressure("T4", Severidade.ALTA, "erro-checkout", 50);

        assertEquals(4, despachante.drenarBufferParaTriagem());
        assertEquals("T2", despachante.proximaTarefa().orElseThrow().id());
        assertEquals("T3", despachante.proximaTarefa().orElseThrow().id());
        assertEquals("T4", despachante.proximaTarefa().orElseThrow().id());
        assertEquals("T1", despachante.proximaTarefa().orElseThrow().id());
    }

    @Test
    void deveAplicarBackpressureQuandoBufferEstiverCheio() throws Exception {
        var despachante = new DespachanteTarefas(2);
        assertTrue(despachante.enfileirarComBackpressure("T1", Severidade.NORMAL, "a", 20));
        assertTrue(despachante.enfileirarComBackpressure("T2", Severidade.NORMAL, "b", 20));
        // Terceiro item deve ser recusado após expirar timeout
        assertFalse(despachante.enfileirarComBackpressure("T3", Severidade.CRITICA, "c", 20));
        assertEquals(2, despachante.pendentesNoBuffer());
    }

    @Test
    void deveSuportarMultiplosProdutoresConcorrentesSemPerda() throws Exception {
        int total = 100;
        var despachante = new DespachanteTarefas(total);
        try (ExecutorService pool = Executors.newFixedThreadPool(4)) {
            CountDownLatch latch = new CountDownLatch(total);
            for (int i = 0; i < total; i++) {
                final int idx = i;
                pool.submit(() -> {
                    try {
                        assertTrue(despachante.enfileirarComBackpressure("T-" + idx, Severidade.NORMAL, "p", 100));
                    } catch (InterruptedException e) {
                        Thread.currentThread().interrupt();
                    } finally {
                        latch.countDown();
                    }
                });
            }
            assertTrue(latch.await(5, TimeUnit.SECONDS));
        }
        assertEquals(total, despachante.drenarBufferParaTriagem());
    }
}
```

## Checklist

- [ ] `ArrayDeque` escolhida para filas FIFO em memória *single-thread* (em vez de `LinkedList`).
- [ ] Métodos seguros (`offer`/`poll`/`peek`) usados no lugar de `add`/`remove`/`element` com tratamento de `null`.
- [ ] `PriorityQueue` utiliza elementos imutáveis e critério de desempate explícito quando ordem FIFO importa.
- [ ] Filas concorrentes (`ArrayBlockingQueue` / `ThreadPoolTaskExecutor`) configuradas com capacidade máxima explícita.
- [ ] Estratégia de rejeição (*backpressure*) definida para quando a fila atingir 100% da capacidade.
- [ ] Eventos críticos persistidos em banco ou *broker* externo antes de depender de filas apenas em RAM.
- [ ] Testes cobrindo fila vazia, empates de prioridade, limite de capacidade e múltiplos produtores.

## Glossário

- **FIFO (*First-In, First-Out*)**: política em que o primeiro elemento inserido na fila é o primeiro a ser consumido.
- **Deque (*Double-Ended Queue*)**: fila de dupla extremidade que permite inserir e remover tanto no início quanto no fim em $O(1)$.
- **Heap Binário**: árvore binária completa armazenada em array em que todo pai respeita uma relação de ordem (mínimo ou máximo) em relação aos filhos.
- **Backpressure**: mecanismo de controle de fluxo que desacelera ou rejeita produtores quando consumidores não acompanham o ritmo de entrada.
- **Starvation (Inanição)**: situação em que tarefas de baixa prioridade aguardam indefinidamente porque tarefas mais prioritárias continuam chegando.

## Conexões

- [[Pilhas (Stack)]] — contraste estrutural LIFO vs. FIFO, compartilhando `ArrayDeque` como implementação preferencial.
- [[Arrays e Listas (ArrayList vs LinkedList)]] — explica por que arrays contíguos (`ArrayDeque` e array do heap) vencem nós encadeados.
- [[Workers Assíncronos]] — emprega `BlockingQueue` em pools de *threads* e filas distribuídas para desacoplar carga.
- [[Webhook]] — recebe eventos HTTP rapidamente e delega o processamento pesado via fila.
- [[Grafos (Graph)]] — a busca em largura (BFS) usa uma `Queue` FIFO, e Dijkstra usa `PriorityQueue`.
- [[Disponibilidade]] — dimensionar limites de fila e *backpressure* impede quedas por esgotamento de memória sob pico.
- [[TDD]] — testes de fronteira e concorrência asseguram ordenação e ausência de perda de mensagens.

## Referências

- **Oracle.** *Java SE 21 — `Queue`, `PriorityQueue` e `BlockingQueue` API Docs* — https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/BlockingQueue.html
- **Oracle.** *The Java Tutorials — Queue Implementations* — https://docs.oracle.com/javase/tutorial/collections/implementations/queue.html
- **Cormen, Thomas H. et al.** *Introduction to Algorithms (CLRS)* (4th ed.) — Capítulo 6: *Heapsort* e Seção 10.1: *Stacks and Queues*.
- **Sedgewick, Robert; Wayne, Kevin.** *Algorithms* (4th ed.) — Seção 2.4: *Priority Queues*.
- **Goetz, Brian et al.** *Java Concurrency in Practice* — Capítulo 5: *Building Blocks (Blocking Queues and the Producer-Consumer Pattern)*.
