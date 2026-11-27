---
title: "Diretivas no Angular"
aliases:
  - "Angular Directives"
  - "ngIf e ngFor"
  - "Control Flow Angular"
  - "Diretivas Estruturais"
  - "Diretivas de Atributo"
  - "@Directive"
tags:
  - angular
  - diretivas
  - control-flow
  - frontend
  - typescript
  - engenharia-de-software
tipo: conceito
status: em-estudo
criado: 2026-11-27
---

# Diretivas no Angular

> [!abstract] Resumo
> **Diretivas no Angular** são instruções declarativas aplicadas a elementos do template para modificar a **estrutura do DOM** (`@if`/`@for` ou `*ngIf`/`*ngFor`), a **aparência** (`ngClass`, `ngStyle`) ou encapsular **comportamentos reutilizáveis** com `@Directive`. No Angular moderno, o *Built-in Control Flow* substitui as diretivas estruturais clássicas com melhor performance e ergonomia.

Parte de: [[Angular (MOC)]]

## Objetivos de aprendizagem

Ao estudar este material, você deverá ser capaz de:
- Classificar diretivas de **atributo**, **estruturais** e **customizadas** (além de entender que componentes são diretivas com template).
- Comparar e aplicar o **Built-in Control Flow moderno** (`@if`, `@for`, `@switch`, `@defer`) frente às diretivas clássicas (`*ngIf`, `*ngFor`).
- Explicar por que `track` / `trackBy` com identificador único é essencial na reconciliação de listas no DOM.
- Implementar uma `@Directive` customizada *standalone* usando `host` bindings e Signals de forma segura.
- Testar alterações estruturais e comportamentais de diretivas com `TestBed` e componentes hospedeiros (*Host Components*).

## Conceito e Funcionamento

### Fundamento teórico: os 3 tipos de diretivas
Internamente, toda diretiva é uma classe TypeScript decorada com `@Directive` que se acopla a um elemento do DOM via seletor CSS:
1. **Componentes (`@Component`)**: são diretivas que possuem um template próprio.
2. **Diretivas de Atributo**: alteram aparência ou comportamento de um elemento existente sem destruir nem recriar nós do DOM (ex.: `ngClass`, `ngStyle`, `ngModel`, máscaras de CPF/telefone, foco automático).
3. **Diretivas Estruturais e *Built-in Control Flow***: adicionam, removem ou repetem subárvores no DOM. Nas versões clássicas, o asterisco (`*ngIf`, `*ngFor`) é açúcar sintático para `<ng-template>`. A partir do Angular 17+, o **Control Flow nativo** (`@if`, `@for`, `@switch`, `@defer`) é compilado diretamente no compilador de templates, eliminando a importação de `CommonModule` e melhorando o *tree-shaking* e o *type narrowing*.

### Árvore de decisão no template

```mermaid
flowchart TD
    Q{"O que precisa mudar no DOM?"} --> E["Adicionar, remover ou iterar elementos"]
    Q --> A["Alterar classe ou estilo condicional"]
    Q --> B["Reutilizar comportamento em vários elementos"]
    E --> CF["Usar @if / @for (com track) / @switch / @defer"]
    A --> CS["Preferir [class.x] / [style.y] (ou ngClass/ngStyle se dinâmico)"]
    B --> DIR["Criar @Directive customizada (standalone) + host bindings"]
```

### Control Flow Moderno vs. Diretivas Estruturais Clássicas

| Recurso | Control Flow Moderno (Angular 17+) | Diretivas Clássicas (Legado) | Diferença Prática |
| :--- | :--- | :--- | :--- |
| **Condicional** | `@if (cond) { ... } @else { ... }` | `*ngIf="cond; else tpl"` + `<ng-template>` | Sintaxe natural sem `<ng-template>` auxiliar |
| **Iteração** | `@for (item of lista; track item.id)` | `*ngFor="let item of lista; trackBy: fn"` | `track` é **obrigatório** e evita re-renderização total |
| **Lista vazia** | Bloco nativo `@empty { ... }` | Exige `*ngIf="lista.length === 0"` separado | Código mais legível e menos propenso a erro |
| **Seleção múltipla** | `@switch (status) { @case ('OK') ... }` | `[ngSwitch]` + `*ngSwitchCase` | Melhor *type narrowing* pelo TypeScript |
| **Importação** | Nenhuma (nativo do compilador) | Exige `CommonModule` ou `NgIf`/`NgFor` | Bundles menores e menos boilerplate |
| **Carregamento preguiçoso** | `@defer (on viewport) { ... }` | Não existe nativamente | *Lazy loading* declarativo de blocos pesados do template |

