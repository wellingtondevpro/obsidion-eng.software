---
title: "Data Binding no Angular"
aliases:
  - "Templates e Binding no Angular"
  - "Two-Way Binding"
  - "Property Binding"
  - "Event Binding"
  - "Banana in a Box"
  - "Model Signal"
tags:
  - angular
  - data-binding
  - templates
  - frontend
  - typescript
  - engenharia-de-software
tipo: conceito
status: em-estudo
criado: 2026-11-27
---

# Data Binding no Angular

> [!abstract] Resumo
> **Data Binding** é o mecanismo declarativo do Angular que sincroniza o estado da classe TypeScript com a interface HTML (DOM). Ele suporta fluxos unidirecionais do código para a tela (`{{ }}`, `[prop]`, `[attr.*]`), da tela para o código (`(event)`), e sincronização bidirecional (`[(ngModel)]` e `model()`).

Parte de: [[Angular (MOC)]]

## Objetivos de aprendizagem

Ao estudar este material, você deverá ser capaz de:
- Diferenciar *Interpolation*, *Property*, *Attribute*, *Class*, *Style*, *Event* e *Two-Way Binding*.
- Escolher corretamente entre **Property Binding** (`[prop]`) e **Attribute Binding** (`[attr.*]`) entendendo a diferença entre DOM e HTML.
- Implementar *Two-Way Binding* clássico (`[(ngModel)]`) e moderno com **Signal `model()`**.
- Aplicar boas práticas de performance (*Change Detection*, `computed()`) e proteção contra **XSS** (`DomSanitizer`).
- Testar sincronização de template, acessibilidade e disparo de eventos no `TestBed`.

## Conceito e Funcionamento

### Fundamento teórico: fluxo unidirecional e sincronização
O Angular compila templates HTML em instruções eficientes que mantêm o DOM sincronizado com o estado do componente durante o ciclo de **Change Detection** (ou de forma granular com **Signals**). O framework adota **Unidirectional Data Flow** (fluxo de dados unidirecional de pai para filho durante a verificação): alterar dados durante a própria leitura do template gera erro em modo de desenvolvimento (`ExpressionChangedAfterItHasBeenCheckedError`), protegendo a interface contra estados inconsistentes.

### Fluxo das direções de Data Binding

```mermaid
flowchart LR
    TS["Classe TypeScript (Estado / Signals)"] -- "{{ expr }} / [prop] / [attr.*] / [class.*] / [style.*]" --> DOM["Template HTML (DOM)"]
    DOM -- "(click) / (input) / (evento)='acao($event)'" --> TS
    TS <-- "[(ngModel)] ou [(valor)] (Banana in a Box)" --> DOM
```

### Tabela completa dos tipos de Data Binding

| Tipo de Binding | Sintaxe | Direção | Alvo | Uso Principal |
| :--- | :--- | :---: | :--- | :--- |
| **Text Interpolation** | `{{ expressao }}` | TS → DOM | Nó de texto | Exibir texto e valores formatados com *pipes* |
| **Property Binding** | `[disabled]="carregando()"` | TS → DOM | Propriedade DOM / `input()` | Passar booleanos, objetos, URLs e entradas de filhos |
| **Attribute Binding** | `[attr.aria-label]="rotulo"` | TS → DOM | Atributo HTML | Acessibilidade (`aria-*`), `colspan`, `data-*`, SVG |
| **Class Binding** | `[class.erro]="invalido()"` | TS → DOM | `classList` do elemento | Alternar classes CSS de forma limpa e performática |
| **Style Binding** | `[style.width.%]="progresso()"` | TS → DOM | Estilo inline DOM | Definir estilos dinâmicos com unidade explícita |
| **Event Binding** | `(click)="salvar($event)"` | DOM → TS | Eventos DOM / `output()` | Reagir a cliques, teclas (`keydown.enter`), submits |
| **Two-Way Binding** | `[(ngModel)]="nome"` / `[(valor)]="x"` | TS ↔ DOM | Propriedade + Evento | Sincronizar inputs de formulário e componentes customizados |

### Propriedade DOM vs. Atributo HTML
- **Atributo HTML**: existe no código-fonte HTML inicial (ex.: `<input value="Ana">`, `aria-expanded`, `colspan`) e **sempre é string**.
- **Propriedade DOM**: vive no objeto JavaScript do elemento em memória (ex.: `input.value`, `button.disabled`) e aceita qualquer tipo (booleano, número, objeto).
- **Regra prática**: prefira sempre **Property Binding (`[prop]`)**; recorra a **`[attr.nome]`** quando o atributo HTML não possui propriedade equivalente no DOM (caso clássico de `aria-*` e `colspan`).

