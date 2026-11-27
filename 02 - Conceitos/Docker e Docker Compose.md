---
title: "Docker e Docker Compose"
aliases:
  - "Docker"
  - "Docker Compose"
  - "Containers"
  - "Dockerfile Multi-stage"
  - "Containerização"
tags:
  - docker
  - docker-compose
  - containers
  - devops
  - infraestrutura
  - java
  - spring-boot
  - engenharia-de-software
tipo: conceito
status: em-estudo
criado: 2026-11-27
---

# Docker e Docker Compose

> [!abstract] Resumo
> **Docker** empacota aplicações e todas as suas dependências em **containers** leves, isolados e imutáveis que executam de forma idêntica do notebook do desenvolvedor até a produção. O **Docker Compose** complementa o Docker orquestrando pilhas multicontainer (ex.: API Spring Boot + PostgreSQL + Redis) de maneira declarativa em um único arquivo `compose.yaml`.

Parte de: [[Infraestrutura e DevOps (MOC)]]

## Objetivos de aprendizagem

Ao estudar este material, você deverá ser capaz de:
- Explicar como containers funcionam no kernel Linux (**Namespaces**, **cgroups** e **OverlayFS**) e diferenciá-los de Máquinas Virtuais (VMs).
- Construir um `Dockerfile` de produção com **Multi-stage Build**, cache inteligente de camadas e **usuário não-root** para **Java 21 / Spring Boot 3**.
- Orquestrar serviços interdependentes no `compose.yaml` com redes privadas, volumes persistentes, limites de recursos e `healthcheck`.
- Prevenir vulnerabilidades clássicas de containers: execução como `root`, vazamento de segredos em camadas, imagens pesadas e tags mutáveis.
- Validar imagens, *healthchecks* e usar **Testcontainers** em testes de integração Java.

## Conceito e Funcionamento

### Fundamentos no kernel Linux

Um container **não é uma mini-VM**: é um processo Linux comum isolado pelo próprio kernel do host por meio de três pilares:
1. **Namespaces**: isolam o que o processo *enxerga* (árvore de processos `PID`, rede `NET`, sistema de arquivos `MNT`, usuários `USER`).
2. **cgroups (*Control Groups*)**: limitam quanto o processo pode *consumir* de CPU, memória RAM e I/O, impedindo que um serviço derrube o host inteiro.
3. **UnionFS / OverlayFS**: sistema de arquivos em camadas (*layers*) somente leitura empilhadas na **Imagem**, acrescidas de uma camada fina gravável e efêmera quando o **Container** inicia.

### Pipeline de *Multi-stage Build* e rede interna no Compose

```mermaid
flowchart LR
    subgraph BUILD["Dockerfile Multi-stage Build"]
        S1["Estágio 1: maven + JDK 21 (Compila app.jar)"] -->|"COPY --from=build"| S2["Estágio 2: JRE 21 Alpine + usuário appuser (Enxuta)"]
    end
    subgraph COMPOSE["Docker Compose (Rede privada app-net)"]
        API["Container api (:8080, non-root)"] -->|"DNS interno: postgres:5432"| PG["Container postgres (healthcheck)"]
        PG --> VOL[("Volume nomeado: pgdata")]
    end
    S2 --> API
```

### Tabela comparativa: Máquina Virtual (VM) vs. Container (Docker)

| Critério | **Máquina Virtual (VM)** | **Container (Docker)** |
| :--- | :--- | :--- |
| **Virtualização** | Hardware virtualizado por *Hypervisor* | Isolamento em nível de sistema operacional (Namespaces/cgroups) |
| **Kernel / SO** | Cada VM carrega um SO e kernel completos | Compartilha o kernel Linux do host |
| **Tempo de inicialização** | Dezenas de segundos a minutos | Milissegundos a poucos segundos |
| **Consumo de RAM/Disco** | Alto (GBs por VM) | Muito baixo (MBs; camadas compartilhadas) |
| **Isolamento de segurança** | Mais forte (fronteira de hardware/kernel) | Forte, mas exige endurecimento (*non-root*, *seccomp*, *capabilities*) |
| **Uso típico** | Infraestrutura base ([[Configuração de VPS]]) | Empacotamento e entrega contínua de aplicações e microsserviços |

