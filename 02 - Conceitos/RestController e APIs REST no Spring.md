---
title: "RestController e APIs REST no Spring"
aliases:
  - "@RestController"
  - "Controllers REST no Spring"
  - "Spring Web MVC REST"
  - "APIs RESTful no Spring Boot"
  - "@RestControllerAdvice"
tags:
  - spring-boot
  - rest
  - controller
  - apis
  - java
  - engenharia-de-software
tipo: conceito
status: em-estudo
criado: 2026-11-27
---

# RestController e APIs REST no Spring

> [!abstract] Resumo
> `@RestController` é a estereotipagem do Spring Web MVC (combinação de `@Controller` + `@ResponseBody`) dedicada à construção de **APIs RESTful** sobre HTTP. Ele atua como adaptador de borda: roteia requisições via `DispatcherServlet`, desserializa payloads JSON com **Jackson**, valida contratos com **Bean Validation** (`@Valid`) e serializa respostas semânticas (`ResponseEntity`, `ProblemDetail`).

Parte de: [[Spring Boot (MOC)]]

## Objetivos de aprendizagem

Ao estudar este material, você deverá ser capaz de:
- Explicar o ciclo de uma requisição HTTP no `DispatcherServlet`, diferenciando `@Controller` de `@RestController`.
- Projetar recursos REST coerentes aplicando verbos HTTP, códigos de status semânticos e cabeçalho `Location`.
- Estruturar a separação `Controller → UseCase/Service → Repository` utilizando `record` DTOs imutáveis e `@Valid`.
- Padronizar o tratamento global de exceções com `@RestControllerAdvice` e `ProblemDetail` (RFC 9457).
- Escrever testes de fatia web (`@WebMvcTest` + `MockMvc`) validando contratos, serialização e cenários de erro.

## Conceito e Funcionamento

No estilo arquitetural **REST** (*Representational State Transfer*), formalizado por Roy Fielding, clientes e servidores interagem por meio de **recursos** identificáveis por URI, manipulados por uma interface uniforme (métodos HTTP) e representações autodescritivas (como JSON), sob comunicação *stateless*. No Spring MVC, o `DispatcherServlet` atua como *Front Controller*: consulta o `HandlerMapping` para encontrar o método do `@RestController`, converte o JSON de entrada via `HttpMessageConverter` (Jackson), executa validações e serializa o retorno na resposta HTTP.

### Ciclo de vida de uma requisição no Spring MVC

```mermaid
sequenceDiagram
    participant C as "Cliente (Angular / Mobile)"
    participant D as "DispatcherServlet"
    participant R as "@RestController (Adaptador HTTP)"
    participant S as "Service / UseCase (Domínio)"
    participant A as "@RestControllerAdvice"

    C->>D: 1. POST /api/v1/orders (JSON)
    D->>R: 2. Desserializa DTO (Jackson) + valida (@Valid)
    alt Payload válido
        R->>S: 3. Delega regra de negócio
        S-->>R: 4. Retorna OrderResponse (record)
        R-->>C: 5. 201 Created + Location + JSON
    else Erro de validação ou domínio
        R-->>A: 3b. Lança exceção (MethodArgumentNotValid / NotFound)
        A-->>C: 4b. 400 / 404 + ProblemDetail (RFC 9457)
    end
```

### `@Controller` vs. `@RestController`

| Aspecto | `@Controller` | `@RestController` |
| :--- | :--- | :--- |
| **Composição** | Especialização de `@Component` | `@Controller` + `@ResponseBody` |
| **Retorno padrão** | Nome lógico de *view* (Thymeleaf, JSP) resolvido pelo `ViewResolver` | Objeto serializado diretamente no corpo HTTP via `HttpMessageConverter` |
| **Uso típico** | Aplicações *Server-Side Rendering* (SSR) | APIs RESTful consumidas por SPAs ([[Angular (MOC)|Angular]]), apps e integrações |
| **Negociação de conteúdo** | HTML renderizado no servidor | JSON/XML conforme cabeçalhos `Accept` e `Content-Type` |

