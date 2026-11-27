---
title: "Web Workers e Service Workers no Angular"
aliases:
  - "Web Workers no Angular"
  - "Service Workers no Angular"
  - "Angular PWA"
  - "ngsw-config.json"
  - "SwUpdate"
tags:
  - angular
  - web-workers
  - service-workers
  - pwa
  - frontend
  - typescript
  - performance
  - engenharia-de-software
tipo: conceito
status: em-estudo
criado: 2026-11-27
---

# Web Workers e Service Workers no Angular

> [!abstract] Resumo
> No ecossistema Angular, **Web Workers** executam processamento intensivo de CPU em uma *thread* paralela para não congelar a interface, enquanto **Service Workers** (`@angular/service-worker`) atuam como um *proxy* programável de rede entre a aplicação e o servidor — viabilizando cache inteligente, funcionamento offline (**PWA**) e notificações *push*.

Parte de: [[Angular (MOC)]]

## Objetivos de aprendizagem

Ao estudar este material, você deverá ser capaz de:
- Diferenciar claramente arquitetura, ciclo de vida e finalidade de **Web Workers** (CPU) e **Service Workers** (rede/cache/PWA).
- Criar, integrar e encerrar um Web Worker no Angular (`ng g web-worker`) utilizando *Transferable Objects* quando necessário.
- Configurar `ngsw-config.json` combinando `assetGroups` (`prefetch` vs. `lazy`) e `dataGroups` (`performance` vs. `freshness`).
- Gerenciar atualizações seguras de versão com `SwUpdate` sem deixar usuários presos em caches antigos.
- Aplicar práticas de segurança (HTTPS, isolamento de dados autenticados) e estratégias de teste para ambos os mecanismos.

## Conceito e Funcionamento

### Fundamento teórico: protegendo a *Main Thread* e a rede
O navegador executa JavaScript, *Change Detection*, layout e pintura de pixels em uma única **Main Thread**. Para manter animações a 60 FPS, cada quadro dispõe de ~16,6 ms; tarefas síncronas acima de **50 ms** (*Long Tasks*) congelam cliques, rolagem e digitação. Já em conexões móveis instáveis, depender exclusivamente da rede derruba a [[Disponibilidade]] percebida. Os dois tipos de *Workers* resolvem problemas ortogonais:

```mermaid
flowchart LR
    UI["Main Thread (Angular App + DOM)"] <-- "postMessage / ArrayBuffer" --> WW["Web Worker (Thread de CPU)"]
    UI <-- "Requisições HTTP / fetch" --> SW["Service Worker (ngsw-worker.js)"]
    SW <-- "Leitura / Escrita" --> CACHE["Cache Storage (Browser)"]
    SW <-- "Rede (HTTPS)" --> API["API Backend (Spring Boot)"]
```

### Web Worker vs. Service Worker

| Aspecto | Web Worker | Service Worker (`@angular/service-worker`) |
| :--- | :--- | :--- |
| **Problema resolvido** | Tarefas pesadas de **CPU** travando a UI | Latência de **rede**, modo offline (**PWA**) e atualizações |
| **Acesso ao DOM** | Não | Não |
| **Ciclo de vida** | Ligado à aba/componente que o criou | Independente da aba (gerenciado pelo navegador) |
| **Comunicação** | `postMessage` / `onmessage` (*Structured Clone* ou *Transferable*) | Intercepta eventos `fetch`, `push` e ciclo `SwUpdate` |
| **Exige HTTPS?** | Não (mesma origem) | **Sim** (em produção; `localhost` permitido em dev) |
| **Comando Angular CLI** | `ng generate web-worker app` | `ng add @angular/pwa` |
| **Casos de uso típicos** | *Parsing* de CSV/JSON grande, criptografia, gráficos, PDF | Cache de bundles, APIs offline, *Web Push* (`SwPush`) |

### Estratégias do `ngsw-config.json` (Angular Service Worker)
O Angular abstrai a complexidade do Service Worker nativo via arquivo declarativo `ngsw-config.json`:
- **`assetGroups`** (arquivos estáticos do build: HTML, JS, CSS, imagens):
  - `installMode: "prefetch"`: baixa imediatamente em segundo plano para garantir abertura instantânea offline.
  - `installMode: "lazy"`: armazena em cache apenas quando o recurso é solicitado pela primeira vez (ideal para imagens pesadas).
- **`dataGroups`** (respostas dinâmicas de APIs REST):
  - `strategy: "performance"` (**Cache-First**): responde instantaneamente do cache até expirar `maxAge` — ideal para tabelas de domínio que mudam pouco (ex.: estados, categorias).
  - `strategy: "freshness"` (**Network-First**): consulta a rede primeiro e só recorre ao cache se a rede falhar ou ultrapassar `timeout` — ideal para dados que precisam estar atualizados.

