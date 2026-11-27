---
title: "Kubernetes"
aliases:
  - "K8s"
  - "K3s"
  - "Orquestração de Containers"
  - "Manifestos Kubernetes"
tags:
  - kubernetes
  - k8s
  - k3s
  - containers
  - devops
  - infraestrutura
  - engenharia-de-software
tipo: conceito
status: em-estudo
criado: 2026-11-27
---

# Kubernetes

> [!abstract] Resumo
> **Kubernetes (K8s)** é o padrão de mercado para orquestração declarativa de containers em clusters de múltiplos servidores. Por meio de um laço contínuo de reconciliação (*Reconciliation Loop*), ele automatiza deploy sem indisponibilidade (*rolling updates*), descoberta de serviços, escalonamento horizontal e autorrecuperação (*self-healing*).

Parte de: [[Infraestrutura e DevOps (MOC)]]

## Objetivos de aprendizagem

Ao estudar este material, você deverá ser capaz de:
- Descrever a arquitetura de um cluster Kubernetes diferenciando **Control Plane** (`kube-apiserver`, `etcd`, `kube-scheduler`, `kube-controller-manager`) e **Worker Nodes** (`kubelet`, `kube-proxy`, `containerd`).
- Explicar o papel e a interação entre `Pod`, `Deployment`, `Service`, `Ingress`, `ConfigMap` e `Secret`.
- Escrever manifestos completos para uma API **Spring Boot** com `startupProbe`, `readinessProbe`, `livenessProbe`, limites de recursos e `securityContext` não-root.
- Mitigar riscos de produção: *OOMKill*, `Secret` em Base64 puro no Git, mau uso de `livenessProbe` e ausência de *NetworkPolicies*.
- Validar manifestos, simular *rolling updates* e testar *rollbacks* localmente com `kubectl --dry-run`, `kind`/`k3d` e testes de fumaça.

## Conceito e Funcionamento

### Arquitetura do Cluster e *Reconciliation Loop*

O Kubernetes opera sob um modelo **declarativo**: você descreve o **estado desejado** em manifestos YAML (ex.: "quero 3 réplicas da imagem `minha-api:1.2.0`") e os controladores observam continuamente o **estado atual**, agindo automaticamente sempre que houver desvio (por exemplo, recriando um *Pod* se um servidor cair).

```mermaid
flowchart TB
    subgraph CP["Control Plane (Decisão e Estado)"]
        API["kube-apiserver (Porta de entrada REST)"]
        ETCD[("etcd (Banco CP / Raft)")]
        SCHED["kube-scheduler (Escolhe o nó)"]
        CTRL["kube-controller-manager (Reconcilia estado)"]
        API <--> ETCD
        API <--> SCHED
        API <--> CTRL
    end

    subgraph WN["Worker Nodes (Execução das Aplicações)"]
        ING["Ingress Controller (HTTPS / TLS)"] --> SVC["Service (ClusterIP estável)"]
        SVC --> P1["Pod 1 (Spring Boot)"]
        SVC --> P2["Pod 2 (Spring Boot)"]
        CM["ConfigMap / Secret"] -.->|"Env / Volume"| P1
        CM -.->|"Env / Volume"| P2
    end

    CP -->|"kubelet + containerd"| WN
```

### Tabela comparativa: Principais objetos do Kubernetes

| Objeto | Papel principal | Ciclo de vida / Escopo | Uso típico em uma API Java |
| :--- | :--- | :--- | :--- |
| **`Pod`** | Menor unidade implantável (encapsula 1 ou mais containers) | Efêmero (IP muda ao recriar) | Executa o container da JVM Spring Boot |
| **`Deployment`** | Gerencia `ReplicaSets`, *rolling updates* e *rollbacks* | Persistente / declarativo | Mantém $N$ réplicas da API sempre ativas |
| **`Service`** | Endpoint IP/DNS interno estável + balanceamento L4 | Estável dentro do cluster | Expõe `minha-api-svc:80` para outros serviços |
| **`Ingress`** | Roteamento HTTP/HTTPS L7 externo por domínio/caminho + TLS | Borda do cluster | Roteia `https://api.empresa.com` para o `Service` |
| **`ConfigMap`** | Parâmetros de configuração não sensíveis (chave-valor) | Montado como env ou arquivo | `SPRING_PROFILES_ACTIVE`, URLs, timeouts |
| **`Secret`** | Credenciais e chaves (armazenado em Base64; requer proteção) | Montado como env ou arquivo | Senha do PostgreSQL, chave HMAC de [[Webhook]] |
| **`HPA`** | *Horizontal Pod Autoscaler* escala réplicas por CPU/RAM/métrica | Contínuo | Sobe de 2 para 6 réplicas em picos de tráfego |

- **K3s**: distribuição certificada e enxuta do Kubernetes (binário único, baixo consumo de RAM), excelente para rodar em [[Configuração de VPS|VPSs]] ou ambientes *edge*.

