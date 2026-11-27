---
title: "Integridade"
aliases:
  - "Integrity"
  - "Integridade de Dados"
  - "Data Integrity"
  - "Autenticidade e Integridade"
tags:
  - seguranca-da-informacao
  - triade-cid
  - criptografia
  - integridade-de-dados
  - banco-de-dados
  - java
  - engenharia-de-software
tipo: conceito
status: em-estudo
criado: 2026-11-27
---

# Integridade

> [!abstract] Resumo
> **Integridade** é o princípio que garante que dados, mensagens e sistemas permaneçam exatos, completos e consistentes — livres de adulteração maliciosa ou corrupção acidental durante o armazenamento, o processamento e a transmissão.

Parte de: [[Segurança da Informação (MOC)]] | [[Banco de Dados e Persistência (MOC)]]

## Objetivos de aprendizagem

Ao estudar este material, você deverá ser capaz de:
- Explicar o papel da **Integridade** na Tríade CID e por que ela vai além da criptografia.
- Diferenciar **hash criptográfico (`SHA-256`)**, **HMAC (`HMAC-SHA256`)** e **assinatura digital (`ECDSA`/`RSA`)**.
- Combinar integridade criptográfica em trânsito com integridade transacional ([[Transações e ACID]]) e controle de concorrência otimista no banco de dados.
- Implementar verificação `HMAC-SHA256` em tempo constante e invariantes transacionais em **Java 21 + Spring Boot**.
- Prevenir vulnerabilidades clássicas como *timing attacks*, *lost updates* e corrupção silenciosa em integrações.

## Conceito e Funcionamento

A integridade responde à pergunta: **"Posso confiar que este dado é exatamente o que deveria ser e não foi modificado indevidamente?"**. Na Engenharia de Software, ela precisa ser garantida em **quatro camadas complementares**:

1. **Integridade de transporte**: TLS/HTTPS com cifras autenticadas (AEAD) impede que intermediários (*Man-in-the-Middle*) alterem pacotes em trânsito.
2. **Integridade criptográfica de mensagem**: *hashes*, códigos HMAC e assinaturas digitais detectam qualquer alteração de um único bit (**efeito avalanche**).
3. **Integridade de domínio e aplicação**: validações de entrada, objetos imutáveis, invariantes de negócio e controle de versão (`@Version` / `ETag`) evitam estados inválidos ou sobrescritas concorrentes.
4. **Integridade de persistência**: restrições relacionais (`PRIMARY KEY`, `FOREIGN KEY`, `UNIQUE`, `CHECK`, `NOT NULL`) e [[Transações e ACID]] impedem gravações parciais ou corrupção por concorrência.

### Fluxo ponta a ponta de verificação de integridade

```mermaid
sequenceDiagram
    participant E as Emissor
    participant R as Receptor Spring Boot
    participant S as Servico de Dominio
    participant DB as Banco Relacional ACID

    E->>E: 1. Calcula HMAC-SHA256 do payload bruto
    E->>R: 2. POST via TLS + Header X-Signature
    R->>R: 3. Recalcula HMAC e compara em tempo constante
    alt Assinatura invalida
        R-->>E: 401 Unauthorized - payload adulterado
    else Assinatura valida
        R->>S: 4. Valida invariantes e versao esperada
        S->>DB: 5. UPDATE com version esperada em transacao ACID
        DB-->>R: 6. Commit consistente
        R-->>E: 200 OK / 202 Accepted
    end
```

### Hash Simples vs. HMAC vs. Assinatura Digital

| Mecanismo | Chave Utilizada | Protege contra corrupção acidental? | Protege contra atacante ativo? | Oferece Não-Repúdio? | Uso Típico |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Hash (`SHA-256`)** | Nenhuma | Sim | Não (atacante pode recalcular o hash) | Não | *Checksum* de arquivos, integridade de downloads |
| **HMAC (`HMAC-SHA256`)** | Segredo compartilhado | Sim | Sim | Não (ambos conhecem o segredo) | [[Webhook|Webhooks]], autenticação serviço → serviço |
| **Assinatura Digital (`ECDSA` / `RSA`)** | Privada (assina) / Pública (valida) | Sim | Sim | **Sim** (só o dono da privada assina) | JWT (`RS256`/`ES256`), notas fiscais, certificados |

> [!important] Hash sem chave não garante autenticidade
> Se um atacante intercepta uma mensagem em canal inseguro e altera tanto o conteúdo quanto o `SHA-256` que o acompanha, o receptor não perceberá a fraude. Sempre que houver risco de adulteração maliciosa, use **HMAC** (chave simétrica) ou **assinatura digital** (chave assimétrica).

> [!warning] Integridade não é só segurança de rede
> Mesmo com TLS e HMAC perfeitos, duas requisições concorrentes atualizando o mesmo saldo sem isolamento ou trava otimista causam **Lost Update**, violando a integridade financeira do sistema. Veja [[Níveis de Isolamento e Concorrência]].

## Exemplo prático na Engenharia de Software

