---
title: "Rancher"
aliases:
  - "SUSE Rancher"
  - "Rancher Manager"
  - "Rancher Fleet"
  - "Gestão Multi-Cluster Kubernetes"
tags:
  - rancher
  - fleet
  - gitops
  - kubernetes
  - k3s
  - devops
  - ci-cd
  - infraestrutura
  - engenharia-de-software
tipo: conceito
status: em-estudo
criado: 2026-11-27
---

# Rancher

> [!abstract] Resumo
> **Rancher** é uma plataforma *open-source* de gerenciamento centralizado para múltiplos clusters [[Kubernetes]] (K3s, RKE2, EKS, GKE, AKS ou *bare-metal* em [[Configuração de VPS|VPS]]). Ele unifica governança (RBAC e SSO), catálogo de aplicativos Helm, observabilidade e entrega contínua **GitOps** por meio do **Rancher Fleet**.

Parte de: [[Infraestrutura e DevOps (MOC)]]

## Objetivos de aprendizagem

Ao estudar este material, você deverá ser capaz de:
- Separar com clareza as responsabilidades entre **VPS (infraestrutura)**, **Kubernetes + Rancher (orquestração e governança)** e **CI/CD (build e entrega contínua)**.
- Explicar a arquitetura *Management Cluster* vs. *Downstream Clusters* e como o **Rancher Fleet** implementa GitOps orientado a *pull*.
- Diferenciar a instalação do Rancher para laboratório (container Docker único) da implantação recomendada para produção (K3s/RKE2 + Helm + `cert-manager`).
- Configurar um fluxo completo conectando **GitHub Actions (CI)** ao **Rancher Fleet (CD/GitOps)** para promover versões entre `staging` e `production`.
- Aplicar boas práticas de RBAC, isolamento de credenciais, backups de `etcd` e testes de promoção e *rollback*.

## Conceito e Funcionamento

### Separação de camadas: VPS vs. Kubernetes/Rancher vs. CI/CD

| Camada | Responsabilidade principal | Ferramentas típicas | O que **não** é papel desta camada |
| :--- | :--- | :--- | :--- |
| **VPS / Cloud (Infra)** | Prover máquinas Linux seguras (CPU, RAM, disco, SSH, UFW) | Hetzner, DigitalOcean, EC2, Ubuntu | Orquestrar réplicas de containers ou rodar pipelines de teste |
| **Kubernetes + Rancher** | Orquestrar *Pods*, gerenciar múltiplos clusters, RBAC, Helm e monitoramento | K3s, RKE2, Rancher Manager | Compilar código Java ou executar testes unitários de PR |
| **CI (Integração Contínua)** | Compilar, rodar testes ([[TDD]]), escanear imagem e publicar no Registry | GitHub Actions, GitLab CI | Acessar produção com conta `cluster-admin` permanente |
| **CD / GitOps (Entrega)** | Observar repositório Git e reconciliar manifestos nos clusters-alvo | **Rancher Fleet**, Argo CD | Substituir controle de versão ou rodar build pesado de aplicação |

### Fluxo completo CI/CD + GitOps com Rancher Fleet

```mermaid
flowchart LR
    DEV["Desenvolvedor (Git Push)"] --> CI["CI: GitHub Actions (Build + TDD + Trivy)"]
    CI -->|"Push tag imutável"| REG["Container Registry (GHCR)"]
    CI -->|"Atualiza tag no repo GitOps"| GITOPS["Repositório GitOps (Manifestos / Helm)"]
    FLEET["Rancher Fleet (Management Cluster)"] -->|"Pull contínuo"| GITOPS
    FLEET -->|"Reconcilia via cattle-agent"| STG["Downstream Cluster: Staging (K3s)"]
    FLEET -->|"Promoção aprovada"| PROD["Downstream Cluster: Produção (RKE2 / VPS)"]
    REG -.->|"Pull imagem"| STG
    REG -.->|"Pull imagem"| PROD
```

### Arquitetura interna do Rancher

- **Management Cluster (*Local*)**: cluster dedicado onde o Rancher Manager executa, mantendo autenticação centralizada (OIDC/AD/GitHub), políticas RBAC e o controlador do **Fleet**.
- **Downstream Clusters**: clusters gerenciados onde rodam as aplicações de negócio (ex.: APIs Spring Boot e frontends Angular). Cada cluster executa o `cattle-cluster-agent`, que mantém conexão segura de saída com o Rancher sem precisar expor a API do Kubernetes para a internet pública.
- **Projetos e Namespaces**: o Rancher introduz o conceito de **Project**, que agrupa múltiplos *namespaces* do Kubernetes sob as mesmas cotas de recursos e regras de RBAC.

