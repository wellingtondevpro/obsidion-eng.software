---
title: "Disponibilidade"
aliases:
  - "Availability"
  - "Alta Disponibilidade"
  - "High Availability"
  - "Resiliência Operacional"
tags:
  - seguranca-da-informacao
  - triade-cid
  - infraestrutura
  - alta-disponibilidade
  - resiliencia
  - spring-boot
  - java
  - engenharia-de-software
tipo: conceito
status: em-estudo
criado: 2026-11-27
---

# Disponibilidade

> [!abstract] Resumo
> **Disponibilidade (*Availability*)** é o princípio que garante que sistemas, serviços e informações estejam acessíveis, responsivos e operacionais no momento em que usuários autorizados precisarem deles — mesmo diante de falhas de hardware, picos de carga, deploys ou ataques.

Parte de: [[Segurança da Informação (MOC)]] | [[Infraestrutura e DevOps (MOC)]]

## Objetivos de aprendizagem

Ao estudar este material, você deverá ser capaz de:
- Explicar o pilar de **Disponibilidade** na Tríade CID e seu *trade-off* com Consistência no [[Teorema CAP e BASE|Teorema CAP]].
- Calcular disponibilidade a partir de **MTBF** e **MTTR** e interpretar os níveis de SLA (os "noves").
- Identificar e eliminar **Pontos Únicos de Falha (SPOF)** usando redundância, balanceamento de carga, *health checks* e *rate limiting*.
- Configurar *probes* (`liveness` e `readiness`), *graceful shutdown* e *Circuit Breaker* em **Java 21 + Spring Boot**.
- Definir metas realistas de recuperação de desastres (**RTO** e **RPO**) e estratégias de validação contínua.

## Conceito e Funcionamento

A disponibilidade mede a proporção do tempo em que um serviço atende requisições válidas conforme o esperado:

$$\text{Disponibilidade} = \frac{\text{MTBF}}{\text{MTBF} + \text{MTTR}}$$

Onde **MTBF** (*Mean Time Between Failures*) indica a frequência das falhas e **MTTR** (*Mean Time To Recovery*) indica a rapidez com que o serviço volta a operar. Na prática moderna (SRE), também se mede **disponibilidade baseada em requisições**: requisições bem-sucedidas divididas pelo total de requisições válidas.

### Arquitetura de Alta Disponibilidade (sem SPOF)

```mermaid
flowchart LR
    U["Usuários / Clientes"] --> W["WAF + Rate Limiter"]
    W --> LB["Load Balancer (Múltiplas Zonas)"]
    LB -->|"Readiness OK"| A1["Instância API 1 (Spring Boot)"]
    LB -->|"Readiness OK"| A2["Instância API 2 (Spring Boot)"]
    A1 --> DB1["Banco Primário"]
    A2 --> DB1
    DB1 -->|"Replicação"| DB2["Réplica Standby (Failover)"]
    DB1 -.->|"Backup Contínuo"| BK["Armazenamento Offsite (RPO/RTO)"]
```

### Tabela dos "Noves" de Disponibilidade (SLA)

| Meta de Disponibilidade | *Downtime* Máximo por Ano | *Downtime* Máximo por Mês | Arquitetura Típica Exigida |
| :--- | :--- | :--- | :--- |
| **99% (dois noves)** | ~3,65 dias | ~7,3 horas | Instância única com monitoramento e backup simples |
| **99,9% (três noves)** | ~8,77 horas | ~43,8 minutos | Balanceador + 2+ réplicas + deploy sem parada |
| **99,95%** | ~4,38 horas | ~21,9 minutos | Múltiplas zonas de disponibilidade (Multi-AZ) + failover automático |
| **99,99% (quatro noves)** | ~52,6 minutos | ~4,38 minutos | Multi-AZ ativo-ativo, automação de *self-healing*, *chaos testing* |
| **99,999% (cinco noves)** | ~5,26 minutos | ~26 segundos | Multi-região ativo-ativo, custo e complexidade elevadíssimos |

### Liveness Probe vs. Readiness Probe

| Sonda (*Probe*) | Pergunta que Responde | Ação do Orquestrador ([[Kubernetes]]) se Falhar | O que Verificar |
| :--- | :--- | :--- | :--- |
| **Liveness** | "O processo está vivo ou travado (*deadlock*)?" | **Reinicia** o container | Saúde interna da JVM/processo |
| **Readiness** | "Esta instância está pronta para receber tráfego?" | **Remove** do Load Balancer temporariamente | Banco de dados, fila, aquecimento de cache |

> [!warning] Armadilha clássica: colocar dependência externa na `liveness`
> Nunca faça a *liveness probe* falhar porque o banco de dados ou uma API externa caiu. Se fizer isso, o [[Kubernetes]] reiniciará todos os seus pods em cascata (*restart storm*), agravando a indisponibilidade. Dependências externas pertencem à **readiness probe** (ou degradação graciosa via *Circuit Breaker*).

