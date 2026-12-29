---
date: 2026-12-28T10:36:00+07:00
title: "Angular Directives"
group: "Angular"
sorts: 8
terms: "programing"
owner: Rosalina
description: "Direktif struktural (*ngIf, *ngFor) dan direktif atribut kustom di Angular"
---

## General
Direktif menambahkan perilaku ke elemen dan komponen yang sudah ada.

- Direktif struktural (`*ngIf`, `*ngFor`) menambahkan atau menghapus elemen DOM
- Direktif atribut (`[ngClass]`, yang disesuaikan) mengubah tampilan atau perilaku
- `*` adalah singkatan dari `<ng-template>`
- `@Input('alias')` memungkinkan Anda mengikat menggunakan nama lain

## Attribute
- `*ngIf` : menampilkan atau menghapus elemen DOM berdasarkan kondisi
- `*ngFor` : mengiterasi elemen untuk setiap item dalam array
- `@HostBinding` : mengatur gaya elemen
- `@HostListener` : merespons peristiwa mouse atau elemen host

## Example

### code snippet 1: Direktif Dasar
```ts
import { bootstrapApplication } from '@angular/platform-browser';
import { Component } from '@angular/core';
import { CommonModule } from '@angular/common';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [CommonModule],
  template: `
    <h3>Directives</h3>
    <p *ngIf="items.length > 0">We have {{ items.length }} items</p>
    <ul>
      <li *ngFor="let item of items">{{ item }}</li>
    </ul>
    <button (click)="toggle()">Toggle Items</button>
  `
})
export class App {
  show = true;
  get items() { return this.show ? ['Angular', 'Components', 'Directives'] : []; }
  toggle() { this.show = !this.show; }
}

bootstrapApplication(App);
```

**Output:**
```text
Directives
We have 3 items
- Angular
- Components
- Directives
[ Toggle Items ]
```

### code snippet 2: `ngIf` dengan `else`
```ts
import { bootstrapApplication } from '@angular/platform-browser';
import { Component } from '@angular/core';
import { CommonModule } from '@angular/common';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [CommonModule],
  template: `
    <h3>ngIf with else</h3>
    <button (click)="loggedIn = !loggedIn">{{ loggedIn ? 'Log out' : 'Log in' }}</button>
    <ng-container *ngIf="loggedIn; else loggedOut">
      <p>Welcome back, {{ user }}!</p>
    </ng-container>
    <ng-template #loggedOut>
      <p>Please log in to continue.</p>
    </ng-template>
  `
})
export class App {
  loggedIn = false;
  user = 'Angular User';
}

bootstrapApplication(App);
```

**Output:**
```text
ngIf with else
[ Log in ]
Please log in to continue.
```

### code snippet 3: Sintaks `ngIf then/else`
```ts
import { bootstrapApplication } from '@angular/platform-browser';
import { Component } from '@angular/core';
import { CommonModule } from '@angular/common';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [CommonModule],
  template: `
    <button (click)="hasAccess = !hasAccess">Toggle Access</button>
    <ng-container *ngIf="hasAccess; then accessTpl; else noAccessTpl"></ng-container>
    <ng-template #accessTpl><p style="color: seagreen">Access granted.</p></ng-template>
    <ng-template #noAccessTpl><p style="color: crimson">Access denied.</p></ng-template>
  `
})
export class App {
  hasAccess = true;
}

bootstrapApplication(App);
```

**Output:**
```text
[ Toggle Access ]
Access granted.
```

### code snippet 4: Perulangan `*ngFor` dengan Indeks
```ts
import { bootstrapApplication } from '@angular/platform-browser';
import { Component } from '@angular/core';
import { CommonModule } from '@angular/common';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [CommonModule],
  template: `
    <ul>
      <li *ngFor="let item of items; index as i">{{ i + 1 }}. {{ item }}</li>
    </ul>
  `
})
export class App {
  items = ['Templates', 'Components', 'Data Binding', 'Directives'];
}

bootstrapApplication(App);
```

**Output:**
```text
1. Templates
2. Components
3. Data Binding
4. Directives
```

### code snippet 5: Direktif Atribut (Sorotan Saat Mengarahkan Kursor)
```ts
import { bootstrapApplication } from '@angular/platform-browser';
import { Component, Directive, Input, HostBinding, HostListener } from '@angular/core';

@Directive({
  selector: '[w3Highlight]',
  standalone: true
})
export class HighlightDirective {
  @Input('w3Highlight') highlightColor = 'lightyellow';
  @HostBinding('style.transition') transition = 'background-color 150ms ease-in-out';
  @HostBinding('style.backgroundColor') bg = '';
  @HostListener('mouseenter') onEnter() { this.bg = this.highlightColor; }
  @HostListener('mouseleave') onLeave() { this.bg = ''; }
}

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [HighlightDirective],
  template: `<div [w3Highlight]="'lightyellow'" style="padding:10px;border:1px dashed #bbb;">I get highlighted on hover</div>`
})
export class App {}

bootstrapApplication(App);
```

**Output:**
```text
[ I get highlighted on hover ] (latar berubah kuning muda saat disorot mouse)
```

## Security and Privacy
Impor `CommonModule`, hindari pekerjaan berat di templat, dan gunakan hanya satu direktif `*` per elemen (bungkus dengan `<ng-container>` jika diperlukan).

## Technical Summary
`else` menampilkan templat cadangan, sedangkan `then/else` menamai kedua cabang tersebut. Gunakan nama selektor yang spesifik dan jaga agar penangan tetap ringan.

## Specifications
Angular modern (CLI 18+/20+/22+), TypeScript, `CommonModule`.

## Compatibility
| Teknologi | Dukungan / padanan |
|---|---|
| AngularJS (1.x) | `ng-if`, `ng-repeat` |
| Vue | `v-if`, `v-for`, custom directives |
| React | Conditional rendering & `.map()` |
| CSS | Pseudo-class `:hover` |

## Reference
- W3Schools. (2026). *Angular Directives*. https://www.w3schools.com/angular/
