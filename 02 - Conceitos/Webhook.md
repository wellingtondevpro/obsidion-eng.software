---
title: "Webhook"
aliases:
  - "Webhooks"
  - "HTTP Callback"
  - "Notificações HTTP"
tags:
  - webhook
  - spring-boot
  - apis
  - integracao-de-sistemas
  - java
  - engenharia-de-software
tipo: conceito
status: em-estudo
criado: 2026-11-27
---

# Webhook

> [!abstract] Resumo
> Webhook é um mecanismo de integração orientado a eventos (*Event-Driven*) no qual um sistema emissor envia uma requisição `HTTP POST` para outro sistema assim que um evento ocorre. Em vez de consultar repetidamente uma API (*polling*), o sistema receptor é notificado em tempo quase real.

Parte de: [[Spring Boot (MOC)]] · [[Arquitetura e Design de Software (MOC)]] · [[Infraestrutura e DevOps (MOC)]]

## Objetivos de aprendizagem

Ao estudar este material, você deverá ser capaz de:
- Explicar o conceito, a anatomia e a finalidade de Webhooks.
- Descrever o fluxo completo entre emissor, receptor, persistência e processamento assíncrono.
- Diferenciar Webhook, API REST, *Polling* e Fila de Mensagens.
- Implementar um endpoint receptor em **Java + Spring Boot** com separação de responsabilidades e validação HMAC-SHA256.
- Aplicar estratégias de segurança, idempotência, ordenação e testes em produção.

## Conceito e Funcionamento

### Anatomia de um Webhook
- **Emissor (*Provider*)**: sistema onde o evento ocorre (ex.: gateway de pagamento, GitHub, ERP) e que dispara a requisição HTTP.
- **Receptor (*Consumer*)**: aplicação que expõe uma URL pública HTTPS (`POST`) para receber a notificação.
- **Evento (*Event Type*)**: identificador do ocorrido (ex.: `payment.approved`, `order.shipped`).
- **Payload**: corpo JSON contendo identificador único (`id` / `eventId`), tipo, *timestamp* e dados do domínio (`data`).
- **Headers**: metadados como `Content-Type`, `X-Event-Id` e assinatura criptográfica (`X-Signature`).

### Ciclo de vida e fluxo recomendado

```mermaid
sequenceDiagram
    participant P as Provedor (Emissor)
    participant A as Controller (Spring Boot)
    participant U as UseCase + Banco
    participant W as Worker Assíncrono

    Note over P,A: 1. Registro: consumidor cadastra URL HTTPS + eventos + segredo
    P->>A: 2. Evento ocorre -> POST /webhooks/payments + X-Signature
    A->>U: 3. Valida HMAC, timestamp e idempotência (eventId)
    U->>U: 4. Persiste evento (RECEIVED) antes de confirmar
    A-->>P: 5. Responde rápido (202 Accepted)
    W->>U: 6. Processa em background e atualiza para PROCESSED
    Note over P,A: Em erro 5xx/timeout, o provedor aplica Retry com Exponential Backoff
```

> [!important] Regra de ouro antes de responder `202 Accepted`
> O registro durável do evento (no banco de dados ou fila) deve acontecer **antes** de retornar `202 Accepted` ao emissor. Caso contrário, uma queda logo após a resposta fará o evento se perder sem que o provedor tente reenviar.

### Webhook vs. Polling vs. WebSocket/SSE

| Modelo | Iniciativa / Direção | Conexão | Latência | Uso típico |
| :--- | :--- | :--- | :--- | :--- |
| **Polling** | Cliente consulta repetidamente (*pull*) | Curta e frequente | Alta (depende do intervalo) | Sistemas legados sem suporte a eventos |
| **Long Polling** | Cliente abre e aguarda resposta | Mantida aberta até evento | Baixa | Notificações simples em clientes web |
| **Webhook** | Emissor notifica receptor (*push*) | Curta (apenas no evento) | Baixa (quase tempo real) | Integrações servidor → servidor |
| **WebSocket / SSE** | Bidirecional / Servidor → Cliente | Persistente | Muito baixa | Chats, dashboards ao vivo |

### Webhook não é uma Fila de Mensagens

| Aspecto | Webhook | Fila / Broker |
| :--- | :--- | :--- |
| **Comunicação** | HTTP direto entre sistemas | Publicação e consumo via infraestrutura intermediária |
| **Acoplamento** | Emissor conhece a URL do receptor | Produtor e consumidor desacoplados pelo *broker* |
| **Persistência e Retenção** | Depende da política de *retry* do emissor | O *broker* retém mensagens e oferece DLQ nativa |
| **Consumidores** | Um endpoint por assinatura configurada | Múltiplos consumidores independentes (*consumer groups*) |

