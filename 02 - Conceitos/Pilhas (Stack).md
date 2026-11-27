---
title: "Pilhas (Stack)"
aliases:
  - "Pilha"
  - "Stack"
  - "LIFO"
  - "ArrayDeque"
  - "Call Stack"
tags:
  - estruturas-de-dados
  - pilha
  - stack
  - lifo
  - arraydeque
  - java
  - engenharia-de-software
tipo: conceito
status: em-estudo
criado: 2026-11-27
---

# Pilhas (Stack)

> [!abstract] Resumo
> **Pilha (*Stack*)** é uma estrutura de dados linear governada pela política **LIFO (*Last-In, First-Out*)**: o último elemento inserido no topo é o primeiro a ser removido. Em Java moderno, deve ser implementada com `Deque<T>` + `ArrayDeque<T>`, garantindo `push`, `pop` e `peek` em $O(1)$ amortizado sem o custo de sincronização da classe legada `java.util.Stack`.

Parte de: [[Estruturas de Dados (MOC)]]

## Objetivos de aprendizagem

Ao estudar este material, você deverá ser capaz de:
- Explicar a disciplina **LIFO**, o funcionamento do ponteiro de topo e a relação direta com a *Call Stack* da JVM.
- Comparar em memória e complexidade `ArrayDeque`, `java.util.Stack` e `LinkedList` atuando como pilha.
- Justificar tecnicamente por que `java.util.Stack` é considerada legada e desencorajada pela documentação oficial do Java.
- Implementar um motor real de **Undo/Redo** com histórico limitado em **Java 21** usando `ArrayDeque`.
- Substituir recursões profundas por pilhas explícitas para evitar `StackOverflowError` em produção.

## Conceito e Funcionamento

### Anatomia LIFO e funcionamento interno do `ArrayDeque`

Todas as operações essenciais de uma pilha ocorrem em uma única extremidade — o **topo** (*top*):
- **`push(e)`**: empilha um elemento no topo.
- **`pop()`**: remove e retorna o elemento do topo (lança `NoSuchElementException` se vazia).
- **`peek()`**: consulta o topo sem remover (retorna `null` se vazia).

Na JVM, `ArrayDeque<E>` usa um **array circular contíguo** (`Object[] elements`) com dois índices (`head` e `tail`). Ao chamar `push(e)`, `head` recua circularmente em $O(1)$ usando aritmética modular rápida; quando o array enche, sua capacidade dobra (ou cresce em 50% em tamanhos grandes no Java 21), mantendo excelente *CPU cache locality* e custo **amortizado $O(1)$**.

```mermaid
flowchart TB
    subgraph Operacoes["Ciclo LIFO (Topo da Pilha)"]
        direction LR
        P1["push(A)"] --> P2["push(B)"] --> P3["push(C)"] --> P4["pop() → retorna C"]
    end

    subgraph Estado["Estado na Memória (ArrayDeque)"]
        direction TB
        T["Topo (head) → C (último a entrar, primeiro a sair)"]
        M["Meio → B"]
        B["Base → A (primeiro a entrar)"]
        T --- M --- B
    end

    Operacoes --> Estado
```

### Tabela comparativa de implementações em Java

| Operação / Aspecto | `ArrayDeque<T>` (Recomendada) | `java.util.Stack<T>` (Legada) | `LinkedList<T>` |
| :--- | :--- | :--- | :--- |
| **`push(e)`** | $O(1)$ amortizado | $O(1)$ amortizado (com *lock* `synchronized`) | $O(1)$ (aloca `Node`) |
| **`pop()` / `peek()`** | $O(1)$ | $O(1)$ (com *lock* `synchronized`) | $O(1)$ |
| **Layout em memória** | Array circular contíguo (ótimo cache L1/L2) | Array contíguo (herda de `Vector`) | Nós espalhados no *heap* (*cache misses*) |
| **Aceita `null`?** | Não (lança `NullPointerException`) | Sim | Sim |
| **Encapsulamento LIFO** | Via `Deque<T>` (não expõe índice aleatório) | Quebrado (herda `get(i)` e `insertElementAt` de `Vector`) | Quebrado (implementa `List<T>`) |
| **Espaço auxiliar** | Referências + margem de crescimento | Referências + monitor de sincronização | ~24–32 bytes extras por nó |

