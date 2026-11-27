---
title: "Componentes no Angular"
aliases:
  - "Angular Components"
  - "@Component"
  - "Standalone Components"
  - "Lifecycle Hooks Angular"
  - "Smart e Dumb Components"
tags:
  - angular
  - componentes
  - frontend
  - typescript
  - signals
  - engenharia-de-software
tipo: conceito
status: em-estudo
criado: 2026-11-27
---

# Componentes no Angular

> [!abstract] Resumo
> **Componentes no Angular** são as unidades fundamentais de construção de interfaces web. Cada componente encapsula lógica TypeScript (`.ts`), template HTML (`.html`), estilos isolados (`.scss`/`.css`) e testes (`.spec.ts`), organizando a aplicação em uma árvore reativa de visualização com ciclo de vida bem definido.

Parte de: [[Angular (MOC)]]

## Objetivos de aprendizagem

Ao estudar este material, você deverá ser capaz de:
- Explicar a anatomia de um `@Component` (*Standalone Components*, encapsulamento de estilos e metadados).
- Dominar a sequência de *lifecycle hooks* e o impacto de `ChangeDetectionStrategy.OnPush`.
- Implementar comunicação Pai ↔ Filho usando **Signals** (`input()`, `output()`) e reconhecer a sintaxe clássica (`@Input()`, `@Output()`).
- Estruturar interfaces separando **Smart Components** (containers) de **Dumb Components** (apresentacionais).
- Prevenir *memory leaks*, evitar antipadrões de DOM e escrever testes de componente com `TestBed`.

## Conceito e Funcionamento

### Anatomia de um `@Component` moderno
Gerado via CLI com `ng generate component nome` (`ng g c`), um componente moderno no Angular é **Standalone por padrão** (dispensa `NgModule`), declarando diretamente suas dependências no array `imports`:
- **`selector`**: tag HTML personalizada que instancia o componente (ex.: `app-pedido-card`).
- **`template` / `templateUrl`**: marcação declarativa com [[Data Binding no Angular]] e [[Diretivas no Angular]].
- **`styleUrl` / `styles`**: estilos escopados por padrão via `ViewEncapsulation.Emulated` (o Angular injeta atributos únicos no CSS para evitar colisão entre componentes).
- **`changeDetection`**: `Default` (verifica toda a subárvore) ou `OnPush` (verifica apenas quando entradas mudam, eventos ocorrem no componente ou Signals/Observables emitem — recomendado para produção).

### Ciclo de vida (*Lifecycle Hooks*)

```mermaid
flowchart TD
    C["1. constructor (Injeção via inject)"] --> CH["2. ngOnChanges (Mudança de @Input)"]
    CH --> IN["3. ngOnInit (Inicialização única)"]
    IN --> DC["4. ngDoCheck (Detecção customizada)"]
    DC --> ACI["5. ngAfterContentInit (ng-content projetado)"]
    ACI --> AVI["6. ngAfterViewInit (View e viewChild prontos)"]
    AVI --> UPD["7. Atualizações via Signals / Change Detection"]
    UPD --> DES["8. ngOnDestroy (Limpeza de recursos e DestroyRef)"]
```

1. **`constructor` / `inject()`**: instanciação da classe e injeção de dependências (evite chamadas HTTP aqui).
2. **`ngOnChanges()`**: executa antes do `ngOnInit` e sempre que um `@Input()` recebe nova referência (com `input()` Signal, prefira `computed()` ou `effect()`).
3. **`ngOnInit()`**: executa uma única vez após a primeira resolução de entradas — ideal para disparar carregamentos iniciais.
4. **`ngAfterViewInit()`**: executa quando o DOM do próprio componente e suas referências (`viewChild()`) já estão prontos.
5. **`ngOnDestroy()`**: executa imediatamente antes da remoção do componente do DOM — ponto crítico para encerrar *subscriptions*, *timers* e Web Workers.

### API Clássica vs. API Moderna de Componentes

| Aspecto | Abordagem Clássica (Legado) | Abordagem Moderna (Angular 17+) | Benefício Prático |
| :--- | :--- | :--- | :--- |
| **Empacotamento** | Declarado em `NgModule` | **Standalone Component** (`imports: [...]`) | Menos boilerplate e *lazy loading* direto por rota |
| **Entradas (Pai → Filho)** | `@Input() titulo!: string` | `titulo = input.required<string>()` | Reatividade granular via Signals e segurança de tipos |
| **Saídas (Filho → Pai)** | `@Output() salvar = new EventEmitter()` | `salvar = output<number>()` | API mais enxuta sem acoplamento ao `EventEmitter` do RxJS |
| **Injeção de Dependência** | Parâmetros no `constructor` | Função `inject(MeuService)` | Facilita herança, composição e funções utilitárias |
| **Detecção de Mudanças** | `ChangeDetectionStrategy.Default` | `OnPush` + Signals (`computed`) | Menos ciclos de verificação e melhor FPS |

