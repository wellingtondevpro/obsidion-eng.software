---
title: "Árvores (Árvore Binária e BST)"
aliases:
  - "Árvores"
  - "Árvore Binária de Busca"
  - "BST"
  - "Red-Black Tree"
  - "TreeMap"
  - "B-Tree"
  - "B+Tree"
tags:
  - estruturas-de-dados
  - arvores
  - bst
  - red-black-tree
  - b-tree
  - treemap
  - java
  - engenharia-de-software
tipo: conceito
status: em-estudo
criado: 2026-11-27
---

# Árvores (Árvore Binária e BST)

> [!abstract] Resumo
> **Árvore** é uma estrutura hierárquica conexa e acíclica formada por raiz, nós internos e folhas. Quando organizada como **Árvore Binária de Busca (BST)** auto-balanceada — como a **Red-Black Tree** no `TreeMap` do Java ou a **B+Tree** em bancos de dados —, garante buscas exatas, ordenação contínua e consultas por faixa (*range queries*) em tempo **$O(\log n)$**.

Parte de: [[Estruturas de Dados (MOC)]]

## Objetivos de aprendizagem

Ao estudar este material, você deverá ser capaz de:
- Explicar a propriedade invariante da **BST** (`esquerda < nó < direita`), os quatro percursos clássicos e como ela degenera para $O(n)$ sem balanceamento.
- Comparar **AVL**, **Red-Black Tree** (`TreeMap`/`TreeSet` na JVM) e **B+Tree** (índices em disco de bancos relacionais) sob a ótica de memória, cache e I/O.
- Analisar a complexidade Big-O de buscas pontuais, consultas por faixa e manutenção do balanceamento.
- Implementar um índice temporal/faixa em **Java 21** usando `NavigableMap` (`subMap`, `floorEntry`, `ceilingEntry`, `headMap`).
- Evitar erros críticos como `Comparator` inconsistente com `equals()`, chaves `null` em `TreeMap` e `StackOverflowError` em percursos recursivos.

## Conceito e Funcionamento

### BST, degeneração e auto-balanceamento

Em uma **Árvore Binária de Busca (BST)**, toda chave da subárvore esquerda é menor que a do nó atual, e toda chave da subárvore direita é maior. Porém, se inserirmos chaves já ordenadas (`10, 20, 30, 40...`), uma BST simples se transforma em uma lista encadeada com altura $h = n$, degradando buscas de $O(\log n)$ para **$O(n)$**.

Para evitar a degeneração, estruturas de produção usam **auto-balanceamento**:
- **AVL Tree**: exige que a diferença de altura entre subárvores de qualquer nó seja no máximo 1. Entrega buscas ligeiramente mais rápidas (altura menor), porém realiza mais rotações em inserções e remoções.
- **Red-Black Tree (`TreeMap` e `TreeSet` no Java)**: aplica invariantes de cores (vermelho/preto) que garantem altura $\le 2\log_2(n + 1)$. Faz no máximo 2 rotações na inserção e 3 na remoção, sendo o equilíbrio ideal para cargas mistas de leitura e escrita em RAM.
- **B-Tree e B+Tree (PostgreSQL, MySQL/InnoDB, Oracle)**: árvores $M$-árias com alto *fanout* (centenas de chaves por nó, dimensionado para páginas de disco de 8 KB–16 KB). Na **B+Tree**, os dados (ou ponteiros para tuplas) ficam apenas nas **folhas**, que são ligadas em lista duplamente encadeada — tornando `BETWEEN` e `ORDER BY` leituras sequenciais ultrarrápidas.

```mermaid
flowchart TD
    subgraph RB["Red-Black Tree / BST (Em Memória — TreeMap)"]
        R["50 (Preto)"] --> L1["25 (Vermelho)"]
        R --> R1["75 (Vermelho)"]
        L1 --> L2["10 (Preto)"]
        L1 --> L3["35 (Preto)"]
        R1 --> R2["60 (Preto)"]
        R1 --> R3["90 (Preto)"]
    end

    subgraph BP["B+Tree (Em Disco — Índice de SGBD)"]
        direction TB
        BR["Página Raiz: [ 30 | 60 ]"] --> BF1["Folha: 10, 20, 25"]
        BR --> BF2["Folha: 30, 40, 50"]
        BR --> BF3["Folha: 60, 75, 90"]
        BF1 <--> BF2
        BF2 <--> BF3
    end
```