Implementação em **Java 21 + Spring Boot** unindo as duas faces da integridade: **verificação criptográfica `HMAC-SHA256`** na borda e **controle transacional + *Optimistic Locking*** na persistência.

### 1. Verificador criptográfico (`HMAC-SHA256` em tempo constante)

```java
package com.exemplo.integridade.crypto;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Service;

import javax.crypto.Mac;
import javax.crypto.spec.SecretKeySpec;
import java.nio.charset.StandardCharsets;
import java.security.MessageDigest;
import java.util.HexFormat;

@Service
public class IntegridadeHmacService {

    private static final String ALGORITMO = "HmacSHA256";
    private final byte[] chaveSecreta;

    public IntegridadeHmacService(@Value("${app.integridade.hmac-secret}") String segredo) {
        if (segredo == null || segredo.length() < 32) {
            throw new IllegalArgumentException("Segredo HMAC deve possuir ao menos 32 caracteres.");
        }
        this.chaveSecreta = segredo.getBytes(StandardCharsets.UTF_8);
    }

    public String assinar(byte[] payloadBruto) {
        try {
            Mac mac = Mac.getInstance(ALGORITMO);
            mac.init(new SecretKeySpec(chaveSecreta, ALGORITMO));
            return HexFormat.of().formatHex(mac.doFinal(payloadBruto));
        } catch (Exception e) {
            throw new IllegalStateException("Erro ao calcular assinatura HMAC-SHA256.", e);
        }
    }

    public boolean assinaturaValida(byte[] payloadBruto, String assinaturaRecebida) {
        if (assinaturaRecebida == null || assinaturaRecebida.isBlank()) {
            return false;
        }
        String esperada = assinar(payloadBruto);
        // Comparação em tempo constante previne timing attacks
        return MessageDigest.isEqual(
            esperada.getBytes(StandardCharsets.UTF_8),
            assinaturaRecebida.toLowerCase().getBytes(StandardCharsets.UTF_8)
        );
    }
}
```

### 2. Integridade transacional e *Optimistic Locking* no domínio

```java
package com.exemplo.integridade.conta;

import jakarta.persistence.*;
import java.math.BigDecimal;

@Entity
@Table(name = "contas")
public class Conta {

    @Id
    private Long id;

    @Column(nullable = false, precision = 19, scale = 2)
    private BigDecimal saldo;

    @Version // Incrementada automaticamente a cada UPDATE; bloqueia Lost Update
    private Long versao;

    protected Conta() {}

    public Conta(Long id, BigDecimal saldoInicial) {
        if (saldoInicial.compareTo(BigDecimal.ZERO) < 0) {
            throw new IllegalArgumentException("Saldo inicial não pode ser negativo.");
        }
        this.id = id;
        this.saldo = saldoInicial;
    }

    public void debitar(BigDecimal valor) {
        if (valor.compareTo(BigDecimal.ZERO) <= 0) {
            throw new IllegalArgumentException("Valor de débito deve ser positivo.");
        }
        if (this.saldo.compareTo(valor) < 0) {
            throw new IllegalStateException("Saldo insuficiente para manter integridade da conta.");
        }
        this.saldo = this.saldo.subtract(valor);
    }

    public BigDecimal getSaldo() { return saldo; }
    public Long getVersao() { return versao; }
}
```

### 3. Caso de uso unindo assinatura + transação ACID

```java
package com.exemplo.integridade.conta;

import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import java.math.BigDecimal;

@Service
public class DebitoContaService {

    private final ContaRepository repository;

    public DebitoContaService(ContaRepository repository) {
        this.repository = repository;
    }

    @Transactional
    public void executarDebito(Long contaId, BigDecimal valor) {
        Conta conta = repository.findById(contaId)
            .orElseThrow(() -> new IllegalArgumentException("Conta inexistente."));
        conta.debitar(valor);
        // Ao fazer flush, JPA executa:
        // UPDATE contas SET saldo = ?, versao = versao + 1 WHERE id = ? AND versao = ?
        // Se outra transação alterou a conta antes, lança OptimisticLockException (HTTP 409)
    }
}
```

## Segurança, Confiabilidade e Boas Práticas

- **Sempre use comparação em tempo constante**: `String.equals()` interrompe no primeiro caractere diferente, permitindo *timing attacks* que descobrem a assinatura byte a byte. Use `MessageDigest.isEqual`.
- **Calcule sobre os bytes originais**: nunca desserialize JSON para um objeto e re-serialize para validar HMAC; diferenças de espaços ou ordem de chaves invalidam a assinatura.
- **Abandone MD5 e SHA-1**: ambos possuem ataques práticos de colisão conhecidos. Adote `SHA-256` ou `SHA-512` (família SHA-2) ou `SHA-3`.
- **Use `ETag` e `If-Match` em APIs REST**: em [[Protocolo HTTP, URL, Headers e ETag|APIs HTTP]], combine `ETag` com `@Version` para evitar que dois clientes sobrescrevam silenciosamente alterações um do outro (retornando `412 Precondition Failed` ou `409 Conflict`).
- **Integridade da cadeia de suprimentos**: fixe versões de dependências, valide *checksums* de artefatos e proteja imagens no [[Docker e Docker Compose|Docker]] por *digest* (`@sha256:...`).
- **Constraints no banco são a última linha de defesa**: bugs na aplicação acontecem; `NOT NULL`, `UNIQUE`, `FOREIGN KEY` e `CHECK (saldo >= 0)` no SGBD garantem que dados corrompidos jamais sejam persistidos.

