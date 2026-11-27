---
title: "Grafos (Graph)"
aliases:
  - "Grafo"
  - "Grafos"
  - "BFS e DFS"
  - "Ordenação Topológica"
  - "DAG"
  - "Lista de Adjacência"
tags:
  - estruturas-de-dados
  - grafos
  - bfs
  - dfs
  - dag
  - ordenacao-topologica
  - java
  - engenharia-de-software
tipo: conceito
status: em-estudo
criado: 2026-11-27
---

# Grafos (Graph)

> [!abstract] Resumo
> **Grafo** $G = (V, E)$ é uma estrutura de dados não linear composta por **vértices ($V$)** e **arestas ($E$)** capaz de modelar redes e relacionamentos arbitrários — como dependências entre [[Spring Beans]], pipelines de build, redes sociais, malhas viárias e grafos de conhecimento. Dominar **Lista de Adjacência**, **BFS**, **DFS**, **detecção de ciclos** e **Ordenação Topológica** resolve problemas centrais da Engenharia de Software.

Parte de: [[Estruturas de Dados (MOC)]]

## Objetivos de aprendizagem

Ao estudar este material, você deverá ser capaz de:
- Classificar grafos em direcionados, não direcionados, ponderados, cíclicos e **DAGs (*Directed Acyclic Graphs*)**.
- Comparar **Lista de Adjacência** e **Matriz de Adjacência** quanto a uso de memória, localidade de cache e complexidade Big-O.
- Explicar o funcionamento e as aplicações práticas de **BFS**, **DFS**, **Ordenação Topológica** e **Dijkstra**.
- Implementar em **Java 21** um resolvedor de dependências de módulos capaz de detectar ciclos e calcular ordem segura de inicialização e menor distância em saltos.
- Evitar falhas clássicas de produção como loops infinitos sem controle de `visitados`, `StackOverflowError` em DFS profundo e explosão de memória $O(V^2)$.

## Conceito e Funcionamento

### Representações em memória e localidade de cache

A escolha da representação define o consumo de memória e a velocidade dos algoritmos:
- **Lista de Adjacência (`Map<V, List<V>>`)**: armazena, para cada vértice, apenas seus vizinhos diretos. Ocupa **$O(V + E)$** de memória — indispensável para **grafos esparsos** (a imensa maioria dos sistemas reais: redes de microserviços, dependências de pacotes, malhas rodoviárias). Tem localidade de cache menor ao saltar entre listas no *heap*, mas evita iterar por milhões de zeros.
- **Matriz de Adjacência (`boolean[V][V]` ou `int[V][V]`)**: array bidimensional contíguo. Verifica se existe aresta entre `u` e `v` em **$O(1)$** com ótima *cache locality*, porém exige **$O(V^2)$** de espaço: para 100.000 vértices, seriam necessários ~10 GB mesmo que cada nó tenha apenas 3 vizinhos!

```mermaid
flowchart LR
    subgraph DAG["Grafo Direcionado de Dependências (DAG)"]
        API["API Gateway"] --> PED["PedidosService"]
        API --> AUTH["AuthService"]
        PED --> PAG["PagamentosService"]
        PED --> DB["DatabasePool"]
        AUTH --> DB
        PAG --> DB
    end
```

### Algoritmos fundamentais e tabela comparativa de complexidade

| Algoritmo | Estrutura auxiliar | Tempo (Lista Adj.) | Espaço | Aplicação principal na Engenharia |
| :--- | :--- | :--- | :--- | :--- |
| **BFS (*Breadth-First Search*)** | [[Filas (Queue e Deque)\|Queue]] + `Set` | $O(V + E)$ | $O(V)$ | Menor caminho em grafos **sem peso**, alcance em níveis |
| **DFS (*Depth-First Search*)** | [[Pilhas (Stack)\|Stack]] / Recursão | $O(V + E)$ | $O(V)$ | Detecção de ciclos, componentes conexos, *backtracking* |
| **Ordenação Topológica (Kahn / DFS)** | `Queue` (graus) ou DFS pós-ordem | $O(V + E)$ | $O(V)$ | Ordem de build (Maven/Gradle), inicialização de [[Spring Beans]] |
| **Dijkstra** | `PriorityQueue` (Min-Heap) | $O((V + E)\log V)$ | $O(V)$ | Menor caminho em grafos **ponderados sem pesos negativos** |