> [!warning] Por que NÃO usar `java.util.Stack`?
> 1. **Herança quebrada**: `Stack` estende `Vector`, permitindo acessar ou remover elementos do meio da pilha (`stack.get(0)`), violando o contrato LIFO.
> 2. **Sincronização desnecessária**: cada método é `synchronized`, gerando sobrecarga em código *single-thread* sem garantir atomicidade em operações compostas (como `if (!stack.isEmpty()) stack.pop()`).
> 3. **Recomendação oficial**: o próprio Javadoc de `Stack` recomenda explicitamente `Deque<Integer> stack = new ArrayDeque<>()`.

> [!important] Pilha de Chamadas (*Call Stack*) da JVM
> Cada *thread* da JVM possui uma pilha nativa privada de **stack frames**. A cada invocação de método, um *frame* (variáveis locais, pilha de operandos e endereço de retorno) é empilhado; ao retornar, é desempilhado. Recursões profundas (ex.: árvores degeneradas ou grafos com ciclos) esgotam o limite configurado em `-Xss` (geralmente 512 KB–1 MB) e disparam `StackOverflowError`.

## Exemplo prático na Engenharia de Software

Cenário real: **Motor de Histórico Undo/Redo** (usado em editores de documentos, fluxos de aprovação e ferramentas de design), empregando **duas pilhas** (`desfazer` e `refazer`) com limite máximo de capacidade para conter o consumo de memória.

```java
package com.exemplo.editor;

import java.time.Instant;
import java.util.ArrayDeque;
import java.util.Deque;
import java.util.Objects;
import java.util.Optional;

public record AcaoDocumento(String id, String descricao, String estadoAnterior, String estadoNovo, Instant ocorridaEm) {}

public class HistoricoUndoRedo {

    private final int limiteHistorico;
    private final Deque<AcaoDocumento> pilhaDesfazer;
    private final Deque<AcaoDocumento> pilhaRefazer;

    public HistoricoUndoRedo(int limiteHistorico) {
        if (limiteHistorico <= 0) {
            throw new IllegalArgumentException("O limite de histórico deve ser positivo.");
        }
        this.limiteHistorico = limiteHistorico;
        this.pilhaDesfazer = new ArrayDeque<>(limiteHistorico);
        this.pilhaRefazer = new ArrayDeque<>(limiteHistorico);
    }

    public void registrar(AcaoDocumento acao) {
        Objects.requireNonNull(acao, "Ação não pode ser nula.");
        if (pilhaDesfazer.size() == limiteHistorico) {
            // Descarta a ação mais antiga na base do Deque em O(1)
            pilhaDesfazer.removeLast();
        }
        pilhaDesfazer.push(acao);
        // Nova ramificação invalida ações anteriormente desfeitas
        pilhaRefazer.clear();
    }

    public Optional<AcaoDocumento> desfazer() {
        AcaoDocumento ultima = pilhaDesfazer.pollFirst(); // seguro: retorna null se vazia
        if (ultima == null) {
            return Optional.empty();
        }
        pilhaRefazer.push(ultima);
        return Optional.of(ultima);
    }

    public Optional<AcaoDocumento> refazer() {
        AcaoDocumento desfeita = pilhaRefazer.pollFirst();
        if (desfeita == null) {
            return Optional.empty();
        }
        pilhaDesfazer.push(desfeita);
        return Optional.of(desfeita);
    }

    public Optional<AcaoDocumento> espiarUltimaAcao() {
        return Optional.ofNullable(pilhaDesfazer.peekFirst());
    }

    public int totalDesfazer() {
        return pilhaDesfazer.size();
    }
}
```

