---
title: "Protocolo HTTP, URL, Headers e ETag"
aliases:
  - "HTTP"
  - "URL"
  - "Headers HTTP"
  - "ETag"
  - "RFC 9110"
  - "Concorrência Otimista HTTP"
tags:
  - http
  - url
  - rest
  - web
  - java
  - spring-boot
  - engenharia-de-software
tipo: conceito
status: em-estudo
criado: 2026-11-27
---

# Protocolo HTTP, URL, Headers e ETag

> [!abstract] Resumo
> O **HTTP (*Hypertext Transfer Protocol*)** é o protocolo de camada de aplicação, *stateless* e orientado a requisição-resposta, que sustenta a Web e APIs REST. Compreender sua semântica (RFC 9110) — anatomia de **URLs**, propriedades dos **métodos**, negociação por **Headers** e requisições condicionais com **ETag** (`304` e `412`) — é essencial para construir sistemas performáticos, seguros e resistentes a condições de corrida.

Parte de: [[Spring Boot (MOC)]]

## Objetivos de aprendizagem

Ao estudar este material, você deverá ser capaz de:
- Explicar a arquitetura *stateless* do HTTP e classificar os métodos quanto à **segurança (*safe*)**, **idempotência** e **cacheabilidade**.
- Decompor cada componente de uma **URL** e identificar o que trafega pela rede e o que permanece no cliente.
- Empregar **Request Headers** e **Response Headers** corretamente para autenticação, negociação de conteúdo e cache.
- Implementar requisições condicionais com **ETag** usando `If-None-Match` (`304 Not Modified`) e `If-Match` (`412 Precondition Failed`).
- Diferenciar *Strong ETag* de *Weak ETag* e evitar erros comuns de segurança em URLs e caches intermediários.

## Conceito e Funcionamento

### 1. Semântica e propriedades dos métodos HTTP (RFC 9110)

Um método é **seguro (*safe*)** quando não altera o estado do recurso no servidor (apenas leitura), e **idempotente** quando executá-lo $N$ vezes produz o mesmo efeito de executá-lo uma única vez:

| Método | Intenção | Seguro (*Safe*) | Idempotente | Cacheável |
| :--- | :--- | :---: | :---: | :---: |
| **`GET`** | Recuperar representação do recurso | Sim | Sim | Sim |
| **`HEAD`** | Recuperar apenas headers (sem corpo) | Sim | Sim | Sim |
| **`POST`** | Criar recurso ou disparar processamento | Não | Não | Apenas com headers explícitos |
| **`PUT`** | Substituir integralmente o recurso alvo | Não | Sim | Não |
| **`PATCH`** | Aplicar alteração parcial no recurso | Não | Não (em geral) | Não |
| **`DELETE`** | Remover o recurso alvo | Não | Sim | Não |
| **`OPTIONS`** | Descrever capacidades / *preflight* CORS | Sim | Sim | Não |

### 2. Anatomia da URL (RFC 3986)

```text
https://api.exemplo.com:8443/v1/produtos/42?moeda=BRL&expand=itens#especificacoes
└─1──┘  └──────2──────┘└─3─┘└──────4──────┘└──────────5──────────┘└──────6──────┘
```

1. **Scheme**: protocolo (`http` porta 80; `https` sobre TLS porta 443).
2. **Host**: domínio DNS ou endereço IP do servidor de origem.
3. **Port**: porta TCP (omitida quando padrão do *scheme*).
4. **Path**: caminho hierárquico que identifica o recurso.
5. **Query String**: pares `chave=valor` após `?` para filtros, ordenação e paginação.
6. **Fragment**: `#especificacoes` — interpretado **exclusivamente no cliente** (navegador/SPA); **nunca é enviado ao servidor**.

*(Nota: a sintaxe obsoleta `usuario:senha@host` — User Info — é formalmente desencorajada pela RFC 9110 por vazar credenciais em logs e históricos).*

### 3. Headers essenciais em APIs

- **Request Headers**: `Host`, `Authorization` (`Bearer <jwt>`), `Accept` (`application/json`), `Content-Type`, `Accept-Language`, `If-None-Match`, `If-Match`, `Idempotency-Key`.
- **Response Headers**: `Content-Type`, `Location` (em `201 Created` e redirects `3xx`), `ETag`, `Cache-Control`, `Vary`, `Retry-After`, `Set-Cookie`.

