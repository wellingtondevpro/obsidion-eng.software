---
title: "Internacionalização (i18n) e LocaleResolver no Spring"
aliases:
  - "Internacionalização no Spring"
  - "i18n Spring Boot"
  - "LocaleResolver"
  - "MessageSource"
  - "AcceptHeaderLocaleResolver"
  - "Localização (l10n)"
tags:
  - spring-boot
  - i18n
  - internacionalizacao
  - java
  - angular
  - engenharia-de-software
tipo: conceito
status: em-estudo
criado: 2026-11-27
---

# Internacionalização (i18n) e LocaleResolver no Spring

> [!abstract] Resumo
> A **Internacionalização (i18n)** prepara uma aplicação para suportar múltiplos idiomas e convenções regionais sem alterar sua lógica de negócio, enquanto a **Localização (l10n)** fornece traduções e formatos específicos de cada região. No Spring Boot, esse mecanismo apoia-se em **`LocaleResolver`** (que determina o `Locale` ativo na requisição) e **`MessageSource`** (que resolve chaves semânticas em arquivos `messages*.properties`).

Parte de: [[Spring Boot (MOC)]]

## Objetivos de aprendizagem

Ao estudar este material, você deverá ser capaz de:
- Diferenciar **i18n** (*internationalization*) de **l10n** (*localization*) e estruturar *bundles* `messages*.properties` com chaves semânticas.
- Explicar como `DispatcherServlet`, `LocaleResolver`, `LocaleContextHolder` e `MessageSource` colaboram durante uma requisição HTTP.
- Escolher a estratégia adequada de `LocaleResolver` (`AcceptHeaderLocaleResolver`, `CookieLocaleResolver`, `SessionLocaleResolver`) para APIs *stateless* vs. SSR.
- Integrar i18n com Bean Validation (`@Valid`), `@RestControllerAdvice` (`ProblemDetail`) e um frontend [[Angular (MOC)|Angular]] via `HttpInterceptor`.
- Evitar armadilhas de produção relacionadas a *fallback* do sistema operacional, codificação UTF-8, moedas, datas e fusos horários.

## Conceito e Funcionamento

### Fluxo da resolução de idioma na requisição HTTP

```mermaid
sequenceDiagram
    participant NG as "Frontend (Angular HttpInterceptor)"
    participant DS as "DispatcherServlet"
    participant LR as "AcceptHeaderLocaleResolver"
    participant LC as "LocaleContextHolder (ThreadLocal)"
    participant MS as "MessageSource (ResourceBundle)"

    NG->>DS: 1. GET /api/v1/usuarios/99 + Accept-Language en-US
    DS->>LR: 2. resolveLocale(request)
    LR-->>DS: 3. Retorna Locale(en_US) ou defaultLocale(pt_BR)
    DS->>LC: 4. Vincula Locale à thread atual
    DS->>MS: 5. getMessage(user.not.found, args, locale)
    Note over MS: Busca messages_en_US -> messages_en -> messages.properties
    MS-->>NG: 6. 404 ProblemDetail traduzido (User 99 not found)
```

### Comparativo das implementações de `LocaleResolver`

| Implementação | Onde persiste a escolha | Natureza | Uso recomendado |
| :--- | :--- | :--- | :--- |
| **`AcceptHeaderLocaleResolver`** | Cabeçalho HTTP `Accept-Language` | *Stateless* | **APIs REST** consumidas por SPAs ([[Angular (MOC)|Angular]], React) e apps mobile |
| **`CookieLocaleResolver`** | Cookie no navegador do cliente | *Stateless* no servidor | Aplicações web MVC/Thymeleaf com seletor de idioma persistente |
| **`SessionLocaleResolver`** | `HttpSession` no servidor | *Stateful* | Sistemas legados baseados em sessão no servidor |
| **`FixedLocaleResolver`** | Fixo na configuração | Imutável | Microserviços internos restritos a um único idioma institucional |

