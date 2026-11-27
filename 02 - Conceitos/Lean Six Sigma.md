---
title: "Lean Six Sigma"
aliases:
  - "LSS"
  - "Seis Sigma"
  - "Six Sigma"
  - "DMAIC"
tags:
  - lean-six-sigma
  - six-sigma
  - lean
  - otimizacao-de-processos
  - qualidade-de-software
  - metricas
  - java
  - engenharia-de-software
tipo: conceito
status: em-estudo
criado: 2026-11-27
---

# Lean Six Sigma

> [!abstract] Resumo
> **Lean Six Sigma (LSS)** é uma metodologia de melhoria contínua que combina o foco do **Lean** (eliminar desperdícios e acelerar o fluxo de valor) com o rigor estatístico do **Six Sigma** (reduzir variabilidade e defeitos até o nível de **3,4 defeitos por milhão de oportunidades — DPMO**). Na Engenharia de Software, aplica-se à redução de falhas em produção, estabilidade de pipelines de entrega, previsibilidade de *Lead Time* e governança orientada a dados.

Parte de: [[Agilidade e Otimização de Processos (MOC)]] · [[Testes e Qualidade de Software (MOC)]]

## Objetivos de aprendizagem

Ao estudar este material, você deverá ser capaz de:
- Explicar como **Lean** (velocidade e fluxo) e **Six Sigma** (precisão e controle de variabilidade) se complementam.
- Aplicar o ciclo **DMAIC** (*Define, Measure, Analyze, Improve, Control*) e diferenciá-lo do **DMADV** (*Design for Six Sigma*).
- Calcular e interpretar **DPMO**, **Nível Sigma**, **Rendimento (*Yield*)** e limites de controle estatístico (**UCL / LCL**).
- Implementar em **Java 21** um analisador de telemetria de qualidade de entregas e estabilidade de processo.
- Reconhecer os limites do Lean Six Sigma no desenvolvimento criativo de software e evitar burocracia excessiva.

## Conceito e Funcionamento

### A sinergia entre Lean e Six Sigma

Enquanto o [[Lean Software Development|Lean]] ataca atividades que não agregam valor (*Muda* — desperdício), sobrecarga (*Muri*) e irregularidade (*Mura*), o **Six Sigma** (originado na Motorola em 1986 e popularizado pela GE) usa estatística inferencial para eliminar a **causa raiz da variabilidade** em processos repetíveis.

- **Lean sem Six Sigma**: entrega mais rápido, mas pode entregar defeitos mais rápido se a variabilidade técnica não estiver sob controle.
- **Six Sigma sem Lean**: produz com altíssima precisão, mas pode manter etapas lentas, burocráticas e cheias de filas de espera.
- **Lean Six Sigma**: fluxo enxuto, rápido e estatisticamente previsível.

### O ciclo DMAIC passo a passo

```mermaid
flowchart LR
    D["1. Define<br/>(Problema, SIPOC, CTQ)"] --> M["2. Measure<br/>(Linha de base, DPMO, Lead Time)"]
    M --> A["3. Analyze<br/>(Causa raiz, Ishikawa, Pareto)"]
    A --> I["4. Improve<br/>(Experimentos, Poka-Yoke, Automação)"]
    I --> C["5. Control<br/>(Cartas de Controle, SLOs, Alertas)"]
    C -->|"Monitoramento contínuo"| D
```