### 4. Requisições condicionais com ETag (`304` e `412`)

A **ETag (*Entity Tag*)** é um identificador opaco da versão atual da representação de um recurso (por exemplo, derivado da coluna `@Version` do banco ou de um hash SHA-256 do conteúdo). Ela viabiliza dois fluxos críticos:

```mermaid
sequenceDiagram
    participant C1 as "Cliente A"
    participant C2 as "Cliente B"
    participant API as "API Spring Boot"

    C1->>API: 1. GET /api/v1/produtos/42
    API-->>C1: 2. 200 OK + ETag "3" + JSON

    Note over C1,API: Cenário 1 — Revalidação de Cache (If-None-Match)
    C1->>API: 3. GET /api/v1/produtos/42 + If-None-Match "3"
    API-->>C1: 4. 304 Not Modified (sem corpo, economiza banda)

    Note over C2,API: Cenário 2 — Concorrência Otimista (If-Match)
    C2->>API: 5. PUT /api/v1/produtos/42 + If-Match "3"
    API-->>C2: 6. 200 OK + ETag "4" (recurso atualizado)
    C1->>API: 7. PUT /api/v1/produtos/42 + If-Match "3" (versão antiga)
    API-->>C1: 8. 412 Precondition Failed (evita Lost Update)
```

> [!important] Strong ETag vs. Weak ETag
> - **Strong ETag (`"v3"`)**: garante equivalência **byte a byte** da representação. Obrigatória em requisições `If-Match` para controle de concorrência em escrita (`PUT`/`PATCH`/`DELETE`).
> - **Weak ETag (`W/"v3"`)**: indica equivalência **semântica** (o conteúdo significa o mesmo, mas bytes podem variar, ex.: compressão gzip ou ordem de chaves JSON). Segundo a RFC 9110, uma *weak ETag* serve para cache (`If-None-Match`), mas **nunca casa** na comparação forte exigida por `If-Match`.

> [!warning] Visão de Mentor — Nunca trafegue segredos na URL nem envie corpo em `GET`
> URLs e *Query Strings* ficam gravadas em logs de Nginx, *load balancers*, APM e histórico do navegador: tokens, senhas e CPFs devem ir apenas em headers (`Authorization`) ou corpo JSON sobre **HTTPS**. Da mesma forma, evite `@RequestBody` em `GET`, pois proxies, CDNs e clientes HTTP frequentemente descartam o corpo de requisições `GET`.

## Exemplo prático na Engenharia de Software

Implementação em **Java 21 + Spring Boot 3** separando `Controller`, `Service` e `Repository`, suportando tanto revalidação de cache (`If-None-Match` → `304`) quanto concorrência otimista (`If-Match` → `412`):

### 1. DTOs e Service com controle de versão

```java
package com.exemplo.catalogo.application;

import com.exemplo.catalogo.domain.Produto;
import com.exemplo.catalogo.domain.ProdutoRepository;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import java.math.BigDecimal;

@Service
public class ProdutoService {

    private final ProdutoRepository repository;

    public ProdutoService(ProdutoRepository repository) {
        this.repository = repository;
    }

    @Transactional(readOnly = true)
    public ProdutoView buscarPorId(Long id) {
        Produto p = repository.findById(id).orElseThrow();
        return new ProdutoView(p.getId(), p.getNome(), p.getPreco(), p.getVersion());
    }

    @Transactional
    public ProdutoView atualizar(Long id, AtualizarProdutoRequest req, long versaoEsperada) {
        Produto p = repository.findById(id).orElseThrow();
        if (p.getVersion() != versaoEsperada) {
            throw new PreconditionFailedException("Versão desatualizada. Atualize o recurso antes de salvar.");
        }
        p.atualizar(req.nome(), req.preco());
        Produto salvo = repository.saveAndFlush(p); // incrementa @Version
        return new ProdutoView(salvo.getId(), salvo.getNome(), salvo.getPreco(), salvo.getVersion());
    }

    public record AtualizarProdutoRequest(String nome, BigDecimal preco) {}
    public record ProdutoView(Long id, String nome, BigDecimal preco, long version) {}
}
```