- Em aplicações SSR com `CookieLocaleResolver` ou `SessionLocaleResolver`, adiciona-se o `LocaleChangeInterceptor` para permitir alternância via *query param* (`?lang=en`). Em APIs REST com `AcceptHeaderLocaleResolver`, esse interceptor **não deve** ser usado (lança `UnsupportedOperationException` ao tentar chamar `setLocale`).

> [!important] Ordem de *fallback* e o perigo do Locale do SO
> Ao buscar `en_US`, o `MessageSource` procura nesta ordem: `messages_en_US.properties` → `messages_en.properties` → `messages_<systemLocale>.properties` (se `fallbackToSystemLocale=true`) → `messages.properties`. Se `fallbackToSystemLocale` ficar `true` (padrão), o mesmo container [[Docker e Docker Compose|Docker]] pode responder em inglês na nuvem Linux (`en_US`) e em português na máquina local (`pt_BR`). Defina sempre **`fallbackToSystemLocale(false)`**.

> [!tip] Visão de Mentor — Locale é apresentação, nunca segurança
> Nunca armazene idioma dentro de *claims* de autenticação JWT como fonte única nem misture regras de negócio com texto traduzido. Use **chaves semânticas hierárquicas** (`order.status.invalid`, `validation.email.invalid`) e delegue tradução apenas às fronteiras de saída (respostas, validações e notificações).

## Exemplo prático na Engenharia de Software

### 1. Arquivos de mensagens (UTF-8)

```properties
# src/main/resources/i18n/messages.properties (padrão pt-BR)
user.not.found=Usuário {0} não encontrado.
validation.user.name.blank=O nome do usuário é obrigatório.
error.title.not.found=Recurso não encontrado

# src/main/resources/i18n/messages_en.properties
user.not.found=User {0} not found.
validation.user.name.blank=User name is required.
error.title.not.found=Resource not found
```

### 2. Configuração Spring Boot 3 (`MessageSource`, `LocaleResolver` e Bean Validation)

```java
package com.exemplo.i18n.config;

import org.springframework.context.MessageSource;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.context.support.ReloadableResourceBundleMessageSource;
import org.springframework.validation.beanvalidation.LocalValidatorFactoryBean;
import org.springframework.web.servlet.LocaleResolver;
import org.springframework.web.servlet.i18n.AcceptHeaderLocaleResolver;
import java.util.List;
import java.util.Locale;

@Configuration
public class I18nConfig {

    @Bean
    public MessageSource messageSource() {
        var source = new ReloadableResourceBundleMessageSource();
        source.setBasename("classpath:i18n/messages");
        source.setDefaultEncoding("UTF-8");
        source.setFallbackToSystemLocale(false);
        source.setUseCodeAsDefaultMessage(false);
        return source;
    }

    @Bean
    public LocaleResolver localeResolver() {
        var resolver = new AcceptHeaderLocaleResolver();
        resolver.setDefaultLocale(Locale.of("pt", "BR"));
        resolver.setSupportedLocales(List.of(Locale.of("pt", "BR"), Locale.ENGLISH, Locale.of("es")));
        return resolver;
    }

    @Bean
    public LocalValidatorFactoryBean validator(MessageSource messageSource) {
        var bean = new LocalValidatorFactoryBean();
        bean.setValidationMessageSource(messageSource); // integra @NotBlank(message = "{validation...}")
        return bean;
    }
}
```

### 3. Service de mensagens, Controller e `@RestControllerAdvice` traduzido

```java
package com.exemplo.i18n.application;

import org.springframework.context.MessageSource;
import org.springframework.context.i18n.LocaleContextHolder;
import org.springframework.stereotype.Service;

@Service
public class MensagemService {

    private final MessageSource messageSource;

    public MensagemService(MessageSource messageSource) {
        this.messageSource = messageSource;
    }

    public String obter(String chave, Object... args) {
        return messageSource.getMessage(chave, args, LocaleContextHolder.getLocale());
    }
}
```