Na prática, os dois trabalham juntos: o endpoint Webhook recebe o HTTP, valida, persiste e delega para um [[Workers Assíncronos|Worker Assíncrono]].

### Exemplo ilustrativo de Payload

```json
{
  "id": "evt_8f21a",
  "type": "payment.approved",
  "createdAt": "2026-11-27T13:30:00Z",
  "data": {
    "paymentId": "pay_12345",
    "orderId": "order_987",
    "amount": 149.90,
    "currency": "BRL"
  }
}
```

## Exemplo prático na Engenharia de Software

Implementação em **Java 21 + Spring Boot 3** separando **Controller** (adaptação HTTP + validação HMAC sobre o corpo bruto) e **UseCase** (idempotência, persistência e disparo assíncrono):

### 1. DTO com `record`

```java
package com.exemplo.webhook.dto;

import java.math.BigDecimal;
import java.time.Instant;

public record PaymentWebhookRequest(
    String id,
    String type,
    Instant createdAt,
    PaymentData data
) {
    public record PaymentData(
        String paymentId,
        String orderId,
        BigDecimal amount,
        String currency
    ) {}
}
```

### 2. UseCase (Idempotência + Evento Interno)

```java
package com.exemplo.webhook.application;

import com.exemplo.webhook.dto.PaymentWebhookRequest;
import org.springframework.context.ApplicationEventPublisher;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
public class ReceivePaymentWebhookUseCase {

    private final ApplicationEventPublisher publisher;
    // Em produção, injetar também o WebhookEventRepository (com UNIQUE em provider_event_id)

    public ReceivePaymentWebhookUseCase(ApplicationEventPublisher publisher) {
        this.publisher = publisher;
    }

    @Transactional
    public void execute(PaymentWebhookRequest request) {
        // 1. Checar idempotência: se request.id() já existir na tabela webhook_event, retornar sem duplicar
        // 2. Persistir evento com status RECEIVED antes de confirmar
        if ("payment.approved".equals(request.type())) {
            publisher.publishEvent(request);
        }
    }
}
```

### 3. Controller receptor com validação `HMAC-SHA256`

```java
package com.exemplo.webhook.controller;

import com.exemplo.webhook.application.ReceivePaymentWebhookUseCase;
import com.exemplo.webhook.dto.PaymentWebhookRequest;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import javax.crypto.Mac;
import javax.crypto.spec.SecretKeySpec;
import java.nio.charset.StandardCharsets;
import java.security.MessageDigest;
import java.util.HexFormat;

@RestController
@RequestMapping("/webhooks")
public class PaymentWebhookController {

    private final String secret;
    private final ObjectMapper objectMapper;
    private final ReceivePaymentWebhookUseCase useCase;

    public PaymentWebhookController(
            @Value("${app.webhook.secret}") String secret,
            ObjectMapper objectMapper,
            ReceivePaymentWebhookUseCase useCase) {
        this.secret = secret;
        this.objectMapper = objectMapper;
        this.useCase = useCase;
    }

    @PostMapping("/payments")
    public ResponseEntity<Void> receive(
            @RequestHeader("X-Webhook-Signature") String assinaturaRecebida,
            @RequestBody String rawBody) throws Exception {

        if (!assinaturaValida(rawBody, assinaturaRecebida)) {
            return ResponseEntity.status(HttpStatus.UNAUTHORIZED).build();
        }

        PaymentWebhookRequest request = objectMapper.readValue(rawBody, PaymentWebhookRequest.class);
        useCase.execute(request);

        return ResponseEntity.accepted().build();
    }

    private boolean assinaturaValida(String payload, String assinaturaRecebida) throws Exception {
        Mac mac = Mac.getInstance("HmacSHA256");
        mac.init(new SecretKeySpec(secret.getBytes(StandardCharsets.UTF_8), "HmacSHA256"));
        String esperada = HexFormat.of().formatHex(mac.doFinal(payload.getBytes(StandardCharsets.UTF_8)));

        // Comparação em tempo constante previne timing attacks
        return MessageDigest.isEqual(
            esperada.getBytes(StandardCharsets.UTF_8),
            assinaturaRecebida.getBytes(StandardCharsets.UTF_8)
        );
    }
}
```

## Segurança, Confiabilidade e Boas Práticas

### Segurança
- **HTTPS obrigatório**: protege payload e cabeçalhos em trânsito.
- **Validação HMAC em tempo constante**: use sempre os *bytes* exatos do corpo (`rawBody`) antes da desserialização e compare com `MessageDigest.isEqual`.
- **Proteção contra *Replay Attacks***: valide o `timestamp` do evento dentro de uma janela de tolerância (ex.: 5 minutos) quando fornecido pelo provedor.
- **Segredos fora do código**: injete via variáveis de ambiente / gerenciador de segredos (`@Value`), nunca *hardcoded* nem exibidos em logs.
- **Autenticação ≠ Autorização**: mesmo com assinatura válida, verifique se o recurso existe e se a transição de estado é permitida no domínio.

