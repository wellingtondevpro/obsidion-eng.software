---
title: "Arrays e Listas (ArrayList vs LinkedList)"
aliases:
  - "ArrayList"
  - "LinkedList"
  - "Arrays"
  - "Lista Encadeada"
  - "Array Dinâmico"
  - "List em Java"
tags:
  - estruturas-de-dados
  - arrays
  - listas
  - arraylist
  - linkedlist
  - java
  - engenharia-de-software
tipo: conceito
status: em-estudo
criado: 2026-11-27
---

# Arrays e Listas (ArrayList vs LinkedList)

> [!abstract] Resumo
> **Arrays** e **`ArrayList`** armazenam elementos em blocos contíguos de memória, garantindo acesso direto por índice em $O(1)$ e excelente localidade de cache da CPU. Já **`LinkedList`** organiza elementos em nós duplamente encadeados dispersos no *heap*, oferecendo inserção nas extremidades em $O(1)$, mas penalizando leituras aleatórias em $O(n)$ e consumo de memória.

Parte de: [[Estruturas de Dados (MOC)]]

## Objetivos de aprendizagem

Ao estudar este material, você deverá ser capaz de:
- Explicar como o layout de memória contígua vs. nós encadeados impacta a localidade de cache (*CPU cache locality*) e o desempenho real na JVM.
- Comparar rigorosamente a complexidade Big-O de tempo e espaço entre array primitivo, `ArrayList`, `LinkedList` e `CopyOnWriteArrayList`.
- Descrever o mecanismo interno de redimensionamento (`grow()` em 1,5x) e o contador estrutural `modCount` do `ArrayList`.
- Implementar serviços em **Java 21** que aplicam pré-alocação, programação orientada à interface `List<T>` e cópias defensivas imutáveis.
- Prevenir falhas comuns de produção como `ConcurrentModificationException`, sobrecarga de *boxing* e vazamento de coleções mutáveis.

## Conceito e Funcionamento

### Layout em memória e localidade de cache da CPU

Processadores modernos não buscam apenas 1 byte por vez na RAM: eles carregam blocos inteiros chamados **linhas de cache** (*cache lines*, tipicamente 64 bytes) para os níveis L1/L2/L3.

- **Array primitivo (`int[]`)**: armazena os valores diretamente lado a lado na memória. Uma única linha de cache de 64 bytes comporta até 16 inteiros de 32 bits, permitindo pré-busca (*prefetching*) extremamente rápida.
- **`ArrayList<T>`**: encapsula um `Object[] elementData` contíguo. As referências ficam lado a lado (com *Compressed OOPs* na JVM de 64 bits, cada referência ocupa 4 bytes). Quando o array enche, a JVM aloca um novo array com **50% a mais de capacidade** (`oldCapacity + (oldCapacity >> 1)`) e copia os ponteiros via `Arrays.copyOf` (intrínseco nativo `System.arraycopy`), garantindo custo **amortizado $O(1)$** para `add(e)` no final.
- **`LinkedList<T>`**: cada elemento exige um objeto interno `Node<E>` separado no *heap* contendo 3 referências (`item`, `next`, `prev`) mais o cabeçalho do objeto (~24–32 bytes extras por elemento). Como os nós ficam espalhados pelo *heap*, percorrer a lista dispara *pointer chasing* e constantes *cache misses*.

```mermaid
flowchart LR
    subgraph Contiguo["ArrayList (Memória Contígua — Object[])"]
        direction LR
        A0["[0] ref → Ana"] --- A1["[1] ref → Bruno"] --- A2["[2] ref → Carla"] --- A3["[3] null (livre)"]
    end

    subgraph Encadeado["LinkedList (Nós Dispersos no Heap)"]
        direction LR
        N0["Node (prev:null | Ana | next)"] <--> N1["Node (prev | Bruno | next)"] <--> N2["Node (prev | Carla | next:null)"]
    end
```

### Tabela comparativa de complexidade (Tempo e Espaço)

