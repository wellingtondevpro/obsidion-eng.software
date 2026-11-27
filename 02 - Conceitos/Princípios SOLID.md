---
title: "Princípios SOLID"
aliases:
  - "SOLID"
  - "SRP OCP LSP ISP DIP"
  - "Princípios de Design Orientado a Objetos"
  - "Clean Architecture SOLID"
tags:
  - solid
  - arquitetura-de-software
  - clean-code
  - poo
  - java
  - engenharia-de-software
tipo: conceito
status: em-estudo
criado: 2026-11-27
---

# Princípios SOLID

> [!abstract] Resumo
> **SOLID** reúne cinco princípios de design orientado a objetos (**SRP, OCP, LSP, ISP e DIP**) consolidados por Robert C. Martin para gerenciar dependências, aumentar a coesão e reduzir o custo de mudança em sistemas de software. Aplicados com pragmatismo, eles transformam bases acopladas em módulos extensíveis e altamente testáveis.

Parte de: [[Arquitetura e Design de Software (MOC)]]

## Objetivos de aprendizagem

Ao estudar este material, você deverá ser capaz de:
- Definir com precisão cada um dos cinco princípios (**SRP, OCP, LSP, ISP, DIP**) e explicar o problema estrutural que cada um resolve.
- Diagnosticar violações comuns em código Java/Spring (classes "Deus", cadeias de `if/else` por tipo, exceções inesperadas em subclasses, interfaces inchadas).
- Refatorar serviços fortemente acoplados aplicando inversão de dependência e polimorfismo.
- Equilibrar SOLID com simplicidade (*KISS/YAGNI*), evitando *over-engineering* prematuro.
- Relacionar **DIP** à [[Injeção de Dependências no Spring]] e aos testes unitários com [[TDD]].

## Conceito e Funcionamento

### Os cinco princípios em detalhe

1. **S — Single Responsibility Principle (SRP)**: um módulo ou classe deve ter **uma única razão para mudar** — isto é, responder a um único ator/stakeholder. Misturar cálculo tributário (Financeiro), formatação de relatório (UX) e persistência SQL (DBA) na mesma classe faz com que a mudança de uma área quebre outra.
2. **O — Open/Closed Principle (OCP)**: entidades de software devem ser **abertas para extensão, mas fechadas para modificação**. Em vez de editar um `switch` central toda vez que surge uma nova regra, introduz-se um contrato polimórfico e adiciona-se uma nova classe.
3. **L — Liskov Substitution Principle (LSP)**: se `S` é subtipo de `T`, objetos de `T` devem poder ser substituídos por objetos de `S` **sem alterar as propriedades esperadas do programa** (pré-condições não podem ficar mais restritivas; pós-condições e invariantes não podem ser enfraquecidas). Exemplo clássico de violação: `Quadrado extends Retangulo` ou uma subclasse que lança `UnsupportedOperationException` em um método obrigatório do contrato.
4. **I — Interface Segregation Principle (ISP)**: clientes não devem ser forçados a depender de métodos que não utilizam. Interfaces gordas (*fat interfaces*) criam recompilações desnecessárias e implementações cheias de métodos vazios.
5. **D — Dependency Inversion Principle (DIP)**: módulos de alto nível (regras de negócio) não devem depender de módulos de baixo nível (banco, HTTP, SDK externo); **ambos devem depender de abstrações**, e a abstração pertence ao domínio — não ao detalhe de infraestrutura.

### Inversão de Dependência (DIP): fluxo de controle vs. dependência

```mermaid
graph LR
    subgraph "Alto Nivel (Dominio / Aplicacao)"
        S["ProcessadorPedidoService"]
        I["GatewayPagamento (interface)"]
        S -->|"depende em compilacao"| I
    end
    subgraph "Baixo Nivel (Infraestrutura)"
        A["StripeGatewayAdapter"]
        A -.->|"implements (inverte dependencia)"| I
    end
```

Observe que, em **tempo de execução**, `ProcessadorPedidoService` chama `StripeGatewayAdapter`; porém, em **tempo de compilação**, o sentido da seta aponta da infraestrutura para o domínio. Isso permite trocar o provedor ou injetar um *fake* sem tocar nas regras de negócio.

### Quadro resumo dos princípios SOLID

| Princípio | Problema que combate | Sintoma clássico de violação | Técnica idiomática em Java / Spring |
| :--- | :--- | :--- | :--- |
| **SRP** | Baixa coesão e efeitos colaterais entre áreas | Classe *God Object* com 1.000 linhas e múltiplos motivos de edição | Separar domínio, casos de uso, adaptadores HTTP e repositórios |
| **OCP** | Regressão ao adicionar novas variantes | `if/else` ou `switch` crescente por tipo de regra | Polimorfismo via `interface` + [[Padrões de Projeto Comportamentais e DAO (Strategy, Observer, DAO)|Strategy]] / `Map` de beans |
| **LSP** | Quebra silenciosa de contratos em herança | `instanceof` para desviar de subtipos; `UnsupportedOperationException` | Composição sobre herança; testes de contrato compartilhados |
| **ISP** | Acoplamento a operações irrelevantes | Implementações com métodos vazios ou `throw new UnsupportedOperationException()` | Quebrar interfaces grandes em papéis específicos (`Leitor`, `Escritor`) |
| **DIP** | Domínio refém de banco, SDKs ou frameworks | `new StripeClient()` ou `DriverManager` dentro de serviços de negócio | Interfaces no domínio + injeção por construtor no Spring |