### Comparação: Instalação Lab vs. Produção

| Aspecto | **Laboratório / Estudo (Docker único)** | **Produção (K3s/RKE2 + Helm + HA)** |
| :--- | :--- | :--- |
| **Topologia** | 1 container em 1 VPS (mínimo 4 GB RAM) | Cluster dedicado com 3 nós (quórum `etcd`) |
| **Alta Disponibilidade** | Não (ponto único de falha) | Sim (tolera queda de 1 nó sem parar o painel) |
| **TLS / Certificados** | Autoassinado ou Let's Encrypt embutido | Gerenciado via `cert-manager` + Ingress |
| **Backup / DR** | Cópia do volume `/var/lib/rancher` | *Snapshots* do `etcd` + *Rancher Backup Operator* |

> [!warning] Visão de Mentor — Nunca use `docker run --privileged rancher/rancher` em produção!
> O comando em container único é ótimo para aprender a interface e testar clusters em laboratório, mas não possui redundância de `etcd` nem facilidade de recuperação corporativa. Em produção, instale o Rancher via **Helm** sobre um cluster **K3s** ou **RKE2** com 3 nós de Control Plane.

> [!tip] Por que GitOps (Fleet) supera deploy *push* via `kubectl` no CI
> No modelo *push*, você precisa guardar um `kubeconfig` privilegiado dentro dos segredos do GitHub Actions e expor a API do cluster para runners externos. Com **Rancher Fleet (modelo pull)**, o repositório Git é a fonte única de verdade, o cluster puxa as mudanças de dentro para fora e qualquer alteração manual indevida (*configuration drift*) é detectada e corrigida automaticamente.

## Exemplo prático na Engenharia de Software

### 1. Instalação em Produção (Helm sobre K3s/RKE2 com `cert-manager`)

```bash
# Adicionar repositórios oficiais
helm repo add jetstack https://charts.jetstack.io
helm repo add rancher-stable https://releases.rancher.com/server-charts/stable
helm repo update

# 1. Instalar cert-manager para TLS automático (Let's Encrypt)
helm upgrade --install cert-manager jetstack/cert-manager \
  --namespace cert-manager --create-namespace \
  --set crds.enabled=true

# 2. Instalar Rancher Manager no cluster de gerenciamento
helm upgrade --install rancher rancher-stable/rancher \
  --namespace cattle-system --create-namespace \
  --set hostname=rancher.seudominio.com \
  --set bootstrapPassword=TroqueEstaSenhaNoPrimeiroLogin \
  --set ingress.tls.source=letsEncrypt \
  --set letsEncrypt.email=infra@seudominio.com \
  --set letsEncrypt.ingress.class=nginx
```

### 2. Entrega Contínua GitOps no Rancher Fleet (`gitrepo.yaml` + `fleet.yaml`)

```yaml
# Aplicado no Rancher (Management Cluster) para vigiar o repositório GitOps
apiVersion: fleet.cattle.io/v1alpha1
kind: GitRepo
metadata:
  name: minha-api-gitops
  namespace: fleet-default
spec:
  repo: https://github.com/organizacao/minha-api-deploy.git
  branch: main
  paths:
    - k8s/minha-api
  targets:
    - name: staging
      clusterSelector:
        matchLabels:
          env: staging
    - name: producao
      clusterSelector:
        matchLabels:
          env: producao
```

```yaml
# k8s/minha-api/fleet.yaml (no repositório GitOps: customiza valores por ambiente)
defaultNamespace: staging
kustomize:
  dir: base
targetCustomizations:
  - name: producao
    clusterSelector:
      matchLabels:
        env: producao
    kustomize:
      dir: overlays/producao
    yaml:
      overlays: []
```

### 3. Pipeline de CI no GitHub Actions (Build, Testes e Publicação da Imagem)

```yaml
name: ci-build-and-publish
on:
  push:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: "21"
          cache: maven
      - run: mvn -B verify
      - uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - uses: docker/build-push-action@v6
        with:
          push: true
          tags: ghcr.io/${{ github.repository }}:${{ github.sha }}
```

## Segurança, Confiabilidade e Boas Práticas

