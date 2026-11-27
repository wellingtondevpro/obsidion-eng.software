---
title: "Confidencialidade"
aliases:
  - "Confidentiality"
  - "Sigilo da Informação"
  - "Proteção de Dados Sensíveis"
  - "Privacidade da Informação"
tags:
  - seguranca-da-informacao
  - triade-cid
  - criptografia
  - autenticacao-e-autorizacao
  - spring-boot
  - java
  - engenharia-de-software
tipo: conceito
status: em-estudo
criado: 2026-11-27
---

# Confidencialidade

> [!abstract] Resumo
> **Confidencialidade** é o pilar da Segurança da Informação que garante que dados, credenciais e recursos sejam acessados e compreendidos **exclusivamente por pessoas, processos ou sistemas devidamente autenticados e autorizados**. Ela protege o sigilo da informação em trânsito, em repouso e durante o processamento.

Parte de: [[Segurança da Informação (MOC)]]

## Objetivos de aprendizagem

Ao estudar este material, você deverá ser capaz de:
- Explicar o papel da **Confidencialidade** na Tríade CID e diferenciá-la com precisão de [[Confiabilidade]] e [[Integridade]].
- Distinguir **autenticação**, **autorização** (RBAC/ABAC) e o **Princípio do Menor Privilégio** em APIs corporativas.
- Escolher corretamente entre criptografia simétrica (`AES-GCM`), assimétrica (`RSA`/`ECDSA`) e *hash* adaptativo (`BCrypt`/`Argon2id`).
- Implementar proteção de dados em repouso, armazenamento seguro de senhas e controle de acesso em **Java 21 + Spring Boot**.
- Prevenir falhas críticas de produção como vazamento em logs, *hardcoded secrets* e quebra de autorização por objeto (BOLA/IDOR).

## Conceito e Funcionamento

Na Engenharia de Software, confidencialidade não se resume a "colocar senha no sistema". Ela é construída por **defesa em profundidade (*Defense in Depth*)**, combinando múltiplas camadas para que a falha de um único controle não exponha dados sensíveis.

> [!warning] Confidencialidade vs. Confiabilidade
> É comum confundir **Confidencialidade** (sigilo: *quem pode ver o quê*) com **[[Confiabilidade]]** (estabilidade: *o sistema funcionar corretamente sem falhar*). Um sistema pode ser altamente confiável e ainda assim vazar dados se não aplicar controle de acesso e criptografia adequados.

### Fluxo de proteção em camadas

```mermaid
flowchart LR
    C["Cliente (Web / Mobile)"] -->|"HTTPS / TLS 1.3"| G["API Gateway / Filtro"]
    G -->|"1. Autenticação (AuthN)"| A["Validação JWT / Sessão"]
    A -->|"2. Autorização (AuthZ)"| P["Política RBAC / ABAC"]
    P -->|"3. Aplicação"| S["Service (AES-256-GCM)"]
    S -->|"Dado cifrado"| DB["Banco de Dados (Em Repouso)"]
    S -.->|"Mascaramento PII"| L["Logs e Observabilidade"]
```

1. **Em trânsito (*in transit*)**: o canal entre cliente, balanceador e serviços é protegido por **TLS 1.3 (HTTPS)**, impedindo interceptação (*sniffing*).
2. **Autenticação (*AuthN*)**: comprova a identidade de quem faz a requisição (credenciais + MFA, tokens JWT assinados ou mTLS entre serviços).
3. **Autorização (*AuthZ*)**: verifica se a identidade autenticada tem permissão para a ação e para o **recurso específico** (evitando acesso horizontal indevido).
4. **Em repouso (*at rest*)**: protege discos, backups e colunas sensíveis com criptografia forte (`AES-256-GCM`) e senhas com *hash* adaptativo irreversível.
5. **Em observabilidade**: mascara dados pessoais (PII) e credenciais antes de gravar logs, métricas ou *traces*.

### Controles por estado do dado