> [!warning] Visão de Mentor — Nunca rode como `root` nem copie `.env` para dentro da imagem!
> Por padrão, processos dentro de um container rodam como UID `0` (`root`). Em uma eventual falha de escape de container ou escrita em volume montado, isso eleva severamente o impacto. Além disso, cada comando `COPY` grava uma camada **permanente**: mesmo que você dê `RUN rm .env` na linha seguinte, a senha continuará recuperável via `docker save` / `docker history`. Sempre use usuário não-root e injete segredos apenas em *runtime*.

> [!tip] Use `ENTRYPOINT` em formato *exec* (array JSON)
> Escreva `ENTRYPOINT ["java", ...]` em vez de formato *shell* (`ENTRYPOINT java ...`). No formato *exec*, a JVM assume o **PID 1** e recebe diretamente o sinal `SIGTERM` do Docker/Kubernetes, permitindo *graceful shutdown* (encerrar requisições HTTP e transações JDBC em curso antes de desligar).

## Exemplo prático na Engenharia de Software

### 1. `Dockerfile` Multi-stage pronto para produção (Java 21 + Spring Boot 3)

```dockerfile
# --- Estágio 1: Build (JDK completo + Maven, descartado ao final) ---
FROM maven:3.9.9-eclipse-temurin-21-alpine AS build
WORKDIR /workspace

# Copia pom.xml primeiro para aproveitar cache de camadas das dependências
COPY pom.xml .
RUN mvn -B dependency:go-offline

COPY src ./src
RUN mvn -B package -DskipTests

# --- Estágio 2: Runtime (Apenas JRE enxuto + usuário não-root) ---
FROM eclipse-temurin:21.0.5_11-jre-alpine AS runtime
WORKDIR /app

# Cria usuário e grupo sem privilégios administrativos
RUN addgroup -S appgroup && adduser -S appuser -G appgroup

COPY --from=build --chown=appuser:appgroup /workspace/target/*.jar /app/app.jar

USER appuser
EXPOSE 8080

# JVM ciente dos limites de cgroups do container
ENTRYPOINT ["java", "-XX:MaxRAMPercentage=75.0", "-Djava.security.egd=file:/dev/./urandom", "-jar", "/app/app.jar"]
```

### 2. `.dockerignore` (reduz contexto de build e bloqueia segredos)

```text
.git
.env
.env.*
target/
*.log
README.md
```

### 3. `compose.yaml` com *healthcheck*, rede isolada, limites e persistência

```yaml
services:
  postgres:
    image: postgres:16.6-alpine
    restart: unless-stopped
    environment:
      POSTGRES_DB: ${DB_NAME:-app_db}
      POSTGRES_USER: ${DB_USER:-app}
      POSTGRES_PASSWORD: ${DB_PASSWORD:?Defina DB_PASSWORD no ambiente}
    volumes:
      - pgdata:/var/lib/postgresql/data
    networks:
      - app-net
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $${POSTGRES_USER} -d $${POSTGRES_DB}"]
      interval: 5s
      timeout: 3s
      retries: 10
      start_period: 10s
    deploy:
      resources:
        limits:
          memory: 512M

  api:
    build:
      context: .
      dockerfile: Dockerfile
    restart: unless-stopped
    ports:
      - "127.0.0.1:8080:8080" # Expõe apenas no localhost (Nginx na VPS faz o proxy HTTPS)
    environment:
      SPRING_DATASOURCE_URL: jdbc:postgresql://postgres:5432/${DB_NAME:-app_db}
      SPRING_DATASOURCE_USERNAME: ${DB_USER:-app}
      SPRING_DATASOURCE_PASSWORD: ${DB_PASSWORD:?Defina DB_PASSWORD no ambiente}
      SERVER_SHUTDOWN: graceful
    depends_on:
      postgres:
        condition: service_healthy
    networks:
      - app-net
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"
    deploy:
      resources:
        limits:
          cpus: "1.0"
          memory: 512M

networks:
  app-net:
    driver: bridge

volumes:
  pgdata:
```

## Segurança, Confiabilidade e Boas Práticas