> [!important] Por que `track` / `trackBy` é inegociável em listas
> Quando um array é substituído por uma nova referência (ex.: retorno atualizado de uma API), sem `track` por chave estável o Angular precisa destruir e recriar **todos os nós do DOM** da lista — perdendo foco de inputs, reiniciando animações e causando lentidão. Com `track item.id`, apenas os itens efetivamente inseridos, removidos ou alterados são tocados.

> [!tip] Visão de Mentor — Prefira `[class.ativa]` a `[ngClass]` em casos simples
> O time do Angular recomenda usar *Class Binding* (`[class.concluida]="tarefa.concluida"`) e *Style Binding* (`[style.fontWeight]="..."`) diretamente quando há poucas condições, pois evitam a sobrecarga de diffing de objetos das diretivas `ngClass` e `ngStyle`. Reserve `ngClass`/`ngStyle` para mapas dinâmicos vindos de variáveis.

## Exemplo prático na Engenharia de Software

### 1. Diretiva Customizada *Standalone* (sem manipular DOM inseguramente)

```typescript
// destaque-hover.directive.ts
import { Directive, input, signal } from '@angular/core';

@Directive({
  selector: '[appDestaqueHover]',
  standalone: true,
  host: {
    '[style.backgroundColor]': 'ativo() ? cor() : null',
    '(mouseenter)': 'ativo.set(true)',
    '(mouseleave)': 'ativo.set(false)',
  },
})
export class DestaqueHoverDirective {
  readonly cor = input<string>('#eef6ff', { alias: 'appDestaqueHover' });
  readonly ativo = signal(false);
}
```

### 2. Componente usando Control Flow Moderno (`@if`, `@for`, `@empty`) + Diretiva Customizada

```typescript
// lista-tarefas.component.ts
import { ChangeDetectionStrategy, Component, signal } from '@angular/core';
import { DestaqueHoverDirective } from './destaque-hover.directive';

export interface Tarefa {
  id: number;
  titulo: string;
  concluida: boolean;
}

@Component({
  selector: 'app-lista-tarefas',
  standalone: true,
  imports: [DestaqueHoverDirective],
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    @if (mostrarLista()) {
      <ul>
        @for (tarefa of tarefas(); track tarefa.id) {
          <li
            [appDestaqueHover]="'#e8f5e9'"
            [class.concluida]="tarefa.concluida"
            [style.font-weight]="tarefa.concluida ? 'normal' : 'bold'"
          >
            {{ tarefa.titulo }}
          </li>
        } @empty {
          <li>Nenhuma tarefa cadastrada.</li>
        }
      </ul>
    } @else {
      <p>Lista ocultada pelo usuário.</p>
    }
  `,
})
export class ListaTarefasComponent {
  readonly mostrarLista = signal(true);
  readonly tarefas = signal<Tarefa[]>([
    { id: 1, titulo: 'Estudar Spring Beans', concluida: true },
    { id: 2, titulo: 'Revisar Control Flow no Angular', concluida: false },
  ]);
}
```

### Equivalência clássica (para manutenção de bases legadas)

```html
<!-- Sintaxe anterior (exige CommonModule / NgIf / NgFor / NgClass) -->
<ul *ngIf="mostrarLista">
  <li *ngFor="let tarefa of tarefas; trackBy: trackById"
      [ngClass]="{ concluida: tarefa.concluida }">
    {{ tarefa.titulo }}
  </li>
</ul>
```

## Segurança, Confiabilidade e Boas Práticas

- **Evite `ElementRef.nativeElement.innerHTML` dentro de diretivas**: escrever HTML cru diretamente no elemento contorna o `DomSanitizer` do Angular (risco crítico de **XSS**) e quebra aplicações que utilizam Server-Side Rendering (SSR). Prefira **`host` bindings declarativos** (como no exemplo acima) ou o serviço `Renderer2`.
- **Cuidado com `track $index` em listas mutáveis**: usar `$index` só é seguro em listas estáticas. Em listas onde itens são filtrados, reordenados ou removidos, `track $index` faz o Angular reaproveitar o componente errado para outro dado, corrompendo estados locais (ex.: checkboxes ou inputs internos). Use sempre um ID imutável (`track item.id`).
- **Não combine duas diretivas estruturais no mesmo elemento**: `*ngIf` e `*ngFor` na mesma tag causam erro de compilação; em código legado, envolva uma delas em `<ng-container>` (ou migre para `@if` envolvendo `@for`).
- **Composição com `hostDirectives`**: no Angular moderno, diretivas *standalone* podem ser compostas declarativamente em componentes ou outras diretivas via `hostDirectives`, evitando herança frágil.

## Testes

Para testar uma diretiva customizada de forma fiel, crie um pequeno **HostComponent** de teste no arquivo `.spec.ts` e valide tanto o comportamento da diretiva quanto a presença/ausência de nós no DOM:

```typescript
// destaque-hover.directive.spec.ts
import { Component } from '@angular/core';
import { TestBed } from '@angular/core/testing';
import { By } from '@angular/platform-browser';
import { DestaqueHoverDirective } from './destaque-hover.directive';

