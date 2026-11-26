---
tags:
  - seguranca-da-informacao
  - engenharia-de-software
  - moc
tipo: mapa-de-conteudo
---

# Segurança da Informação

A **Segurança da Informação** protege dados e sistemas contra acesso não autorizado, alteração indevida e indisponibilidade. Na prática, ela se apoia na **Tríade CID** (em inglês, *CIA Triad*) e conversa diretamente com atributos de qualidade da Engenharia de Software, como a [[Confiabilidade]].

> [!info] Os três pilares clássicos (Tríade CID)
> - [[Confidencialidade]] — garantir que apenas quem tem autorização acesse a informação.
> - [[Integridade]] — garantir que a informação não seja alterada ou corrompida sem autorização.
> - [[Disponibilidade]] — garantir que sistemas e dados estejam acessíveis quando necessários.

## Visão visual das conexões

```mermaid
graph TD
    SI["Segurança da Informação"] --> C["Confidencialidade (Sigilo)"]
    SI --> I["Integridade (Exatidão)"]
    SI --> D["Disponibilidade (Acesso)"]
    D --> R["Confiabilidade (Reliability)"]
    I --> R
```

## Notas conectadas

- [[Disponibilidade]] — continuidade do serviço, redundância, backups e proteção contra DDoS.
- [[Integridade]] — hashes, assinaturas digitais, controle de alterações e consistência.
- [[Confidencialidade]] — criptografia, autenticação, controle de acesso (RBAC) e proteção contra vazamentos.
- [[Confiabilidade]] — diferença entre *Confidencialidade* (sigilo) e *Confiabilidade* (*reliability* na Engenharia de Software).

> [!tip] Como ver isso conectado no Obsidian
> Pressione `Ctrl + G` para abrir a **Visualização em Grafo** e veja este mapa conectado às notas individuais. No painel lateral direito, abra **Backlinks** para ver quem aponta para cada nota.