> [!important] Detecção de ciclos em grafos direcionados exige 3 estados (ou algoritmo de Kahn)
> Um simples `Set<V> visitados` **não basta** para detectar ciclos em grafos direcionados! Em um diamante (`A → B`, `A → C`, `B → D`, `C → D`), visitar `D` duas vezes não é ciclo. É preciso distinguir nós **em processamento na pilha atual** (`EM_ANDAMENTO`) de nós já **finalizados** (`CONCLUIDO`), ou usar o **algoritmo de Kahn** (se o número de nós ordenados ao final for menor que $|V|$, existe ciclo).

## Exemplo prático na Engenharia de Software

Cenário real: **Resolvedor de Ordem de Inicialização de Módulos/Serviços** (semelhante ao que o container de [[Injeção de Dependências no Spring]] ou ferramentas de build executam), combinando:
1. **Ordenação Topológica (Kahn)** em $O(V + E)$ — iterativa (imune a `StackOverflowError`) e com detecção automática de dependência circular.
2. **BFS** em $O(V + E)$ — calcula o menor número de saltos (*hops*) entre dois módulos para análise de impacto.

```java
package com.exemplo.dependencias;

import java.util.*;

public class ResolvedorDependencias {

    // Aresta A -> B significa: B depende de A (A precisa iniciar antes de B)
    private final Map<String, List<String>> dependentes = new HashMap<>();
    private final Set<String> modulos = new LinkedHashSet<>();

    public void registrarModulo(String modulo) {
        Objects.requireNonNull(modulo, "Módulo obrigatório.");
        modulos.add(modulo);
        dependentes.computeIfAbsent(modulo, k -> new ArrayList<>());
    }

    public void adicionarDependencia(String modulo, String dependeDe) {
        registrarModulo(modulo);
        registrarModulo(dependeDe);
        dependentes.get(dependeDe).add(modulo);
    }

    // Ordenação Topológica via Algoritmo de Kahn: O(V + E) sem risco de StackOverflowError
    public List<String> resolverOrdemInicializacao() {
        Map<String, Integer> grauEntrada = new HashMap<>();
        for (String m : modulos) {
            grauEntrada.put(m, 0);
        }
        for (List<String> vizinhos : dependentes.values()) {
            for (String dependente : vizinhos) {
                grauEntrada.merge(dependente, 1, Integer::sum);
            }
        }

        Queue<String> prontos = new ArrayDeque<>();
        for (Map.Entry<String, Integer> entry : grauEntrada.entrySet()) {
            if (entry.getValue() == 0) {
                prontos.offer(entry.getKey());
            }
        }

        List<String> ordem = new ArrayList<>(modulos.size());
        while (!prontos.isEmpty()) {
            String atual = prontos.poll();
            ordem.add(atual);
            for (String dependente : dependentes.getOrDefault(atual, List.of())) {
                int restante = grauEntrada.merge(dependente, -1, Integer::sum);
                if (restante == 0) {
                    prontos.offer(dependente);
                }
            }
        }

        if (ordem.size() != modulos.size()) {
            List<String> emCiclo = grauEntrada.entrySet().stream()
                .filter(e -> e.getValue() > 0)
                .map(Map.Entry::getKey)
                .toList();
            throw new IllegalStateException("Dependência circular detectada envolvendo: " + emCiclo);
        }
        return List.copyOf(ordem);
    }

    // BFS: menor distância em saltos entre origem e destino (O(V + E))
    public OptionalInt menorDistanciaEmSaltos(String origem, String destino) {
        if (!modulos.contains(origem) || !modulos.contains(destino)) {
            return OptionalInt.empty();
        }
        if (origem.equals(destino)) {
            return OptionalInt.of(0);
        }

        Set<String> visitados = new HashSet<>();
        Queue<Map.Entry<String, Integer>> fila = new ArrayDeque<>();
        visitados.add(origem);
        fila.offer(Map.entry(origem, 0));

        while (!fila.isEmpty()) {
            var atual = fila.poll();
            int distancia = atual.getValue();
            for (String vizinho : dependentes.getOrDefault(atual.getKey(), List.of())) {
                if (vizinho.equals(destino)) {
                    return OptionalInt.of(distancia + 1);
                }
                if (visitados.add(vizinho)) {
                    fila.offer(Map.entry(vizinho, distancia + 1));
                }
            }
        }
        return OptionalInt.empty();
    }
}
```