### Percursos clássicos de árvores

- ***In-order* (`Esquerda → Raiz → Direita`)**: na BST, devolve todas as chaves em **ordem crescente**.
- ***Pre-order* (`Raiz → Esquerda → Direita`)**: útil para clonar ou serializar a estrutura hierárquica.
- ***Post-order* (`Esquerda → Direita → Raiz`)**: processa filhos antes do pai (ex.: cálculo de tamanho de diretórios ou liberação de recursos).
- ***Level-order* (BFS)**: percorre nível por nível usando uma [[Filas (Queue e Deque)|Fila]].

### Tabela comparativa de complexidade e uso

| Estrutura | Busca / Inserção / Remoção | Consulta por Faixa ($k$ itens) | Layout / Localidade | Uso típico |
| :--- | :--- | :--- | :--- | :--- |
| **BST não balanceada** | $O(\log n)$ médio / **$O(n)$ pior** | $O(h + k)$ | Nós dispersos na RAM | Didática; evitar em produção |
| **Red-Black (`TreeMap`)** | **$O(\log n)$ garantido** | $O(\log n + k)$ | Nós `Entry` dispersos no *heap* | Mapas ordenados em memória |
| **ConcurrentSkipListMap** | $O(\log n)$ esperado | $O(\log n + k)$ | Lista multinível (*lock-free*) | Mapa ordenado concorrente na JVM |
| **B+Tree (SGBD)** | $O(\log_M n)$ (3–4 páginas) | $O(\log_M n + k)$ sequencial | Páginas contíguas (8–16 KB) | Índices em SSD/disco no banco |

> [!tip] Visão de Mentor — Por que SGBDs usam B+Tree em vez de Red-Black Tree?
> Na RAM, cada ponteiro custa dezenas de nanossegundos; no SSD/disco, cada salto de página custa microssegundos ou milissegundos. Com *fanout* de 500 chaves por página, uma B+Tree de apenas **3 níveis** indexa $500^3 = 125\text{ milhões}$ de linhas, exigindo no máximo 3 leituras de página e mantendo ótima localidade de cache.

## Exemplo prático na Engenharia de Software

Cenário real: **Índice Temporal de Auditoria com Janela Deslizante** em **Java 21**, usando `NavigableMap` (`TreeMap`) para consultas por intervalo de tempo (`subMap`), busca do evento imediatamente anterior (`floorEntry`) e limpeza eficiente de registros expirados (`headMap(...).clear()`).

```java
package com.exemplo.auditoria;

import java.time.Instant;
import java.util.List;
import java.util.Map;
import java.util.NavigableMap;
import java.util.Objects;
import java.util.Optional;
import java.util.TreeMap;

public record EventoAuditoria(Instant timestamp, String usuario, String acao) {}

public class IndiceAuditoriaTemporal {

    // TreeMap (Red-Black Tree) mantém chaves ordenadas por Instant em O(log n)
    private final NavigableMap<Instant, EventoAuditoria> indice = new TreeMap<>();

    public void registrar(EventoAuditoria evento) {
        Objects.requireNonNull(evento, "Evento obrigatório.");
        Objects.requireNonNull(evento.timestamp(), "Timestamp obrigatório.");
        indice.put(evento.timestamp(), evento);
    }

    // Range Query em O(log n + k): busca inclusiva no intervalo [inicio, fim]
    public List<EventoAuditoria> buscarPorJanela(Instant inicio, Instant fim) {
        if (inicio.isAfter(fim)) {
            throw new IllegalArgumentException("Início não pode ser posterior ao fim.");
        }
        return List.copyOf(indice.subMap(inicio, true, fim, true).values());
    }

    // Encontra o último estado conhecido até um instante de referência (<= referencia)
    public Optional<EventoAuditoria> ultimoEventoAte(Instant referencia) {
        Map.Entry<Instant, EventoAuditoria> entrada = indice.floorEntry(referencia);
        return Optional.ofNullable(entrada).map(Map.Entry::getValue);
    }

    // Remove eventos estritamente anteriores ao corte (expurgo de janela deslizante)
    public int expurgarAnterioresA(Instant corte) {
        NavigableMap<Instant, EventoAuditoria> antigos = indice.headMap(corte, false);
        int removidos = antigos.size();
        antigos.clear();
        return removidos;
    }

    public int total() {
        return indice.size();
    }
}
```