| Estado do Dado | Ameaça Principal | Controle Recomendado | Exemplo Prático |
| :--- | :--- | :--- | :--- |
| **Em trânsito** | *Sniffing*, *Man-in-the-Middle* | TLS 1.2/1.3, HSTS, mTLS interno | HTTPS obrigatório no Nginx / [[Configuração de VPS]] |
| **Em repouso** | Roubo de backup, SQL Injection, acesso ao disco | Criptografia de volume (TDE) + cifragem de campos (`AES-GCM`) | Documento/token cifrado antes de persistir no banco |
| **Em uso (memória)** | *Memory dump*, exposição em DTO/logs | Minimização de dados, DTOs específicos, mascaramento | Nunca retornar `entity` JPA com campo `senhaHash` na API |
| **Credenciais** | *Credential stuffing*, força bruta offline | *Hash* adaptativo com *salt* único (`Argon2id` / `BCrypt`) | `PasswordEncoder` no Spring Security |

### Criptografia vs. Hash vs. Codificação

| Técnica | Reversível? | Usa Chave? | Finalidade Correta |
| :--- | :--- | :--- | :--- |
| **Codificação (Base64, URL)** | Sim (trivial) | Não | Transporte seguro de bytes em texto (**não oferece segurança**) |
| **Hash Adaptativo (BCrypt, Argon2id)** | Não | Não (usa *salt*) | Armazenamento de senhas com custo computacional alto |
| **Criptografia Simétrica (AES-256-GCM)** | Sim | Chave única secreta | Cifrar dados sensíveis em repouso com alta performance |
| **Criptografia Assimétrica (RSA, ECDH)** | Sim | Par pública/privada | Troca de chaves, TLS, assinatura digital e *envelope encryption* |

> [!important] Base64 não é criptografia
> Codificar um CPF ou token em Base64 não protege sua confidencialidade — qualquer pessoa reverte em milissegundos. O mesmo vale para `MD5` e `SHA-1` para senhas: são rápidos demais e vulneráveis a ataques com GPU.

## Exemplo prático na Engenharia de Software

Implementação em **Java 21 + Spring Boot** separando **cifragem autenticada em repouso (`AES-256-GCM`)**, **serviço de credenciais (`BCrypt`)** e **controle de acesso no Controller**:

### 1. Serviço de criptografia em repouso (`AES-256-GCM`)

```java
package com.exemplo.seguranca.crypto;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Service;

import javax.crypto.Cipher;
import javax.crypto.SecretKey;
import javax.crypto.spec.GCMParameterSpec;
import javax.crypto.spec.SecretKeySpec;
import java.nio.ByteBuffer;
import java.nio.charset.StandardCharsets;
import java.security.SecureRandom;
import java.util.Base64;

@Service
public class AesGcmCryptoService {

    private static final String ALGORITMO = "AES/GCM/NoPadding";
    private static final int IV_BYTES = 12;      // 96 bits recomendados pelo NIST
    private static final int TAG_BITS = 128;     // Tag de autenticação (integridade + sigilo)

    private final SecretKey secretKey;
    private final SecureRandom secureRandom = new SecureRandom();

    public AesGcmCryptoService(@Value("${app.crypto.aes-key-base64}") String keyBase64) {
        byte[] keyBytes = Base64.getDecoder().decode(keyBase64);
        if (keyBytes.length != 32) {
            throw new IllegalArgumentException("A chave AES-256 deve possuir exatamente 32 bytes.");
        }
        this.secretKey = new SecretKeySpec(keyBytes, "AES");
    }

    public String cifrar(String textoPuro) {
        try {
            byte[] iv = new byte[IV_BYTES];
            secureRandom.nextBytes(iv); // IV único a cada cifragem evita padrões repetidos

            Cipher cipher = Cipher.getInstance(ALGORITMO);
            cipher.init(Cipher.ENCRYPT_MODE, secretKey, new GCMParameterSpec(TAG_BITS, iv));
            byte[] cifrado = cipher.doFinal(textoPuro.getBytes(StandardCharsets.UTF_8));

            ByteBuffer buffer = ByteBuffer.allocate(iv.length + cifrado.length);
            buffer.put(iv).put(cifrado);
            return Base64.getEncoder().encodeToString(buffer.array());
        } catch (Exception e) {
            throw new IllegalStateException("Falha ao cifrar dado sensível.", e);
        }
    }

    public String decifrar(String payloadBase64) {
        try {
            byte[] decoded = Base64.getDecoder().decode(payloadBase64);
            ByteBuffer buffer = ByteBuffer.wrap(decoded);

            byte[] iv = new byte[IV_BYTES];
            buffer.get(iv);
            byte[] cifrado = new byte[buffer.remaining()];
            buffer.get(cifrado);

            Cipher cipher = Cipher.getInstance(ALGORITMO);
            cipher.init(Cipher.DECRYPT_MODE, secretKey, new GCMParameterSpec(TAG_BITS, iv));
            return new String(cipher.doFinal(cifrado), StandardCharsets.UTF_8);
        } catch (Exception e) {
            throw new IllegalStateException("Falha ao decifrar dado ou integridade comprometida.", e);
        }
    }
}
```

