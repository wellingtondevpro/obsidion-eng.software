---
title: "POO aplicada no Spring Boot"
aliases:
  - "Orientação a Objetos no Spring Boot"
  - "Modelo Rico vs Modelo Anêmico"
  - "Strategy Automático no Spring"
  - "DTO Record no Spring Boot"
tags:
  - poo
  - spring-boot
  - java
  - arquitetura-de-software
  - engenharia-de-software
tipo: conceito
status: em-estudo
criado: 2026-11-27
---

# POO aplicada no Spring Boot

> [!abstract] Resumo
> No **Spring Boot**, a [[Programação Orientada a Objetos (POO) em Java|POO]] deixa de ser teoria acadêmica e se torna o motor da arquitetura: o container IoC injeta implementações polimórficas automaticamente, entidades `@Entity` ricas protegem invariantes de negócio, `@Service` coordena transações e `record` DTOs blindam a fronteira HTTP contra vazamentos de domínio.

Parte de: [[Spring Boot (MOC)]] e [[Arquitetura e Design de Software (MOC)]]

## Objetivos de aprendizagem

Ao estudar este material, você deverá ser capaz de:
- Usar polimorfismo automático do Spring (`List<Interface>` e `Map<String, Interface>`) para eliminar `if/else` de roteamento.
- Diferenciar **Modelo Rico** e **Modelo Anêmico** em entidades JPA (`@Entity`), equilibrando regras no domínio e orquestração em `@Service`.
- Proteger endpoints `@RestController` com `record` DTOs, evitando vazamento de entidades JPA e *Mass Assignment*.
- Compreender como proxies dinâmicos (CGLIB) do Spring afetam modificadores `final`, `private` e auto-invocação de métodos.
- Testar entidades ricas e serviços polimórficos sem depender de subir o contexto completo do Spring.

## Conceito e Funcionamento

### Como o Spring potencializa os pilares da POO

1. **Polimorfismo gerenciado pelo Container IoC**: ao declarar `List<Notificador>` ou `Map<String, Notificador>` no construtor de um bean, o Spring descobre e injeta automaticamente todas as implementações registradas — aplicando *Strategy* e **OCP** sem alterar código consumidor.
2. **Separação entre Domínio Rico e Serviços de Aplicação**:
   - **`@Entity` (Domínio)**: guarda estado persistente e protege suas próprias invariantes (`pedido.cancelar(motivo)`).
   - **`@Service` (Aplicação)**: orquestra casos de uso, abre [[Transações e ACID|transações (`@Transactional`)]], consulta repositórios e publica eventos.
   - **`@RestController` (Adaptador HTTP)**: traduz requisições HTTP para DTOs validados e converte saídas em `record` DTOs.
3. **Imutabilidade e Encapsulamento nas Bordas**: `record` DTOs + Bean Validation (`@NotBlank`, `@Positive`) garantem que dados malformados nunca alcancem a camada de domínio.

```mermaid
graph TD
    C["PedidoController (@RestController)"] -->|"CancelarPedidoRequest (record)"| S["PedidoApplicationService (@Service / @Transactional)"]
    S -->|"carrega / salva"| R["PedidoRepository (interface)"]
    S -->|"chama pedido.cancelar(motivo)"| E["Pedido (@Entity Rica)"]
    S -->|"despacho polimorfico"| M["Map de Canal -> Notificador"]
    M --> N1["EmailNotificador (@Component)"]
    M --> N2["SmsNotificador (@Component)"]
    S -->|"PedidoResponse (record)"| C
```

### Modelo Anêmico vs. Modelo Rico no Spring Boot