> [!important] Regra dos 50 ms e zero acesso ao DOM
> Nem Web Workers nem Service Workers acessam `window` ou `document`. No Web Worker, para grandes buffers binários (`ArrayBuffer`), passe-os como **Transferable Objects** (`postMessage(buffer, [buffer])`) para transferir a posse de memória em $O(1)$ sem duplicar dados.

> [!warning] Visão de Mentor — Cache cego de APIs autenticadas é falha grave de segurança
> Nunca inclua endpoints com dados privados/financeiros em `dataGroups` sem avaliar risco de [[Confidencialidade]]. Em computadores compartilhados, respostas armazenadas no `Cache Storage` podem permanecer acessíveis após o *logout* se o cache não for invalidado adequadamente.

## Exemplo prático na Engenharia de Software

### 1. Web Worker para processamento pesado em Standalone Component

```typescript
// csv-parser.worker.ts
/// <reference lib="webworker" />

export function somarValoresCsv(conteudo: string): number {
  return conteudo
    .split('\n')
    .slice(1)
    .reduce((acc, linha) => {
      const valor = Number(linha.split(',')[2]);
      return acc + (Number.isFinite(valor) ? valor : 0);
    }, 0);
}

addEventListener('message', ({ data }: MessageEvent<ArrayBuffer>) => {
  const texto = new TextDecoder().decode(data);
  const total = somarValoresCsv(texto);
  postMessage({ total });
});
```

```typescript
// relatorio-importacao.component.ts
import { ChangeDetectionStrategy, Component, OnDestroy, signal } from '@angular/core';

@Component({
  selector: 'app-relatorio-importacao',
  standalone: true,
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <button type="button" [disabled]="processando()" (click)="processarArquivo()">
      {{ processando() ? 'Calculando em background...' : 'Processar CSV' }}
    </button>
    @if (total() !== null) {
      <p>Total apurado: {{ total() }}</p>
    }
  `,
})
export class RelatorioImportacaoComponent implements OnDestroy {
  private worker?: Worker;
  readonly processando = signal(false);
  readonly total = signal<number | null>(null);

  processarArquivo(): void {
    if (typeof Worker === 'undefined') {
      return; // Fallback síncrono se o navegador não suportar Workers
    }
    this.worker?.terminate();
    this.processando.set(true);

    this.worker = new Worker(new URL('./csv-parser.worker', import.meta.url), { type: 'module' });
    this.worker.onmessage = ({ data }: MessageEvent<{ total: number }>) => {
      this.total.set(data.total);
      this.processando.set(false);
    };
    this.worker.onerror = () => this.processando.set(false);

    const buffer = new TextEncoder().encode('id,item,valor\n1,Livro,120.50\n2,Curso,279.50').buffer;
    this.worker.postMessage(buffer, [buffer]); // Transferable Object (cópia zero)
  }

  ngOnDestroy(): void {
    this.worker?.terminate();
  }
}
```

### 2. Service Worker: `ngsw-config.json` e atualização segura via `SwUpdate`

```json
{
  "$schema": "./node_modules/@angular/service-worker/config/schema.json",
  "index": "/index.html",
  "assetGroups": [
    {
      "name": "app-shell",
      "installMode": "prefetch",
      "resources": {
        "files": ["/favicon.ico", "/index.html", "/*.css", "/*.js"]
      }
    }
  ],
  "dataGroups": [
    {
      "name": "api-catalogo-fresco",
      "urls": ["/api/produtos/**"],
      "cacheConfig": {
        "strategy": "freshness",
        "maxSize": 100,
        "maxAge": "1h",
        "timeout": "3s"
      }
    },
    {
      "name": "api-dominios-estaticos",
      "urls": ["/api/estados", "/api/categorias"],
      "cacheConfig": {
        "strategy": "performance",
        "maxSize": 50,
        "maxAge": "1d"
      }
    }
  ]
}
```

```typescript
// atualizacao-app.service.ts
import { Injectable, inject } from '@angular/core';
import { SwUpdate, VersionReadyEvent } from '@angular/service-worker';
import { filter } from 'rxjs';

@Injectable({ providedIn: 'root' })
export class AtualizacaoAppService {
  private readonly swUpdate = inject(SwUpdate);