### 2. Serviço de senhas e DTO seguro (sem vazamento de atributos)

```java
package com.exemplo.seguranca.usuario;

import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.stereotype.Service;

@Service
public class CredencialService {

    private final PasswordEncoder passwordEncoder; // Bean configurado com BCryptPasswordEncoder(12)

    public CredencialService(PasswordEncoder passwordEncoder) {
        this.passwordEncoder = passwordEncoder;
    }

    public String gerarHashSenha(String senhaPura) {
        return passwordEncoder.encode(senhaPura);
    }

    public boolean autenticar(String senhaInformada, String hashArmazenado) {
        return passwordEncoder.matches(senhaInformada, hashArmazenado);
    }

    public record UsuarioPublicoResponse(Long id, String nome, String emailMascarado) {}
}
```

### 3. Autorização granular no Controller (prevenindo IDOR/BOLA)

```java
package com.exemplo.seguranca.prontuario;

import org.springframework.security.access.prepost.PreAuthorize;
import org.springframework.security.core.annotation.AuthenticationPrincipal;
import org.springframework.security.oauth2.jwt.Jwt;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/pacientes/{pacienteId}/prontuario")
public class ProntuarioController {

    private final ProntuarioService service;

    public ProntuarioController(ProntuarioService service) {
        this.service = service;
    }

    @GetMapping
    @PreAuthorize("hasAnyRole('MEDICO', 'PACIENTE')")
    public ProntuarioResponse consultar(
            @PathVariable Long pacienteId,
            @AuthenticationPrincipal Jwt jwt) {
        // Verifica vínculo de propriedade (ABAC): evita que um paciente leia o prontuário de outro
        return service.buscarComAutorizacao(pacienteId, jwt.getSubject(), jwt.getClaimAsStringList("roles"));
    }
}
```

## Segurança, Confiabilidade e Boas Práticas

### Erros comuns de produção
- **BOLA / IDOR (OWASP API1)**: autenticar o usuário, mas esquecer de verificar se ele é dono do recurso `/{id}` solicitado.
- **Vazamento em logs e URLs**: enviar tokens, senhas ou CPF em *query strings* (`?token=...`) faz o segredo ficar gravado em logs de proxies, navegadores e APM. Use cabeçalhos (`Authorization: Bearer ...`) ou corpo HTTPS.
- **Reutilização de IV no AES-GCM**: usar um IV fixo ou previsível destrói completamente o sigilo do `AES-GCM`. Gere sempre um IV aleatório com `SecureRandom`.
- **Segredos no repositório Git**: chaves e senhas em `application.properties` vazam no histórico do Git. Use variáveis de ambiente, *Vault* ou *AWS/GCP Secret Manager* e rotacione chaves periodicamente.

### Trade-offs arquiteturais
- **Criptografia de campo vs. consultas SQL**: cifrar um CPF com `AES-GCM` impede `WHERE cpf = ?` ou ordenação no banco. Quando a busca exata for obrigatória, armazene um *blind index* (`HMAC-SHA256` com chave dedicada) em coluna separada.
- **Custo do hash vs. [[Disponibilidade]]**: um fator de trabalho muito alto no `BCrypt` (ex.: custo 15+) protege melhor contra força bruta offline, mas pode esgotar CPU em picos de login legítimos. Calibre para ~100–250 ms no hardware de produção.
- **Conformidade LGPD/GDPR**: aplique **minimização de dados** — o dado mais seguro é aquele que você não coleta nem retém além do prazo legal.

## Testes

- **Testes unitários (JUnit 5)**: validar que a cifragem gera *ciphertexts* diferentes para a mesma entrada (prova de IV aleatório), que a decifragem recupera o texto original e que adulterar qualquer byte lança exceção (propriedade AEAD do GCM).
- **Testes de segurança de API (`MockMvc`)**: validar que requisições anônimas retornam `401 Unauthorized`, usuários sem perfil adequado recebem `403 Forbidden` e tentativas de acesso cruzado (IDOR) são bloqueadas.
- **Auditoria automatizada no CI**: executar *secret scanning* (ex.: Gitleaks/TruffleHog) e análise de logs para garantir que nenhum PII ou segredo vaze.