| Dimensão | Modelo Anêmico (`@Entity` só com getters/setters) | Modelo Rico (`@Entity` com comportamento e invariantes) |
| :--- | :--- | :--- |
| **Onde vivem as regras** | Espalhadas em múltiplos `@Service` (*Transaction Scripts*) | Centralizadas nos próprios objetos de domínio |
| **Proteção de estado** | Baixa — qualquer serviço pode chamar `setStatus(...)` fora de ordem | Alta — transições inválidas são bloqueadas pela entidade |
| **Testes unitários** | Exigem *mocks* pesados de repositórios e serviços | Testes puros em milissegundos diretamente na entidade |
| **Risco de duplicação** | Alto — mesma validação repetida em vários casos de uso | Baixo — regra escrita e validada em um único lugar |
| **Quando faz sentido** | CRUDs triviais sem regras de transição complexas | Domínios com ciclos de vida, cálculos e regras de negócio reais |

> [!important] Nunca exponha `@Entity` diretamente no `@RestController`
> Retornar ou receber `@Entity` na borda HTTP cria quatro problemas graves em produção: **1)** *Mass Assignment* (cliente envia campos como `role="ADMIN"`), **2)** vazamento de dados sensíveis (`senhaHash`), **3)** `LazyInitializationException` ou loops infinitos de serialização JSON em relacionamentos bidirecionais, e **4)** acoplamento rígido entre o contrato da API e o schema do banco.

> [!warning] Proxies CGLIB e a armadilha do `private` / `self-invocation`
> O Spring implementa `@Transactional`, `@Cacheable` e `@Async` envolvendo seus beans em **proxies** (via subclasse CGLIB). Por isso: métodos anotados não podem ser `private` nem `final`, e uma chamada interna `this.metodoTransacional()` ignora o proxy completamente.

## Exemplo prático na Engenharia de Software

Implementação em **Java 21 + Spring Boot 3** unindo entidade JPA rica, polimorfismo automático tipado por `enum` e `record` DTOs na borda REST:

### 1. Entidade `@Entity` rica com invariantes protegidas

```java
package com.exemplo.pedidos;

import jakarta.persistence.*;
import java.time.Instant;
import java.util.Objects;

@Entity
public class Pedido {

    public enum Status { CRIADO, PAGO, ENVIADO, CANCELADO }

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Enumerated(EnumType.STRING)
    private Status status = Status.CRIADO;

    private String motivoCancelamento;
    private Instant atualizadoEm;

    protected Pedido() {} // Exigido pelo JPA (protected evita uso indevido externo)

    public static Pedido novo() {
        Pedido pedido = new Pedido();
        pedido.atualizadoEm = Instant.now();
        return pedido;
    }

    public void cancelar(String motivo) {
        if (this.status == Status.ENVIADO || this.status == Status.CANCELADO) {
            throw new IllegalStateException("Pedido no status " + status + " não pode ser cancelado.");
        }
        if (motivo == null || motivo.isBlank()) {
            throw new IllegalArgumentException("Motivo do cancelamento é obrigatório.");
        }
        this.status = Status.CANCELADO;
        this.motivoCancelamento = motivo.trim();
        this.atualizadoEm = Instant.now();
    }

    public Long getId() { return id; }
    public Status getStatus() { return status; }
    public String getMotivoCancelamento() { return motivoCancelamento; }
}
```

### 2. Polimorfismo automático via `List<Notificador>` indexado por `EnumMap`

```java
package com.exemplo.pedidos;

import org.springframework.stereotype.Component;
import java.util.*;

public enum CanalNotificacao { EMAIL, SMS }

public interface Notificador {
    CanalNotificacao canal();
    void enviar(String destino, String mensagem);
}

@Component
class EmailNotificador implements Notificador {
    @Override public CanalNotificacao canal() { return CanalNotificacao.EMAIL; }
    @Override public void enviar(String destino, String mensagem) {
        // Integração SMTP / provedor transacional
    }
}

@Component
class SmsNotificador implements Notificador {
    @Override public CanalNotificacao canal() { return CanalNotificacao.SMS; }
    @Override public void enviar(String destino, String mensagem) {
        // Integração gateway SMS
    }
}
```

### 3. Serviço orquestrador + Controller com `record` DTOs