> [!tip] O segredo do "Banana in a Box" `[()]` e o moderno `model()`
> A sintaxe `[(valor)]="preco"` é apenas açúcar sintático para `[valor]="preco" (valorChange)="preco = $event"`. No Angular moderno, a função `model()` cria automaticamente um par de entrada/saída reativo baseado em Signals para *Two-Way Binding* entre componentes sem precisar declarar `@Input()` + `@Output()` manualmente.

> [!warning] Visão de Mentor — Evite funções pesadas em `{{ calcularTotal() }}`
> Expressões no template são reavaliadas em cada ciclo de *Change Detection*. Chamar métodos que filtram listas ou recalculam valores diretamente em `{{ }}` degrada rapidamente a fluidez da tela. Substitua por **`computed()`** (Signals) ou por um **Pipe puro** (`pure: true`), que só recalcula quando a entrada muda.

## Exemplo prático na Engenharia de Software

Exemplo em **Angular moderno (Standalone + Signals + `model()`)** demonstrando todos os tipos de *Data Binding* com acessibilidade e performance:

### 1. Componente Filho com Two-Way Binding moderno (`model()`)

```typescript
// contador-input.component.ts
import { ChangeDetectionStrategy, Component, model } from '@angular/core';

@Component({
  selector: 'app-contador-input',
  standalone: true,
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <button type="button" (click)="alterar(-1)" [attr.aria-label]="'Diminuir quantidade'">-</button>
    <span>{{ quantidade() }}</span>
    <button type="button" (click)="alterar(1)" [attr.aria-label]="'Aumentar quantidade'">+</button>
  `,
})
export class ContadorInputComponent {
  readonly quantidade = model<number>(1);

  alterar(delta: number): void {
    this.quantidade.update((atual) => Math.max(1, atual + delta));
  }
}
```

### 2. Componente Pai integrando os 7 tipos de Binding

```typescript
// perfil-editor.component.ts
import { ChangeDetectionStrategy, Component, computed, signal } from '@angular/core';
import { FormsModule } from '@angular/forms';
import { ContadorInputComponent } from './contador-input.component';