```java
import org.junit.jupiter.api.Test;
import java.util.Base64;
import static org.junit.jupiter.api.Assertions.*;

class AesGcmCryptoServiceTest {

    private final String chaveBase64 = Base64.getEncoder().encodeToString(new byte[32]);
    private final AesGcmCryptoService crypto = new AesGcmCryptoService(chaveBase64);

    @Test
    void deveCifrarComIvAleatorioEDecifrarCorretamente() {
        String cifrado1 = crypto.cifrar("123.456.789-00");
        String cifrado2 = crypto.cifrar("123.456.789-00");

        assertNotEquals(cifrado1, cifrado2);
        assertEquals("123.456.789-00", crypto.decifrar(cifrado1));
    }

    @Test
    void deveFalharQuandoCiphertextForAdulterado() {
        String cifrado = crypto.cifrar("segredo-critico");
        String adulterado = cifrado.substring(0, cifrado.length() - 2) + "AA";

        assertThrows(IllegalStateException.class, () -> crypto.decifrar(adulterado));
    }
}
```

## Checklist

- [ ] Todo tráfego externo e sensível usa HTTPS/TLS 1.2+ com HSTS configurado.
- [ ] Senhas são armazenadas exclusivamente com `Argon2id` ou `BCrypt` (nunca texto claro, MD5 ou SHA-256 simples).
- [ ] Todos os endpoints protegidos validam autenticação (`401`) e autorização no nível do objeto (`403` contra IDOR).
- [ ] Chaves criptográficas e segredos são injetados por variáveis de ambiente ou *Secret Manager*, com plano de rotação.
- [ ] Dados pessoais (PII), tokens e cabeçalhos `Authorization` são omitidos ou mascarados nos logs.
- [ ] Entidades de persistência nunca são expostas diretamente em [[RestController e APIs REST no Spring|controllers REST]] (uso de DTOs).
- [ ] Pipeline de CI possui *secret scanning* para bloquear commits com credenciais.

## Glossário

- **Tríade CID**: modelo clássico da Segurança da Informação composto por **Confidencialidade**, **[[Integridade]]** e **[[Disponibilidade]]**.
- **Princípio do Menor Privilégio**: conceder a usuários e serviços apenas as permissões estritamente necessárias para sua função.
- **RBAC / ABAC**: modelos de autorização baseados em papéis (*Role-Based*) ou atributos contextuais (*Attribute-Based*, como dono do recurso).
- **AES-GCM**: modo de operação de criptografia autenticada (AEAD) que garante simultaneamente sigilo e detecção de adulteração.
- **Hash Adaptativo**: função unidirecional com *salt* e custo configurável (`BCrypt`, `Argon2id`) projetada para resistir a ataques de força bruta.
- **BOLA / IDOR**: vulnerabilidade em que um usuário autenticado acessa dados de outro alterando identificadores na requisição.

## Conexões

- [[Integridade]] — alterações não autorizadas em políticas de acesso ou *ciphertexts* quebram diretamente a confidencialidade.
- [[Disponibilidade]] — controles de sigilo (como custo de hash e rotação de chaves) devem ser calibrados sem comprometer o acesso legítimo.
- [[Confiabilidade]] — diferenciação conceitual essencial entre proteger segredos e operar sem falhas.
- [[RestController e APIs REST no Spring]] — fronteira onde filtros de autenticação, autorização e DTOs impedem vazamento de dados.
- [[Protocolo HTTP, URL, Headers e ETag]] — define boas práticas para trafegar credenciais em cabeçalhos HTTPS em vez de parâmetros de URL.
- [[Configuração de VPS]] — proteção da infraestrutura com SSH por chave pública, firewall e certificados TLS.
- [[Dados Estruturados vs Não Estruturados]] — classificação de dados sensíveis e conformidade LGPD em bancos relacionais, documentos e arquivos.

## Referências

- **OWASP.** *OWASP Top 10 & API Security Top 10* — https://owasp.org/www-project-top-ten/
- **OWASP.** *Cryptographic Storage Cheat Sheet* — https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html
- **NIST.** *SP 800-53 — Security and Privacy Controls for Information Systems* — https://csrc.nist.gov/publications/sp800
- **Spring.** *Spring Security Reference Documentation* — https://docs.spring.io/spring-security/reference/
