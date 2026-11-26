---
tags:
  - seguranca-da-informacao
  - triade-cid
tipo: conceito
---

# Integridade

**Integridade** é a garantia de que os dados e sistemas permaneçam exatos, completos e livres de alterações não autorizadas ou acidentais durante armazenamento, processamento e trânsito.

Parte de: [[Segurança da Informação (MOC)]]

## Principais ameaças
- **Adulteração maliciosa:** modificação de registros, saldos ou código-fonte.
- **Interceptação (*Man-in-the-Middle*):** alteração de pacotes em trânsito.
- **Corrupção acidental:** falhas de escrita, bugs concorrentes ou perda parcial em transferências.

## Mecanismos de proteção na Engenharia de Software
- **Funções de Hash criptográfico (ex.: SHA-256):** detectam qualquer mudança mínima no conteúdo.
- **Assinaturas digitais e HMAC:** garantem autenticidade e integridade da origem.
- **HTTPS / TLS:** protege os dados contra alteração em trânsito.
- **Transações ACID e controle de versão:** evitam estados inconsistentes em bancos e código.

## Conexões com outros pilares
- Sem [[Integridade]], um sistema com alta [[Disponibilidade]] apenas entrega dados errados mais rápido.
- Junto com a [[Disponibilidade]], sustenta a [[Confiabilidade]] percebida pelo usuário.
- Complementa a [[Confidencialidade]]: ocultar dados não basta se alguém puder modificá-los.