1. **Define (Definir)**: delimitar o problema, escopo, clientes, mapa **SIPOC** (*Suppliers, Inputs, Process, Outputs, Customers*) e requisitos **CTQ** (*Critical to Quality*, ex.: taxa de erro HTTP 5xx < 0,1%, tempo de build < 5 min).
2. **Measure (Medir)**: coletar dados confiáveis do estado atual (*baseline*) — defeitos por release, *Change Failure Rate*, *Cycle Time*, MTTR — garantindo que o sistema de medição não esteja enviesado.
3. **Analyze (Analisar)**: separar sintomas de causas raiz usando **Diagrama de Ishikawa (Espinha de Peixe)**, **Princípio de Pareto (80/20)**, **5 Porquês** e análise de correlação/regressão.
4. **Improve (Melhorar)**: implementar contramedidas direcionadas à causa raiz — ex.: [[TDD]], *Poka-Yoke* (validações automatizadas no CI/CD, *feature flags*, testes de contrato) e redução de lotes ([[Kanban]]).
5. **Control (Controlar)**: sustentar os ganhos com **Cartas de Controle** (limites **UCL/LCL**), SLOs, alertas automáticos e revisões periódicas para impedir regressão do processo.

> [!tip] DMAIC vs. DMADV (DFSS)
> Use **DMAIC** para melhorar um processo ou sistema **já existente** (ex.: reduzir falhas em deploys de uma API). Use **DMADV** (*Define, Measure, Analyze, Design, Verify*) — também chamado de *Design for Six Sigma (DFSS)* — quando o processo atual não consegue atingir a meta mesmo otimizado e precisa ser **reprojetado do zero**.

### Escala Sigma e DPMO (com deslocamento de 1,5$\sigma$ de longo prazo)

| Nível Sigma | DPMO (Defeitos por Milhão) | Rendimento (*Yield*) | Impacto prático em Software / Operações |
| :---: | :---: | :---: | :--- |
| **2$\sigma$** | 308.537 | 69,15% | Retrabalho crônico, incidentes frequentes em produção |
| **3$\sigma$** | 66.807 | 93,32% | Média de processos imaturos; alta variabilidade de entregas |
| **4$\sigma$** | 6.210 | 99,38% | Padrão razoável para operações de TI; ainda há incidentes relevantes |
| **5$\sigma$** | 233 | 99,977% | Alta maturidade operacional e automação rigorosa |
| **6$\sigma$** | 3,4 | 99,99966% | Excelência classe mundial (sistemas críticos, pagamentos, aviação) |

### Lean vs. Six Sigma vs. Lean Six Sigma

| Dimensão | Lean | Six Sigma | Lean Six Sigma |
| :--- | :--- | :--- | :--- |
| **Foco principal** | Eliminar desperdícios e acelerar fluxo | Reduzir variação e defeitos estatísticos | Fluxo rápido **e** baixa variabilidade |
| **Abordagem** | Qualitativa / fluxo visual ([[Kanban]], VSM) | Quantitativa / estatística (DMAIC, ANOVA) | Híbrida (fluxo + dados estatísticos) |
| **Pergunta-chave** | *"Onde o trabalho está parado?"* | *"Por que os resultados variam tanto?"* | *"Como entregar rápido sem defeitos?"* |
| **Aplicação ideal em TI** | Fluxo de features, WIP, filas de PR | Incidentes em produção, latência p99, qualidade de dados | Pipelines CI/CD, SRE, suporte e engenharia de plataforma |

### Estrutura de papéis (*Belts*)

- **White / Yellow Belt**: noções básicas de desperdício, coleta de dados e apoio a projetos locais.
- **Green Belt**: profissional que lidera projetos DMAIC dentro da própria área (ex.: Tech Lead / QA Lead) em paralelo às funções normais.
- **Black Belt**: especialista dedicado em estatística aplicada e liderança de iniciativas transversais de alto impacto.
- **Master Black Belt / Champion**: governança, mentoria estatística e alinhamento executivo dos projetos.

> [!warning] Visão de Mentor — Onde Lean Six Sigma funciona (e onde atrapalha) em Software
> Desenvolvimento de software **não é uma linha de montagem industrial**: criar uma funcionalidade inédita envolve descoberta, incerteza e criatividade, onde [[Metodologias Ágeis]] e [[Extreme Programming (XP)]] brilham. Aplique Lean Six Sigma nos **processos repetíveis e mensuráveis** da engenharia — pipeline de CI/CD, taxa de falha de deploys, estabilidade de [[Webhook|integrações]], latência de APIs, triagem de bugs e qualidade de dados — e **não** para engessar a descoberta de produto com planilhas burocráticas.