### Anotações de mapeamento e extração de dados

- **Rotas**: `@GetMapping`, `@PostMapping`, `@PutMapping`, `@PatchMapping`, `@DeleteMapping`.
- **`@PathVariable`**: identifica um recurso específico no caminho (`/api/orders/{id}`).
- **`@RequestParam`**: filtros, paginação e ordenação na *query string* (`?page=0&size=20&sort=createdAt,desc`).
- **`@RequestBody`**: desserializa o JSON do corpo para um `record` DTO; combine sempre com `@Valid`.
- **`@RequestHeader`**: extrai cabeçalhos como `If-Match`, `Idempotency-Key` ou `Accept-Language`.

> [!warning] Visão de Mentor — Controller fino e nunca exponha `@Entity`
> O `@RestController` é apenas a **camada de adaptação HTTP**. Regras de negócio, controle transacional (`@Transactional`) e acesso a repositórios pertencem ao `@Service`/UseCase. Além disso, **nunca** receba ou retorne `@Entity` JPA no controller: isso abre vulnerabilidade de **Mass Assignment** (o cliente altera campos internos como `role` ou `saldo`), causa `LazyInitializationException` na serialização e acopla o contrato público da API ao esquema do banco.

## Exemplo prático na Engenharia de Software

Implementação limpa em **Java 21 + Spring Boot 3** separando DTOs (`record`), `UseCase`, `Controller` e tratamento global de erros com `ProblemDetail` (RFC 9457):

### 1. DTOs com Bean Validation (`record`)

```java
package com.exemplo.orders.api.dto;

import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.Positive;
import jakarta.validation.constraints.Size;
import java.math.BigDecimal;
import java.util.UUID;

public record CreateOrderRequest(
    @NotBlank(message = "Nome do cliente é obrigatório")
    @Size(max = 120)
    String cliente,

    @Positive(message = "Valor do pedido deve ser maior que zero")
    BigDecimal valor
) {}

public record OrderResponse(UUID id, String cliente, BigDecimal valor, String status) {}
```

### 2. UseCase/Service e Repository (camada de aplicação)

```java
package com.exemplo.orders.application;

import com.exemplo.orders.api.dto.CreateOrderRequest;
import com.exemplo.orders.api.dto.OrderResponse;
import com.exemplo.orders.domain.Order;
import com.exemplo.orders.domain.OrderNotFoundException;
import com.exemplo.orders.domain.OrderRepository;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import java.util.UUID;

@Service
public class OrderService {

    private final OrderRepository repository;

    public OrderService(OrderRepository repository) {
        this.repository = repository;
    }

    @Transactional
    public OrderResponse criar(CreateOrderRequest request) {
        Order salvo = repository.save(Order.criar(request.cliente(), request.valor()));
        return toResponse(salvo);
    }

    @Transactional(readOnly = true)
    public OrderResponse buscarPorId(UUID id) {
        Order pedido = repository.findById(id)
            .orElseThrow(() -> new OrderNotFoundException(id));
        return toResponse(pedido);
    }

    @Transactional
    public void cancelar(UUID id) {
        Order pedido = repository.findById(id)
            .orElseThrow(() -> new OrderNotFoundException(id));
        pedido.cancelar();
    }

    private OrderResponse toResponse(Order order) {
        return new OrderResponse(order.getId(), order.getCliente(), order.getValor(), order.getStatus().name());
    }
}
```

### 3. `@RestController` com `Location` e status semânticos