> [!tip] Backup não testado não garante recuperação
> Defina claramente **RTO** (*Recovery Time Objective* — tempo máximo fora do ar) e **RPO** (*Recovery Point Objective* — perda máxima aceitável de dados) e execute exercícios periódicos de restauração em ambiente isolado.

## Exemplo prático na Engenharia de Software

Em **Java 21 + Spring Boot**, garantimos alta disponibilidade combinando **sondas de saúde customizadas**, **proteção contra falhas em cascata (*Circuit Breaker* + *Fallback*)** e ***graceful shutdown*** durante deploys.

### 1. `HealthIndicator` customizado para a `readiness`

```java
package com.exemplo.disponibilidade.health;

import org.springframework.boot.actuate.health.Health;
import org.springframework.boot.actuate.health.HealthIndicator;
import org.springframework.stereotype.Component;

import javax.sql.DataSource;
import java.sql.Connection;

@Component("bancoPrincipal")
public class BancoPrincipalHealthIndicator implements HealthIndicator {

    private final DataSource dataSource;

    public BancoPrincipalHealthIndicator(DataSource dataSource) {
        this.dataSource = dataSource;
    }

    @Override
    public Health health() {
        try (Connection conn = dataSource.getConnection()) {
            if (conn.isValid(2)) { // Timeout curto de 2 segundos para não travar a sonda
                return Health.up().withDetail("validacao", "conexao-ativa").build();
            }
            return Health.down().withDetail("motivo", "conexao-invalida").build();
        } catch (Exception e) {
            return Health.down(e).withDetail("motivo", "falha-ao-conectar").build();
        }
    }
}
```

### 2. Proteção com *Circuit Breaker* e degradação graciosa

```java
package com.exemplo.disponibilidade.catalogo;

import java.time.Clock;
import java.time.Duration;
import java.time.Instant;
import java.util.List;
import java.util.concurrent.atomic.AtomicInteger;
import java.util.concurrent.atomic.AtomicReference;

public class CatalogoResilienteService {

    private final CatalogoExternoClient client;
    private final Clock clock;
    private final int limiteFalhas;
    private final Duration tempoAbertura;

    private final AtomicInteger falhasConsecutivas = new AtomicInteger(0);
    private final AtomicReference<Instant> abertoAte = new AtomicReference<>(Instant.MIN);
    private volatile List<String> ultimoSnapshotCache = List.of("Plano Básico", "Plano Pro");

    public CatalogoResilienteService(
            CatalogoExternoClient client, Clock clock, int limiteFalhas, Duration tempoAbertura) {
        this.client = client;
        this.clock = clock;
        this.limiteFalhas = limiteFalhas;
        this.tempoAbertura = tempoAbertura;
    }

    public List<String> listarProdutosDisponiveis() {
        // Circuito aberto: falha rápido sem esgotar threads aguardando serviço fora do ar
        if (clock.instant().isBefore(abertoAte.get())) {
            return ultimoSnapshotCache;
        }
        try {
            List<String> produtos = client.buscarProdutos();
            falhasConsecutivas.set(0);
            ultimoSnapshotCache = List.copyOf(produtos);
            return produtos;
        } catch (RuntimeException e) {
            if (falhasConsecutivas.incrementAndGet() >= limiteFalhas) {
                abertoAte.set(clock.instant().plus(tempoAbertura));
            }
            return ultimoSnapshotCache; // Degradação graciosa preserva disponibilidade parcial
        }
    }

    public interface CatalogoExternoClient {
        List<String> buscarProdutos();
    }
}
```

### 3. Probes e *Graceful Shutdown* no `application.yml`

```yaml
server:
  shutdown: graceful # Aguarda requisições em andamento terminarem antes de encerrar a JVM

spring:
  lifecycle:
    timeout-per-shutdown-phase: 30s

management:
  endpoint:
    health:
      probes:
        enabled: true
      group:
        readiness:
          include: readinessState, bancoPrincipal
        liveness:
          include: livenessState # Mantém liveness isolada de dependências externas
```

## Segurança, Confiabilidade e Boas Práticas

- **Mitigação de DoS/DDoS e exaustão de recursos**: aplique *Rate Limiting* (por IP, usuário ou *tenant*) na borda (Nginx/API Gateway), limite tamanho máximo de payloads e defina limites estritos no pool de conexões [[JDBC]] e threads HTTP.
- **Zero-downtime deployments**: combine *graceful shutdown* com *rolling updates* no [[Kubernetes]] e migrações de banco retrocompatíveis (*Expand and Contract*), evitando indisponibilidade durante atualizações.
- **Cada "nove" custa exponencialmente mais**: sair de `99,9%` para `99,99%` exige automação, redundância Multi-AZ e disciplina operacional rigorosa. Use **Error Budget** (SLI/SLO) para decidir quando priorizar estabilidade sobre novas *features*.
- **Cuidado com *Thundering Herd***: quando um serviço ou cache volta do ar, milhares de clientes tentando reconectar simultaneamente podem derrubá-lo de novo. Combine cache escalonado com *backoff* e *jitter*.
- **Trade-off CAP**: diante de uma partição de rede em sistemas distribuídos ([[Teorema CAP e BASE]]), você precisa escolher conscientemente entre manter o serviço respondendo com dados potencialmente defasados (AP) ou recusar escritas para preservar consistência forte (CP).

