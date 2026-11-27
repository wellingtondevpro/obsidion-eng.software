---
title: "Tabelas Hash (HashMap e HashSet)"
aliases:
  - "Tabela Hash"
  - "HashMap"
  - "HashSet"
  - "LinkedHashMap"
  - "ConcurrentHashMap"
  - "equals e hashCode"
tags:
  - estruturas-de-dados
  - hash-table
  - hashmap
  - hashset
  - concurrent-hashmap
  - java
  - engenharia-de-software
tipo: conceito
status: em-estudo
criado: 2026-11-27
---

# Tabelas Hash (HashMap e HashSet)

> [!abstract] Resumo
> **Tabela Hash (*Hash Table*)** armazena pares **chave → valor** mapeando cada chave a um índice de *bucket* por meio de uma função de hash, atingindo busca, inserção e remoção em tempo médio **$O(1)$**. Na JVM, dominar *buckets*, fator de carga, *treeification*, o contrato `equals()`/`hashCode()` e `ConcurrentHashMap` evita bugs silenciosos e gargalos críticos em produção.

Parte de: [[Estruturas de Dados (MOC)]]

## Objetivos de aprendizagem

Ao estudar este material, você deverá ser capaz de:
- Explicar o funcionamento interno do `HashMap` na JVM: array de *buckets* em potência de 2, *bit-spreading*, colisões, *resize* (`loadFactor = 0.75`) e *treeification* (Java 8+).
- Aplicar com rigor o contrato **`equals()` e `hashCode()`** e justificar por que chaves devem ser imutáveis.
- Comparar em tempo, espaço e concorrência `HashMap`, `LinkedHashMap`, `HashSet` e `ConcurrentHashMap`.
- Implementar um serviço de deduplicação idempotente e agregação concorrente em **Java 21** usando `record` e `ConcurrentHashMap`.
- Prevenir vulnerabilidades e falhas reais como *HashDoS*, chaves mutáveis, *rehashing* excessivo e condições de corrida em beans *singleton*.

## Conceito e Funcionamento

### Funcionamento interno do `HashMap` na JVM (Java 8+)

Internamente, `HashMap<K, V>` mantém um array contíguo de *buckets* (`Node<K,V>[] table`), cujo tamanho $n$ é sempre uma **potência de 2** (padrão inicial: 16). O acesso ocorre em quatro passos:

1. **Espalhamento (*Bit-Spreading*)**: a JVM calcula `h = key.hashCode()` e combina os bits superiores com os inferiores via `hash = h ^ (h >>> 16)` para reduzir colisões quando a tabela é pequena.
2. **Cálculo do índice**: em vez de usar módulo (`%`), calcula `(n - 1) & hash` — operação *bitwise* de 1 ciclo de CPU, possível justamente porque $n$ é potência de 2.
3. **Resolução de colisões (*Separate Chaining* + *Treeification*)**: chaves distintas podem cair no mesmo *bucket*. Inicialmente, o *bucket* encadeia nós em uma lista ligada ($O(k)$). A partir do Java 8, quando um *bucket* atinge **`TREEIFY_THRESHOLD = 8`** elementos **e** a capacidade total da tabela é ao menos **`MIN_TREEIFY_CAPACITY = 64`**, a lista é convertida em uma **Árvore Red-Black** (reduzindo o pior caso de $O(n)$ para $O(\log n)$). Se encolher para `UNTREEIFY_THRESHOLD = 6`, volta a ser lista.
4. **Redimensionamento (*Resize* / *Rehashing*)**: quando `size > capacidade * loadFactor` (padrão `0.75`, ou seja, 12 itens em capacidade 16), a tabela **dobra de tamanho** (`2x`) e redistribui os nós em $O(n)$.

> [!tip] `HashSet<E>` e `LinkedHashMap<K, V>` por baixo dos panos
> `HashSet<E>` é um *wrapper* direto sobre `HashMap<E, Object>`, armazenando os elementos como chaves associadas a um objeto sentinela `PRESENT`. Já `LinkedHashMap` mantém uma lista duplamente encadeada adicional entre todos os nós, preservando ordem de inserção ou de último acesso (`accessOrder = true`, base para caches **LRU**).