@Component({
  selector: 'app-perfil-editor',
  standalone: true,
  imports: [FormsModule, ContadorInputComponent],
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <section>
      <h2>Olá, {{ nome() || 'Visitante' }}!</h2>

      <input
        type="text"
        [ngModel]="nome()"
        (ngModelChange)="nome.set($event)"
        (keydown.enter)="salvar()"
        [class.invalido]="nomeInvalido()"
        [attr.aria-label]="'Nome completo do usuário'"
        [attr.aria-invalid]="nomeInvalido()"
      />

      <div class="barra" [style.width.%]="progresso()"></div>

      <app-contador-input [(quantidade)]="licencas" />

      <button type="button" [disabled]="nomeInvalido() || salvando()" (click)="salvar()">
        {{ salvando() ? 'Salvando...' : 'Salvar (' + licencas() + ' licenças)' }}
      </button>
    </section>
  `,
})
export class PerfilEditorComponent {
  readonly nome = signal('Wellington');
  readonly licencas = signal(2);
  readonly salvando = signal(false);

  readonly nomeInvalido = computed(() => this.nome().trim().length < 3);
  readonly progresso = computed(() => (this.nomeInvalido() ? 30 : 100));

  salvar(): void {
    if (!this.nomeInvalido()) {
      this.salvando.set(true);
    }
  }
}
```

## Segurança, Confiabilidade e Boas Práticas

### Proteção contra XSS (*Cross-Site Scripting*)
- **Sanitização automática por contexto**: o Angular trata todo valor interpolado ou vinculado como potencialmente malicioso. Em `{{ texto }}`, tags HTML são escapadas como texto literal; em `[innerHTML]`, `[href]` e `[src]`, o `DomSanitizer` remove scripts (`<script>`, `onerror=...`, `javascript:`).
- **Perigo do `bypassSecurityTrustHtml()`**: desabilitar o `DomSanitizer` com dados vindos de formulários, parâmetros de URL ou bancos sem sanitização rigorosa introduz vulnerabilidade crítica de **XSS**. Use apenas com conteúdo estático confiável ou sanitizado previamente no backend.

### Confiabilidade e Armadilhas de Template
- **Evite efeitos colaterais em expressões de leitura**: expressões em `{{ }}` ou `[prop]` devem ser puras e idempotentes — nunca altere propriedades da classe dentro de um *getter* lido no template.
- **Prefira `[disabled]="condicao"` em vez de `disabled="{{ condicao }}"`**: interpolação sempre produz string, e a string `"false"` em HTML pode ser interpretada incorretamente como *truthy* em propriedades booleanas.
- **Acessibilidade obrigatória**: utilize `[attr.aria-label]`, `[attr.aria-invalid]` e `[attr.aria-busy]` em conjunto com estados de formulário e carregamento.

## Testes

No `TestBed`, valide a sincronização entre TS e DOM simulando eventos reais e inspecionando atributos/propriedades após `fixture.detectChanges()`:

```typescript
// perfil-editor.component.spec.ts
import { TestBed } from '@angular/core/testing';
import { By } from '@angular/platform-browser';
import { PerfilEditorComponent } from './perfil-editor.component';

describe('PerfilEditorComponent', () => {
  it('deve desabilitar o botão quando o nome for inválido e atualizar aria-invalid', () => {
    const fixture = TestBed.createComponent(PerfilEditorComponent);
    fixture.detectChanges();

    const inputDebug = fixture.debugElement.query(By.css('input'));
    inputDebug.nativeElement.value = 'Jo';
    inputDebug.nativeElement.dispatchEvent(new Event('input'));
    fixture.detectChanges();

    const botao: HTMLButtonElement = fixture.nativeElement.querySelector('button[type="button"]:last-of-type');
    expect(inputDebug.nativeElement.getAttribute('aria-invalid')).toBe('true');
    expect(botao.disabled).toBeTrue();
  });

  it('deve escapar HTML malicioso na interpolação prevenindo XSS', () => {
    const fixture = TestBed.createComponent(PerfilEditorComponent);
    fixture.componentInstance.nome.set('<img src=x onerror=alert(1)>');
    fixture.detectChanges();

    expect(fixture.nativeElement.querySelector('img')).toBeNull();
    expect(fixture.nativeElement.querySelector('h2').textContent).toContain('<img');
  });
});
```

## Checklist

- [ ] `[prop]` utilizado para valores não-string (booleanos, números, objetos) em vez de interpolação em atributos.
- [ ] `[attr.*]` aplicado para atributos de acessibilidade (`aria-*`) e atributos sem propriedade DOM.
- [ ] Zero chamadas de métodos custosos dentro de `{{ }}` (substituídas por `computed()` ou *pipes* puros).
- [ ] Nenhuma chamada a `bypassSecurityTrust*` recebendo dados não confiáveis do usuário.
- [ ] Expressões de template livres de efeitos colaterais (evitando `ExpressionChangedAfterItHasBeenCheckedError`).
- [ ] Eventos de teclado e acessibilidade (`keydown.enter`, `type="button"`) devidamente tratados.
- [ ] Testes automatizados validando bindings de propriedade, atributos ARIA e disparo de eventos.

## Glossário

- **Interpolation (`{{ }}`)**: vinculação unidirecional que avalia uma expressão TypeScript e a renderiza como texto escapado no template.
- **Property Binding (`[prop]`)**: vinculação unidirecional que atribui valores tipados a propriedades de elementos DOM ou entradas de componentes/diretivas.
- **Attribute Binding (`[attr.x]`)**: vinculação voltada a atributos HTML que não possuem propriedade correspondente no objeto DOM.
- **Two-Way Binding (`[()]`)**: açúcar sintático que combina *property binding* e *event binding* para sincronização bidirecional entre estado e UI.
- **DomSanitizer**: serviço nativo do Angular que higieniza valores dinâmicos em contextos sensíveis (HTML, estilos, URLs) para mitigar ataques de XSS.

## Conexões

- [[Componentes no Angular]] — todo *data binding* ocorre entre a classe e o template de um componente.
- [[Diretivas no Angular]] — diretivas como `ngClass`, `ngStyle`, `ngModel` e diretivas customizadas operam sobre a sintaxe de *binding*.
- [[Web Workers e Service Workers no Angular]] — resultados emitidos por Web Workers atualizam Signals/estado que refletem no template via *data binding*.
- [[Integridade]] — a sanitização automática do Angular protege a integridade da página contra injeção de scripts (XSS).
- [[TDD]] — testes de *binding* com `TestBed` asseguram que regras de UI e acessibilidade não regridam.

## Referências

- **Angular.** *Binding dynamic text, properties and attributes* — https://angular.dev/guide/templates/binding
- **Angular.** *Adding event listeners* — https://angular.dev/guide/templates/event-listeners
- **Angular.** *Two-way binding* — https://angular.dev/guide/templates/two-way-binding
- **Angular.** *Preventing Cross-Site Scripting (XSS)* — https://angular.dev/best-practices/security