### 2. Controller aplicando `ETag`, `If-None-Match` (`304`) e `If-Match` (`412`)

```java
package com.exemplo.catalogo.api;

import com.exemplo.catalogo.application.PreconditionFailedException;
import com.exemplo.catalogo.application.ProdutoService;
import com.exemplo.catalogo.application.ProdutoService.*;
import org.springframework.http.CacheControl;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;
import org.springframework.web.context.request.WebRequest;
import java.util.concurrent.TimeUnit;

@RestController
@RequestMapping("/api/v1/produtos")
public class ProdutoEtagController {

    private final ProdutoService service;

    public ProdutoEtagController(ProdutoService service) {
        this.service = service;
    }

    @GetMapping("/{id}")
    public ResponseEntity<ProdutoView> buscar(@PathVariable Long id, WebRequest webRequest) {
        ProdutoView produto = service.buscarPorId(id);
        String etag = String.valueOf(produto.version());

        // Spring compara If-None-Match com a ETag e já prepara 304 Not Modified se não mudou
        if (webRequest.checkNotModified(etag)) {
            return null;
        }

        return ResponseEntity.ok()
            .cacheControl(CacheControl.maxAge(30, TimeUnit.SECONDS).cachePrivate().mustRevalidate())
            .eTag(etag) // gera header ETag: "3"
            .body(produto);
    }

    @PutMapping("/{id}")
    public ResponseEntity<ProdutoView> atualizar(
            @PathVariable Long id,
            @RequestHeader(value = "If-Match", required = false) String ifMatch,
            @RequestBody AtualizarProdutoRequest request) {

        if (ifMatch == null || ifMatch.isBlank()) {
            // 428 Precondition Required quando a API exige If-Match obrigatório
            return ResponseEntity.status(HttpStatus.PRECONDITION_REQUIRED).build();
        }
        if (ifMatch.startsWith("W/")) {
            return ResponseEntity.status(HttpStatus.PRECONDITION_FAILED).build(); // Weak ETag rejeitada
        }

        long versaoEsperada = Long.parseLong(ifMatch.replace("\"", ""));
        try {
            ProdutoView atualizado = service.atualizar(id, request, versaoEsperada);
            return ResponseEntity.ok()
                .eTag(String.valueOf(atualizado.version()))
                .body(atualizado);
        } catch (PreconditionFailedException ex) {
            return ResponseEntity.status(HttpStatus.PRECONDITION_FAILED).build(); // 412
        }
    }
}
```

## Segurança, Confiabilidade e Boas Práticas

- **HTTPS/TLS obrigatório**: sem TLS, headers como `Authorization`, `Cookie` e o payload trafegam em texto claro; em produção, configure redirecionamento HTTPS e HSTS no proxy reverso ([[Configuração de VPS]]).
- **`Cache-Control` e `Vary` para dados privados**: respostas autenticadas nunca devem ser cacheadas em CDNs compartilhadas; use `Cache-Control: private, no-store` para dados sensíveis e inclua `Vary: Accept-Language, Authorization` quando a resposta variar por cabeçalho.
- **Exigindo `If-Match` com `428 Precondition Required`**: em recursos críticos sujeitos a edição concorrente, rejeitar `PUT` sem `If-Match` com `428` impede que clientes antigos ignorem a proteção contra *Lost Update*.
- **Cuidado com `ShallowEtagHeaderFilter`**: esse filtro do Spring gera ETag calculando hash MD5 da resposta já renderizada — economiza banda de rede (`304`), mas **não evita** a consulta ao banco nem o processamento no servidor. Para aliviar o banco, derive a ETag de `@Version` ou `updatedAt`.
- **Negociação explícita de `Content-Type`**: rejeite payloads inesperados com `415 Unsupported Media Type` e respeite o `Accept` do cliente (`406 Not Acceptable`).

## Testes

Com `@WebMvcTest` + `MockMvc`, valide emissão da `ETag`, cache (`304`) e concorrência otimista (`412` e `428`):