@Component({
  standalone: true,
  imports: [DestaqueHoverDirective],
  template: `<p [appDestaqueHover]="'rgb(232, 245, 233)'">Item</p>`,
})
class HostTesteComponent {}

describe('DestaqueHoverDirective', () => {
  it('deve aplicar cor de fundo no mouseenter e remover no mouseleave', () => {
    const fixture = TestBed.createComponent(HostTesteComponent);
    fixture.detectChanges();

    const pDebug = fixture.debugElement.query(By.css('p'));
    pDebug.triggerEventHandler('mouseenter', null);
    fixture.detectChanges();
    expect(pDebug.nativeElement.style.backgroundColor).toBe('rgb(232, 245, 233)');

    pDebug.triggerEventHandler('mouseleave', null);
    fixture.detectChanges();
    expect(pDebug.nativeElement.style.backgroundColor).toBe('');
  });
});
```

Para diretivas estruturais / `@if` e `@for`, valide com `querySelectorAll('li').length` que os elementos são efetivamente inseridos/removidos do DOM e que o bloco `@empty` é exibido quando o array fica vazio.

## Checklist

- [ ] Control Flow moderno (`@if`, `@for`, `@switch`) utilizado em novos templates.
- [ ] Todas as listas dinâmicas usam `track item.id` (ou `trackBy` em `*ngFor`), evitando `$index` em listas mutáveis.
- [ ] Bloco `@empty` tratado para listas vazias melhorando a experiência do usuário.
- [ ] `[class.x]` e `[style.y]` preferidos a `ngClass`/`ngStyle` em bindings condicionais simples.
- [ ] Comportamentos repetidos de UI/DOM extraídos para `@Directive` *standalone* reutilizável.
- [ ] Diretivas customizadas usam `host` bindings ou `Renderer2` (zero `nativeElement.innerHTML`).
- [ ] Testes automatizados cobrindo estados condicionais, lista vazia e eventos da diretiva.

## Glossário

- **Diretiva de Atributo**: diretiva que modifica aparência ou comportamento de um elemento DOM existente sem alterar a estrutura da árvore.
- **Diretiva Estrutural**: diretiva clássica (`*ngIf`, `*ngFor`) que manipula o layout adicionando ou removendo elementos via `<ng-template>`.
- **Built-in Control Flow**: sintaxe nativa de template do Angular (`@if`, `@for`, `@switch`, `@defer`) compilada diretamente sem depender de `CommonModule`.
- **`track` / `trackBy`**: função ou expressão que informa ao Angular a identidade única de cada item de uma lista para reconciliação eficiente do DOM.
- **`hostDirectives`**: API de composição que permite acoplar diretivas *standalone* diretamente ao elemento hospedeiro de um componente ou outra diretiva.

## Conexões

- [[Componentes no Angular]] — todo componente é uma diretiva com template, e diretivas ampliam o poder de seus templates.
- [[Data Binding no Angular]] — `host` bindings, `[class.*]`, `ngClass` e `ngStyle` dependem diretamente dos mecanismos de *binding*.
- [[Web Workers e Service Workers no Angular]] — listas extensas pré-processadas em Web Workers beneficiam-se de `@for` com `track` e `@defer`.
- [[Princípios SOLID]] — extrair comportamentos transversais de DOM para `@Directive` e usar `hostDirectives` favorece composição sobre herança.
- [[TDD]] — testar diretivas com *Host Components* garante comportamento consistente em qualquer componente consumidor.

## Referências

- **Angular.** *Attribute Directives* — https://angular.dev/guide/directives/attribute-directives
- **Angular.** *Structural Directives* — https://angular.dev/guide/directives/structural-directives
- **Angular.** *Control Flow* — https://angular.dev/guide/templates/control-flow
- **Angular.** *Directive Composition API* — https://angular.dev/guide/directives/directive-composition-api