  monitorarAtualizacoes(): void {
    if (!this.swUpdate.isEnabled) return;

    this.swUpdate.versionUpdates
      .pipe(filter((evt): evt is VersionReadyEvent => evt.type === 'VERSION_READY'))
      .subscribe(() => {
        if (confirm('Nova versão disponível. Deseja atualizar agora?')) {
          document.location.reload();
        }
      });
  }
}
```

## Segurança, Confiabilidade e Boas Práticas

- **HTTPS obrigatório em produção**: Service Workers interceptam todo o tráfego da origem; por isso, os navegadores exigem TLS válido (configurado em proxy reverso como Nginx — veja [[Configuração de VPS]]) para impedir sequestro permanente de cache por ataques *Man-in-the-Middle*.
- **Controle de versões e *Safety Worker***: sem `SwUpdate`, usuários podem permanecer dias usando um bundle antigo incompatível com a nova API. Caso um Service Worker defeituoso seja publicado, o Angular disponibiliza o `safety-worker.js` como *kill switch* para desregistrar automaticamente o SW nos clientes.
- **Vazamento de threads e memória em Web Workers**: sempre chame `worker.terminate()` no `ngOnDestroy()` ou reutilize um único Worker gerenciado por um serviço `providedIn: 'root'`, evitando abrir dezenas de *threads* paralelas a cada clique.
- **Cabeçalhos HTTP de `ngsw.json`**: configure o servidor web para servir `ngsw.json` e `ngsw-worker.js` com `Cache-Control: no-cache`, garantindo que o navegador detecte novas versões do build imediatamente ([[Protocolo HTTP, URL, Headers e ETag]]).
- **Trade-off de serialização**: mover tarefas muito pequenas (< 5 ms) para Web Worker pode piorar o desempenho devido ao custo de criação da *thread* e serialização via *Structured Clone*.

## Testes

- **Testes unitários da lógica do Web Worker**: extraia o algoritmo puro (como `somarValoresCsv`) para funções TypeScript exportadas e teste diretamente com Jasmine/Jest sem precisar instanciar um Worker real; no teste do componente via `TestBed`, injete/mocke a fábrica de Worker e valide estados de carregamento e `terminate()` no `fixture.destroy()`.
- **Testes do Service Worker**: o comando `ng serve` **desativa** o Service Worker por padrão. Para validar cache e modo offline:
  1. Execute `ng build` (produção).
  2. Sirva a pasta `dist/<app>/browser` com um servidor HTTP estático (`npx http-server -p 8080 -c-1 dist/<app>/browser`).
  3. Valide no Chrome DevTools (*Application → Service Workers / Cache Storage*), ative o modo *Offline* e verifique o comportamento das estratégias `freshness` e `performance`.
- **Teste unitário de `SwUpdate`**: em `TestBed`, forneça um mock de `SwUpdate` com um `Subject` em `versionUpdates` emitindo `VERSION_READY` para validar a reação da UI.

## Checklist

- [ ] Tarefas de CPU acima de 50 ms isoladas em Web Worker com fallback seguro (`typeof Worker`).
- [ ] `worker.terminate()` invocado no `ngOnDestroy()` (ou ciclo centralizado em serviço singleton).
- [ ] *Transferable Objects* utilizados ao enviar grandes `ArrayBuffer` para evitar cópia pesada.
- [ ] Service Worker servido exclusivamente via HTTPS em produção com `ngsw.json` sem cache agressivo.
- [ ] Estratégias `performance` (estáticos) e `freshness` (dinâmicos) configuradas corretamente no `ngsw-config.json`.
- [ ] Endpoints com dados sensíveis/autenticados excluídos de cache persistente inseguro.
- [ ] `SwUpdate` monitorando `VERSION_READY` e `VERSION_INSTALLATION_FAILED` para evitar versões travadas.

## Glossário

- **Main Thread**: *thread* principal do navegador responsável por executar JavaScript da UI, *Change Detection*, layout e renderização de quadros.
- **Transferable Objects**: objetos (como `ArrayBuffer`) cuja posse de memória é transferida diretamente para o Web Worker sem cópia, com custo constante.
- **`ngsw-config.json`**: arquivo declarativo que define grupos de assets, endpoints de API e políticas de cache do Service Worker do Angular.
- **Freshness vs. Performance**: estratégias de cache de dados — *network-first* (prioriza dado atual com fallback offline) versus *cache-first* (prioriza resposta instantânea).
- **`SwUpdate`**: serviço injetável do `@angular/service-worker` que notifica a aplicação sobre novas versões prontas ou falhas de ativação do Service Worker.

## Conexões

- [[Workers Assíncronos]] — contraparte arquitetural no backend (filas e `@Async`) para tirar trabalho pesado do caminho crítico de resposta.
- [[Componentes no Angular]] — gerenciam a inicialização e o encerramento seguro (`ngOnDestroy`) de Web Workers.
- [[Disponibilidade]] — Service Workers elevam a disponibilidade percebida permitindo operação em redes instáveis ou modo offline.
- [[Confidencialidade]] — exige critério rigoroso para nunca cachear dados privados em dispositivos compartilhados.
- [[Protocolo HTTP, URL, Headers e ETag]] — cabeçalhos `Cache-Control` e `ETag` interagem diretamente com a atualização do `ngsw.json` e do cache.
- [[Configuração de VPS]] — servidor Nginx com TLS/HTTPS necessário para habilitar Service Workers em produção.

## Referências

- **Angular.** *Background processing using Web Workers* — https://angular.dev/ecosystem/web-workers
- **Angular.** *Angular Service Worker Introduction* — https://angular.dev/ecosystem/service-workers
- **Angular.** *Service Worker Configuration (`ngsw-config.json`)* — https://angular.dev/ecosystem/service-workers/config
- **MDN Web Docs.** *Using Web Workers & Service Worker API* — https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API