```mermaid
flowchart LR
    K["Chave (record / String)"] --> H["hash = h ^ (h >>> 16)"]
    H --> IDX["indice = (n - 1) & hash"]
    IDX --> B0["Bucket [0] → null"]
    IDX --> B1["Bucket [1] → Node(k1,v1) → Node(k4,v4)"]
    IDX --> B2["Bucket [2] → Red-Black Tree (>= 8 colisões e cap >= 64)"]
```

### Tabela comparativa de complexidade e características

| Estrutura | `get` / `contains` (Médio) | Pior Caso (Colisões) | `put` / `remove` (Médio) | Ordenação | *Thread-Safe* / `null` |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`HashMap<K, V>`** | $O(1)$ | $O(\log n)$ (Java 8+ c/ árvore) | $O(1)$ amortizado | Nenhuma | Não / aceita 1 chave `null` |
| **`HashSet<E>`** | $O(1)$ | $O(\log n)$ | $O(1)$ amortizado | Nenhuma | Não / aceita 1 `null` |
| **`LinkedHashMap<K, V>`** | $O(1)$ | $O(\log n)$ | $O(1)$ amortizado | Inserção ou acesso (LRU) | Não / aceita `null` |
| **`ConcurrentHashMap<K, V>`** | $O(1)$ (*lock-free*) | $O(\log n)$ | $O(1)$ (*lock* por *bucket*) | Nenhuma | Sim / **proíbe** `null` |

> [!important] Contrato obrigatório de `equals()` e `hashCode()`
> 1. Se `a.equals(b)` retorna `true`, então `a.hashCode() == b.hashCode()` **deve obrigatoriamente** ser `true`.
> 2. O contrário não é obrigatório: dois objetos diferentes podem ter o mesmo `hashCode()` (colisão válida, desempatada por `equals()`).
> 3. Sobrescrever `equals()` sem sobrescrever `hashCode()` faz `map.get(chave)` e `set.contains(obj)` retornarem `null`/`false` silenciosamente porque procuram no *bucket* errado.

## Exemplo prático na Engenharia de Software

Cenário real: **Indexador Idempotente e Agregador de Eventos** (como em receptores de [[Webhook]] rodando em beans *singleton* multi-thread), usando chave composta imutável (`record`) e operações atômicas do `ConcurrentHashMap`.

```java
package com.exemplo.eventos;

import java.util.Map;
import java.util.Objects;
import java.util.Set;
import java.util.concurrent.ConcurrentHashMap;

// record gera equals(), hashCode() e imutabilidade automaticamente
public record ChaveEvento(String provedor, String eventoId) {
    public ChaveEvento {
        Objects.requireNonNull(provedor, "Provedor obrigatório.");
        Objects.requireNonNull(eventoId, "eventoId obrigatório.");
    }
}

public class IndexadorEventosService {

    // Conjunto concorrente apoiado em ConcurrentHashMap para deduplicação em O(1)
    private final Set<ChaveEvento> eventosProcessados = ConcurrentHashMap.newKeySet();
    private final ConcurrentHashMap<String, Long> contagemPorTipo = new ConcurrentHashMap<>();

    public boolean registrarSeNovo(ChaveEvento chave, String tipoEvento) {
        Objects.requireNonNull(chave);
        Objects.requireNonNull(tipoEvento);

        // Operação atômica: evita race condition do padrão check-then-act (contains + add)
        boolean primeiroRegistro = eventosProcessados.add(chave);
        if (primeiroRegistro) {
            contagemPorTipo.merge(tipoEvento, 1L, Long::sum);
        }
        return primeiroRegistro;
    }

    public long totalPorTipo(String tipoEvento) {
        return contagemPorTipo.getOrDefault(tipoEvento, 0L);
    }

    public Map<String, Long> snapshotContagens() {
        // Cópia imutável para não expor o mapa concorrente interno
        return Map.copyOf(contagemPorTipo);
    }
}
```

## Segurança, Confiabilidade e Boas Práticas