| Operação / Aspecto | Array (`T[]`) | `ArrayList<T>` | `LinkedList<T>` | `CopyOnWriteArrayList<T>` |
| :--- | :--- | :--- | :--- | :--- |
| **Acesso por índice (`get(i)`)** | $O(1)$ | $O(1)$ (`RandomAccess`) | $O(n)$ (percorre da ponta mais próxima) | $O(1)$ (sem *lock*) |
| **Inserção no final (`add(e)`)** | N/A (tamanho fixo) | $O(1)$ amortizado / $O(n)$ no *resize* | $O(1)$ | $O(n)$ (copia todo o array) |
| **Inserção/remoção no início** | N/A | $O(n)$ (desloca elementos) | $O(1)$ | $O(n)$ |
| **Inserção/remoção no meio** | N/A | $O(n)$ (desloca via `arraycopy`) | $O(n)$ p/ buscar + $O(1)$ p/ religar | $O(n)$ |
| **Busca por valor (`contains`)** | $O(n)$ | $O(n)$ | $O(n)$ | $O(n)$ |
| **Espaço auxiliar por elemento** | 0 bytes extras | Referência + sobra até 50% | ~24–32 bytes extras (`Node`) | Cópia completa a cada escrita |

> [!tip] Visão de Mentor — Por que `LinkedList` raramente vence em Java?
> Mesmo quando você já possui um `ListIterator` no meio da coleção, o custo de *cache misses* e pressão no *Garbage Collector* dos nós da `LinkedList` costuma superar o deslocamento vetorizado (`System.arraycopy`) do `ArrayList`. Na prática: use **`ArrayList`** como lista padrão e **`ArrayDeque`** para filas ou pilhas.

> [!important] Interface marcadora `RandomAccess` e `modCount`
> `ArrayList` implementa `RandomAccess`, sinalizando a utilitários como `Collections.binarySearch` que o acesso indexado é $O(1)$. Além disso, `ArrayList` e `LinkedList` mantêm um contador interno `modCount`: se a lista sofrer alteração estrutural durante um `for-each` fora do próprio `Iterator.remove()`, a JVM lança `ConcurrentModificationException` (*fail-fast*).

## Exemplo prático na Engenharia de Software

Cenário real de backend: paginação, filtragem em lote e exposição segura de um catálogo de pedidos em memória, evitando realocações sucessivas (*resize*), vazamento de estado mutável e `ConcurrentModificationException`.

```java
package com.exemplo.catalogo;

import java.math.BigDecimal;
import java.util.ArrayList;
import java.util.List;
import java.util.Objects;

public record PedidoResumo(String id, String cliente, BigDecimal total, boolean ativo) {}

public class CatalogoPedidosService {

    private final List<PedidoResumo> pedidos;

    public CatalogoPedidosService(List<PedidoResumo> pedidosIniciais) {
        // Cópia defensiva: impede que alterações externas corrompam o estado interno
        this.pedidos = new ArrayList<>(Objects.requireNonNull(pedidosIniciais));
    }

    public List<PedidoResumo> listarAtivosAcimaDe(BigDecimal valorMinimo) {
        // Pré-alocação reduz realocações (grow) e pressão de GC em lotes grandes
        List<PedidoResumo> filtrados = new ArrayList<>(Math.min(pedidos.size(), 256));
        for (PedidoResumo pedido : pedidos) {
            if (pedido.ativo() && pedido.total().compareTo(valorMinimo) >= 0) {
                filtrados.add(pedido);
            }
        }
        return List.copyOf(filtrados); // Retorno imutável
    }

    public List<PedidoResumo> paginar(int pagina, int tamanhoPagina) {
        if (pagina < 0 || tamanhoPagina <= 0) {
            throw new IllegalArgumentException("Página >= 0 e tamanhoPagina > 0 são obrigatórios.");
        }
        int inicio = pagina * tamanhoPagina;
        if (inicio >= pedidos.size()) {
            return List.of();
        }
        int fim = Math.min(inicio + tamanhoPagina, pedidos.size());
        // subList compartilha o array interno; copiar desacopla a fatia da lista original
        return List.copyOf(pedidos.subList(inicio, fim));
    }

    public int removerInativos() {
        int antes = pedidos.size();
        // removeIf usa BitSet interno no ArrayList: O(n) em única passagem sem ConcurrentModificationException
        pedidos.removeIf(pedido -> !pedido.ativo());
        return antes - pedidos.size();
    }
}
```

