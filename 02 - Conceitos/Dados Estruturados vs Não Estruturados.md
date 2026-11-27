---
title: "Dados Estruturados vs Não Estruturados"
aliases:
  - "Dados Estruturados"
  - "Dados Semiestruturados"
  - "Dados Não Estruturados"
  - "Governança de Dados"
  - "Modelagem e Armazenamento de Dados"
tags:
  - dados
  - governanca-de-dados
  - banco-de-dados
  - lgpd
  - java
  - spring-boot
  - engenharia-de-software
tipo: conceito
status: em-estudo
criado: 2026-11-27
---

# Dados Estruturados vs Não Estruturados

> [!abstract] Resumo
> Os dados são o ativo central de qualquer sistema corporativo, e a forma como são organizados determina diretamente desempenho, escalabilidade, custo e conformidade legal. Distinguir **dados estruturados** (esquema rígido em tabelas relacionais), **semiestruturados** (JSON, XML com flexibilidade controlada) e **não estruturados** (documentos, mídias, logs livres) permite escolher o armazenamento correto e aplicar governança (LGPD/GDPR) desde a arquitetura.

Parte de: [[Banco de Dados e Persistência (MOC)]]

## Objetivos de aprendizagem

Ao estudar este material, você deverá ser capaz de:
- Diferenciar com rigor técnico **dados estruturados**, **semiestruturados** e **não estruturados**, relacionando cada um aos paradigmas *schema-on-write* e *schema-on-read*.
- Escolher a tecnologia de persistência adequada (SGBD relacional, `JSONB`, banco de documentos, *Object Storage* ou *Data Lake*) para cada caso de uso.
- Projetar arquiteturas híbridas em **Java 21 + Spring Boot** separando binários em *Object Storage* e metadados estruturados em PostgreSQL.
- Aplicar práticas de qualidade, indexação, governança e conformidade com **LGPD/GDPR** (minimização, criptografia, retenção e anonimização).
- Validar restrições de esquema, migrações e integrações de armazenamento por meio de testes automatizados com **Testcontainers**.

## Conceito e Funcionamento

### Os três espectros de estruturação de dados

1. **Dados Estruturados (*Schema-on-Write*)**: aderem a um esquema rígido definido previamente — tabelas, colunas tipadas, chaves primárias, chaves estrangeiras e *constraints* (`NOT NULL`, `UNIQUE`, `CHECK`). O banco rejeita qualquer registro fora do contrato no momento da escrita. São a base de sistemas transacionais (OLTP) com [[Transações e ACID]].
2. **Dados Semiestruturados**: não exigem tabelas fixas, mas carregam **marcadores autodescritivos** (chaves, *tags*, hierarquias), como **JSON**, **XML**, **YAML** ou **Avro/Parquet**. Permitem evoluir atributos sem `ALTER TABLE` custosos e são onipresentes em APIs REST, payloads de [[Webhook|Webhooks]] e colunas `JSONB` do PostgreSQL.
3. **Dados Não Estruturados (*Schema-on-Read*)**: não possuem modelo de dados interno padronizado — PDFs, notas fiscais escaneadas, imagens, áudios, vídeos, e-mails e textos livres. A interpretação só ocorre na leitura (via OCR, NLP, indexação *full-text* ou modelos de IA). Representam a maior parcela do volume corporativo.

### Fluxo arquitetural de roteamento e persistência

```mermaid
flowchart LR
    API["API Spring Boot (Ingestão)"] --> DEC{"Tipo de Dado"}
    DEC -->|"Estruturado (Transacional)"| PG["PostgreSQL (Tabelas + Constraints ACID)"]
    DEC -->|"Semiestruturado (Eventos / Atributos)"| JSONB["PostgreSQL JSONB ou Banco de Documentos"]
    DEC -->|"Não Estruturado (PDF, Imagem, Vídeo)"| S3["Object Storage (S3 / MinIO)"]
    S3 -->|"Retorna storageKey + checksum"| PG
    PG -->|"ETL / CDC"| LAKE["Data Lake / Warehouse (Analytics)"]
```