```java
package com.exemplo.pedidos;

import jakarta.validation.Valid;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.NotNull;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import org.springframework.web.bind.annotation.*;
import java.util.*;

public record CancelarPedidoRequest(
        @NotBlank String motivo,
        @NotNull CanalNotificacao canal,
        @NotBlank String destino) {}

public record PedidoResponse(Long id, Pedido.Status status, String motivoCancelamento) {
    public static PedidoResponse from(Pedido pedido) {
        return new PedidoResponse(pedido.getId(), pedido.getStatus(), pedido.getMotivoCancelamento());
    }
}

@Service
public class PedidoApplicationService {

    private final PedidoRepository repository;
    private final Map<CanalNotificacao, Notificador> notificadores;

    // Injeção por construtor: o Spring injeta todos os beans que implementam Notificador
    public PedidoApplicationService(PedidoRepository repository, List<Notificador> listaNotificadores) {
        this.repository = repository;
        this.notificadores = new EnumMap<>(CanalNotificacao.class);
        listaNotificadores.forEach(n -> this.notificadores.put(n.canal(), n));
    }

    @Transactional
    public PedidoResponse cancelar(Long pedidoId, CancelarPedidoRequest req) {
        Pedido pedido = repository.findById(pedidoId)
                .orElseThrow(() -> new NoSuchElementException("Pedido não encontrado: " + pedidoId));

        pedido.cancelar(req.motivo()); // Regra encapsulada na entidade rica

        Notificador notificador = Optional.ofNullable(notificadores.get(req.canal()))
                .orElseThrow(() -> new IllegalArgumentException("Canal não suportado: " + req.canal()));
        notificador.enviar(req.destino(), "Pedido " + pedidoId + " cancelado.");

        return PedidoResponse.from(pedido);
    }
}

@RestController
@RequestMapping("/api/pedidos")
class PedidoController {
    private final PedidoApplicationService service;

    PedidoController(PedidoApplicationService service) {
        this.service = service;
    }

    @PostMapping("/{id}/cancelamento")
    PedidoResponse cancelar(@PathVariable Long id, @Valid @RequestBody CancelarPedidoRequest request) {
        return service.cancelar(id, request);
    }
}
```

**Decisões arquiteturais:**
- Indexar `List<Notificador>` em um `EnumMap` no construtor é mais seguro que `Map<String, Notificador>` baseado em nomes de beans, pois evita erros de digitação e valida tipos em compilação.
- `EmailNotificador`, `SmsNotificador` e `PedidoController` são *package-private*: o Spring continua detectando e injetando-os normalmente, reforçando o encapsulamento modular.

## Segurança, Confiabilidade e Boas Práticas

- **Desabilite *Open Session in View (OSIV)***: configure `spring.jpa.open-in-view=false` para impedir consultas SQL silenciosas durante a serialização JSON fora da transação e evitar exaustão do pool de conexões.
- **Beans `@Service` e `@Component` devem ser *stateless***: por padrão têm [[Escopos de Beans no Spring|escopo `singleton`]]; guardar estado mutável de requisição em atributos de instância causa vazamento de dados entre usuários concorrentes.
- **Injeção por construtor com `final`**: descarte `@Autowired` em atributos (*Field Injection*), que esconde dependências, permite estados parcialmente inicializados e dificulta testes unitários puros.
- **Não injete repositórios dentro de `@Entity`**: entidades JPA são criadas pelo Hibernate, não pelo container Spring; mantenha dependências de infraestrutura nos serviços de aplicação.

## Testes

Separe testes rápidos de domínio dos testes de integração HTTP:

```java
import org.junit.jupiter.api.Test;
import java.util.*;
import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.Mockito.*;

class PedidoDominioEServicoTest {

    @Test
    void entidadeRicaDeveImpedirCancelamentoDuplicadoSemSubirSpring() {
        Pedido pedido = Pedido.novo();
        pedido.cancelar("Desistência do cliente");

        assertThrows(IllegalStateException.class, () -> pedido.cancelar("Segundo cancelamento"));
    }

    @Test
    void servicoDeveSelecionarNotificadorCorretoPorPolimorfismo() {
        PedidoRepository repo = mock(PedidoRepository.class);
        Pedido pedido = Pedido.novo();
        when(repo.findById(1L)).thenReturn(Optional.of(pedido));

        List<String> enviados = new ArrayList<>();
        Notificador fakeEmail = new Notificador() {
            @Override public CanalNotificacao canal() { return CanalNotificacao.EMAIL; }
            @Override public void enviar(String d, String m) { enviados.add(d + ":" + m); }
        };

        PedidoApplicationService service = new PedidoApplicationService(repo, List.of(fakeEmail));
        PedidoResponse resp = service.cancelar(1L,
                new CancelarPedidoRequest("Erro no endereço", CanalNotificacao.EMAIL, "ana@ex.com"));

        assertEquals(Pedido.Status.CANCELADO, resp.status());
        assertEquals(1, enviados.size());
    }
}
```

Na borda HTTP, utilize `@WebMvcTest(PedidoController.class)` com `MockMvc` para validar Bean Validation (`400 Bad Request` quando `motivo` estiver vazio) e serialização JSON dos `record`s.

## Checklist

- [ ] `@RestController` recebe e retorna apenas `record` DTOs (nunca `@Entity`).
- [ ] Invariantes e transições de estado encapsuladas nos métodos da entidade rica.
- [ ] Dependências injetadas exclusivamente via construtor com campos `final`.
- [ ] Beans `@Service` e `@Component` totalmente *stateless* (*thread-safe*).
- [ ] Múltiplas implementações resolvidas via polimorfismo (`List`/`Map` de interfaces).
- [ ] `spring.jpa.open-in-view=false` configurado para evitar queries acidentais na camada web.
- [ ] Testes unitários validam regras de domínio sem subir o contexto Spring.

## Glossário

- **Modelo Anêmico**: antipadrão em que entidades contêm apenas dados e *getters/setters*, delegando toda a lógica de negócio a serviços procedurais.
- **Modelo Rico**: abordagem orientada a objetos em que entidades e objetos de valor encapsulam estado e regras de transição consistentes.
- **Proxy CGLIB**: subclasse gerada em *runtime* pelo Spring para interceptar chamadas a métodos anotados (`@Transactional`, `@Async`).
- **Mass Assignment**: vulnerabilidade em que um cliente HTTP sobrescreve campos sensíveis não intencionados ao vincular JSON diretamente a uma entidade persistente.
- **Open Session in View (OSIV)**: padrão (ativo por padrão no Spring Boot) que mantém a sessão Hibernate aberta durante toda a requisição HTTP, podendo causar problemas de performance e concorrência.

## Conexões

- [[Programação Orientada a Objetos (POO) em Java]] — fundamentos dos pilares e encapsulamento aplicados no domínio.
- [[Injeção de Dependências no Spring]] — explica como o container resolve construtores, listas e mapas de beans.
- [[RestController e APIs REST no Spring]] — detalha o design da borda HTTP com `record` DTOs e validação.
- [[Princípios SOLID]] — polimorfismo automático aplica OCP e DIP diretamente no Spring.
- [[Padrões de Projeto Comportamentais e DAO (Strategy, Observer, DAO)]] — mostra o padrão *Strategy* e *Observer* idiomáticos.
- [[Escopos de Beans no Spring]] — esclarece por que beans `singleton` precisam ser *stateless*.
- [[Organização de Pacotes (By Layer vs By Feature)]] — explora o uso de classes *package-private* em módulos Spring Boot.

## Referências

- **Spring.** *Spring Boot Reference Documentation* — https://docs.spring.io/spring-boot/reference/
- **Fowler, Martin.** *Anemic Domain Model* — https://martinfowler.com/bliki/AnemicDomainModel.html
- **Evans, Eric.** *Domain-Driven Design: Tackling Complexity in the Heart of Software*. Addison-Wesley, 2003.
- **Mihalcea, Vlad.** *High-Performance Java Persistence*. Vlad Mihalcea, 2016.