## Segurança, Confiabilidade e Boas Práticas

- **Controle obrigatório de `visitados`**: jamais percorra um grafo (BFS ou DFS) sem registrar os nós visitados em um `Set<V>` ($O(1)$) no momento do **enfileiramento** (e não apenas ao desenfileirar). Marcar tarde demais faz o mesmo nó entrar múltiplas vezes na fila, multiplicando o consumo de memória e causando loops infinitos em grafos cíclicos.
- **Evite `StackOverflowError` em DFS**: grafos com caminhos longos (ex.: 20.000 nós em cadeia) estouram a pilha da JVM se o DFS for recursivo. Prefira versões iterativas com `ArrayDeque` ou o **algoritmo de Kahn** para ordenação topológica.
- **Cuidado com grafos desconexos**: uma única execução de BFS/DFS partindo de um vértice `s` alcança apenas a componente conectada de `s`. Para processar o grafo completo, itere por todos os vértices ainda não presentes em `visitados`.
- **Limites de profundidade (*DoS* em consultas de grafo)**: em APIs que expõem travessias de grafo (ex.: "amigos de amigos" ou análise de impacto), sempre imponha um limite máximo de saltos (`maxDepth`) e de nós expandidos para impedir explosão combinatória e esgotamento de memória.
- **Arestas com peso negativo**: Dijkstra assume pesos $\ge 0$. Com pesos negativos, ele produz resultados silenciosamente errados — nesses casos, utilize **Bellman-Ford**.

> [!warning] Visão de Mentor — Dependências circulares em arquitetura de software
> Quando o container do Spring lança `BeanCurrentlyInCreationException`, ele acabou de detectar um ciclo no grafo de [[Spring Beans]]. Em vez de mascarar o sintoma com `@Lazy`, redesenhe o acoplamento extraindo uma interface ou um componente intermediário para devolver ao sistema a forma de um **DAG**.

## Testes

Testes unitários em **JUnit 5** cobrindo grafo vazio, grafo desconexo, DAG com ordenação topológica, detecção de ciclo (direto e indireto) e menor caminho com BFS:

```java
import org.junit.jupiter.api.Test;
import java.util.List;
import java.util.OptionalInt;
import static org.junit.jupiter.api.Assertions.*;

class ResolvedorDependenciasTest {

    @Test
    void deveLidarComGrafoVazioEModuloIsolado() {
        var grafo = new ResolvedorDependencias();
        assertTrue(grafo.resolverOrdemInicializacao().isEmpty());
        assertEquals(OptionalInt.empty(), grafo.menorDistanciaEmSaltos("A", "B"));

        grafo.registrarModulo("Unico");
        assertEquals(List.of("Unico"), grafo.resolverOrdemInicializacao());
        assertEquals(OptionalInt.of(0), grafo.menorDistanciaEmSaltos("Unico", "Unico"));
    }

    @Test
    void deveResolverOrdemTopologicaEMenorCaminhoEmDagDesconexo() {
        var grafo = new ResolvedorDependencias();
        grafo.adicionarDependencia("Pedidos", "Database");
        grafo.adicionarDependencia("Pagamentos", "Database");
        grafo.adicionarDependencia("API", "Pedidos");
        grafo.adicionarDependencia("API", "Pagamentos");
        grafo.registrarModulo("WorkerIsolado"); // componente desconexo

        List<String> ordem = grafo.resolverOrdemInicializacao();
        assertEquals(5, ordem.size());
        assertTrue(ordem.indexOf("Database") < ordem.indexOf("Pedidos"));
        assertTrue(ordem.indexOf("Pedidos") < ordem.indexOf("API"));
        assertTrue(ordem.contains("WorkerIsolado"));

        assertEquals(OptionalInt.of(2), grafo.menorDistanciaEmSaltos("Database", "API"));
        assertEquals(OptionalInt.empty(), grafo.menorDistanciaEmSaltos("Database", "WorkerIsolado"));
    }

    @Test
    void deveDetectarDependenciaCircularELancarExcecao() {
        var grafo = new ResolvedorDependencias();
        grafo.adicionarDependencia("A", "B");
        grafo.adicionarDependencia("B", "C");
        grafo.adicionarDependencia("C", "A");

        IllegalStateException ex = assertThrows(
            IllegalStateException.class,
            grafo::resolverOrdemInicializacao
        );
        assertTrue(ex.getMessage().contains("Dependência circular"));
    }
}
```