## Segurança, Confiabilidade e Boas Práticas

- **Evite `ConcurrentModificationException`**: nunca chame `lista.remove(item)` dentro de um loop `for (T item : lista)`. Prefira `lista.removeIf(predicado)` (que no `ArrayList` compacta o array em $O(n)$ em uma única varredura) ou `Iterator.remove()`.
- **Concorrência explícita**: `ArrayList` e `LinkedList` **não são *thread-safe***. Para leituras massivas com escritas raras (ex.: lista de *listeners* ou regras em cache), use `CopyOnWriteArrayList`. Para alta concorrência com escrita frequente, prefira estruturas concorrentes adequadas (`ConcurrentLinkedQueue`, `ConcurrentHashMap`) ou sincronização no domínio.
- **Armadilha de `subList()`**: `List.subList(from, to)` retorna uma **visão** (*view*) apoiada na lista original. Retê-la em cache impede o *Garbage Collector* de coletar a lista inteira e qualquer alteração estrutural na lista-mãe invalida a fatia. Sempre materialize com `List.copyOf(...)` ou `new ArrayList<>(...)`.
- **Custo de *boxing* de primitivos**: `List<Integer>` armazena referências para objetos `Integer` (16 bytes cada) em vez de `int` (4 bytes), multiplicando o consumo de memória em 4x–5x. Em processamento numérico massivo, prefira arrays primitivos (`int[]`, `double[]`) ou `IntStream`.
- **Imutabilidade em fronteiras de API**: nunca retorne a instância interna mutável de um serviço ou entidade. Use `List.of(...)` ou `List.copyOf(...)` (que rejeitam `null` e bloqueiam mutação em tempo de execução).

> [!warning] `Arrays.asList(...)` vs. `List.of(...)`
> `Arrays.asList(a, b)` cria uma lista de **tamanho fixo** (lança `UnsupportedOperationException` em `add`/`remove`), mas permite `set(i, x)` e reflete mudanças no array original. Já `List.of(a, b)` é estruturalmente e conteudisticamente imutável e não aceita elementos `null`.

## Testes

Testes unitários em **JUnit 5** cobrindo bordas de paginação, imutabilidade, remoção em lote sem exceção de modificação concorrente e concorrência controlada:

```java
import org.junit.jupiter.api.Test;
import java.math.BigDecimal;
import java.util.List;
import static org.junit.jupiter.api.Assertions.*;

class CatalogoPedidosServiceTest {

    @Test
    void deveRetornarListaVaziaQuandoCatalogoEstiverVazioOuPaginaForaDoLimite() {
        var service = new CatalogoPedidosService(List.of());
        assertTrue(service.paginar(0, 10).isEmpty());

        var unico = new CatalogoPedidosService(List.of(
            new PedidoResumo("P1", "Ana", new BigDecimal("120.00"), true)
        ));
        assertEquals(1, unico.paginar(0, 10).size());
        assertTrue(unico.paginar(1, 10).isEmpty());
    }

    @Test
    void deveGarantirRetornoImutavelERemoverInativosSemConcurrentModification() {
        var service = new CatalogoPedidosService(List.of(
            new PedidoResumo("P1", "Ana", new BigDecimal("200.00"), true),
            new PedidoResumo("P2", "Bruno", new BigDecimal("50.00"), false),
            new PedidoResumo("P3", "Carla", new BigDecimal("300.00"), false)
        ));

        List<PedidoResumo> ativos = service.listarAtivosAcimaDe(new BigDecimal("100.00"));
        assertEquals(1, ativos.size());
        assertThrows(UnsupportedOperationException.class, () -> ativos.clear());

        assertEquals(2, service.removerInativos());
        assertEquals(1, service.paginar(0, 10).size());
    }

    @Test
    void deveValidarParametrosInvalidosNaPaginacao() {
        var service = new CatalogoPedidosService(List.of());
        assertThrows(IllegalArgumentException.class, () -> service.paginar(-1, 10));
        assertThrows(IllegalArgumentException.class, () -> service.paginar(0, 0));
    }
}
```