- **Chaves mutáveis corrompem a tabela**: se você usar um objeto mutável (ex.: uma entidade JPA ou `List`) como chave e alterar um campo usado no `hashCode()` após inseri-lo, o objeto ficará "preso" no *bucket* antigo — `get()`, `containsKey()` e `remove()` nunca mais o encontrarão (vazamento de memória silencioso). Use sempre tipos imutáveis: `String`, `UUID`, `Integer` ou `record`.
- **Proteção contra *HashDoS***: em versões antigas ou linguagens sem *treeification* / *hash randomization*, um atacante podia enviar milhares de parâmetros HTTP com o mesmo hash, degradando o servidor para $O(n^2)$ e derrubando a CPU. A *treeification* do Java 8+ mitiga o pior caso para $O(\log n)$ (especialmente quando a chave implementa `Comparable`), mas limitar o tamanho máximo de entradas continua obrigatório.
- **Concorrência em beans `singleton` ([[Escopos de Beans no Spring]])**: usar `HashMap` compartilhado entre requisições concorrentes pode causar perda silenciosa de dados ou `ConcurrentModificationException` (e em JVMs legadas até loop infinito no *resize*). Use **`ConcurrentHashMap`** e prefira seus métodos atômicos (`putIfAbsent`, `computeIfAbsent`, `merge`) em vez de `if (!map.containsKey(k)) map.put(k, v)`.
- **Pré-dimensionamento correto (Java 19+)**: se você sabe que vai inserir 1.000 itens, `new HashMap<>(1000)` ainda fará *resize* ao atingir 750 (`0.75 * 1000`)! A partir do Java 19, use **`HashMap.newHashMap(1000)`** (ou `HashSet.newHashSet(1000)`), que calcula automaticamente a capacidade considerando o `loadFactor`.
- **Memória e *Cache Locality***: cada entrada de `HashMap` aloca um objeto `Node` (~32 bytes além da chave e do valor). Mapas de primitivos como `Map<Integer, Integer>` multiplicam o consumo de RAM por causa do *boxing*.

> [!warning] Atenção ao `computeIfAbsent` no `ConcurrentHashMap`
> A função passada para `computeIfAbsent` pode segurar o *lock* do *bucket* enquanto executa. **Nunca** execute chamadas de rede, consultas lentas ao banco ou atualização recursiva do mesmo mapa dentro de `computeIfAbsent` (risco de contenção severa ou `IllegalStateException: Recursive update`).

## Testes

Testes unitários em **JUnit 5** cobrindo mapa vazio, contrato `equals`/`hashCode`, colisões intencionais no mesmo *bucket* e concorrência sob múltiplas *threads*:

```java
import org.junit.jupiter.api.Test;
import java.util.HashMap;
import java.util.Map;
import java.util.concurrent.*;
import java.util.concurrent.atomic.AtomicInteger;
import static org.junit.jupiter.api.Assertions.*;

class IndexadorEventosServiceTest {

    // Chave de teste que força colisão no mesmo bucket (hashCode constante)
    record ChaveColisao(String valor) {
        @Override public int hashCode() { return 42; }
    }

    @Test
    void deveLidarComEstruturaVaziaEChavesComColisaoDeHash() {
        var service = new IndexadorEventosService();
        assertEquals(0L, service.totalPorTipo("payment.approved"));
        assertTrue(service.snapshotContagens().isEmpty());

        Map<ChaveColisao, String> mapa = new HashMap<>();
        mapa.put(new ChaveColisao("A"), "primeiro");
        mapa.put(new ChaveColisao("B"), "segundo");
        assertEquals(2, mapa.size());
        assertEquals("primeiro", mapa.get(new ChaveColisao("A")));
        assertEquals("segundo", mapa.get(new ChaveColisao("B")));
    }

    @Test
    void deveGarantirIdempotenciaSobAltaConcorrencia() throws Exception {
        var service = new IndexadorEventosService();
        var mesmaChave = new ChaveEvento("stripe", "evt_100");
        int threads = 16;
        AtomicInteger aceitos = new AtomicInteger();

        try (ExecutorService pool = Executors.newFixedThreadPool(threads)) {
            CountDownLatch inicio = new CountDownLatch(1);
            CountDownLatch fim = new CountDownLatch(threads);
            for (int i = 0; i < threads; i++) {
                pool.submit(() -> {
                    try {
                        inicio.await();
                        if (service.registrarSeNovo(mesmaChave, "payment.approved")) {
                            aceitos.incrementAndGet();
                        }
                    } catch (InterruptedException e) {
                        Thread.currentThread().interrupt();
                    } finally {
                        fim.countDown();
                    }
                });
            }
            inicio.countDown();
            assertTrue(fim.await(5, TimeUnit.SECONDS));
        }

        assertEquals(1, aceitos.get());
        assertEquals(1L, service.totalPorTipo("payment.approved"));
    }
}
```