> [!important] `readinessProbe` vs. `livenessProbe` — O erro que derruba clusters inteiros
> - **`startupProbe`**: dá folga para aplicações lentas na inicialização (como JVM + Flyway) antes de ativar as demais *probes*.
> - **`readinessProbe`**: indica se o *Pod* está pronto para receber tráfego. Se falhar, o Kubernetes apenas **remove o Pod do `Service`** sem reiniciá-lo.
> - **`livenessProbe`**: indica se o processo travou (ex.: *deadlock* na JVM). Se falhar, o Kubernetes **mata e reinicia o container**.
> **Regra de ouro**: jamais inclua a saúde do PostgreSQL ou APIs externas na `livenessProbe`! Se o banco oscilar por 10 segundos, o Kubernetes reiniciará todos os seus *Pods* em cascata (*CrashLoopBackOff*). No Spring Boot, habilite `management.endpoint.health.probes.enabled=true` e use `/actuator/health/readiness` e `/actuator/health/liveness`.

> [!warning] `Secret` em YAML não é criptografia!
> O recurso `Secret` do Kubernetes codifica valores apenas em **Base64** (trivialmente reversível). Nunca commite manifestos `Secret` reais no Git: use **External Secrets Operator** (integrado a Vault/AWS Secrets Manager), **Sealed Secrets** ou SOPS, e habilite *Encryption at Rest* no `etcd`.

## Exemplo prático na Engenharia de Software

Manifesto completo e endurecido para produção de uma API **Spring Boot 3**, contendo `ConfigMap`, `Secret` (exemplo de estrutura), `Deployment` (*zero-downtime*, não-root, *probes* e limites), `Service` e `Ingress`:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: minha-api-config
  namespace: producao
data:
  SPRING_PROFILES_ACTIVE: "prod"
  MANAGEMENT_ENDPOINT_HEALTH_PROBES_ENABLED: "true"
  SERVER_SHUTDOWN: "graceful"
---
apiVersion: v1
kind: Secret
metadata:
  name: minha-api-secret
  namespace: producao
type: Opaque
stringData:
  # Em produção real, injete via External Secrets Operator / Vault (nunca commite valores reais)
  SPRING_DATASOURCE_PASSWORD: "SUBSTITUIR_VIA_EXTERNAL_SECRETS"
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: minha-api
  namespace: producao
spec:
  replicas: 2
  revisionHistoryLimit: 5
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 0 # Zero-downtime: só derruba o Pod antigo após o novo ficar Ready
      maxSurge: 1
  selector:
    matchLabels:
      app: minha-api
  template:
    metadata:
      labels:
        app: minha-api
    spec:
      terminationGracePeriodSeconds: 30
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
        fsGroup: 1000
      containers:
        - name: api
          image: ghcr.io/organizacao/minha-api:1.4.2
          imagePullPolicy: IfNotPresent
          ports:
            - containerPort: 8080
          envFrom:
            - configMapRef:
                name: minha-api-config
            - secretRef:
                name: minha-api-secret
          resources:
            requests:
              cpu: "250m"
              memory: "384Mi"
            limits:
              cpu: "1000m"
              memory: "512Mi"
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop: ["ALL"]
          volumeMounts:
            - name: tmp-dir
              mountPath: /tmp
          startupProbe:
            httpGet:
              path: /actuator/health/liveness
              port: 8080
            failureThreshold: 30
            periodSeconds: 5
          readinessProbe:
            httpGet:
              path: /actuator/health/readiness
              port: 8080
            periodSeconds: 10
            failureThreshold: 3
          livenessProbe:
            httpGet:
              path: /actuator/health/liveness
              port: 8080
            periodSeconds: 15
            failureThreshold: 3
      volumes:
        - name: tmp-dir
          emptyDir: {}
---
apiVersion: v1
kind: Service
metadata:
  name: minha-api-service
  namespace: producao
spec:
  selector:
    app: minha-api
  ports:
    - name: http
      port: 80
      targetPort: 8080
  type: ClusterIP
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: minha-api-ingress
  namespace: producao
  annotations:
    cert-manager.io/cluster-issuer: "letsencrypt-prod"
spec:
  ingressClassName: nginx
  tls:
    - hosts: ["api.seudominio.com"]
      secretName: minha-api-tls
  rules:
    - host: api.seudominio.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: minha-api-service
                port:
                  number: 80