```java
@WebMvcTest(ProdutoEtagController.class)
class ProdutoEtagControllerTest {

    @Autowired private MockMvc mockMvc;
    @MockitoBean private ProdutoService service;

    @Test
    void deveRetornar304QuandoIfNoneMatchBaterComVersaoAtual() throws Exception {
        when(service.buscarPorId(42L)).thenReturn(new ProdutoView(42L, "Teclado", new BigDecimal("250.00"), 3L));

        mockMvc.perform(get("/api/v1/produtos/42").header("If-None-Match", "\"3\""))
            .andExpect(status().isNotModified())
            .andExpect(header().string("ETag", "\"3\""))
            .andExpect(content().string(""));
    }

    @Test
    void deveRetornar412QuandoIfMatchEstiverDesatualizado() throws Exception {
        when(service.atualizar(eq(42L), any(), eq(2L))).thenThrow(new PreconditionFailedException("Desatualizada"));

        mockMvc.perform(put("/api/v1/produtos/42")
                .header("If-Match", "\"2\"")
                .contentType(MediaType.APPLICATION_JSON)
                .content("""
                    {"nome": "Teclado Pro", "preco": 300.00}
                """))
            .andExpect(status().isPreconditionFailed());
    }
}
```

## Checklist

- [ ] Nenhuma credencial, token ou dado sensível trafegado na URL ou *Query String*.
- [ ] Métodos HTTP respeitando semântica de segurança (*safe*) e idempotência (`GET`, `PUT`, `DELETE`).
- [ ] `ETag` forte (`"versao"`) emitida em recursos sujeitos a cache ou edição concorrente.
- [ ] `If-None-Match` validado retornando `304 Not Modified` sem corpo.
- [ ] `If-Match` verificado em atualizações críticas retornando `412 Precondition Failed` em conflito (e `428` se ausente).
- [ ] `Cache-Control` configurado adequadamente (`private`/`no-store` para dados sensíveis).
- [ ] Testes `MockMvc` cobrindo `200` + `ETag`, `304 Not Modified` e `412 Precondition Failed`.

## Glossário

- **Stateless**: propriedade em que cada requisição HTTP contém todas as informações necessárias para ser processada, sem depender de estado de sessão mantido no servidor.
- **ETag (*Entity Tag*)**: identificador de versão de uma representação retornado no cabeçalho HTTP para cache e controle de concorrência.
- **Lost Update**: anomalia de concorrência em que duas edições simultâneas fazem a última gravação sobrescrever silenciosamente as alterações da primeira.
- **Requisição Condicional**: requisição HTTP guiada por pré-condições (`If-None-Match`, `If-Match`, `If-Modified-Since`) que alteram a execução conforme o estado atual do recurso.
- **Content Negotiation**: mecanismo pelo qual cliente e servidor negociam formato (`Accept`), idioma (`Accept-Language`) e compressão (`Accept-Encoding`).

## Conexões

- [[RestController e APIs REST no Spring]] — camada do Spring MVC que consome rotas, headers e produz códigos HTTP semânticos.
- [[Níveis de Isolamento e Concorrência]] — `ETag` + `If-Match` estende o controle de concorrência otimista (`@Version`) até a camada HTTP.
- [[Internacionalização (i18n) e LocaleResolver no Spring]] — utiliza negociação de conteúdo via cabeçalho `Accept-Language`.
- [[Webhook]] — integra sistemas via `HTTP POST`, cabeçalhos de assinatura HMAC e status `202`/`401`/`500`.
- [[Confidencialidade]] — HTTPS/TLS protege cabeçalhos `Authorization`, cookies e payloads contra interceptação.
- [[Integridade]] — pré-condições `If-Match` impedem sobrescritas silenciosas e corrupção lógica de recursos.
- [[Configuração de VPS]] — onde TLS, Nginx e cabeçalhos de cache/segurança são aplicados em produção.

## Referências

- **IETF.** *RFC 9110 — HTTP Semantics* — https://www.rfc-editor.org/rfc/rfc9110
- **IETF.** *RFC 9111 — HTTP Caching* — https://www.rfc-editor.org/rfc/rfc9111
- **IETF.** *RFC 3986 — Uniform Resource Identifier (URI): Generic Syntax* — https://www.rfc-editor.org/rfc/rfc3986
- **Spring.** *Spring Framework Reference — HTTP Caching & ETags* — https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-caching.html
- **MDN Web Docs.** *HTTP Conditional Requests & Headers* — https://developer.mozilla.org/en-US/docs/Web/HTTP/Conditional_requests