## Checklist

- [ ] Chaves usadas em `HashMap`/`HashSet` são imutáveis (`String`, `UUID`, `record`).
- [ ] Classes usadas como chave implementam `equals()` e `hashCode()` de forma consistente.
- [ ] `HashMap.newHashMap(n)` utilizado quando a quantidade esperada de entradas é conhecida.
- [ ] `ConcurrentHashMap` adotada em qualquer mapa compartilhado por múltiplas *threads* (ex.: beans `singleton`).
- [ ] Operações compostas substituídas por métodos atômicos (`putIfAbsent`, `merge`, `computeIfAbsent`).
- [ ] Nenhum I/O bloqueante executado dentro de `computeIfAbsent` em `ConcurrentHashMap`.
- [ ] Testes automatizados cobrindo contrato `equals`/`hashCode`, colisões e concorrência.

## Glossário

- **Bucket**: posição do array interno da tabela hash onde ficam armazenadas as entradas cujo hash mapeou para aquele índice.
- **Colisão de Hash**: situação em que duas chaves distintas produzem o mesmo índice de *bucket*, exigindo desempate via `equals()`.
- **Load Factor (Fator de Carga)**: razão limite entre quantidade de elementos e capacidade do array (padrão `0.75`) que dispara o redimensionamento (*rehashing*).
- **Treeification**: otimização do `HashMap` (Java 8+) que converte um *bucket* com muitas colisões de lista encadeada para Árvore Red-Black.
- **HashDoS**: ataque de negação de serviço que envia chaves crafted para colidir propositalmente e degradar a tabela hash.

## Conexões

- [[Arrays e Listas (ArrayList vs LinkedList)]] — `HashMap` combina acesso $O(1)$ em array de *buckets* com encadeamento em colisões.
- [[Árvores (Árvore Binária e BST)]] — `HashMap` usa Red-Black Tree em colisões extremas; `TreeMap` troca $O(1)$ por ordenação em $O(\log n)$.
- [[Webhook]] — aplica conjuntos/índices por `eventId` para garantir deduplicação idempotente.
- [[Service Locator]] — mantém registro de serviços indexado por chave em tabela hash.
- [[Escopos de Beans no Spring]] — beans `singleton` exigem `ConcurrentHashMap` para estado compartilhado seguro.
- [[Disponibilidade]] — proteção contra *HashDoS* e contenção de *locks* preserva o tempo de resposta do serviço.
- [[TDD]] — testes de colisão e concorrência validam o contrato `equals`/`hashCode` e a atomicidade.

## Referências

- **Oracle.** *Java SE 21 — `HashMap` e `ConcurrentHashMap` API Docs* — https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/HashMap.html
- **Bloch, Joshua.** *Effective Java* (3rd ed.) — Itens 10 (*Obey the general contract when overriding equals*) e 11 (*Always override hashCode when you override equals*).
- **Cormen, Thomas H. et al.** *Introduction to Algorithms (CLRS)* (4th ed.) — Capítulo 11: *Hash Tables*.
- **Sedgewick, Robert; Wayne, Kevin.** *Algorithms* (4th ed.) — Seção 3.4: *Hash Tables*.
- **OpenJDK.** *JEP 180: Handle Frequent HashMap Collisions with Balanced Trees* — https://openjdk.org/jeps/180