### Tabela comparativa: Estruturado vs. Semiestruturado vs. Não Estruturado

| Critério | **Estruturado** | **Semiestruturado** | **Não Estruturado** |
| :--- | :--- | :--- | :--- |
| **Definição de esquema** | Rígido (*Schema-on-Write*) | Flexível / parcial (chaves e hierarquias) | Ausente (*Schema-on-Read*) |
| **Formatos típicos** | Tabelas SQL, CSV estrito | JSON, XML, YAML, BSON, Parquet | PDF, JPEG/PNG, MP4, áudio, texto livre |
| **Armazenamento ideal** | PostgreSQL, Oracle, MySQL | PostgreSQL (`JSONB`), MongoDB, Elasticsearch | Amazon S3, MinIO, GCS, Azure Blob |
| **Indexação e consulta** | Índices B-Tree ([[Árvores (Árvore Binária e BST)]]), SQL rico, `JOIN` | Índices invertidos (`GIN`), JSONPath | Metadados externos, busca vetorial ou *full-text* |
| **Integridade transacional** | Forte ([[Transações e ACID]]) | Média (depende do motor) | Eventual (versionamento e *checksums*) |
| **Casos de uso** | Pedidos, saldos, cadastros, folha | Payloads de [[Webhook]], catálogos dinâmicos | Contratos PDF, exames médicos, mídia, logs |

> [!warning] Visão de Mentor — Nunca salve arquivos binários pesados direto no banco relacional
> Armazenar PDFs, vídeos ou imagens grandes em colunas `BLOB` / `bytea` do PostgreSQL ou MySQL infla o tamanho dos backups, consome *shared buffers* (cache de memória RAM do SGBD) e degrada *vacuum* e replicação. Salve o binário em **Object Storage** (S3/MinIO) e persista no banco relacional apenas os **metadados estruturados** (`storageKey`, `sha256`, `contentType`, `sizeBytes`).

> [!tip] Pragmatismo arquitetural com PostgreSQL `JSONB`
> Antes de adicionar um banco NoSQL extra à infraestrutura apenas por causa de campos dinâmicos (ex.: atributos específicos de produtos), avalie usar uma coluna `JSONB` com índice `GIN` no próprio PostgreSQL. Você mantém transações ACID para o núcleo do domínio e flexibilidade para os atributos variáveis, sem multiplicar o custo operacional.

## Exemplo prático na Engenharia de Software

Arquitetura híbrida em **PostgreSQL + Java 21 / Spring Boot 3**: o binário (dado não estruturado) vai para o *Object Storage*, enquanto metadados obrigatórios (estruturados) e etiquetas flexíveis (semiestruturadas em `JSONB`) são gravados com integridade no banco relacional.

### 1. Esquema SQL com migração versionada (PostgreSQL)

```sql
CREATE TABLE documentos (
    id            UUID PRIMARY KEY,
    cliente_id    UUID         NOT NULL,
    nome_arquivo  VARCHAR(255) NOT NULL,
    content_type  VARCHAR(100) NOT NULL,
    tamanho_bytes BIGINT       NOT NULL CHECK (tamanho_bytes > 0 AND tamanho_bytes <= 20971520),
    sha256        CHAR(64)     NOT NULL,
    storage_key   VARCHAR(512) NOT NULL UNIQUE,
    atributos     JSONB        NOT NULL DEFAULT '{}'::jsonb,
    criado_em     TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);

-- Índice B-Tree para listagem por cliente e índice GIN para buscas em atributos semiestruturados
CREATE INDEX idx_documentos_cliente ON documentos (cliente_id, criado_em DESC);
CREATE INDEX idx_documentos_atributos_gin ON documentos USING GIN (atributos);
```

### 2. Domínio e UseCase separando armazenamento de binário e metadados