## Segurança, Confiabilidade e Boas Práticas

- **Não use `TreeMap` quando não precisar de ordem**: se você só faz `get(k)` e `put(k, v)` por chave exata, [[Tabelas Hash (HashMap e HashSet)|HashMap]] é $O(1)$ e consome menos CPU em comparações que `TreeMap` ($O(\log n)$).
- **Consistência entre `Comparator` e `equals()`**: no `TreeMap` e `TreeSet`, a igualdade de chaves é decidida por `compare(a, b) == 0`, **não** por `equals()`. Se o seu `Comparator` comparar apenas o campo `preco` (ignorando `id`), dois produtos distintos com o mesmo preço serão tratados como a mesma chave e um sobrescreverá o outro! Sempre adicione um campo único como critério de desempate (ex.: `thenComparing(Produto::id)`).
- **Chaves `null` em `TreeMap`**: com ordenação natural (`Comparable`), `treeMap.put(null, v)` lança `NullPointerException`. Evite chaves nulas por contrato.
- **Concorrência**: `TreeMap` **não é *thread-safe***. Para índices ordenados acessados por múltiplas *threads*, use **`ConcurrentSkipListMap`** ou **`ConcurrentSkipListSet`**.
- **Percursos recursivos em árvores customizadas**: em implementações manuais de árvores sem garantia de balanceamento, recursões podem disparar `StackOverflowError`. Prefira percursos iterativos com [[Pilhas (Stack)|pilha explícita]] (`ArrayDeque`).

> [!warning] Visões (`subMap`, `headMap`, `tailMap`) compartilham o mapa original
> Assim como `subList`, o retorno de `subMap(...)` é uma visão viva ligada ao `TreeMap`. Alterar a visão modifica o mapa original (útil em `antigos.clear()`, mas perigoso se exposto externamente). Sempre retorne cópias imutáveis (`List.copyOf(...)`) nas fronteiras da API.

## Testes

Testes unitários em **JUnit 5** cobrindo índice vazio, elemento único, limites inclusivos/exclusivos de `subMap`, `floorEntry` fora da faixa e expurgo por janela:

```java
import org.junit.jupiter.api.Test;
import java.time.Instant;
import static org.junit.jupiter.api.Assertions.*;

class IndiceAuditoriaTemporalTest {

    @Test
    void deveLidarComIndiceVazioEChaveForaDaFaixa() {
        var indice = new IndiceAuditoriaTemporal();
        Instant agora = Instant.parse("2026-11-27T12:00:00Z");

        assertTrue(indice.ultimoEventoAte(agora).isEmpty());
        assertTrue(indice.buscarPorJanela(agora.minusSeconds(60), agora).isEmpty());
        assertEquals(0, indice.expurgarAnterioresA(agora));
    }

    @Test
    void deveExecutarRangeQueryFloorEExpurgoComPrecisaoDeFronteira() {
        var indice = new IndiceAuditoriaTemporal();
        Instant t1 = Instant.parse("2026-11-27T10:00:00Z");
        Instant t2 = Instant.parse("2026-11-27T10:05:00Z");
        Instant t3 = Instant.parse("2026-11-27T10:10:00Z");

        indice.registrar(new EventoAuditoria(t1, "ana", "LOGIN"));
        indice.registrar(new EventoAuditoria(t2, "ana", "ALTERAR_PERFIL"));
        indice.registrar(new EventoAuditoria(t3, "ana", "LOGOUT"));

        // Range query inclusiva nos dois extremos
        assertEquals(2, indice.buscarPorJanela(t1, t2).size());

        // floorEntry entre t2 e t3 deve retornar o evento de t2
        Instant meio = Instant.parse("2026-11-27T10:07:30Z");
        assertEquals("ALTERAR_PERFIL", indice.ultimoEventoAte(meio).orElseThrow().acao());

        // floorEntry antes de t1 retorna vazio
        assertTrue(indice.ultimoEventoAte(t1.minusSeconds(1)).isEmpty());

        // Expurgo estritamente anterior a t2 remove apenas t1
        assertEquals(1, indice.expurgarAnterioresA(t2));
        assertEquals(2, indice.total());
    }

    @Test
    void deveRejeitarJanelaInvertida() {
        var indice = new IndiceAuditoriaTemporal();
        Instant t1 = Instant.parse("2026-11-27T10:00:00Z");
        Instant t2 = Instant.parse("2026-11-27T10:05:00Z");
        assertThrows(IllegalArgumentException.class, () -> indice.buscarPorJanela(t2, t1));
    }
}
```

