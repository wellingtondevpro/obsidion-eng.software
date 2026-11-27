---
title: "Estruturas de Dados (MOC)"
tags:
  - estruturas-de-dados
  - algoritmos
  - big-o
  - java
  - engenharia-de-software
  - moc
tipo: mapa-de-conteudo
---

# Estruturas de Dados

**Estruturas de Dados** são formas organizadas de armazenar, acessar e manipular dados na memória para resolver problemas com eficiência de tempo e espaço (**Complexidade Big-O**). Escolher a estrutura certa impacta diretamente a latência de APIs, o consumo de memória da JVM, a indexação de bancos de dados, filas de mensageria e algoritmos de negócio.

> [!info] Panorama rápido (Complexidade média)
> | Estrutura | Acesso | Busca | Inserção | Remoção | Implementação Java comum |
> | :--- | :---: | :---: | :---: | :---: | :--- |
> | [[Arrays e Listas (ArrayList vs LinkedList)|ArrayList]] | $O(1)$ | $O(n)$ | $O(1)^*$ | $O(n)$ | `ArrayList<T>` |
> | [[Arrays e Listas (ArrayList vs LinkedList)|LinkedList]] | $O(n)$ | $O(n)$ | $O(1)$ nas pontas | $O(1)$ nas pontas | `LinkedList<T>` |
> | [[Pilhas (Stack)|Pilha (LIFO)]] | $O(n)$ | $O(n)$ | $O(1)$ topo | $O(1)$ topo | `ArrayDeque<T>` |
> | [[Filas (Queue e Deque)|Fila (FIFO)]] | $O(n)$ | $O(n)$ | $O(1)$ fim | $O(1)$ início | `ArrayDeque<T>` / `PriorityQueue<T>` |
> | [[Tabelas Hash (HashMap e HashSet)|Tabela Hash]] | — | $O(1)$ médio | $O(1)$ médio | $O(1)$ médio | `HashMap<K,V>` / `HashSet<T>` |
> | [[Árvores (Árvore Binária e BST)|Árvore Balanceada]] | — | $O(\log n)$ | $O(\log n)$ | $O(\log n)$ | `TreeMap<K,V>` / `TreeSet<T>` |
> | [[Grafos (Graph)|Grafo (Lista Adj.)]] | — | $O(V + E)$ | $O(1)$ | $O(V + E)$ | `Map<V, List<Edge>>` |

*\*Inserção no final do `ArrayList` é $O(1)$ amortizado.*

## Visão visual das conexões

```mermaid
graph TD
    ED["Estruturas de Dados"] --> LIN["Estruturas Lineares"]
    ED --> NLIN["Não Lineares e Associativas"]
    LIN --> ARR["Arrays e Listas (ArrayList vs LinkedList)"]
    LIN --> PIL["Pilhas (Stack - LIFO)"]
    LIN --> FIL["Filas (Queue e Deque - FIFO)"]
    NLIN --> HASH["Tabelas Hash (HashMap e HashSet)"]
    NLIN --> ARV["Árvores (BST / Red-Black / B-Tree)"]
    NLIN --> GRF["Grafos (Vértices e Arestas)"]
    FIL -->|"Base conceitual para"| WA["Workers Assíncronos"]
    ARV -->|"Índices B-Tree em"| BD["Banco de Dados e Persistência (MOC)"]
    GRF -->|"Resolução de dependências"| SB["Spring Beans"]
```

## Trilha de estudo sugerida

1. Comece pelas estruturas lineares: [[Arrays e Listas (ArrayList vs LinkedList)]], [[Pilhas (Stack)]] e [[Filas (Queue e Deque)]].
2. Avance para busca em tempo constante em [[Tabelas Hash (HashMap e HashSet)]], dominando o contrato `equals()`/`hashCode()`.
3. Estude hierarquias e ordenação logarítmica em [[Árvores (Árvore Binária e BST)]].
4. Feche com redes, buscas (BFS/DFS) e dependências em [[Grafos (Graph)]].

## Notas conectadas

- [[Arrays e Listas (ArrayList vs LinkedList)]] — memória contígua, *CPU cache locality*, nós encadeados e quando escolher cada coleção em Java.
- [[Pilhas (Stack)]] — estrutura LIFO, *call stack* da JVM, *undo/redo* e por que preferir `ArrayDeque` a `java.util.Stack`.
- [[Filas (Queue e Deque)]] — estrutura FIFO, `Deque`, `PriorityQueue` (*Heap*), `BlockingQueue` e base para mensageria.
- [[Tabelas Hash (HashMap e HashSet)]] — função de hash, *load factor*, colisões, *treeification* no Java 8+, contrato `equals()`/`hashCode()` e `ConcurrentHashMap`.
- [[Árvores (Árvore Binária e BST)]] — hierarquias, travessias, busca $O(\log n)$, `TreeMap` (Red-Black) e *B-Trees* em bancos de dados.
- [[Grafos (Graph)]] — vértices, arestas, lista vs. matriz de adjacência, BFS, DFS, detecção de ciclos e ordenação topológica.
- [[Workers Assíncronos]] — aplicação prática de filas (*FIFO* / *Dead-Letter Queue*) em processamento em segundo plano.
- [[Spring Beans]] — uso de grafos acíclicos dirigidos (DAG) pelo container Spring para resolver dependências entre beans.