```java
package com.exemplo.documentos.application;

import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.security.MessageDigest;
import java.time.Instant;
import java.util.HexFormat;
import java.util.Map;
import java.util.Set;
import java.util.UUID;

public record DocumentoMetadata(
    UUID id,
    UUID clienteId,
    String nomeArquivo,
    String contentType,
    long tamanhoBytes,
    String sha256,
    String storageKey,
    Map<String, Object> atributos,
    Instant criadoEm
) {}

public interface ObjectStoragePort {
    void putObject(String key, byte[] content, String contentType);
    void deleteObject(String key);
}

public interface DocumentoRepository {
    void salvar(DocumentoMetadata metadata);
}

@Service
public class ArmazenarDocumentoUseCase {

    private static final Set<String> TIPOS_PERMITIDOS = Set.of("application/pdf", "image/png", "image/jpeg");

    private final ObjectStoragePort storage;
    private final DocumentoRepository repository;

    public ArmazenarDocumentoUseCase(ObjectStoragePort storage, DocumentoRepository repository) {
        this.storage = storage;
        this.repository = repository;
    }

    @Transactional
    public DocumentoMetadata executar(UUID clienteId, String nomeArquivo, String contentType,
                                      byte[] conteudo, Map<String, Object> atributos) throws Exception {
        if (!TIPOS_PERMITIDOS.contains(contentType)) {
            throw new IllegalArgumentException("Tipo de arquivo não permitido: " + contentType);
        }

        UUID docId = UUID.randomUUID();
        String storageKey = "clientes/%s/%s".formatted(clienteId, docId);
        String sha256 = HexFormat.of().formatHex(MessageDigest.getInstance("SHA-256").digest(conteudo));

        // 1. Persiste o binário no Object Storage fora do banco relacional
        storage.putObject(storageKey, conteudo, contentType);

        try {
            // 2. Persiste metadados estruturados + JSONB com integridade ACID
            DocumentoMetadata metadata = new DocumentoMetadata(
                docId, clienteId, nomeArquivo, contentType, conteudo.length,
                sha256, storageKey, atributos, Instant.now()
            );
            repository.salvar(metadata);
            return metadata;
        } catch (RuntimeException ex) {
            // Compensação: evita arquivo órfão no Object Storage se o INSERT falhar
            storage.deleteObject(storageKey);
            throw ex;
        }
    }
}
```

## Segurança, Confiabilidade e Boas Práticas

- **Conformidade com LGPD/GDPR e proteção de PII**: classifique dados pessoais (*Personally Identifiable Information*: CPF, e-mail, documentos escaneados) desde a modelagem. Aplique minimização de coleta, criptografia em trânsito (TLS 1.3) e em repouso (AES-256 / KMS — [[Confidencialidade]]), além de políticas automatizadas de retenção, expurgo e anonimização (*crypto-shredding*).
- **Vazamento de PII em dados não estruturados**: logs de aplicação e campos de texto livre frequentemente acumulam tokens, senhas ou CPFs acidentalmente. Aplique *masking* estruturado no logger e nunca registre payloads completos contendo dados sensíveis.
- **Validação de upload e integridade**: valide *magic bytes* (não confie apenas na extensão ou `Content-Type` enviado pelo cliente), limite o tamanho máximo, gere um *hash* SHA-256 para comprovar [[Integridade]] e nunca use `nomeArquivo` do usuário como caminho de disco (previne *Path Traversal*).
- **Consistência entre Object Storage e Banco Relacional**: como S3 e PostgreSQL não compartilham transação distribuída 2PC, trate falhas com compensação ou rotina periódica de reconciliação (*garbage collector* de objetos órfãos).
- **Evolução de esquema sem indisponibilidade**: gerencie DDL com **Flyway** ou **Liquibase** usando o padrão *Expand and Contract* para alterações compatíveis com deploys *zero-downtime*.

## Testes