### Idempotência e Estados de Processamento
Como provedores garantem entrega **pelo menos uma vez (*at-least-once*)**, *retries* com *backoff exponencial* podem entregar o mesmo evento múltiplas vezes. Use uma tabela de controle com restrição `UNIQUE` no `provider_event_id`:

| Estado | Significado |
| :--- | :--- |
| `RECEIVED` | Evento validado e persistido antes do `202 Accepted` |
| `PROCESSING` | Em execução por um [[Workers Assíncronos|worker]] |
| `PROCESSED` | Concluído com sucesso |
| `RETRY_PENDING` | Falhou temporariamente e aguarda reprocessamento |
| `FAILED` | Esgotou tentativas (encaminhar para análise/DLQ) |

### Ordenação e Consistência
Eventos podem chegar **fora de ordem** por atrasos de rede. Não confie apenas na ordem de chegada: valide a transição de estado atual no domínio e, em caso de dúvida, consulte a API REST do provedor para reconciliar o estado.

### Códigos HTTP de Resposta

| Código | Uso recomendado |
| :--- | :--- |
| `200 OK` / `202 Accepted` | Recebido e persistido com sucesso (evita *retries* desnecessários) |
| `400 Bad Request` | Payload JSON malformado ou contrato inválido |
| `401 Unauthorized` | Assinatura HMAC ausente ou inválida |
| `500 Internal Server Error` | Falha interna ao persistir (sinaliza ao emissor para tentar novamente) |

## Testes

- **Testes unitários ([[TDD]])**: validar regras de transição de estado, reconhecimento do `type` e comportamento idempotente ao receber o mesmo `eventId` duas vezes.
- **Testes de integração (`MockMvc` / `@SpringBootTest`)**: enviar JSON + cabeçalho `X-Webhook-Signature` válido e verificar retorno `202 Accepted` e persistência no banco.
- **Testes de falha**: simular assinatura inválida (`401`), payload malformado (`400`), evento fora de ordem e erro temporário no banco (`500`).

## Checklist

- [ ] Endpoint exposto exclusivamente via HTTPS.
- [ ] Assinatura HMAC validada sobre o corpo bruto com comparação em tempo constante.
- [ ] Segredo armazenado fora do código-fonte e ausente dos logs.
- [ ] Restrição `UNIQUE` aplicada ao identificador do evento (`provider_event_id`).
- [ ] Evento persistido antes de retornar `200`/`202`.
- [ ] Processamento pesado delegado para [[Workers Assíncronos]].
- [ ] Logs estruturados com `eventId` / `correlationId`.
- [ ] Testes automatizados cobrindo sucesso, duplicidade e assinatura inválida.

## Glossário

- **Emissor (*Provider*)**: sistema que produz o evento e dispara a requisição HTTP.
- **Receptor (*Consumer*)**: sistema que expõe o endpoint e recebe a notificação.
- **Idempotência**: propriedade que garante o mesmo efeito final mesmo quando um evento é recebido várias vezes.
- **HMAC**: código de autenticação de mensagem baseado em hash criptográfico e segredo compartilhado.
- **Replay Attack**: tentativa de reenviar uma requisição válida capturada anteriormente.

## Conexões

- [[Workers Assíncronos]] — processa tarefas pesadas em segundo plano após o controller responder `202 Accepted`.
- [[Eventos e Listeners no Spring]] — `ApplicationEventPublisher` + `@EventListener` + `@Async` para desacoplar o processamento interno.
- [[Injeção de Dependências no Spring]] — conecta `UseCase`, `ObjectMapper` e repositórios via construtor.
- [[Integridade]] — a assinatura HMAC-SHA256 garante autenticidade e integridade do payload em trânsito.
- [[Confiabilidade]] — persistência prévia, idempotência e reconciliação evitam perda ou duplicação de dados.
- [[TDD]] — testes unitários e de integração garantem comportamento seguro em falhas e *retries*.
- [[Configuração de VPS]] — servidor Linux com Nginx e HTTPS necessário para expor endpoints de webhook em produção.

## Referências

- **Spring.** *Spring Boot Reference Documentation* — https://docs.spring.io/spring-boot/reference/
- **IETF.** *RFC 9110 — HTTP Semantics* — https://www.rfc-editor.org/rfc/rfc9110
- **IETF.** *RFC 2104 — HMAC: Keyed-Hashing for Message Authentication* — https://www.rfc-editor.org/rfc/rfc2104
- **Stripe.** *Webhooks Documentation* — https://docs.stripe.com/webhooks
- **GitHub.** *Webhook Events and Payloads* — https://docs.github.com/en/webhooks/webhook-events-and-payloads
