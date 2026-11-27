---
title: "Infraestrutura e DevOps (MOC)"
tags:
  - infraestrutura
  - devops
  - linux
  - containers
  - kubernetes
  - engenharia-de-software
  - moc
tipo: mapa-de-conteudo
---

# Infraestrutura e DevOps

A área de **Infraestrutura e DevOps** reúne práticas para provisionar, proteger, empacotar, orquestrar e operar aplicações em produção com segurança e alta [[Disponibilidade]]. Abrange desde o *hardening* na [[Configuração de VPS]] até containerização com [[Docker e Docker Compose]], orquestração em [[Kubernetes]] e gestão multi-cluster com [[Rancher]].

> [!info] Pilares práticos (do servidor nu à orquestração)
> - [[Configuração de VPS]] — **Infraestrutura / Servidor**: *hardening* Linux, SSH por chave, firewall (UFW), Fail2ban, Nginx (reverse proxy + TLS) e `systemd`.
> - [[Docker e Docker Compose]] — **Containerização**: empacotamento imutável (`Dockerfile` *multi-stage* não-root) e composição multi-serviço (`compose.yaml`).
> - [[Kubernetes]] — **Orquestração distribuída**: *Control Plane*, *Pods*, *Deployments*, *Services*, *Ingress*, *Probes*, *self-healing* e K3s.
> - [[Rancher]] — **Gestão de Clusters e CD**: administração centralizada de clusters Kubernetes sobre VPS/cloud e entrega contínua via Fleet/GitOps.

## Visão visual das conexões

```mermaid
graph TD
    INFRA["Infraestrutura e DevOps"] --> VPS["Configuração de VPS (Infra/Servidor)"]
    INFRA --> DOC["Docker e Docker Compose"]
    INFRA --> K8S["Kubernetes (Orquestração)"]
    INFRA --> RAN["Rancher (Gestão K8s + GitOps)"]
    DOC -->|"Gera imagens para"| K8S
    K8S -->|"Executa sobre"| VPS
    RAN -->|"Gerencia e implanta em"| K8S
    VPS -->|"Hardening, SSH e TLS"| CONF["Confidencialidade"]
    K8S -->|"Rolling updates e self-healing"| DISP["Disponibilidade"]
    K8S -->|"Probes e resiliência"| RELI["Confiabilidade"]
    VPS -->|"Expõe HTTPS para"| WH["Webhook"]
    DOC -->|"Empacota APIs"| SB["Spring Boot (MOC)"]
```

## Trilha de estudo sugerida

1. Domine os fundamentos de servidor Linux, proxy reverso e TLS em [[Configuração de VPS]].
2. Empacote aplicações de forma reprodutível em [[Docker e Docker Compose]].
3. Evolua para escala, *rolling updates* e recuperação automática em [[Kubernetes]].
4. Centralize governança, RBAC e GitOps em múltiplos ambientes com [[Rancher]].

## Notas conectadas

- [[Configuração de VPS]] — guia prático de *hardening* Linux, SSH por chaves, UFW, Nginx com HTTPS e serviços `systemd`.
- [[Docker e Docker Compose]] — camadas de imagem, *multi-stage build* para Java 21, volumes, redes e `compose.yaml` com *healthchecks*.
- [[Kubernetes]] — arquitetura (*Control Plane* / *Worker Nodes*), *Pods*, *Deployments*, *Services*, *Ingress*, *Liveness/Readiness Probes* e K3s.
- [[Rancher]] — gestão centralizada de clusters Kubernetes, RBAC, Fleet/GitOps e separação de papéis entre VPS, Rancher e CI/CD.
- [[Confidencialidade]] — chaves SSH, TLS/HTTPS, gestão de segredos e isolamento de rede.
- [[Disponibilidade]] — redundância, *rolling updates*, reinício automático, monitoramento e backups.
- [[Confiabilidade]] — *health checks*, *graceful shutdown* e ambientes imutáveis que evitam deriva de configuração.
- [[Webhook]] — exige endpoint HTTPS público e confiável para receber eventos externos.
- [[Workers Assíncronos]] — escalonamento independente de *workers* em containers e *Deployments* dedicados.