> [!important] SRP não significa "cada classe deve ter apenas um método"
> Um equívoco frequente é confundir SRP com granularidade extrema. Uma classe `ContaBancaria` pode ter vários métodos (`creditar`, `debitar`, `encerrar`) e ainda assim respeitar o SRP, pois todos pertencem ao mesmo eixo de mudança (regras de conta).

> [!warning] SOLID não é dogma: evite *over-engineering*
> Criar automaticamente `ClienteService` + `ClienteServiceImpl` quando só existe uma implementação e nenhuma fronteira de I/O acrescenta indireção sem benefício (*Lasagna Code*). Aplique abstrações (OCP/DIP) onde existe **variação real**, **fronteira externa** (banco, API, mensageria, relógio) ou necessidade concreta de isolamento em testes.

## Exemplo prático na Engenharia de Software

### Antes: violando SRP, OCP, ISP e DIP

```java
// ANTIPADRÃO: acoplado a SDK concreto, mistura regra de desconto, pagamento e envio de e-mail
public class ProcessadorPedidoAcoplado {
    private final StripeSdkClient stripe = new StripeSdkClient(); // Viola DIP

    public BigDecimal finalizar(String tipoCliente, BigDecimal valor) {
        // Viola OCP: cada novo perfil obriga editar este método estável
        BigDecimal total;
        if ("VIP".equals(tipoCliente)) {
            total = valor.multiply(new BigDecimal("0.85"));
        } else if ("PARCEIRO".equals(tipoCliente)) {
            total = valor.multiply(new BigDecimal("0.90"));
        } else {
            total = valor;
        }
        stripe.charge(total); // Acoplamento rígido a infraestrutura
        System.out.println("Enviando e-mail de confirmação..."); // Viola SRP
        return total;
    }
}
```

### Depois: refatorado aplicando SOLID em Java 21

```java
package com.exemplo.solid;

import java.math.BigDecimal;
import java.util.Objects;

// ISP: interfaces pequenas, cada uma com papel único
public interface PoliticaDesconto {
    BigDecimal aplicar(BigDecimal valorBase);
}

public interface GatewayPagamento {
    void cobrar(BigDecimal valor);
}

public interface NotificadorConfirmacao {
    void notificar(String destinatario, BigDecimal valorCobrado);
}

// OCP + LSP: novas políticas estendem sem modificar o serviço e honram o contrato (nunca retornam negativo)
public class DescontoVip implements PoliticaDesconto {
    @Override
    public BigDecimal aplicar(BigDecimal valorBase) {
        return valorBase.multiply(new BigDecimal("0.85"));
    }
}

public class SemDesconto implements PoliticaDesconto {
    @Override
    public BigDecimal aplicar(BigDecimal valorBase) {
        return valorBase;
    }
}

// SRP + DIP: orquestra apenas o fluxo de fechamento dependendo exclusivamente de abstrações
public class ProcessadorPedidoService {

    private final GatewayPagamento gateway;
    private final NotificadorConfirmacao notificador;

    public ProcessadorPedidoService(GatewayPagamento gateway, NotificadorConfirmacao notificador) {
        this.gateway = Objects.requireNonNull(gateway);
        this.notificador = Objects.requireNonNull(notificador);
    }

    public BigDecimal finalizar(String emailCliente, BigDecimal valorBase, PoliticaDesconto desconto) {
        if (valorBase == null || valorBase.compareTo(BigDecimal.ZERO) <= 0) {
            throw new IllegalArgumentException("Valor base deve ser positivo.");
        }
        BigDecimal valorFinal = desconto.aplicar(valorBase);
        gateway.cobrar(valorFinal);
        notificador.notificar(emailCliente, valorFinal);
        return valorFinal;
    }
}
```

**Decisões arquiteturais:**
- `ProcessadorPedidoService` tem uma única responsabilidade (orquestrar a finalização) e não conhece Stripe, SMTP nem regras específicas de desconto.
- Adicionar `DescontoBlackFriday` exige zero alterações nas classes existentes (OCP).
- `GatewayPagamento` e `NotificadorConfirmacao` são segregadas (ISP): clientes que só notificam não dependem de cobrança.

## Segurança, Confiabilidade e Boas Práticas