```java
package com.exemplo.orders.api;

import com.exemplo.orders.api.dto.CreateOrderRequest;
import com.exemplo.orders.api.dto.OrderResponse;
import com.exemplo.orders.application.OrderService;
import jakarta.validation.Valid;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;
import org.springframework.web.servlet.support.ServletUriComponentsBuilder;
import java.net.URI;
import java.util.UUID;

@RestController
@RequestMapping("/api/v1/orders")
public class OrderController {

    private final OrderService service;

    public OrderController(OrderService service) {
        this.service = service;
    }

    @GetMapping("/{id}")
    public ResponseEntity<OrderResponse> buscar(@PathVariable UUID id) {
        return ResponseEntity.ok(service.buscarPorId(id));
    }

    @PostMapping
    public ResponseEntity<OrderResponse> criar(@Valid @RequestBody CreateOrderRequest request) {
        OrderResponse criado = service.criar(request);
        URI location = ServletUriComponentsBuilder.fromCurrentRequest()
            .path("/{id}")
            .buildAndExpand(criado.id())
            .toUri();
        return ResponseEntity.created(location).body(criado); // 201 Created + Location
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> cancelar(@PathVariable UUID id) {
        service.cancelar(id);
        return ResponseEntity.noContent().build(); // 204 No Content
    }
}
```

### 4. `@RestControllerAdvice` com `ProblemDetail` (RFC 9457)

```java
package com.exemplo.orders.api.exception;

import com.exemplo.orders.domain.OrderNotFoundException;
import org.springframework.http.HttpStatus;
import org.springframework.http.ProblemDetail;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;
import java.net.URI;
import java.util.Map;
import java.util.stream.Collectors;

@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(OrderNotFoundException.class)
    public ProblemDetail handleNotFound(OrderNotFoundException ex) {
        ProblemDetail problem = ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, ex.getMessage());
        problem.setTitle("Recurso não encontrado");
        problem.setType(URI.create("https://api.exemplo.com/errors/order-not-found"));
        return problem;
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ProblemDetail handleValidation(MethodArgumentNotValidException ex) {
        ProblemDetail problem = ProblemDetail.forStatusAndDetail(
            HttpStatus.BAD_REQUEST, "Um ou mais campos estão inválidos."
        );
        problem.setTitle("Erro de validação");
        Map<String, String> erros = ex.getBindingResult().getFieldErrors().stream()
            .collect(Collectors.toMap(
                fe -> fe.getField(),
                fe -> fe.getDefaultMessage() != null ? fe.getDefaultMessage() : "Inválido",
                (a, b) -> a
            ));
        problem.setProperty("invalidFields", erros);
        return problem;
    }
}
```

## Segurança, Confiabilidade e Boas Práticas

- **Idempotência de `PUT`/`DELETE` vs. `POST`**: `PUT` (substituição integral) e `DELETE` (remoção) devem produzir o mesmo estado final mesmo se repetidos por *retry* de rede. `POST` não é idempotente por natureza — em endpoints financeiros ou de criação sensível, aceite o cabeçalho `Idempotency-Key` com persistência única no banco.
- **Proteção contra vazamento de detalhes internos**: no `@RestControllerAdvice`, nunca exponha *stack traces*, queries SQL ou nomes de classes internas em `detail`; registre o erro completo apenas nos logs com `correlationId`.
- **Validação sintática vs. invariantes de domínio**: `@Valid` protege o contrato de entrada (formato, nulidade, limites), mas regras de negócio (ex.: "pedido cancelado não pode ser pago") devem residir nas entidades e casos de uso.
- **Paginação obrigatória em coleções**: evite endpoints `GET /api/orders` sem limite (`Pageable`), que podem esgotar memória da JVM sob tabelas grandes.
- **Versionamento e evolução compatível**: prefira mudanças retrocompatíveis (adicionar campos opcionais); para quebras de contrato, versione explicitamente (`/api/v1/...`) e documente via OpenAPI/Swagger.

## Testes

Use **`@WebMvcTest`** + **`MockMvc`** (testando apenas a camada web com o `@Service` mockado via `@MockitoBean` / `@MockBean`) para validar rotas, status HTTP, cabeçalho `Location`, Bean Validation e formato `ProblemDetail`:

```java
@WebMvcTest(controllers = {OrderController.class, GlobalExceptionHandler.class})
class OrderControllerTest {

    @Autowired private MockMvc mockMvc;
    @MockitoBean private OrderService service;

    @Test
    void deveRetornar400ComProblemDetailQuandoPayloadForInvalido() throws Exception {
        mockMvc.perform(post("/api/v1/orders")
                .contentType(MediaType.APPLICATION_JSON)
                .content("""
                    {"cliente": "", "valor": -10}
                """))
            .andExpect(status().isBadRequest())
            .andExpect(header().string("Content-Type", containsString("application/problem+json")))
            .andExpect(jsonPath("$.title").value("Erro de validação"))
            .andExpect(jsonPath("$.invalidFields.cliente").exists())
            .andExpect(jsonPath("$.invalidFields.valor").exists());
    }
}
```

- Complemente com testes unitários do `OrderService` ([[TDD]]) e testes de integração de ponta a ponta cobrindo `201 Created`, `404 Not Found` e `204 No Content`.

## Checklist

- [ ] `@RestController` restrito à adaptação HTTP, sem regras de negócio nem acesso direto a `Repository`.
- [ ] Entidades JPA isoladas — entrada e saída exclusivamente por `record` DTOs.
- [ ] Validação de entrada com `@Valid` e anotações `jakarta.validation`.
- [ ] Respostas `201 Created` acompanhadas do cabeçalho `Location`.
- [ ] `@RestControllerAdvice` centralizado retornando `ProblemDetail` (RFC 9457) sem vazar *stack trace*.
- [ ] Coleções paginadas (`Pageable`) e limites máximos definidos.
- [ ] Endpoints testados com `@WebMvcTest` + `MockMvc` cobrindo sucesso, validação (`400`) e não encontrado (`404`).

## Glossário

- **`DispatcherServlet`**: *Front Controller* do Spring MVC responsável por rotear requisições HTTP aos controladores e serializar respostas.
- **`HttpMessageConverter`**: mecanismo do Spring (usando Jackson para JSON) que converte o corpo HTTP em objetos Java e vice-versa.
- **`ProblemDetail` (RFC 9457)**: formato JSON padronizado (`application/problem+json`) para descrever erros HTTP com campos `type`, `title`, `status`, `detail` e extensões.
- **Mass Assignment**: vulnerabilidade em que o cliente injeta propriedades não previstas no JSON que sobrescrevem atributos internos do modelo.
- **Idempotência**: garantia de que múltiplas execuções idênticas de uma operação produzem o mesmo estado final no servidor.

## Conexões

- [[Protocolo HTTP, URL, Headers e ETag]] — fundamenta os verbos, status, cabeçalhos e controle de cache/concorrência operados pelo controller.
- [[Injeção de Dependências no Spring]] — conecta `OrderController` ao `OrderService` por injeção via construtor.
- [[POO aplicada no Spring Boot]] — aplica encapsulamento e DTOs `record` na fronteira HTTP.
- [[Organização de Pacotes (By Layer vs By Feature)]] — define onde posicionar controllers, casos de uso e handlers de exceção no projeto.
- [[Internacionalização (i18n) e LocaleResolver no Spring]] — traduz títulos e detalhes retornados pelo `@RestControllerAdvice`.
- [[Webhook]] — caso especializado de `@RestController` voltado para ingestão assinada de eventos externos.
- [[Integridade]] — validação de contratos, DTOs imutáveis e idempotência preservam a consistência dos dados recebidos.
- [[TDD]] — testes com `@WebMvcTest` e `MockMvc` garantem regressão rápida da camada REST.

## Referências

- **Spring.** *Spring Framework Reference — Annotated Controllers* — https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller.html
- **Spring.** *Spring Framework Reference — Error Responses (`ProblemDetail`)* — https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-ann-rest-exceptions.html
- **IETF.** *RFC 9457 — Problem Details for HTTP APIs* — https://www.rfc-editor.org/rfc/rfc9457
- **Fielding, R. T.** *Architectural Styles and the Design of Network-based Software Architectures (REST)* — University of California, Irvine, 2000.