## Segurança, Confiabilidade e Boas Práticas

- **Eliminação de `StackOverflowError` com pilha explícita**: em algoritmos de busca em profundidade (DFS), percurso de árvores ou avaliação de ASTs sobre entradas vindas de usuários (ex.: JSON aninhado em 50.000 níveis), substitua recursão por um loop iterativo com `ArrayDeque` no *heap* e imponha um **limite máximo de profundidade** (*DoS protection*).
- **Uso seguro de `pollFirst()` / `peekFirst()`**: `pop()` lança `NoSuchElementException` em pilha vazia. Em código defensivo ou que retorna `Optional`, prefira `pollFirst()` e `peekFirst()`, lembrando que `ArrayDeque` não aceita `null` — portanto `null` indica inequivocamente "pilha vazia".
- **Atenção à direção dos métodos do `Deque`**: quando usar `ArrayDeque` como pilha, seja consistente: use `push`/`pop`/`peek` (que operam em `First`) e **não misture** com `add`/`offer` (que operam em `Last`), evitando inverter silenciosamente a ordem LIFO para FIFO.
- **Concorrência**: `ArrayDeque` **não é *thread-safe***. Se múltiplas *threads* compartilharem uma pilha (ex.: *work-stealing* ou buffer concorrente), utilize `ConcurrentLinkedDeque` ou `LinkedBlockingDeque`.
- **Memória retida em *Undo/Redo***: históricos ilimitados vazam memória em sessões longas. Sempre limite o número de itens (descartando pela base com `removeLast()`) ou armazene *deltas* em vez de *snapshots* completos.

> [!tip] Visão de Mentor — Validação de delimitadores e parsers
> Outra aplicação clássica de pilhas é validar balanceamento de delimitadores (`()`, `[]`, `{}`) ou tags XML/HTML em tempo linear $O(n)$ e espaço $O(n)$: cada abertura faz `push`, cada fechamento faz `pop` e verifica se o par corresponde ao esperado. No fim, a expressão só é válida se a pilha terminar vazia.

## Testes

Testes unitários em **JUnit 5** cobrindo pilha vazia, único elemento, sequência LIFO de *Undo/Redo*, invalidação da pilha de *Redo* após nova ação e respeito ao limite de memória:

```java
import org.junit.jupiter.api.Test;
import java.time.Instant;
import static org.junit.jupiter.api.Assertions.*;

class HistoricoUndoRedoTest {

    private AcaoDocumento acao(String id, String antes, String depois) {
        return new AcaoDocumento(id, "Edição " + id, antes, depois, Instant.now());
    }

    @Test
    void deveRetornarVazioQuandoNaoHaAcoesParaDesfazerOuRefazer() {
        var historico = new HistoricoUndoRedo(5);
        assertTrue(historico.desfazer().isEmpty());
        assertTrue(historico.refazer().isEmpty());
        assertTrue(historico.espiarUltimaAcao().isEmpty());
    }

    @Test
    void deveRespeitarOrdemLifoELimparRefazerAposNovaAcao() {
        var historico = new HistoricoUndoRedo(5);
        var a1 = acao("1", "", "Ola");
        var a2 = acao("2", "Ola", "Ola Mundo");
        var a3 = acao("3", "Ola", "Ola Java");

        historico.registrar(a1);
        historico.registrar(a2);

        assertEquals(a2, historico.desfazer().orElseThrow());
        assertEquals(a1, historico.espiarUltimaAcao().orElseThrow());

        // Registrar nova ação após desfazer deve descartar a2 da pilha de redo
        historico.registrar(a3);
        assertTrue(historico.refazer().isEmpty());
        assertEquals(a3, historico.desfazer().orElseThrow());
        assertEquals(a3, historico.refazer().orElseThrow());
    }

    @Test
    void deveDescartarAcaoMaisAntigaQuandoAtingirLimite() {
        var historico = new HistoricoUndoRedo(2);
        historico.registrar(acao("1", "v0", "v1"));
        historico.registrar(acao("2", "v1", "v2"));
        historico.registrar(acao("3", "v2", "v3"));

        assertEquals(2, historico.totalDesfazer());
        assertEquals("3", historico.desfazer().orElseThrow().id());
        assertEquals("2", historico.desfazer().orElseThrow().id());
        assertTrue(historico.desfazer().isEmpty());
    }
}
```