## Testes

- **Testes unitários de resiliência (JUnit 5)**: verificar abertura do *Circuit Breaker* após N falhas, retorno do *fallback* sem chamar o cliente externo enquanto aberto e recuperação após o tempo de janela.
- **Testes de integração de probes (`MockMvc`)**: validar `/actuator/health/liveness` (`200 OK`) e `/actuator/health/readiness` (`503 Service Unavailable` quando o banco simulado falha).
- **Testes de carga e caos**: executar testes de carga/estresse (k6, JMeter) para mapear saturação e simular queda de réplicas para medir o tempo real de *failover* e *recovery*.

```java
import org.junit.jupiter.api.Test;
import java.time.*;
import java.util.List;
import java.util.concurrent.atomic.AtomicInteger;
import static org.junit.jupiter.api.Assertions.*;

class CatalogoResilienteServiceTest {

    @Test
    void deveAbrirCircuitoERetornarFallbackSemSobrecarga() {
        AtomicInteger chamadas = new AtomicInteger();
        CatalogoResilienteService.CatalogoExternoClient clientComFalha = () -> {
            chamadas.incrementAndGet();
            throw new RuntimeException("Timeout externo");
        };

        Clock relogioFixo = Clock.fixed(Instant.parse("2026-11-27T12:00:00Z"), ZoneOffset.UTC);
        var service = new CatalogoResilienteService(clientComFalha, relogioFixo, 2, Duration.ofSeconds(30));

        service.listarProdutosDisponiveis(); // 1ª falha
        service.listarProdutosDisponiveis(); // 2ª falha -> abre o circuito
        List<String> resultado = service.listarProdutosDisponiveis(); // Curto-circuito

        assertEquals(2, chamadas.get()); // 3ª chamada nem atingiu o cliente externo
        assertFalse(resultado.isEmpty());
    }
}
```

## Checklist

- [ ] Nenhum componente crítico (API, banco, load balancer, DNS) opera como Ponto Único de Falha (SPOF).
- [ ] `liveness` e `readiness` configuradas corretamente, sem dependências externas na `liveness`.
- [ ] *Graceful shutdown* habilitado para não interromper requisições em voo durante deploys.
- [ ] *Rate limiting*, limites de payload e *timeouts* explícitos ativos em endpoints públicos.
- [ ] Backups automatizados em local separado (*offsite*) com testes periódicos de restauração.
- [ ] Metas de **SLO**, **RTO** e **RPO** documentadas e alinhadas com o negócio.
- [ ] Monitoramento sintético e alertas ativos para queda de disponibilidade ou aumento de `5xx`.

## Glossário

- **SPOF (*Single Point of Failure*)**: componente único cuja falha interrompe todo o sistema.
- **SLI / SLO / SLA**: respectivamente, o indicador medido (*Indicator*), a meta interna (*Objective*) e o compromisso contratual (*Agreement*) de nível de serviço.
- **RTO (*Recovery Time Objective*)**: tempo máximo tolerável para restabelecer o serviço após um desastre.
- **RPO (*Recovery Point Objective*)**: janela máxima aceitável de perda de dados medida até o último ponto de backup válido.
- **Graceful Shutdown**: desligamento ordenado que rejeita novas requisições mas conclui as que já estão em processamento.
- **Failover**: transição automática ou manual de operação para uma réplica secundária quando a instância primária falha.

## Conexões

- [[Confiabilidade]] — serviços confiáveis (maior MTBF, menor MTTR) sustentam diretamente altos índices de disponibilidade.
- [[Integridade]] — ao acionar *failover* ou restaurar backups, a integridade dos dados precisa ser garantida.
- [[Confidencialidade]] — controles de segurança e criptografia devem ser dimensionados sem bloquear usuários legítimos.
- [[Teorema CAP e BASE]] — explica o *trade-off* estrutural entre Disponibilidade (A) e Consistência (C) sob partições de rede.
- [[Kubernetes]] — provê réplicas, *self-healing*, *readiness/liveness probes* e *rolling updates* nativamente.
- [[Configuração de VPS]] — firewall, `systemd`, proxy reverso Nginx e rotina de backups no nível de servidor.
- [[Workers Assíncronos]] — desacoplam picos de carga e absorvem falhas temporárias sem travar a API síncrona.

## Referências

- **Beyer, Betsy et al.** *Site Reliability Engineering: How Google Runs Production Systems*. O'Reilly Media — https://sre.google/sre-book/table-of-contents/
- **Nygard, Michael T.** *Release It!: Design and Deploy Production-Ready Software* (2ª ed.). Pragmatic Bookshelf.
- **Spring.** *Spring Boot Actuator: Production-ready Features* — https://docs.spring.io/spring-boot/reference/actuator/
- **NIST.** *SP 800-34 — Contingency Planning Guide for Federal Information Systems* — https://csrc.nist.gov/publications/detail/sp/800-34/rev-1/final