- **Testes de integração com Testcontainers + PostgreSQL**: valide que as migrações Flyway sobem sem erros, que as *constraints* (`CHECK`, `UNIQUE`, `NOT NULL`) rejeitam dados corrompidos e que consultas sobre colunas `JSONB` utilizam o índice `GIN` esperado (`EXPLAIN`).
- **Testes de integração de armazenamento híbrido**: utilize **Testcontainers (MinIO ou LocalStack)** para validar o ciclo completo de upload, verificação de `sha256` e limpeza compensatória caso a gravação no banco relacional lance exceção.
- **Testes unitários de contrato ([[TDD]])**: garanta rejeição de `contentType` inválido, arquivo vazio e sanitização de nomes de arquivos.

## Checklist

- [ ] Classificação clara de cada dado da aplicação (estruturado, semiestruturado ou não estruturado) feita na fase de design.
- [ ] Arquivos binários pesados armazenados em *Object Storage*, nunca em `BLOB`/`bytea` no banco transacional.
- [ ] Restrições de integridade (`NOT NULL`, `CHECK`, `UNIQUE`, chaves estrangeiras) aplicadas no próprio SGBD, não apenas na camada Java.
- [ ] Migrações de esquema versionadas com Flyway/Liquibase e validadas em pipeline de CI.
- [ ] Mapeamento de dados pessoais (PII) com políticas de retenção, criptografia e mascaramento em logs conforme LGPD/GDPR.
- [ ] Estratégia de compensação ou reconciliação definida para evitar arquivos órfãos entre S3/MinIO e banco de dados.
- [ ] Índices planejados (B-Tree / GIN) revisados conforme os padrões reais de consulta da aplicação.

## Glossário

- **Schema-on-Write**: modelo em que a estrutura dos dados é validada rigorosamente no momento da gravação (típico de bancos relacionais).
- **Schema-on-Read**: modelo em que dados brutos são armazenados sem estrutura fixa e interpretados apenas quando consultados (típico de *Data Lakes*).
- **JSONB**: tipo binário de JSON no PostgreSQL que remove espaços redundantes, preserva chaves normalizadas e suporta indexação eficiente (`GIN`).
- **Object Storage**: armazenamento distribuído orientado a objetos imutáveis identificados por chave (ex.: Amazon S3, MinIO), ideal para dados não estruturados.
- **PII (*Personally Identifiable Information*)**: qualquer informação capaz de identificar direta ou indiretamente uma pessoa natural, protegida pela LGPD/GDPR.

## Conexões

- [[Transações e ACID]] — garante consistência forte e integridade para dados estruturados em sistemas transacionais.
- [[Teorema CAP e BASE]] — orienta quando migrar de bancos relacionais (CP) para sistemas NoSQL distribuídos (AP).
- [[JDBC]] — API padrão do Java para persistir e consultar dados estruturados e colunas `JSONB` em SGBDs relacionais.
- [[Árvores (Árvore Binária e BST)]] — base teórica dos índices B-Tree que aceleram consultas em dados estruturados.
- [[Webhook]] — exemplo prático de troca de payloads semiestruturados (JSON) entre sistemas.
- [[Confidencialidade]] — criptografia em trânsito/repouso e controle de acesso exigidos pela LGPD.
- [[Integridade]] — *constraints* relacionais e *checksums* SHA-256 asseguram que dados não sejam corrompidos.

## Referências

- **Kleppmann, Martin.** *Designing Data-Intensive Applications* (Capítulos 2 e 3: *Data Models and Query Languages* e *Storage and Retrieval*). O'Reilly Media, 2017.
- **PostgreSQL Global Development Group.** *JSON Types & GIN Indexes* — https://www.postgresql.org/docs/current/datatype-json.html
- **Brasil.** *Lei Geral de Proteção de Dados Pessoais (LGPD — Lei nº 13.709/2018)* — https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm
- **OWASP.** *File Upload Cheat Sheet* — https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html