## Checklist

- [ ] `TreeMap`/`TreeSet` escolhidas apenas quando ordenação ou consulta por faixa é requisito real.
- [ ] Chaves implementam `Comparable` ou recebem `Comparator` consistente com `equals()` (com critério de desempate).
- [ ] Retornos de `subMap`/`headMap`/`tailMap` copiados antes de sair do escopo do serviço.
- [ ] `ConcurrentSkipListMap` utilizada em índices ordenados acessados concorrentemente.
- [ ] Índices B+Tree planejados no banco para colunas filtradas por faixa (`BETWEEN`, `>=`), `JOIN` e `ORDER BY`.
- [ ] Chaves `null` rejeitadas explicitamente antes da inserção no mapa ordenado.
- [ ] Testes cobrindo árvore vazia, limites de fronteira inclusivos/exclusivos e chaves fora do intervalo.

## Glossário

- **BST (*Binary Search Tree*)**: árvore binária na qual todo nó mantém chaves menores à esquerda e maiores à direita.
- **Red-Black Tree**: árvore binária de busca auto-balanceada por regras de coloração que garante operações em $O(\log n)$.
- **B+Tree**: árvore balanceada de múltiplas vias otimizada para blocos de disco, com todas as entradas de dados ligadas sequencialmente nas folhas.
- **Range Query (Consulta por Faixa)**: operação que recupera todos os registros cujas chaves pertencem a um intervalo $[a, b]$.
- **Fanout**: número máximo de filhos (ramificações) que um nó de uma árvore pode possuir.

## Conexões

- [[Banco de Dados e Persistência (MOC)]] — índices B-Tree / B+Tree são a base de desempenho em consultas SQL.
- [[JDBC]] — consultas SQL com `WHERE` por faixa e `ORDER BY` se beneficiam diretamente de índices em árvore.
- [[Tabelas Hash (HashMap e HashSet)]] — contraste clássico entre $O(1)$ sem ordenação (`HashMap`) e $O(\log n)$ ordenado (`TreeMap`).
- [[Grafos (Graph)]] — toda árvore é um caso especial de grafo conexo e acíclico.
- [[Pilhas (Stack)]] — empregada em percursos iterativos (*in-order*, *pre-order*, *post-order*) sem risco de `StackOverflowError`.
- [[Filas (Queue e Deque)]] — empregada no percurso em largura (*level-order*) e na estrutura de Heap (`PriorityQueue`).
- [[TDD]] — testes de fronteira validam precisão de intervalos em `subMap`, `floorEntry` e `ceilingEntry`.

## Referências

- **Oracle.** *Java SE 21 — `TreeMap` e `NavigableMap` API Docs* — https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/TreeMap.html
- **Cormen, Thomas H. et al.** *Introduction to Algorithms (CLRS)* (4th ed.) — Capítulos 12 (*Binary Search Trees*), 13 (*Red-Black Trees*) e 18 (*B-Trees*).
- **Sedgewick, Robert; Wayne, Kevin.** *Algorithms* (4th ed.) — Seção 3.3: *Balanced Search Trees*.
- **Kleppmann, Martin.** *Designing Data-Intensive Applications* — Capítulo 3: *Storage and Retrieval (B-Trees)*.
- **Bloch, Joshua.** *Effective Java* (3rd ed.) — Item 14: *Consider implementing Comparable*.