## Testes

- **Testes unitários de efeito avalanche**: garantir que alterar um único caractere no payload ou usar um segredo diferente invalide a assinatura HMAC.
- **Testes de invariantes de domínio**: validar que débitos negativos ou maiores que o saldo são rejeitados antes de tocar o banco.
- **Testes de integração transacional**: simular exceção no meio de uma transferência e verificar o *rollback* completo, além de testar concorrência otimista (`ObjectOptimisticLockingFailureException`).

```java
import org.junit.jupiter.api.Test;
import java.nio.charset.StandardCharsets;
import static org.junit.jupiter.api.Assertions.*;

class IntegridadeHmacServiceTest {

    private final IntegridadeHmacService service =
        new IntegridadeHmacService("segredo-compartilhado-super-seguro-32chars");

    @Test
    void deveValidarAssinaturaDePayloadIntegro() {
        byte[] payload = "{\"pedidoId\":42,\"valor\":150.00}".getBytes(StandardCharsets.UTF_8);
        String assinatura = service.assinar(payload);

        assertTrue(service.assinaturaValida(payload, assinatura));
    }

    @Test
    void deveRejeitarPayloadQuandoUmUnicoCaractereForAlterado() {
        byte[] original = "{\"pedidoId\":42,\"valor\":150.00}".getBytes(StandardCharsets.UTF_8);
        byte[] adulterado = "{\"pedidoId\":42,\"valor\":150.01}".getBytes(StandardCharsets.UTF_8);
        String assinaturaOriginal = service.assinar(original);

        assertFalse(service.assinaturaValida(adulterado, assinaturaOriginal));
    }
}
```

## Checklist

- [ ] Comunicação externa e interna sensível protegida com HTTPS/TLS.
- [ ] Payloads de [[Webhook|webhooks]] e integrações validados com `HMAC-SHA256` sobre o corpo bruto.
- [ ] Comparação de hashes/assinaturas realizada em tempo constante (`MessageDigest.isEqual`).
- [ ] Operações compostas de escrita protegidas por `@Transactional` e [[Transações e ACID]].
- [ ] Entidades sujeitas a edição concorrente possuem `@Version` (*Optimistic Locking*) ou `ETag`/`If-Match`.
- [ ] Banco de dados reforça invariantes críticos via `UNIQUE`, `FOREIGN KEY`, `NOT NULL` e `CHECK`.
- [ ] Backups possuem verificação periódica de integridade (*checksum* + teste de restauração).

## Glossário

- **Efeito Avalanche**: propriedade criptográfica em que a mudança de 1 único bit na entrada produz uma saída completamente diferente e imprevisível.
- **HMAC**: *Hash-based Message Authentication Code* — código gerado combinando função de *hash* criptográfico com uma chave secreta compartilhada.
- **Assinatura Digital**: mecanismo assimétrico que garante integridade, autenticidade e não-repúdio usando chave privada para assinar e pública para verificar.
- **Não-Repúdio**: garantia de que o emissor não pode negar posteriormente ter assinado/enviado determinada mensagem.
- **Optimistic Locking**: estratégia de controle de concorrência baseada em número de versão que detecta conflitos no momento do `UPDATE`.
- **Integridade Referencial**: regra relacional que impede registros órfãos por meio de chaves estrangeiras (`FOREIGN KEY`).

## Conexões

- [[Confidencialidade]] — ocultar dados não basta se um atacante conseguir adulterá-los sem ser detectado.
- [[Disponibilidade]] — alta disponibilidade sem integridade apenas entrega dados corrompidos em larga escala.
- [[Confiabilidade]] — manter o estado correto mesmo sob falhas depende diretamente de mecanismos de integridade.
- [[Webhook]] — aplica `HMAC-SHA256` sobre o corpo bruto para garantir autenticidade e integridade dos eventos.
- [[Transações e ACID]] — garante atomicidade e consistência nas operações de escrita em banco de dados.
- [[Níveis de Isolamento e Concorrência]] — previne anomalias de concorrência como *Dirty Read* e *Lost Update*.
- [[Protocolo HTTP, URL, Headers e ETag]] — utiliza `ETag` e `If-Match` para controle de integridade em atualizações REST.

## Referências

- **IETF.** *RFC 2104 — HMAC: Keyed-Hashing for Message Authentication* — https://www.rfc-editor.org/rfc/rfc2104
- **NIST.** *FIPS 180-4 — Secure Hash Standard (SHS)* — https://csrc.nist.gov/publications/detail/fips/180/4/final
- **OWASP.** *Cryptographic Storage Cheat Sheet* — https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html
- **Kleppmann, Martin.** *Designing Data-Intensive Applications*. O'Reilly Media (Capítulo 7: *Transactions*).