```java
package com.exemplo.i18n.api;

import com.exemplo.i18n.application.MensagemService;
import com.exemplo.i18n.domain.UsuarioNotFoundException;
import jakarta.validation.Valid;
import jakarta.validation.constraints.NotBlank;
import org.springframework.http.HttpStatus;
import org.springframework.http.ProblemDetail;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/v1/usuarios")
public class UsuarioController {

    @PostMapping
    public ResponseEntity<Void> criar(@Valid @RequestBody CriarUsuarioRequest request) {
        return ResponseEntity.status(HttpStatus.CREATED).build();
    }

    @GetMapping("/{id}")
    public ResponseEntity<Void> buscar(@PathVariable Long id) {
        throw new UsuarioNotFoundException(id);
    }

    public record CriarUsuarioRequest(
        @NotBlank(message = "{validation.user.name.blank}") String nome
    ) {}
}

@RestControllerAdvice
class I18nExceptionHandler {

    private final MensagemService mensagens;

    I18nExceptionHandler(MensagemService mensagens) {
        this.mensagens = mensagens;
    }

    @ExceptionHandler(UsuarioNotFoundException.class)
    public ProblemDetail handleNotFound(UsuarioNotFoundException ex) {
        ProblemDetail problem = ProblemDetail.forStatusAndDetail(
            HttpStatus.NOT_FOUND,
            mensagens.obter("user.not.found", ex.getUsuarioId())
        );
        problem.setTitle(mensagens.obter("error.title.not.found"));
        return problem;
    }
}
```

### 4. Integração com Frontend Angular (`HttpInterceptor` funcional)

```typescript
import { HttpInterceptorFn } from '@angular/common/http';

export const localeInterceptor: HttpInterceptorFn = (req, next) => {
  const idioma = localStorage.getItem('app_locale') ?? navigator.language ?? 'pt-BR';
  return next(req.clone({ setHeaders: { 'Accept-Language': idioma } }));
};
```

## Segurança, Confiabilidade e Boas Práticas

- **Dados estruturados na API, formatação na borda**: trafegue valores monetários como `BigDecimal` + código ISO-4217 (`"currency": "BRL"`) e datas em ISO-8601 UTC (`Instant`: `"2026-11-27T14:30:00Z"`). Evite formatar moeda (`R$ 1.200,50` vs. `$1,200.50`) ou datas localizadas dentro de campos de dados JSON, pois isso quebra clientes analíticos e filtros — formate no frontend ou em documentos/e-mails gerados.
- **Limitar `supportedLocales`**: configurar `setSupportedLocales(...)` impede que cabeçalhos `Accept-Language` malformados ou idiomas não suportados provoquem comportamentos imprevisíveis, redirecionando com segurança para o `defaultLocale`.
- **Pluralização e `MessageFormat`**: lembre-se de que aspas simples (`'`) no `MessageFormat` funcionam como caractere de escape (ex.: `it''s`, não `it's`). Para pluralizações complexas em vários idiomas, considere ICU4J (`PluralFormat`).
- **Propagação de `Locale` em chamadas `@Async`**: `LocaleContextHolder` usa `ThreadLocal`; ao disparar e-mails assíncronos, passe o `Locale` explicitamente no payload do evento ou configure um `TaskDecorator` no executor.
- **Cabeçalho `Vary: Accept-Language`**: quando respostas traduzidas forem cacheadas por proxies/CDNs, inclua `Vary: Accept-Language` para não servir conteúdo em inglês a um usuário em português.

## Testes

Valide resolução de idioma, *fallback* e tradução de erros com `@WebMvcTest` + `MockMvc`:

```java
@WebMvcTest(controllers = {UsuarioController.class, I18nExceptionHandler.class})
@Import({I18nConfig.class, MensagemService.class})
class UsuarioI18nControllerTest {

    @Autowired private MockMvc mockMvc;

    @Test
    void deveRetornarErroEmInglesQuandoAcceptLanguageForEn() throws Exception {
        mockMvc.perform(get("/api/v1/usuarios/99").header("Accept-Language", "en-US"))
            .andExpect(status().isNotFound())
            .andExpect(jsonPath("$.title").value("Resource not found"))
            .andExpect(jsonPath("$.detail").value("User 99 not found."));
    }

    @Test
    void deveUsarFallbackPtBrQuandoIdiomaNaoForSuportado() throws Exception {
        mockMvc.perform(get("/api/v1/usuarios/99").header("Accept-Language", "ja-JP"))
            .andExpect(status().isNotFound())
            .andExpect(jsonPath("$.detail").value("Usuário 99 não encontrado."));
    }
}
```

