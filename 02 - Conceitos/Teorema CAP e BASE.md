---
title: "Teorema CAP e BASE"
aliases:
  - "Teorema CAP"
  - "Teorema PACELC"
  - "Modelo BASE"
  - "Consistência Eventual"
  - "Sistemas Distribuídos CAP"
tags:
  - teorema-cap
  - pacelc
  - base
  - sistemas-distribuidos
  - banco-de-dados
  - arquitetura-de-software
  - engenharia-de-software
tipo: conceito
status: em-estudo
criado: 2026-11-27
---

# Teorema CAP e BASE

> [!abstract] Resumo
> O **Teorema CAP** demonstra que, diante de uma **partição de rede (P)** em um sistema de dados distribuído, é impossível garantir simultaneamente **Consistência forte / Linearizabilidade (C)** e **Disponibilidade total (A)**. Como falhas de rede são inevitáveis em produção, arquitetos precisam decidir entre **CP** (recusar operações para preservar consistência, alinhado a [[Transações e ACID|ACID]]) ou **AP** (continuar respondendo com consistência eventual, alinhado ao modelo **BASE**).

Parte de: [[Banco de Dados e Persistência (MOC)]]

## Objetivos de aprendizagem

Ao estudar este material, você deverá ser capaz de:
- Definir formalmente **Consistência (Linearizabilidade)**, **Disponibilidade** e **Tolerância a Partições**, explicando por que "CA" não existe em redes distribuídas reais.
- Estender o raciocínio do CAP usando o **Teorema PACELC** (latência vs. consistência mesmo sem partições de rede).
- Comparar **CP (ACID)** e **AP (BASE)** com exemplos de bancos de dados e requisitos de domínio.
- Projetar módulos híbridos em **Java 21 + Spring Boot** (ex.: pagamento CP + catálogo AP) lidando com falhas de rede, quórum e *split-brain*.
- Testar degradação controlada e comportamento sob partição simulada de rede.

## Conceito e Funcionamento

### As três propriedades do CAP (com rigor formal)

- **C — Consistência (*Linearizability*)**: toda leitura retorna o valor da escrita mais recente confirmada (ou erro), fazendo o cluster se comportar como se existisse uma única cópia dos dados.
- **A — Disponibilidade (*Availability*)**: toda requisição recebida por um nó **não falho** deve receber uma resposta válida (não erro), sem garantia de conter a escrita mais recente.
- **P — Tolerância a Partições (*Partition Tolerance*)**: o sistema continua operando mesmo quando mensagens entre nós são atrasadas ou perdidas por falhas na rede.

### Estendendo o CAP: o Teorema PACELC

O CAP descreve apenas o que ocorre **durante uma partição**. Daniel Abadi formulou o **PACELC** para cobrir também a operação normal:
> Se houver **P**artição, escolha entre **A** (Disponibilidade) e **C** (Consistência); **E**lse (em operação normal), escolha entre **L** (baixa Latência) e **C** (Consistência forte via replicação síncrona).

### Fluxo de decisão arquitetural (CAP + PACELC)

```mermaid
flowchart TD
    REQ["Requisição em Sistema Distribuído"] --> PART{"Há Partição de Rede (P)?"}
    PART -->|"Sim (Falha de rede entre nós)"| CAP{"Prioridade do Domínio"}
    CAP -->|"CP: Consistência Forte"| CP["Rejeita escrita/leitura no lado sem quórum (503)"]
    CAP -->|"AP: Alta Disponibilidade"| AP["Responde localmente com estado potencialmente defasado"]
    AP --> REC["Reconciliação assíncrona após cura da partição (BASE)"]
    PART -->|"Não (Operação normal - E)"| ELC{"Trade-off Latência vs Consistência"}
    ELC -->|"EL: Baixa Latência"| ASYNC["Replicação assíncrona (responde rápido)"]
    ELC -->|"EC: Consistência Forte"| SYNC["Replicação síncrona / Quórum (W + R > N)"]
```

### Tabela comparativa: CP vs. AP vs. PACELC (e ACID vs. BASE)

| Dimensão | **CP (ACID / PC-EC)** | **AP (BASE / PA-EL)** | **Configurável por Quórum** |
| :--- | :--- | :--- | :--- |
| **Durante partição (P)** | Bloqueia ou retorna erro em nós sem maioria | Aceita leituras/escritas em todos os nós | Depende de $W$ (escrita) e $R$ (leitura) |
| **Sem partição (E)** | Prioriza consistência (replicação síncrona) | Prioriza baixa latência (replicação assíncrona) | Ajustável por operação |
| **Modelo mental** | **ACID** ([[Transações e ACID]]) | **BASE**: *Basically Available, Soft state, Eventual consistency* | Híbrido ($W + R > N$ tende a forte) |
| **Exemplos reais** | `etcd` ([[Kubernetes]]), ZooKeeper, PostgreSQL síncrono, CockroachDB | Apache Cassandra (padrão), Amazon DynamoDB (leitura eventual), DNS | MongoDB (`writeConcern`/`readConcern`), Cassandra (`QUORUM`) |
| **Uso típico** | Saldos financeiros, controle de estoque único, coordenação de cluster | Carrinho, catálogo, curtidas, feeds, caches distribuídos | Plataformas multirregião com SLAs distintos |

