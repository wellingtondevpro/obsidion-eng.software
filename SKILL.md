---
name: obsidian-eng-software
description: >-
  Use this skill when creating, organizing, connecting, or reviewing notes,
  concepts, and Maps of Content (MOCs) in the Engenharia de Software Obsidian
  vault. Ensures consistent folder placement, YAML frontmatter, templates,
  wikilinks, and MOC updates.
---

# Obsidian — Engenharia de Software

Skill para criar, estruturar e conectar notas no vault de **Engenharia de Software** seguindo uma arquitetura **horizontal (em rede)**, baseada em Zettelkasten/MOC, otimizada para **consulta, navegação e estudos**.

## Filosofia Horizontal (Graph-First)

Diferente de ferramentas hierárquicas (como o Notion), este vault prioriza **conexões horizontais** em vez de árvores profundas de pastas:

- **Proibido criar subpastas profundas**: mantenha `02 - Conceitos/` totalmente plano (todas as notas atômicas no mesmo nível).
- **Pertencimento múltiplo via links**: se um conceito é transversal (ex.: *JWT* pertence a *Segurança* e *APIs*), ele fica em um único arquivo em `02 - Conceitos/` e é referenciado em múltiplos MOCs.
- **Organização para consulta e navegação**: a descoberta de conteúdo deve acontecer por `[[Wikilinks]]`, `tags`, propriedades YAML (`tipo`, `status`) e MOCs — nunca dependendo de navegação por diretórios.

## Estrutura de Pastas do Vault

- `00 - Inbox/` — notas rápidas, rascunhos e ideias ainda não processadas.
- `01 - MOCs/` — Mapas de Conteúdo (`<Tema> (MOC).md`) que agrupam e conectam notas de um assunto.
- `02 - Conceitos/` — todas as notas atômicas de conceitos (`<Nome do Conceito>.md`), **sem subpastas**.
- `03 - Projetos/` — anotações práticas ligadas a projetos específicos, labs e estudos de caso.
- `98 - Anexos/` — imagens, PDFs e outros arquivos anexos.
- `99 - Templates/` — modelos reutilizáveis (ex.: `Conceito.md`).

## Como criar uma nota de Conceito

1. Leia [99 - Templates/Conceito.md](99%20-%20Templates/Conceito.md) para manter o padrão atual.
2. Crie o arquivo diretamente em `02 - Conceitos/<Nome do Conceito>.md` (sem subpastas), usando título claro e em português (Title Case).
3. Preencha o frontmatter YAML:
   - `tags:` em `kebab-case`, sem acentos (ex.: `seguranca-da-informacao`, `arquitetura-de-software`).
   - `tipo: conceito`
   - `status:` estado do estudo (`rascunho` | `em-estudo` | `consolidado`) para facilitar consultas e revisões.
   - `criado: YYYY-MM-DD` (data atual).
4. Estruture o corpo da nota:
   - Título H1 igual ao nome da nota.
   - Resumo direto do conceito em 2 ou 3 frases.
   - Link de pertencimento logo após o resumo: `Parte de: [[<Tema> (MOC)]]`.
   - Seções objetivas com foco prático na **Engenharia de Software** (ex.: funcionamento, pontos-chave, exemplo prático, callouts do Obsidian como `> [!info]` ou `> [!warning]` quando útil).
   - Seção `## Conexões` ligando a outros conceitos via `[[Wikilink]]`.

## Como criar ou atualizar um MOC

1. Crie ou edite em `01 - MOCs/<Tema> (MOC).md`.
2. Use o frontmatter:
   - `tags:` incluindo o tema e `moc`.
   - `tipo: mapa-de-conteudo`
3. Inclua:
   - Resumo introdutório do tema.
   - Lista `## Notas conectadas` com `[[Wikilink]]` e uma breve descrição de cada nota ligada.
   - Diagrama `mermaid` (`graph TD`) opcional quando ajudar a visualizar relações entre conceitos.
4. Sempre que criar uma nova nota em `02 - Conceitos/`, adicione a referência dela no MOC correspondente em `01 - MOCs/`.

## Validação antes de concluir

- Verifique se o frontmatter YAML está válido e com `tipo` correto (`conceito` ou `mapa-de-conteudo`).
- Confirme que `Parte de: [[...]]` aponta para um MOC existente (ou recém-criado).
- Confirme que os `[[Wikilinks]]` usam o nome exato dos arquivos (sem a extensão `.md`).
- Mantenha o conteúdo em português, conciso e com exemplos aplicáveis à Engenharia de Software.
- Quando incluir exemplos de código, utilize **Java** como linguagem padrão (a menos que o tema exija outra linguagem específica).