- Complemente com testes unitários verificando que todas as chaves presentes em `messages.properties` existem também nos demais arquivos de idioma (prevenindo `NoSuchMessageException` em produção).

## Checklist

- [ ] Arquivos `messages*.properties` codificados em UTF-8 e organizados por chaves semânticas.
- [ ] `setFallbackToSystemLocale(false)` configurado para independência do idioma do SO/container.
- [ ] `AcceptHeaderLocaleResolver` com `defaultLocale` e `supportedLocales` definidos em APIs REST.
- [ ] `LocalValidatorFactoryBean` integrado ao `MessageSource` para traduzir erros de Bean Validation.
- [ ] `@RestControllerAdvice` centralizando a tradução de respostas `ProblemDetail`.
- [ ] Datas trafegadas em UTC (ISO-8601) e valores monetários em `BigDecimal` + moeda ISO-4217.
- [ ] Frontend Angular enviando `Accept-Language` via `HttpInterceptor` em todas as requisições.
- [ ] Testes automatizados cobrindo múltiplos idiomas, *fallback* e validação de chaves ausentes.

## Glossário

- **i18n (*Internationalization*)**: engenharia da arquitetura do software para suportar vários idiomas e regiões sem reescrita de código (18 letras entre `i` e `n`).
- **l10n (*Localization*)**: adaptação de textos, formatos de data, número e moeda para um mercado/idioma específico (10 letras entre `l` e `n`).
- **`Locale`**: objeto Java (`java.util.Locale`) que representa uma combinação de idioma e região (ex.: `pt-BR`, `en-US`).
- **`LocaleContextHolder`**: classe utilitária do Spring baseada em `ThreadLocal` que expõe o `Locale` associado à requisição atual.
- **`MessageSource`**: abstração do Spring para resolução parametrizada de mensagens internacionalizadas a partir de *ResourceBundles*.

## Conexões

- [[RestController e APIs REST no Spring]] — devolve respostas e `ProblemDetail` traduzidos conforme o idioma do cliente.
- [[Protocolo HTTP, URL, Headers e ETag]] — negociação de idioma via cabeçalho padrão `Accept-Language` e `Vary`.
- [[Angular (MOC)]] — envia `Accept-Language` via `HttpInterceptor` e formata datas/moedas na interface do usuário.
- [[Componentes no Angular]] — exibem textos localizados sincronizados com as mensagens retornadas pela API.
- [[Injeção de Dependências no Spring]] — injeta `MessageSource` e `MensagemService` via construtor nos handlers e serviços.
- [[Spring Beans]] — `MessageSource`, `LocaleResolver` e `LocalValidatorFactoryBean` são *beans* de infraestrutura registrados via `@Configuration`.
- [[Docker e Docker Compose]] — containers frequentemente possuem locale de SO `C` ou `en_US`, tornando `fallbackToSystemLocale(false)` obrigatório.
- [[TDD]] — testes com `MockMvc` garantem cobertura de traduções e *fallbacks* a cada entrega.

## Referências

- **Spring.** *Spring Framework Reference — Internationalization (`MessageSource`)* — https://docs.spring.io/spring-framework/reference/core/beans/context-introduction.html#context-functionality-messagesource
- **Spring.** *Spring Web MVC — Locale Resolution (`LocaleResolver`)* — https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-servlet/localeresolver.html
- **IETF.** *RFC 9110 — HTTP Semantics (`Accept-Language` Header)* — https://www.rfc-editor.org/rfc/rfc9110#name-accept-language
- **IETF.** *BCP 47 — Tags for Identifying Languages* — https://www.rfc-editor.org/info/bcp47
- **Angular.** *Internationalization (i18n) & HTTP Interceptors* — https://angular.dev/guide/i18n