## Checklist

- [ ] Variáveis, parâmetros e retornos declarados pela interface `List<T>` (não pela classe concreta).
- [ ] `ArrayList` adotada como implementação padrão para listas sequenciais e leitura frequente.
- [ ] Capacidade inicial informada (`new ArrayList<>(n)`) quando o tamanho aproximado for conhecido.
- [ ] Remoções condicionais feitas com `removeIf(...)` ou `Iterator.remove()`, nunca dentro de `for-each`.
- [ ] Coleções internas protegidas com cópia defensiva e expostas via `List.copyOf(...)`.
- [ ] `subList(...)` materializada antes de ser armazenada ou retornada fora do escopo do método.
- [ ] Uso de `CopyOnWriteArrayList` restrito a coleções pequenas com leituras dominantes e escritas raras.

## Glossário

- **Localidade de cache (*Cache Locality*)**: propriedade em que dados acessados em sequência residem próximos na memória RAM, aproveitando o carregamento em bloco nas linhas de cache da CPU.
- **Custo amortizado**: média do custo de uma operação ao longo de uma sequência de execuções; no `ArrayList`, cópias esporádicas de $O(n)$ se diluem em $O(1)$ por inserção.
- ***Fail-Fast Iterator***: iterador que detecta alterações estruturais concorrentes via `modCount` e lança `ConcurrentModificationException` imediatamente.
- **Boxing / Unboxing**: conversão automática entre tipos primitivos (`int`) e classes *wrapper* (`Integer`), gerando alocação de objetos no *heap*.
- **Cópia defensiva**: duplicação de uma coleção na entrada ou saída de um componente para impedir mutações indesejadas por terceiros.

## Conexões

- [[Interfaces e Polimorfismo em Java]] — programar contra `List<T>` desacopla o código da implementação concreta.
- [[Pilhas (Stack)]] — utiliza arrays circulares (`ArrayDeque`) para evitar a sobrecarga de nós encadeados.
- [[Filas (Queue e Deque)]] — `LinkedList` e `ArrayDeque` implementam `Deque`, com vantagem prática para o array circular.
- [[Tabelas Hash (HashMap e HashSet)]] — combina array de *buckets* com listas/árvores para reduzir buscas de $O(n)$ para $O(1)$.
- [[JDBC]] — consultas com `JdbcTemplate.query(...)` e repositórios retornam coleções `List<T>`.
- [[Confiabilidade]] — cópias defensivas e imutabilidade evitam corrupção de estado em produção.
- [[TDD]] — testes de fronteira garantem paginação, ordenação e remoção segura.

## Referências

- **Oracle.** *Java SE 21 — `ArrayList` e `LinkedList` API Docs* — https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/ArrayList.html
- **Oracle.** *The Java Tutorials — List Implementations* — https://docs.oracle.com/javase/tutorial/collections/implementations/list.html
- **Bloch, Joshua.** *Effective Java* (3rd ed.) — Itens 28 (*Prefer lists to arrays*), 50 (*Make defensive copies when needed*) e 64 (*Refer to objects by their interfaces*).
- **Cormen, Thomas H. et al.** *Introduction to Algorithms (CLRS)* (4th ed.) — Capítulo 10: *Elementary Data Structures* e Capítulo 17: *Amortized Analysis*.
- **Sedgewick, Robert; Wayne, Kevin.** *Algorithms* (4th ed.) — Seção 1.3: *Bags, Queues, and Stacks*.