> [!warning] Visão de Mentor — O "C" do CAP não é o "C" do ACID!
> Em [[Transações e ACID]], **C** significa preservar regras e *constraints* do banco (invariantes). No **Teorema CAP**, **C** significa **Linearizabilidade** (recência global das leituras entre réplicas). Confundir os dois conceitos é um erro clássico em entrevistas de arquitetura.

> [!tip] Nunca diga "escolhi CA" em arquiteturas distribuídas
> Em redes reais (AWS, datacenters, múltiplas VPSs), cabos rompem, *switches* falham e pausas de *Garbage Collector* isolam nós. Como **P** não é opcional, a decisão real é **como o sistema reage quando P acontece**: sacrifica **A** (torna-se **CP**) ou sacrifica **C** (torna-se **AP**). E dentro de um mesmo produto, módulos diferentes fazem escolhas diferentes!

## Exemplo prático na Engenharia de Software

Arquitetura híbrida em **Java 21 + Spring Boot 3** para um e-commerce: o módulo de **Pagamentos** aplica postura **CP** (*fail-fast* com `503 Service Unavailable` se o primário ACID estiver indisponível), enquanto o módulo de **Catálogo** aplica postura **AP/BASE** servindo cache/réplica local com cabeçalho de controle ([[Protocolo HTTP, URL, Headers e ETag]]).

```java
package com.exemplo.ecommerce.catalogo;

import org.springframework.dao.DataAccessException;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.math.BigDecimal;
import java.time.Instant;
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;

public record ProdutoView(String sku, String nome, BigDecimal preco, boolean dadosEmCache, Instant atualizadoEm) {}

@RestController
@RequestMapping("/api")
public class EstrategiaCapController {

    private final Map<String, ProdutoView> cacheLocal = new ConcurrentHashMap<>();
    private final CatalogoRepository catalogoRepository;
    private final PagamentoService pagamentoService;

    public EstrategiaCapController(CatalogoRepository catalogoRepository, PagamentoService pagamentoService) {
        this.catalogoRepository = catalogoRepository;
        this.pagamentoService = pagamentoService;
    }

    // Módulo AP / BASE: prioriza disponibilidade durante falha parcial do banco primário
    @GetMapping("/produtos/{sku}")
    public ResponseEntity<ProdutoView> consultarProduto(@PathVariable String sku) {
        try {
            ProdutoView atualizado = catalogoRepository.buscarDoBanco(sku);
            cacheLocal.put(sku, atualizado);
            return ResponseEntity.ok(atualizado);
        } catch (DataAccessException ex) {
            // Degradação controlada (AP): serve último estado conhecido em vez de derrubar a vitrine
            ProdutoView fallback = cacheLocal.get(sku);
            if (fallback != null) {
                ProdutoView stale = new ProdutoView(
                    fallback.sku(), fallback.nome(), fallback.preco(), true, fallback.atualizadoEm()
                );
                return ResponseEntity.ok()
                    .header("X-Data-Consistency", "eventual-fallback")
                    .body(stale);
            }
            return ResponseEntity.status(HttpStatus.SERVICE_UNAVAILABLE).build();
        }
    }

    // Módulo CP / ACID: jamais aceita escrita sem consenso/primário saudável
    @PostMapping("/pagamentos")
    public ResponseEntity<Void> processarPagamento(@RequestBody PagamentoCommand cmd) {
        try {
            pagamentoService.debitarComConsistenciaForte(cmd);
            return ResponseEntity.status(HttpStatus.CREATED).build();
        } catch (DataAccessException ex) {
            // Sacrifica disponibilidade (A) para proteger consistência (C) contra gasto duplo
            return ResponseEntity.status(HttpStatus.SERVICE_UNAVAILABLE).build();
        }
    }
}
```

## Segurança, Confiabilidade e Boas Práticas