- **Separe *Management Cluster* de *Downstream Clusters***: nunca misture cargas de trabalho pesadas da aplicação no mesmo cluster que hospeda o painel do Rancher; um pico de memória da API não pode derrubar sua ferramenta de controle e recuperação.
- **RBAC rigoroso e SSO**: integre o Rancher a um provedor de identidade (OIDC/Keycloak/GitHub), desative o uso rotineiro da conta `admin` local após o *bootstrap* e conceda privilégios por **Project/Namespace** segundo o princípio do menor privilégio ([[Confidencialidade]]).
- **Segredos fora do repositório GitOps**: mesmo usando Fleet, nunca salve senhas em Base64 puro no repositório `minha-api-deploy`; combine o Fleet com *External Secrets Operator* ou *Sealed Secrets*.
- **Backups e *Disaster Recovery***: habilite o **Rancher Backup Operator** exportando snapshots criptografados para S3/MinIO antes de qualquer atualização de versão do Rancher, além dos *snapshots* automáticos do `etcd`.
- **Dimensionamento mínimo**: provisione pelo menos 4 GB de RAM e SSD rápido para o nó de gerenciamento, evitando latência elevada no `etcd`.

## Testes

- **Validação local de bundles GitOps**: execute `fleet test` no repositório GitOps durante o Pull Request para verificar a renderização final dos manifestos por ambiente (`staging` vs. `producao`) antes do merge.
- **Promoção progressiva e *smoke test***: valide primeiro a sincronização automática no cluster/namespace `staging`, rode testes de fumaça HTTP contra o *Ingress* (`/actuator/health`) e só então promova a tag para `overlays/producao`.
- **Simulado de *Rollback* GitOps**: reverta um commit no repositório GitOps (`git revert HEAD && git push`) e confirme no painel do Fleet que o cluster restaurou a versão anterior da API automaticamente sem perda de requisições.
- **Simulado de *Backup/Restore***: teste periodicamente a restauração de um *snapshot* do Rancher Backup Operator em um cluster secundário.

## Checklist

- [ ] Papéis de VPS, Kubernetes/Rancher e CI/CD claramente separados na arquitetura da equipe.
- [ ] Rancher de produção implantado via Helm em cluster K3s/RKE2 HA (não em container Docker isolado).
- [ ] Senha inicial de *bootstrap* alterada e SSO/RBAC configurado com princípio do menor privilégio.
- [ ] TLS válido gerenciado por `cert-manager` e firewall da VPS restringindo portas administrativas.
- [ ] Entrega contínua configurada em modelo **GitOps (Rancher Fleet)** usando tags imutáveis (SHA/SemVer).
- [ ] Promoção entre `staging` e `producao` validada com *smoke tests* e *rollback* testado via Git.
- [ ] *Rancher Backup Operator* e *snapshots* do `etcd` enviados para armazenamento *off-site*.

## Glossário

- **Management Cluster**: cluster Kubernetes central onde o Rancher Manager executa para controlar os demais clusters.
- **Downstream Cluster**: cluster Kubernetes gerenciado pelo Rancher onde rodam efetivamente as aplicações de negócio.
- **GitOps**: prática operacional em que o estado desejado da infraestrutura e dos deploys é versionado em Git e reconciliado automaticamente por agentes no cluster.
- **Rancher Fleet**: motor GitOps nativo do Rancher capaz de gerenciar implantações declarativas em um ou milhares de clusters Kubernetes.
- **Helm Chart**: pacote versionado de templates Kubernetes que padroniza instalação e atualização de aplicações complexas (como o próprio Rancher).

## Conexões

- [[Kubernetes]] — orquestrador gerenciado centralmente pelo Rancher.
- [[Configuração de VPS]] — infraestrutura Linux base sobre a qual clusters K3s/RKE2 são construídos.
- [[Docker e Docker Compose]] — gera as imagens versionadas publicadas no Container Registry para o cluster.
- [[Disponibilidade]] — clusters multi-nó, *rolling updates* e promoção controlada protegem a continuidade do serviço.
- [[Confiabilidade]] — GitOps com Fleet elimina *configuration drift* e torna *rollbacks* auditáveis e reproduzíveis.
- [[Confidencialidade]] — RBAC centralizado, SSO e ausência de `kubeconfig` admin exposto no CI.
- [[TDD]] — testes automatizados executados no pipeline de CI antes da geração da imagem implantada pelo Fleet.

## Referências

- **SUSE Rancher.** *Rancher Manager Official Documentation* — https://ranchermanager.docs.rancher.com/
- **SUSE Rancher.** *Fleet — GitOps at Scale Documentation* — https://fleet.rancher.io/
- **RKE2 / K3s.** *Kubernetes Distributions Documentation* — https://docs.rke2.io/
- **CNCF.** *OpenGitOps Principles* — https://opengitops.dev/
