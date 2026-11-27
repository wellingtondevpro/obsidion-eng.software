---
title: "Angular (MOC)"
tags:
  - angular
  - frontend
  - typescript
  - engenharia-de-software
  - moc
tipo: mapa-de-conteudo
---

# Angular

O **Angular** é um framework frontend baseado em TypeScript para construção de aplicações web escaláveis, tipadas e componentizadas. Sua arquitetura organiza a interface em [[Componentes no Angular]], conectados por mecanismos reativos de [[Data Binding no Angular]], manipulação declarativa do DOM com [[Diretivas no Angular]] e execução paralela/offline via [[Web Workers e Service Workers no Angular]].

> [!info] Pilares abordados neste mapa
> - [[Componentes no Angular]] — anatomia (`@Component`, Standalone Components), ciclo de vida (`ngOnInit`, `ngOnDestroy`) e comunicação (`@Input`/`@Output`, Signals).
> - [[Data Binding no Angular]] — interpolação, *property*, *attribute*, *class/style*, *event* e *two-way binding*.
> - [[Diretivas no Angular]] — diretivas de atributo, estruturais (`*ngIf`/`*ngFor` e novo *control flow* `@if`/`@for`) e customizadas.
> - [[Web Workers e Service Workers no Angular]] — processamento pesado fora da *main thread* (Web Worker) e cache/PWA/offline (`@angular/service-worker`).

## Visão visual das conexões

```mermaid
graph TD
    ANG["Angular"] --> COMP["Componentes no Angular"]
    ANG --> BIND["Data Binding no Angular"]
    ANG --> DIR["Diretivas no Angular"]
    ANG --> WRK["Web Workers e Service Workers no Angular"]
    COMP -->|"Usa no template"| BIND
    COMP -->|"Controla o DOM"| DIR
    COMP -->|"Descarrega CPU / cacheia API"| WRK
    ANG -->|"Consome APIs via"| HTTP["Protocolo HTTP, URL, Headers e ETag"]
    ANG -->|"Envia Accept-Language"| I18N["Internacionalização (i18n) e LocaleResolver no Spring"]
```

## Trilha de estudo sugerida

1. Inicie por [[Componentes no Angular]] para dominar a anatomia, *Standalone Components* e o ciclo de vida.
2. Siga para [[Data Binding no Angular]] para entender o fluxo de dados unidirecional e bidirecional entre TypeScript e template.
3. Aprofunde em [[Diretivas no Angular]] para manipular estrutura e aparência do DOM com segurança e performance (`track`).
4. Conclua com [[Web Workers e Service Workers no Angular]] e a integração com backend em [[Protocolo HTTP, URL, Headers e ETag]] e [[Internacionalização (i18n) e LocaleResolver no Spring]].

## Notas conectadas

- [[Componentes no Angular]] — blocos de construção, *Standalone Components*, ciclo de vida, *Change Detection* (`OnPush`) e comunicação entre componentes.
- [[Data Binding no Angular]] — comunicação entre classe TypeScript e template HTML (`{{ }}`, `[prop]`, `(event)`, `[(ngModel)]`) e sanitização contra XSS.
- [[Diretivas no Angular]] — diretivas de atributo, estruturais, novo *control flow* (`@if`, `@for`, `@switch`) e diretivas customizadas com `Renderer2`.
- [[Web Workers e Service Workers no Angular]] — concorrência no navegador (*Web Worker*) e cache/offline/PWA (*Service Worker* + `ngsw-config.json`).
- [[Protocolo HTTP, URL, Headers e ETag]] — fundamentos HTTP, cache condicional (`ETag`) e cabeçalhos usados pelo `HttpClient`.
- [[Internacionalização (i18n) e LocaleResolver no Spring]] — integração de idioma via `Accept-Language` entre frontend Angular e backend Spring Boot.
- [[RestController e APIs REST no Spring]] — contratos REST consumidos pela camada de serviços Angular.