- **Imagens enxutas e tags fixas**: nunca use `latest` em produção — fixe versões exatas (ex.: `eclipse-temurin:21.0.5_11-jre-alpine` ou *digest* `@sha256:...`) para garantir builds reprodutíveis. Imagens *multi-stage* eliminam compiladores (`mvn`, `gcc`, `curl`), reduzindo drasticamente o tamanho (de ~700 MB para ~180 MB) e a superfície de vulnerabilidades (CVEs).
- **Varredura de vulnerabilidades no CI**: execute `trivy image minha-api:1.0.0` no pipeline para bloquear imagens com CVEs críticos antes do deploy.
- **Rotação de logs e limites de memória**: sem `logging.options.max-size`, logs JSON do Docker crescem indefinidamente até esgotar o disco da VPS. Defina `limits.memory` em todos os serviços e configure `-XX:MaxRAMPercentage=75.0` para deixar margem para *metaspace* e memória *off-heap* da JVM.
- **Persistência e backup de volumes**: o sistema de arquivos do container é **efêmero** — todo dado gravado fora de um **Volume** é perdido ao recriar o container. Nunca exponha a porta `5432` do PostgreSQL na seção `ports:` em produção se apenas a `api` na rede `app-net` precisa acessá-lo.

## Testes

- **Validação de imagem e segurança**:
  - `docker build -t minha-api:test .` seguido de `docker run --rm --entrypoint id minha-api:test` para confirmar que o processo roda como `appuser` (não `uid=0`).
  - `docker images minha-api:test` para auditar o tamanho final da imagem.
- **Teste de fumaça (*smoke test*) do stack completo**: suba com `docker compose up -d --wait` (aguarda todos os *healthchecks* ficarem `healthy`) e valide `curl -f http://127.0.0.1:8080/actuator/health`, seguido de `docker compose down -v` ao encerrar o teste.
- **Testes de integração em Java com Testcontainers**: a biblioteca **Testcontainers** usa o daemon Docker para subir containers descartáveis de PostgreSQL, MinIO ou RabbitMQ durante o `mvn test`, garantindo paridade total entre teste e produção ([[TDD]]).

## Checklist

- [ ] `Dockerfile` estruturado em *Multi-stage Build* com imagem runtime enxuta e tag de versão fixa.
- [ ] Execução configurada com usuário não-root (`USER appuser`).
- [ ] `.dockerignore` presente bloqueando `.git`, `.env` e artefatos locais.
- [ ] `ENTRYPOINT` em formato JSON array (*exec*) e `SERVER_SHUTDOWN=graceful` habilitado no Spring Boot.
- [ ] `healthcheck` configurado no banco e `depends_on: condition: service_healthy` na API.
- [ ] Dados persistentes montados em *volumes* nomeados e porta do banco não exposta publicamente.
- [ ] Limites de memória/CPU e rotação de logs (`max-size`/`max-file`) definidos no `compose.yaml`.

## Glossário

- **Imagem Docker**: pacote imutável em camadas contendo sistema de arquivos base, runtime (JRE) e binário da aplicação.
- **Container**: instância em execução de uma imagem, com camada gravável efêmera, rede e processos isolados.
- **Namespaces**: recurso do kernel Linux que isola recursos visíveis por processo (PIDs, rede, usuários, montagem).
- **cgroups (*Control Groups*)**: recurso do kernel Linux que impõe tetos de CPU, memória e I/O a grupos de processos.
- **Multi-stage Build**: técnica no `Dockerfile` que usa múltiplos `FROM` para compilar em uma imagem pesada e copiar apenas o artefato final para uma imagem enxuta.
- **Volume**: área de armazenamento gerenciada pelo Docker fora do ciclo de vida do container para persistir dados como bancos relacionais.

## Conexões

- [[Kubernetes]] — orquestra imagens construídas pelo Docker em clusters distribuídos com *self-healing* e escalonamento automático.
- [[Rancher]] — gerencia múltiplos clusters Kubernetes que executam essas imagens containerizadas.
- [[Configuração de VPS]] — servidor Linux endurecido onde o Docker e o Docker Compose executam em ambientes de nó único.
- [[Spring Boot (MOC)]] — aplicações Spring empacotadas em containers com *graceful shutdown* e Actuator.
- [[JDBC]] — configuração de `SPRING_DATASOURCE_URL` conectando o container da API ao serviço `postgres` pelo DNS interno.
- [[Disponibilidade]] e [[Confiabilidade]] — *healthchecks*, limites de recursos e reinício automático evitam quedas em cascata.

## Referências

- **Docker.** *Multi-stage Builds & Best Practices* — https://docs.docker.com/build/building/multi-stage/
- **Docker.** *Compose File Specification* — https://docs.docker.com/reference/compose-file/
- **Spring Boot.** *Efficient Container Images & Graceful Shutdown* — https://docs.spring.io/spring-boot/reference/packaging/container-images/
- **OWASP.** *Docker Security Cheat Sheet* — https://cheatsheetseries.owasp.org/cheatsheets/Docker_Security_Cheat_Sheet.html