- **Onde aplicar DIP com maior retorno**: fronteiras externas (bancos de dados, APIs HTTP, filas, sistema de arquivos, geração de data/hora com `java.time.Clock` e UUIDs).
- **LSP em coleções e APIs de domínio**: se uma subclasse não consegue suportar uma operação da superclasse (ex.: `ContaSomenteLeitura` herdando `debitar()`), a modelagem está errada — separe em interfaces menores (ISP) em vez de lançar `UnsupportedOperationException`.
- **Respeite a regra de três antes de abstrair**: espere surgir a segunda ou terceira variação concreta antes de criar hierarquias complexas para OCP.
- **Impedindo regressões de dependência**: combine DIP com regras de visibilidade e verificação automatizada (ArchUnit) para impedir que o domínio importe classes de frameworks externos.

## Testes

SOLID impacta diretamente a velocidade e clareza dos testes automatizados ([[TDD]]):

```java
import org.junit.jupiter.api.Test;
import java.math.BigDecimal;
import java.util.concurrent.atomic.AtomicReference;
import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.Mockito.*;

class ProcessadorPedidoServiceTest {

    @Test
    void deveCobrarValorComDescontoENotificarCliente() {
        GatewayPagamento gateway = mock(GatewayPagamento.class);
        AtomicReference<BigDecimal> valorNotificado = new AtomicReference<>();
        NotificadorConfirmacao fakeNotificador = (email, v) -> valorNotificado.set(v);

        ProcessadorPedidoService service = new ProcessadorPedidoService(gateway, fakeNotificador);
        BigDecimal resultado = service.finalizar("cli@ex.com", new BigDecimal("100.00"), new DescontoVip());

        assertEquals(0, new BigDecimal("85.00").compareTo(resultado));
        verify(gateway).cobrar(resultado);
        assertEquals(0, resultado.compareTo(valorNotificado.get()));
    }

    @Test
    void deveHonrarLspParaQualquerPoliticaDeDesconto() {
        var politicas = java.util.List.of(new SemDesconto(), new DescontoVip());
        BigDecimal base = new BigDecimal("100.00");

        for (PoliticaDesconto politica : politicas) {
            BigDecimal calculado = politica.aplicar(base);
            assertTrue(calculado.compareTo(BigDecimal.ZERO) >= 0 && calculado.compareTo(base) <= 0,
                    "Desconto não pode gerar valor negativo nem maior que o valor base.");
        }
    }
}
```

## Checklist

- [ ] Cada classe/módulo responde a um único eixo de mudança claro (SRP).
- [ ] Novas variações de regra entram via extensão polimórfica sem alterar fluxos estáveis (OCP).
- [ ] Subtipos respeitam integralmente pré-condições, pós-condições e invariantes do tipo base (LSP).
- [ ] Nenhuma classe implementa métodos vazios ou lança `UnsupportedOperationException` por interface gorda (ISP).
- [ ] Serviços de negócio dependem de abstrações nas fronteiras externas (DIP).
- [ ] Ausência de interfaces artificiais (`FooService` + `FooServiceImpl`) sem justificativa real (*YAGNI*).
- [ ] Testes unitários executam em memória sem banco ou rede graças à inversão de dependência.

## Glossário

- **Coesão**: grau em que os elementos de uma classe ou módulo trabalham juntos em torno de uma mesma responsabilidade.
- **Acoplamento**: nível de dependência entre módulos; acoplamento baixo limita o impacto de mudanças.
- **Inversão de Dependência (DIP)**: técnica de apontar dependências de código-fonte para abstrações de alto nível em vez de detalhes concretos.
- **Subtipagem Comportamental**: definição formal do LSP segundo Barbara Liskov — compatibilidade vai além da assinatura sintática, abrangendo o comportamento observável.
- **Over-engineering**: introdução prematura de camadas, interfaces e padrões que aumentam a complexidade sem resolver um problema real.

## Conexões

- [[Programação Orientada a Objetos (POO) em Java]] — pilares que viabilizam a aplicação prática do SOLID.
- [[Interfaces e Polimorfismo em Java]] — mecanismos de linguagem que implementam OCP, ISP e DIP.
- [[Injeção de Dependências no Spring]] — operacionaliza o DIP automaticamente em aplicações corporativas.
- [[POO aplicada no Spring Boot]] — aplica OCP e SRP na arquitetura de controllers, serviços e entidades.
- [[Padrões de Projeto Comportamentais e DAO (Strategy, Observer, DAO)]] — concretizam OCP, ISP e DIP em padrões reutilizáveis.
- [[Organização de Pacotes (By Layer vs By Feature)]] — estende o SRP para o nível de pacotes e módulos.
- [[TDD]] — testes unitários atuam como termômetro imediato de violações de SRP e DIP.

## Referências

- **Martin, Robert C.** *Clean Architecture: A Craftsman's Guide to Software Structure and Design*. Prentice Hall, 2017.
- **Martin, Robert C.** *Agile Software Development, Principles, Patterns, and Practices*. Pearson, 2002.
- **Liskov, Barbara H.; Wing, Jeannette M.** *A Behavioral Notion of Subtyping*. ACM Transactions on Programming Languages and Systems, 1994.
- **Fowler, Martin.** *Inversion of Control Containers and the Dependency Injection Pattern* — https://martinfowler.com/articles/injection.html