## Checklist

- [ ] Lista de Adjacência escolhida para grafos esparsos (evitando alocação $O(V^2)$ da matriz).
- [ ] Vértice marcado em `Set<V> visitados` no momento da descoberta/enfileiramento em BFS e DFS.
- [ ] Grafos direcionados com verificação de ciclo via algoritmo de Kahn ou DFS de 3 estados.
- [ ] Algoritmo iterativo (Kahn ou `ArrayDeque`) adotado quando a profundidade do grafo for imprevisível.
- [ ] Componentes desconexos e nós inexistentes tratados explicitamente.
- [ ] Limite de profundidade/expansão configurado em travessias expostas via API.
- [ ] Testes cobrindo grafo vazio, nó isolado, desconexo, ciclos e menor caminho.

## Glossário

- **Vértice (Nó) e Aresta**: entidades que representam os elementos do domínio e os relacionamentos (direcionados ou não) entre eles.
- **DAG (*Directed Acyclic Graph*)**: grafo direcionado sem ciclos, pré-requisito obrigatório para ordenação topológica.
- **Grau de Entrada (*In-Degree*)**: número de arestas direcionadas que chegam a um vértice (número de pré-requisitos pendentes no algoritmo de Kahn).
- **Lista de Adjacência**: representação que associa cada vértice à lista de seus vizinhos diretos em espaço $O(V + E)$.
- **Ordenação Topológica**: sequência linear dos vértices de um DAG em que toda aresta $u \rightarrow v$ garante que $u$ apareça antes de $v$.

## Conexões

- [[Filas (Queue e Deque)]] — estrutura usada pelo BFS, pelo algoritmo de Kahn e (`PriorityQueue`) pelo Dijkstra.
- [[Pilhas (Stack)]] — sustenta o algoritmo DFS iterativo e o *backtracking*.
- [[Tabelas Hash (HashMap e HashSet)]] — armazena listas de adjacência, graus de entrada e o conjunto `visitados` em $O(1)$.
- [[Árvores (Árvore Binária e BST)]] — toda árvore é um grafo conexo e acíclico.
- [[Injeção de Dependências no Spring]] — constrói o grafo de [[Spring Beans]] e valida ausência de ciclos no [[Ciclo de Vida de Beans no Spring|ciclo de vida]].
- [[Confiabilidade]] — detecção precoce de ciclos e limites de travessia evitam travamentos e `StackOverflowError`.
- [[TDD]] — testes de ciclos, grafos desconexos e caminhos mínimos asseguram corretude dos algoritmos.

## Referências

- **Cormen, Thomas H. et al.** *Introduction to Algorithms (CLRS)* (4th ed.) — Capítulos 20 (*Elementary Graph Algorithms*) e 22 (*Single-Source Shortest Paths*).
- **Sedgewick, Robert; Wayne, Kevin.** *Algorithms* (4th ed.) — Capítulo 4: *Graphs* — https://algs4.cs.princeton.edu/40graphs/
- **Oracle.** *Java SE 21 — Collections Framework Overview* — https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/doc-files/coll-overview.html
- **Spring.** *Spring Framework Reference — Dependencies and Circular Dependencies* — https://docs.spring.io/spring-framework/reference/core/beans/dependencies/factory-collaborators.html