## Checklist

- [ ] `Deque<T> pilha = new ArrayDeque<>()` utilizada no lugar da classe legada `java.util.Stack`.
- [ ] Operações padronizadas na mesma extremidade (`push`/`pop`/`peek` ou `*First`), sem misturar com `offer`/`add`.
- [ ] Pilha vazia tratada com `isEmpty()` ou `pollFirst()` antes de desempilhar.
- [ ] Recursões com profundidade controlada por entrada externa convertidas em pilha iterativa explícita.
- [ ] Limite máximo de tamanho configurado para históricos (*Undo/Redo*) ou aninhamento de parsers.
- [ ] Em acesso concorrente entre *threads*, utilizada `ConcurrentLinkedDeque` ou `LinkedBlockingDeque`.
- [ ] Testes unitários cobrindo pilha vazia, elemento único, estouro de limite e inversão de ordem.

## Glossário

- **LIFO (*Last-In, First-Out*)**: política em que o último elemento inserido é o primeiro a ser retirado.
- **Stack Frame**: registro alocado na pilha da *thread* para cada chamada de método, contendo variáveis locais e ponto de retorno.
- **StackOverflowError**: erro fatal da JVM quando a pilha de chamadas excede o espaço reservado por *thread*.
- **Array Circular**: vetor cujos índices de início e fim dão a volta ao atingir o limite físico, permitindo inserções $O(1)$ nas duas pontas sem deslocar elementos.
- **Pilha Explícita**: estrutura `Deque` alocada no *heap* usada em laços iterativos para emular a recursão sem depender da *Call Stack*.

## Conexões

- [[Arrays e Listas (ArrayList vs LinkedList)]] — explica a vantagem de localidade de cache do array interno do `ArrayDeque`.
- [[Filas (Queue e Deque)]] — contraste direto entre LIFO e FIFO, ambos atendidos pela interface `Deque`.
- [[Grafos (Graph)]] — a busca em profundidade (DFS) e a detecção de ciclos utilizam pilha implícita ou explícita.
- [[Árvores (Árvore Binária e BST)]] — percursos iterativos (*in-order*, *pre-order*, *post-order*) dependem de pilhas explícitas.
- [[Tabelas Hash (HashMap e HashSet)]] — frequentemente combinada com pilhas no mapeamento $O(1)$ de delimitadores ou controle de nós visitados.
- [[Confiabilidade]] — limitar profundidade e evitar `StackOverflowError` protege a estabilidade da JVM em produção.
- [[TDD]] — testes de borda validam transições de estado em *Undo/Redo* e parsers.

## Referências

- **Oracle.** *Java SE 21 — `ArrayDeque` API Docs* — https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/ArrayDeque.html
- **Oracle.** *Java SE 21 — `Deque` Interface* — https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Deque.html
- **Cormen, Thomas H. et al.** *Introduction to Algorithms (CLRS)* (4th ed.) — Seção 10.1: *Stacks and Queues*.
- **Sedgewick, Robert; Wayne, Kevin.** *Algorithms* (4th ed.) — Seção 1.3: *Bags, Queues, and Stacks*.
- **Bloch, Joshua.** *Effective Java* (3rd ed.) — Item 64: *Refer to objects by their interfaces*.