### Smart Components vs. Dumb Components
- **Smart (Container)**: conhece serviços, roteamento e estado da aplicação; busca dados e repassa via `input()`.
- **Dumb (Apresentacional)**: recebe tudo por `input()`, emite ações por `output()`, usa `OnPush` e não faz chamadas HTTP — altamente reutilizável e trivial de testar.

> [!important] `OnPush` + Signals como padrão de engenharia
> Adotar `ChangeDetectionStrategy.OnPush` combinado com Signals (`signal()`, `computed()`, `input()`) reduz drasticamente verificações desnecessárias na árvore de componentes e prepara a base de código para aplicações *zoneless* no Angular.

> [!warning] Visão de Mentor — O "God Component"
> Um componente com 800 linhas misturando chamadas `HttpClient`, regras de negócio, manipulação manual do DOM e estado de formulário viola o princípio da responsabilidade única ([[Princípios SOLID]]). Delegue acesso a APIs e regras de domínio para serviços `@Injectable()` e quebre a UI em componentes apresentacionais menores.

## Exemplo prático na Engenharia de Software

Exemplo aplicando **Standalone Components**, **Signals (`input.required`, `output`, `computed`)**, `OnPush` e separação **Smart vs. Dumb**:

### 1. Componente Apresentacional (*Dumb Component*)

```typescript
// pedido-card.component.ts
import { ChangeDetectionStrategy, Component, computed, input, output } from '@angular/core';
import { CurrencyPipe } from '@angular/common';

export interface PedidoResumo {
  id: number;
  cliente: string;
  total: number;
  pago: boolean;
}

@Component({
  selector: 'app-pedido-card',
  standalone: true,
  imports: [CurrencyPipe],
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <article class="card">
      <h3>Pedido #{{ pedido().id }} — {{ pedido().cliente }}</h3>
      <p>Total: {{ pedido().total | currency: 'BRL' }} ({{ statusTexto() }})</p>
      <button type="button" [disabled]="pedido().pago" (click)="aprovar.emit(pedido().id)">
        Aprovar Pagamento
      </button>
    </article>
  `,
})
export class PedidoCardComponent {
  // Em bases legadas, equivalente a @Input({ required: true }) e @Output() EventEmitter
  readonly pedido = input.required<PedidoResumo>();
  readonly aprovar = output<number>();

  readonly statusTexto = computed(() => (this.pedido().pago ? 'Pago' : 'Pendente'));
}
```

### 2. Componente Container (*Smart Component*) com limpeza segura

```typescript
// pedidos-page.component.ts
import { ChangeDetectionStrategy, Component, DestroyRef, OnInit, inject, signal } from '@angular/core';
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';
import { PedidoCardComponent, PedidoResumo } from './pedido-card.component';
import { PedidoService } from './pedido.service';