```

## Segurança, Confiabilidade e Boas Práticas

- **Prevenção de *OOMKill* e *Noisy Neighbor***: defina sempre `resources.requests` (garante agendamento correto no nó) e `resources.limits` (evita que um vazamento de memória derrube outros *Pods* no nó). Alinhe o *heap* da JVM (`-XX:MaxRAMPercentage=75.0`) ao `limits.memory` do *Pod*.
- **Menor privilégio em containers (`securityContext`)**: exija `runAsNonRoot: true`, `allowPrivilegeEscalation: false`, `readOnlyRootFilesystem: true` (montando `/tmp` como `emptyDir` para o Tomcat/Spring) e `capabilities.drop: ["ALL"]`.
- **Isolamento de rede e identidade**: aplique `NetworkPolicy` restringindo quais *Pods* podem conversar com o banco ou com a API, e crie `ServiceAccount` dedicada por aplicação com RBAC mínimo.
- **Alta [[Disponibilidade]] em atualizações**: combine `replicas >= 2`, `PodDisruptionBudget (PDB)` (`minAvailable: 1`) e `podAntiAffinity` para espalhar réplicas em *Worker Nodes* distintos.
- **Consistência do `etcd` e Backups**: o `etcd` usa consenso Raft (**CP** no [[Teorema CAP e BASE]]) — em produção, use 3 ou 5 nós de Control Plane (nunca 2!) e agende *snapshots* criptografados do `etcd`.

## Testes

- **Validação estática em CI**: execute `kubectl apply --dry-run=client -f k8s/` e **kubeconform** (ou `kube-linter`) para detectar erros de esquema e violações de segurança antes do deploy.
- **Testes em cluster local (`kind` ou `k3d`)**: aplique os manifestos em um cluster efêmero local e valide:
  - `kubectl rollout status deployment/minha-api -n producao` (confirma *readiness* sem falhas).
  - **Teste de *rollback***: publique uma imagem propositalmente quebrada, verifique que `maxUnavailable: 0` manteve as réplicas antigas servindo tráfego e execute `kubectl rollout undo deployment/minha-api -n producao`.
  - **Teste de *self-healing***: execute `kubectl delete pod <pod-name>` e confirme a recriação automática mantendo a API acessível via teste de fumaça HTTP.

## Checklist

- [ ] `startupProbe`, `readinessProbe` e `livenessProbe` separadas e apontando para endpoints distintos do Actuator.
- [ ] `resources.requests` e `resources.limits` definidos e alinhados com o tamanho de heap da JVM.
- [ ] `securityContext` endurecido (`runAsNonRoot`, `readOnlyRootFilesystem`, `drop: [ALL]`).
- [ ] Imagens referenciadas por tag imutável ou *digest* (nunca `:latest`).
- [ ] Segredos gerenciados externamente (Vault / External Secrets / Sealed Secrets), sem Base64 real no Git.
- [ ] Estratégia `RollingUpdate` com `maxUnavailable: 0` e `terminationGracePeriodSeconds` para *zero-downtime*.
- [ ] Manifestos validados automaticamente em pipeline de CI e *snapshots* do `etcd` agendados.

## Glossário

- **Control Plane**: camada de gerenciamento do cluster responsável por API, persistência de estado (`etcd`), agendamento e controladores.
- **etcd**: banco de dados chave-valor distribuído de consistência forte (Raft/CP) que armazena todo o estado oficial do cluster Kubernetes.
- **Pod**: menor unidade executável no Kubernetes, agrupando um ou mais containers que compartilham rede e armazenamento local.
- **Reconciliation Loop**: ciclo contínuo dos controladores que compara o estado real do cluster com os manifestos declarados e corrige desvios.
- **OOMKill (*Out of Memory Kill*)**: encerramento forçado (código `137`) de um container pelo kernel Linux ao ultrapassar `limits.memory`.
- **PodDisruptionBudget (PDB)**: política que garante um número mínimo de réplicas disponíveis durante manutenções planejadas de nós.

## Conexões

- [[Docker e Docker Compose]] — constrói as imagens imutáveis executadas pelos *Pods* do Kubernetes.
- [[Rancher]] — plataforma de gestão multi-cluster, RBAC e GitOps (Fleet) construída sobre o Kubernetes.
- [[Configuração de VPS]] — servidores Linux onde os nós do K3s/Kubernetes são provisionados.
- [[Teorema CAP e BASE]] — fundamenta o funcionamento do `etcd` (modelo **CP** com consenso Raft).
- [[Disponibilidade]] — *self-healing*, múltiplas réplicas, *rolling updates* e PDB sustentam alta disponibilidade.
- [[Confiabilidade]] — *probes*, *graceful shutdown* e limites de recursos evitam falhas em cascata.
- [[Spring Boot (MOC)]] — fornece `/actuator/health/readiness` e `/actuator/health/liveness` nativamente.

## Referências

- **Kubernetes.** *Official Documentation — Concepts & Production Best Practices* — https://kubernetes.io/docs/concepts/
- **Spring Boot.** *Kubernetes Probes & Graceful Shutdown* — https://docs.spring.io/spring-boot/reference/actuator/endpoints.html#actuator.endpoints.kubernetes-probes
- **K3s.** *Lightweight Kubernetes Documentation* — https://docs.k3s.io/
- **OWASP.** *Kubernetes Security Cheat Sheet* — https://cheatsheetseries.owasp.org/cheatsheets/Kubernetes_Security_Cheat_Sheet.html