- **Prevenção de *Split-Brain***: se um cluster de 2 nós sofrer partição e ambos se promoverem a primário, ocorrerão escritas divergentes irreversíveis. Use sempre **número ímpar de nós votantes** (3 ou 5) com algoritmos de consenso (*Raft* / *Paxos*, como no `etcd`) para exigir quórum ($\lfloor N/2 \rfloor + 1$) e adote *fencing tokens*.
- **Resolução de conflitos em sistemas AP**: quando dois nós aceitam escritas simultâneas durante uma partição, defina explicitamente a estratégia de convergência — *Last-Write-Wins* (cuidado com relógios dessincronizados / *clock skew*), *CRDTs* ou reconciliação baseada em regras de domínio.
- **Idempotência obrigatória**: em cenários AP/BASE, eventos de sincronização podem ser reentregues após a cura da partição. Toda operação assíncrona deve ser idempotente (como em [[Webhook]]).
- **Read-Your-Own-Writes**: mesmo em sistemas eventualmente consistentes, roteie as leituras imediatas do próprio autor da escrita para o primário (ou use *session tokens*), evitando a frustração de o usuário salvar um cadastro e não vê-lo ao recarregar a página.
- **Não prometa o impossível em SLAs**: prometer "consistência forte global + latência < 10 ms + 100% de disponibilidade" viola simultaneamente CAP e a velocidade da luz (PACELC).

## Testes

- **Injeção de falhas de rede (Chaos / Toxiproxy + Testcontainers)**: insira um proxy **Toxiproxy** entre a aplicação Spring Boot e o PostgreSQL/Redis para simular latência extrema ou corte total de conexão (*partition*).
  - Verifique que o endpoint **CP** (`/api/pagamentos`) retorna `503` sem gravar estado parcial nem duplicar cobrança.
  - Verifique que o endpoint **AP** (`/api/produtos/{sku}`) aciona o fallback, retorna `200 OK` com `X-Data-Consistency: eventual-fallback` e reconverge assim que a rede é restabelecida.
- **Testes de reconciliação e idempotência**: simule reentrega duplicada e fora de ordem de eventos de sincronização garantindo convergência para o mesmo estado final.

## Checklist

- [ ] Requisitos de consistência vs. disponibilidade classificados por contexto delimitado (módulo), não para o sistema inteiro de forma única.
- [ ] Operações financeiras, saldos e autorizações modeladas como **CP / ACID**.
- [ ] Clusters de coordenação/banco configurados com número ímpar de nós (quórum) para evitar *split-brain*.
- [ ] Estratégia explícita de resolução de conflitos e idempotência definida para dados **AP / BASE**.
- [ ] *Timeouts* e *circuit breakers* configurados para falhar rápido em partições sem travar threads.
- [ ] Experiência *Read-Your-Own-Writes* considerada quando houver réplicas de leitura assíncronas.
- [ ] Cenários de partição e fallback validados em testes automatizados.

## Glossário

- **Linearizabilidade**: garantia de que todas as operações parecem ocorrer instantaneamente em uma linha do tempo global única (o **C** do CAP).
- **Partição de Rede**: falha de comunicação que divide um cluster distribuído em subgrupos incapazes de trocar mensagens entre si.
- **Split-Brain**: estado crítico em que duas metades isoladas de um cluster acreditam ser o líder/primário simultaneamente, gerando corrupção de dados.
- **Consistência Eventual**: garantia de que, na ausência de novas atualizações, todas as réplicas convergirão eventualmente para o mesmo valor.
- **PACELC**: extensão do Teorema CAP que inclui o *trade-off* entre Latência (L) e Consistência (C) quando não há partição (E).
- **Quórum**: número mínimo de nós ($W + R > N$) necessários para validar uma escrita ou leitura com garantia de sobreposição.

## Conexões

- [[Transações e ACID]] — base transacional dos sistemas **CP**.
- [[Níveis de Isolamento e Concorrência]] — controle de concorrência dentro de um banco antes mesmo da distribuição entre nós.
- [[Disponibilidade]] — o pilar **A** do CAP e técnicas de resiliência e failover.
- [[Confiabilidade]] — decisões explícitas de CAP/PACELC evitam surpresas catastróficas sob falhas de rede.
- [[Integridade]] — protegida pela escolha CP em fluxos críticos e por reconciliação em fluxos AP.
- [[Kubernetes]] — utiliza o `etcd` (algoritmo Raft, **CP**) para armazenar o estado oficial do cluster sem *split-brain*.
- [[Protocolo HTTP, URL, Headers e ETag]] — cabeçalhos de cache e `ETag` apoiam consistência eventual e validação otimista em APIs.

## Referências

- **Gilbert, Seth; Lynch, Nancy.** *Brewer's Conjecture and the Feasibility of Consistent, Available, Partition-Tolerant Web Services* (ACM SIGACT News, 2002).
- **Brewer, Eric.** *CAP Twelve Years Later: How the "Rules" Have Changed* (IEEE Computer, 2012).
- **Abadi, Daniel.** *Problems with CAP, and Yahoo's Little Known NoSQL System (PACELC)* — https://dbmsmusings.blogspot.com/2010/04/problems-with-cap-and-yahoos-little.html
- **Kleppmann, Martin.** *Designing Data-Intensive Applications* (Capítulo 9: *Consistency and Consensus*). O'Reilly Media, 2017.