@Component({
  selector: 'app-pedidos-page',
  standalone: true,
  imports: [PedidoCardComponent],
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    @for (item of pedidos(); track item.id) {
      <app-pedido-card [pedido]="item" (aprovar)="aprovarPedido($event)" />
    }
  `,
})
export class PedidosPageComponent implements OnInit {
  private readonly pedidoService = inject(PedidoService);
  private readonly destroyRef = inject(DestroyRef);

  readonly pedidos = signal<PedidoResumo[]>([]);

  ngOnInit(): void {
    this.pedidoService
      .listar()
      .pipe(takeUntilDestroyed(this.destroyRef))
      .subscribe((lista) => this.pedidos.set(lista));
  }

  aprovarPedido(id: number): void {
    this.pedidoService
      .aprovar(id)
      .pipe(takeUntilDestroyed(this.destroyRef))
      .subscribe(() => {
        this.pedidos.update((atual) =>
          atual.map((p) => (p.id === id ? { ...p, pago: true } : p))
        );
      });
  }
}
```

## Segurança, Confiabilidade e Boas Práticas

- **Prevenção de *Memory Leaks***: toda assinatura RxJS em observables de longa duração (WebSockets, `ActivatedRoute`, `interval`, *subjects*) deve ser encerrada usando `takeUntilDestroyed()`, `toSignal()` ou o pipe `async`. Timers nativos (`setInterval`) e [[Web Workers e Service Workers no Angular|Web Workers]] devem ser finalizados no `ngOnDestroy()` ou via `DestroyRef.onDestroy(...)`.
- **Nunca manipule o DOM diretamente com `document.querySelector` ou `nativeElement.innerHTML`**: além de abrir brechas de **XSS**, isso quebra renderização no servidor (SSR) e viola o encapsulamento do Angular. Use templates declarativos, `viewChild()` e `Renderer2`.
- **Cuidado com `ViewEncapsulation.None`**: desabilitar o encapsulamento faz com que o CSS do componente vaze globalmente para toda a aplicação, gerando regressões visuais difíceis de rastrear.
- **Imutabilidade com `OnPush`**: ao atualizar arrays ou objetos passados para filhos `OnPush`, crie sempre uma nova referência (`[...lista, novo]` ou `signal.update(...)`), pois mutações *in-place* (`push`) não disparam atualização da view.

## Testes

Testes de componentes validam o contrato público (**entradas → DOM renderizado → eventos emitidos**) usando `TestBed` (Jasmine/Karma ou Jest):

```typescript
// pedido-card.component.spec.ts
import { TestBed } from '@angular/core/testing';
import { PedidoCardComponent, PedidoResumo } from './pedido-card.component';

describe('PedidoCardComponent', () => {
  it('deve renderizar os dados do pedido e emitir o id ao clicar em aprovar', () => {
    const fixture = TestBed.createComponent(PedidoCardComponent);
    const pedidoMock: PedidoResumo = { id: 42, cliente: 'Ana', total: 150, pago: false };

    fixture.componentRef.setInput('pedido', pedidoMock);
    fixture.detectChanges();

    const idsEmitidos: number[] = [];
    fixture.componentInstance.aprovar.subscribe((id) => idsEmitidos.push(id));

    const botao: HTMLButtonElement = fixture.nativeElement.querySelector('button');
    botao.click();

    expect(fixture.nativeElement.textContent).toContain('Pedido #42');
    expect(idsEmitidos).toEqual([42]);
  });
});
```

## Checklist

- [ ] Componente declarado como *Standalone* importando apenas o que realmente utiliza.
- [ ] `ChangeDetectionStrategy.OnPush` aplicado e estado atualizado de forma imutável ou via Signals.
- [ ] Responsabilidade clara: *Smart* gerencia serviços/estado; *Dumb* cuida apenas de apresentação.
- [ ] Nenhuma chamada HTTP ou lógica pesada executada dentro do `constructor`.
- [ ] *Subscriptions*, *timers* e Web Workers limpos via `takeUntilDestroyed()` ou `DestroyRef`/`ngOnDestroy`.
- [ ] Zero manipulação direta de `document` ou `innerHTML` sem sanitização.
- [ ] Arquivo `.spec.ts` cobrindo entradas (`setInput`), renderização condicional e emissão de `output()`.

## Glossário

- **Standalone Component**: componente autossuficiente que gerencia seus próprios `imports` sem necessidade de declaração em um `NgModule`.
- **Lifecycle Hook**: método de gancho invocado pelo Angular em fases específicas da criação, atualização e destruição de um componente.
- **Change Detection (`OnPush`)**: estratégia que restringe a verificação de mudanças do componente a alterações em suas entradas, eventos internos ou sinais reativos.
- **ViewEncapsulation**: mecanismo que isola regras CSS de um componente para evitar vazamento de estilos no restante da página.
- **Smart / Dumb Component**: padrão arquitetural que separa componentes conectados a serviços/estado (*Smart*) de componentes puros de apresentação (*Dumb*).

## Conexões

- [[Data Binding no Angular]] — define a sintaxe `[pedido]`, `(aprovar)` e `{{ }}` que conecta a classe ao template do componente.
- [[Diretivas no Angular]] — componentes são diretivas com template; diretivas estruturais e `@if`/`@for` controlam sua renderização.
- [[Web Workers e Service Workers no Angular]] — Web Workers criados em componentes precisam ser finalizados no `ngOnDestroy()`.
- [[Princípios SOLID]] — a separação *Smart*/*Dumb* e delegação para serviços aplicam o Princípio da Responsabilidade Única no frontend.
- [[TDD]] — componentes apresentacionais com entradas e saídas explícitas permitem ciclos rápidos de desenvolvimento guiado por testes.

## Referências

- **Angular.** *Components Overview* — https://angular.dev/guide/components
- **Angular.** *Component Lifecycle* — https://angular.dev/guide/components/lifecycle
- **Angular.** *Angular Signals* — https://angular.dev/guide/signals
- **Angular.** *Testing Components* — https://angular.dev/guide/testing/components-basics
