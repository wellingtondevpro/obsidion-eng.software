---
tags:
  - seguranca-da-informacao
  - triade-cid
tipo: conceito
---

# Confidencialidade

**Confidencialidade** é o princípio que garante que a informação seja acessada **apenas por pessoas, processos ou sistemas autorizados**.

Parte de: [[Segurança da Informação (MOC)]]

> [!warning] Confidencialidade vs. Confiabilidade
> No dia a dia, é muito comum confundir **Confidencialidade** (sigilo) com **[[Confiabilidade]]** (o sistema funcionar como esperado sem falhar). Em Segurança da Informação, o terceiro pilar da Tríade CID é a **Confidencialidade**.

## Principais ameaças
- **Vazamento de dados:** exposição de credenciais, chaves de API ou dados pessoais (LGPD).
- **Engenharia social e phishing:** roubo de acesso por engano ao usuário.
- **Escuta de rede (*Sniffing*):** captura de tráfego sem criptografia.

## Mecanismos de proteção na Engenharia de Software
- **Criptografia em trânsito (TLS) e em repouso (AES-256).**
- **Autenticação forte (MFA) e autorização (RBAC / ABAC)** com princípio do menor privilégio.
- **Gestão de segredos:** nunca versionar senhas ou tokens no Git.

## Conexões com outros pilares
- Depende da [[Integridade]] das políticas de acesso (se um invasor altera permissões, quebra o sigilo).
- Precisa de equilíbrio com a [[Disponibilidade]]: controles rígidos demais não podem impedir o acesso legítimo.