## Exemplo prático na Engenharia de Software

Em engenharia de plataforma e SRE, um time pode aplicar **DMAIC** para medir a qualidade de requisições de uma API crítica ou de execuções de pipeline, calculando **DPMO**, estimando o **Nível Sigma** e monitorando a estabilidade do tempo de resposta via **Carta de Controle** ($\bar{x} \pm 3\sigma$, isto é, *Upper Control Limit* e *Lower Control Limit*).

### 1. Modelos de domínio imutáveis (`record`)

```java
package com.exemplo.lss.domain;

import java.util.List;

public record AmostraProcesso(
    long totalUnidades,
    int oportunidadesPorUnidade,
    long totalDefeitos
) {
    public AmostraProcesso {
        if (totalUnidades <= 0) {
            throw new IllegalArgumentException("totalUnidades deve ser maior que zero");
        }
        if (oportunidadesPorUnidade <= 0) {
            throw new IllegalArgumentException("oportunidadesPorUnidade deve ser maior que zero");
        }
        if (totalDefeitos < 0 || totalDefeitos > totalUnidades * oportunidadesPorUnidade) {
            throw new IllegalArgumentException("totalDefeitos fora do intervalo válido");
        }
    }
}

public record RelatorioSigma(
    double dpmo,
    double yieldPercentual,
    double nivelSigmaAproximado
) {}

public record LimitesControle(
    double media,
    double desvioPadrao,
    double lcl,
    double ucl,
    List<Double> pontosForaDeControle
) {}
```

### 2. Serviço de cálculo estatístico (DPMO, Sigma e Carta de Controle)

```java
package com.exemplo.lss.service;

import com.exemplo.lss.domain.AmostraProcesso;
import com.exemplo.lss.domain.LimitesControle;
import com.exemplo.lss.domain.RelatorioSigma;

import java.util.List;

public class AnalisadorLeanSixSigmaService {

    /**
     * Calcula DPMO, Yield e estima o Nível Sigma (considerando o deslocamento padrão de 1.5 sigma).
     */
    public RelatorioSigma calcularCapabilidade(AmostraProcesso amostra) {
        double totalOportunidades = (double) amostra.totalUnidades() * amostra.oportunidadesPorUnidade();
        double dpmo = (amostra.totalDefeitos() / totalOportunidades) * 1_000_000.0;
        double yield = (1.0 - (amostra.totalDefeitos() / totalOportunidades)) * 100.0;
        double nivelSigma = estimarNivelSigma(dpmo);

        return new RelatorioSigma(dpmo, yield, nivelSigma);
    }

    /**
     * Calcula limites de controle de Shewhart (média +/- 3 desvios-padrão) para detectar
     * causas especiais de variação (ex.: regressões de latência ou aumento súbito de Cycle Time).
     */
    public LimitesControle calcularCartaControle(List<Double> medicoes) {
        if (medicoes == null || medicoes.size() < 2) {
            throw new IllegalArgumentException("São necessárias pelo menos 2 medições para calcular variabilidade");
        }

        double media = medicoes.stream().mapToDouble(Double::doubleValue).average().orElseThrow();
        double varianciaAmostral = medicoes.stream()
            .mapToDouble(v -> Math.pow(v - media, 2))
            .sum() / (medicoes.size() - 1);
        double desvio = Math.sqrt(varianciaAmostral);

        double ucl = media + (3.0 * desvio);
        double lcl = Math.max(0.0, media - (3.0 * desvio));

        List<Double> foraDeControle = medicoes.stream()
            .filter(v -> v > ucl || v < lcl)
            .toList();

        return new LimitesControle(media, desvio, lcl, ucl, foraDeControle);
    }

    // Aproximação clássica de tabela Sigma para fins de telemetria e alertas gerenciais
    private double estimarNivelSigma(double dpmo) {
        if (dpmo <= 3.4) return 6.0;
        if (dpmo <= 233.0) return 5.0;
        if (dpmo <= 6_210.0) return 4.0;
        if (dpmo <= 66_807.0) return 3.0;
        if (dpmo <= 308_537.0) return 2.0;
        return 1.0;
    }
}
```

