---
title: "Configuração de VPS"
aliases:
  - "VPS Linux"
  - "Hardening de Servidor"
  - "Servidor Linux em Produção"
  - "Nginx Reverse Proxy e systemd"
tags:
  - vps
  - linux
  - nginx
  - systemd
  - devops
  - infraestrutura
  - seguranca-da-informacao
  - engenharia-de-software
tipo: conceito
status: em-estudo
criado: 2026-11-27
---

# Configuração de VPS

> [!abstract] Resumo
> Uma **VPS (*Virtual Private Server*)** é um servidor Linux virtualizado que provê a infraestrutura base (CPU, RAM, disco e rede) para hospedar aplicações em produção. Prepará-la com rigor de Engenharia de Software exige *hardening* de SSH, firewall restritivo (UFW), proteção contra força bruta (Fail2ban), proxy reverso com TLS (Nginx + Certbot), gerenciamento resiliente de processos (`systemd` ou Docker) e rotina testada de backups.

Parte de: [[Infraestrutura e DevOps (MOC)]]

## Objetivos de aprendizagem

Ao estudar este material, você deverá ser capaz de:
- Projetar a arquitetura de rede de uma VPS expondo apenas as portas estritamente necessárias (`22`, `80` e `443`).
- Executar o *hardening* completo em Ubuntu/Debian: usuário não-root, SSH por chave Ed25519, UFW, Fail2ban e atualizações automáticas de segurança.
- Configurar **Nginx** como *Reverse Proxy* com terminação TLS (Let's Encrypt/Certbot) e cabeçalhos de segurança HTTP.
- Gerenciar uma API **Java 21 / Spring Boot** com uma unidade `systemd` isolada, segura e com reinício automático.
- Validar a postura de segurança, renovação de certificados e recuperação de falhas com testes práticos de infraestrutura.

## Conceito e Funcionamento

### Arquitetura em camadas de uma VPS em produção

Uma aplicação Java nunca deve ficar exposta diretamente na porta `80`/`443` rodando como `root`. Em produção, a VPS divide responsabilidades em camadas defensivas (*Defense in Depth*):

```mermaid
flowchart LR
    INT["Internet (HTTPS :443 / HTTP :80)"] --> UFW["Firewall UFW (Permite 22, 80, 443)"]
    UFW --> NG["Nginx (Reverse Proxy + TLS + Rate Limit)"]
    NG -->|"/api/*"| API["Spring Boot (127.0.0.1:8080 via systemd)"]
    NG -->|"/*"| SPA["Frontend Angular (Arquivos estáticos)"]
    API -->|"Rede local"| DB["PostgreSQL (127.0.0.1:5432 - Isolado)"]
```

### Fluxo passo a passo de provisionamento e *hardening*

1. **Atualização e usuário operacional**: atualizar pacotes do sistema operacional, criar um usuário dedicado com privilégios `sudo` (ex.: `deploy`) e copiar sua chave SSH pública **Ed25519**.
2. **Hardening de SSH (`/etc/ssh/sshd_config`)**: desabilitar login direto como `root` (`PermitRootLogin no`) e autenticação por senha (`PasswordAuthentication no`).
3. **Firewall de borda (`UFW`)**: definir política padrão `deny incoming` e liberar exclusivamente `OpenSSH` (ou porta customizada/VPN), `80` (redirecionamento e desafio ACME) e `443` (HTTPS).
4. **Mitigação de força bruta e patches**: ativar **Fail2ban** para banir IPs reincidentes e habilitar `unattended-upgrades` para correções críticas de segurança do kernel/OpenSSL.
5. **Proxy Reverso + TLS**: configurar **Nginx** para terminar HTTPS (via **Certbot** / Let's Encrypt com renovação automática), comprimir respostas (`gzip`), aplicar *rate limiting* e repassar o tráfego interno para `127.0.0.1:8080`.
6. **Supervisão de processo**: executar a API como usuário sem privilégios (`appuser`) via `systemd` (com `Restart=on-failure` e logs no `journald`) ou via [[Docker e Docker Compose]].

### Tabela comparativa: Estratégias de execução em VPS

| Estratégia | Complexidade | Isolamento | Custo de RAM base | Caso de uso ideal |
| :--- | :--- | :--- | :--- | :--- |
| **`systemd` + JAR + Nginx** | Baixa | Processo + *sandboxing* `systemd` | Muito baixo (~250 MB) | API única, VPS pequena (1–2 GB RAM), máximo controle |
| **[[Docker e Docker Compose]]** | Baixa / Média | Containers (namespaces + cgroups) | Baixo (~400 MB) | Múltiplos serviços (API + DB + Redis) com deploy reprodutível |
| **[[Kubernetes]] (K3s) + [[Rancher]]** | Alta | Cluster multi-nó + *self-healing* | Médio/Alto (4+ GB RAM) | Alta disponibilidade em múltiplas VPSs e times maiores |

> [!warning] Visão de Mentor — Nunca feche seu terminal SSH atual após alterar o `sshd_config`!
> Antes de encerrar a sessão original depois de aplicar `PasswordAuthentication no` e `PermitRootLogin no`, valide a sintaxe com `sudo sshd -t`, reinicie o serviço e abra um **segundo terminal** testando `ssh deploy@<ip>`. Um erro de permissão em `~/.ssh/authorized_keys` pode trancar você permanentemente fora da VPS.

> [!important] Portas de banco de dados nunca vão para a internet pública
> Mantenha PostgreSQL (`5432`), MySQL (`3306`), Redis (`6379`) e endpoints internos do Spring Boot Actuator escutando exclusivamente em `127.0.0.1` (ou rede privada/VPN). Para manutenção remota, use um túnel SSH (`ssh -L 5432:127.0.0.1:5432 deploy@servidor`).

## Exemplo prático na Engenharia de Software

### 1. Script de *hardening* inicial (Ubuntu 24.04 LTS)

```bash
#!/usr/bin/env bash
set -euo pipefail

# 1. Atualização do SO e pacotes essenciais
sudo apt update && sudo apt upgrade -y
sudo apt install -y ufw fail2ban nginx certbot python3-certbot-nginx unattended-upgrades

# 2. Usuário de deploy e usuário de runtime sem shell para a API
sudo adduser --disabled-password --gecos "" deploy
sudo usermod -aG sudo deploy
sudo useradd --system --no-create-home --shell /usr/sbin/nologin appuser

# 3. Hardening de SSH (garanta antes que a chave pública esteja em /home/deploy/.ssh/authorized_keys)
sudo tee /etc/ssh/sshd_config.d/99-hardening.conf > /dev/null <<'EOF'
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
MaxAuthTries 3
X11Forwarding no
EOF
sudo sshd -t && sudo systemctl reload ssh

# 4. Firewall restritivo (UFW)
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow OpenSSH
sudo ufw allow 'Nginx Full'
sudo ufw --force enable
sudo systemctl enable --now fail2ban
```

### 2. Nginx como Reverse Proxy seguro (`/etc/nginx/sites-available/minha-api`)

```nginx
limit_req_zone $binary_remote_addr zone=api_limit:10m rate=20r/s;

server {
    listen 80;
    server_name api.seudominio.com;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl http2;
    server_name api.seudominio.com;

    # Certificados gerenciados automaticamente por: sudo certbot --nginx -d api.seudominio.com
    ssl_certificate     /etc/letsencrypt/live/api.seudominio.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/api.seudominio.com/privkey.pem;
    ssl_protocols       TLSv1.2 TLSv1.3;

    # Cabeçalhos de segurança HTTP
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-Frame-Options "DENY" always;

    client_max_body_size 10M;

    location / {
        limit_req zone=api_limit burst=40 nodelay;
        proxy_pass http://127.0.0.1:8080;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_connect_timeout 5s;
        proxy_read_timeout 30s;
    }

    # Bloqueia acesso externo ao Spring Actuator (mantenha acesso apenas interno/monitoramento)
    location /actuator {
        deny all;
    }
}
```

### 3. Serviço `systemd` resiliente e com *sandboxing* (`/etc/systemd/system/minha-api.service`)

```ini
[Unit]
Description=Minha API Spring Boot (Java 21)
After=network-online.target postgresql.service
Wants=network-online.target

[Service]
Type=simple
User=appuser
Group=appuser
WorkingDirectory=/opt/minha-api
EnvironmentFile=/etc/minha-api/env
ExecStart=/usr/bin/java -Xms256m -Xmx512m -jar /opt/minha-api/app.jar
Restart=on-failure
RestartSec=5
SuccessExitStatus=143

# Sandboxing de sistema operacional (menor privilégio)
NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=strict
ProtectHome=true
ReadWritePaths=/var/log/minha-api

[Install]
WantedBy=multi-user.target
```

## Segurança, Confiabilidade e Boas Práticas

- **Proteção do arquivo de segredos**: o arquivo `/etc/minha-api/env` deve pertencer a `root:appuser` com permissão `chmod 640`, jamais versionado no Git nem legível por outros usuários do sistema ([[Confidencialidade]]).
- **Backups seguindo a regra 3-2-1 e *Disaster Recovery***: agende `pg_dump` diário criptografado enviado para armazenamento externo (S3/Backblaze — nunca apenas no mesmo disco da VPS!). Defina **RPO** (perda máxima aceitável de dados) e **RTO** (tempo máximo para restaurar o serviço) e teste a restauração periodicamente.
- **Gestão de disco e memória**: configure `SystemMaxUse=500M` no `/etc/systemd/journald.conf` e `logrotate` no Nginx para evitar que logs lotem 100% do disco e travem o PostgreSQL. Configure uma partição/arquivo *swap* moderado e alertas de uso de disco (> 80%).
- **Configuração reproduzível (IaC)**: ao escalar de 1 para várias VPSs, evite configuração manual ("servidor *snowflake*"): automatize o provisionamento com Ansible ou Terraform.

## Testes

- **Validação de sintaxe e portas expostas**:
  - `sudo sshd -t` e `sudo nginx -t` antes de qualquer reload.
  - `sudo ss -tulpn` internamente e `nmap -Pn <ip-da-vps>` de uma máquina externa para comprovar que **apenas** `22`, `80` e `443` respondem.
- **Validação de TLS e renovação automática**: `sudo certbot renew --dry-run` e `curl -Iv https://api.seudominio.com/health` confirmando redirecionamento `301`, TLS 1.3 e presença de `Strict-Transport-Security`.
- **Teste de resiliência do `systemd` e *smoke test***: simule queda abrupta (`sudo kill -9 $(pgrep -f app.jar)`), confirme via `journalctl -u minha-api -n 50` que o `systemd` reiniciou a API em ~5 segundos e valide resposta `200 OK` no endpoint de saúde interno.
- **Simulado de *Disaster Recovery***: restaure o último backup criptografado em uma instância de teste para confirmar integridade real do dump.

## Checklist

- [ ] Login `root` via SSH desativado e autenticação restrita exclusivamente a chaves públicas Ed25519.
- [ ] UFW habilitado com política `deny incoming`, liberando apenas portas essenciais (`22`, `80`, `443`).
- [ ] Fail2ban e `unattended-upgrades` ativos e monitorados.
- [ ] Nginx configurado com TLS (Certbot), cabeçalhos de segurança, *rate limiting* e bloqueio externo de `/actuator`.
- [ ] Banco de dados vinculado apenas a `127.0.0.1` ou rede privada (invisível na internet pública).
- [ ] Aplicação executando como usuário não-root via `systemd` (`Restart=on-failure`) ou container isolado.
- [ ] Backups automáticos enviados para armazenamento *off-site* com teste periódico de restauração.

## Glossário

- **Hardening**: conjunto de práticas que reduzem a superfície de ataque de um sistema operacional removendo serviços desnecessários e restringindo acessos.
- **Reverse Proxy**: servidor intermediário (como o Nginx) que recebe requisições dos clientes, termina TLS e encaminha o tráfego para backends internos.
- **UFW (*Uncomplicated Firewall*)**: interface simplificada sobre o `iptables`/`nftables` do Linux para gerenciar regras de filtragem de pacotes.
- **Fail2ban**: daemon que monitora logs de autenticação e cria regras temporárias de firewall bloqueando IPs suspeitos de força bruta.
- **RPO / RTO**: *Recovery Point Objective* (volume máximo tolerável de perda de dados) e *Recovery Time Objective* (tempo máximo para restabelecer operação).

## Conexões

- [[Confidencialidade]] — autenticação por chave criptográfica, TLS 1.3 e permissão `640` em arquivos de ambiente.
- [[Disponibilidade]] — firewall, *rate limiting*, reinício automático do `systemd` e backups *off-site*.
- [[Confiabilidade]] — *sandboxing* de processos, rotação de logs e simulados de *Disaster Recovery*.
- [[Webhook]] — depende de domínio HTTPS válido na VPS para receber callbacks com segurança.
- [[Docker e Docker Compose]] — alternativa padronizada ao `systemd` para empacotar e executar múltiplos serviços na VPS.
- [[Kubernetes]] e [[Rancher]] — orquestração de clusters construídos sobre uma ou múltiplas VPSs Linux.

## Referências

- **Ubuntu.** *Ubuntu Server Security & Firewall (UFW)* — https://ubuntu.com/server/docs/security-introduction
- **Nginx.** *Reverse Proxy & HTTPS Configuration Guide* — https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/
- **EFF / Let's Encrypt.** *Certbot Instructions* — https://certbot.eff.org/
- **Freedesktop.** *systemd.exec & Sandboxing Manual* — https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html