**Decisões arquiteturais aplicadas**:
- **Validação de invariantes nos `record`s**: impede entradas fisicamente impossíveis (ex.: mais defeitos do que oportunidades ou divisão por zero).
- **Separação pura de domínio**: `AnalisadorLeanSixSigmaService` não depende de framework nem banco de dados, podendo ser reutilizado tanto em um job agendado quanto em dashboards de observabilidade e testado em milissegundos ([[TDD]]).

## Segurança, Confiabilidade e Boas Práticas

- **Lei de Goodhart (*vanity metrics*)**: quando uma métrica vira meta punitiva (ex.: punir desenvolvedores por defeitos registrados), as pessoas passam a esconder bugs em vez de corrigir a causa raiz. Use métricas para melhorar o **sistema**, nunca para culpar indivíduos.
- **Variação de Causa Comum vs. Causa Especial**: reagir a oscilações normais dentro dos limites de controle (causa comum) gera *tampering* e **piora** a variabilidade. Investigue incidentes individuais quando houver causa especial (ponto fora de UCL/LCL) e redesenhe o processo quando a causa comum for inaceitável.
- **Poka-Yoke na Engenharia de Software**: a melhor fase *Improve* elimina o erro humano pela raiz — tipagem forte em Java/TypeScript, validações em tempo de compilação, linters, análise estática, testes automatizados no CI e *schema migrations* versionadas.
- **Custo-benefício do 6$\sigma$**: atingir 6$\sigma$ exige investimento exponencial. Um sistema de cobrança bancária ou controle aéreo justifica 5$\sigma$–6$\sigma$; um protótipo de validação de mercado não. Alinhe o nível Sigma ao impacto de negócio e ao [[Disponibilidade|Error Budget]].
- **Qualidade dos dados na fase Measure**: telemetria incompleta, logs sem *correlationId* ou definições ambíguas de "o que é um defeito" contaminam toda a análise estatística (*Garbage In, Garbage Out*).

## Testes

```java
package com.exemplo.lss.service;

import com.exemplo.lss.domain.AmostraProcesso;
import org.junit.jupiter.api.Test;

import java.util.List;

import static org.junit.jupiter.api.Assertions.*;

class AnalisadorLeanSixSigmaServiceTest {

    private final AnalisadorLeanSixSigmaService service = new AnalisadorLeanSixSigmaService();

    @Test
    void deveClassificarProcessoComAltaQualidadeComoSeisSigma() {
        var amostra = new AmostraProcesso(1_000_000L, 1, 3L);
        var relatorio = service.calcularCapabilidade(amostra);

        assertEquals(3.0, relatorio.dpmo(), 0.01);
        assertEquals(6.0, relatorio.nivelSigmaAproximado());
        assertTrue(relatorio.yieldPercentual() > 99.999);
    }

    @Test
    void deveDetectarOutlierForaDoLimiteSuperiorDeControle() {
        var medicoes = List.of(100.0, 102.0, 98.0, 101.0, 99.0, 100.0, 101.0, 99.0, 100.0, 102.0, 450.0);
        var limites = service.calcularCartaControle(medicoes);

        assertTrue(limites.pontosForaDeControle().contains(450.0));
    }

    @Test
    void deveRejeitarAmostraComDefeitosAcimaDasOportunidades() {
        assertThrows(IllegalArgumentException.class,
            () -> new AmostraProcesso(10, 2, 25));
    }
}
```

- **Validação estatística de processo (fase *Control*)**: além de testes unitários no código de métricas, valide o processo real comparando a taxa de defeitos e *Cycle Time* antes (*Measure*) e depois (*Improve*) por janelas estatisticamente comparáveis.
- **Testes de regressão automatizados**: funcionam como o mecanismo *Control* + *Poka-Yoke* contínuo no pipeline de CI/CD.

## Checklist

- [ ] O problema foi claramente delimitado com requisitos **CTQ** mensuráveis (fase *Define*).
- [ ] Existe linha de base confiável (*DPMO*, *Change Failure Rate*, *Lead Time* ou latência p99) antes de propor mudanças (fase *Measure*).
- [ ] A causa raiz foi validada com dados (Pareto, Ishikawa, 5 Porquês) em vez de achismo (fase *Analyze*).
- [ ] As melhorias incorporam mecanismos *Poka-Yoke* automatizados no código/CI (fase *Improve*).
- [ ] Há monitoramento contínuo com alertas/SLOs para evitar regressão do ganho (fase *Control*).
- [ ] O nível de rigor estatístico é proporcional à criticidade do domínio (sem burocratizar descoberta ágil).
- [ ] As métricas são usadas para melhorar o sistema, evitando metas punitivas (Lei de Goodhart).

## Glossário

- **DMAIC**: ciclo estruturado de melhoria de processos existentes (*Define, Measure, Analyze, Improve, Control*).
- **DMADV (DFSS)**: ciclo para projetar novos processos ou produtos já orientados à baixa variabilidade (*Define, Measure, Analyze, Design, Verify*).
- **DPMO**: *Defects Per Million Opportunities* — número padronizado de defeitos a cada milhão de oportunidades de erro.
- **CTQ (*Critical to Quality*)**: características mensuráveis que o cliente ou negócio considera essenciais para a qualidade.
- **Poka-Yoke**: mecanismo à prova de erros que impede ou detecta falhas humanas automaticamente na origem.
- **SIPOC**: diagrama de alto nível que mapeia *Suppliers, Inputs, Process, Outputs, Customers* de um fluxo.

## Conexões

- [[Lean Software Development]] — fornece os 7 princípios e a eliminação dos 7 desperdícios que compõem a metade *Lean* da metodologia.
- [[Kanban]] — complementa o Lean Six Sigma com gestão visual do fluxo, limite de *WIP* e métricas de *Lead Time* / *Cycle Time*.
- [[Metodologias Ágeis]] — define quando priorizar adaptação rápida e descoberta iterativa em vez de otimização estatística rígida.
- [[Extreme Programming (XP)]] — fornece práticas técnicas (*CI*, refatoração, programação em par) que funcionam como *Poka-Yoke* no código.
- [[TDD]] — reduz drasticamente a variabilidade de defeitos antes mesmo da integração, sustentando a fase *Improve* e *Control*.
- [[BDD]] — traduz requisitos **CTQ** de negócio em especificações executáveis verificáveis continuamente.
- [[Confiabilidade]] — atributo de qualidade de produção diretamente elevado pela redução sistemática de defeitos e variabilidade.
- [[Disponibilidade]] — SLAs ("noves") e *Error Budgets* dialogam diretamente com a escala Sigma e o controle estatístico de falhas.

## Referências

- **George, Michael L.** *Lean Six Sigma: Combining Six Sigma Quality with Lean Production Speed*. McGraw-Hill, 2002.
- **Pyzdek, Thomas; Keller, Paul.** *The Six Sigma Handbook*. 5th ed. McGraw-Hill, 2018.
- **ASQ (American Society for Quality).** *Lean Six Sigma & DMAIC Overview* — https://asq.org/quality-resources/six-sigma
- **Forsgren, Nicole; Humble, Jez; Kim, Gene.** *Accelerate: The Science of Lean Software and DevOps*. IT Revolution, 2018.
