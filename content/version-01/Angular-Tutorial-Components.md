---
date: 2026-12-28T10:36:00+07:00
title: "Angular Components"
group: "Angular"
sorts: 6
terms: "programing"
owner: Rosalina
description: "Pembuatan komponen Angular mandiri, @Input, @Output, content projection, dan lifecycle hooks"
---

## General
Komponen merupakan blok bangunan dari aplikasi Angular. Setiap komponen mengendalikan sebuah tampilan.

- Selektor: tag yang digunakan dalam templat
- Template dan gaya: ditulis langsung di dalam template atau dalam berkas terpisah
- Standalone: mencantumkan dependensinya dalam bagian `imports`

## Attribute
- `@Input()` : meneruskan data satu arah, dari komponen induk ke komponen anak
- `@Output()` : memungkinkan anak memberi tahu induknya dengan `EventEmitter`
- `<ng-content>` : menampilkan konten induk di dalam komponen anak
- `ngOnInit` : menyiapkan segalanya setelah input siap
- `ngOnDestroy` : membersihkan timer dan langganan

## Example

### code snippet 1: Input Komponen (`@Input()`)
```ts
import { bootstrapApplication } from '@angular/platform-browser';
import { Component, Input } from '@angular/core';

@Component({
  selector: 'hello-comp',
  standalone: true,
  template: `<p>Hello {{ name }} from child!</p>`
})
export class HelloComponent {
  @Input() name = '';
}

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [HelloComponent],
  template: `
    <h3>Parent Component</h3>
    <hello-comp [name]="user"></hello-comp>
  `
})
export class App {
  user = 'Angular';
}

bootstrapApplication(App);
```

**Output:**
```text
Parent Component
Hello Angular from child!
```

### code snippet 2: Output Komponen (`@Output()`)
```ts
import { bootstrapApplication } from '@angular/platform-browser';
import { Component, Input, Output, EventEmitter } from '@angular/core';

@Component({
  selector: 'counter-button',
  standalone: true,
  template: `<button (click)="inc()">Clicked {{ count }} times</button>`
})
export class CounterButton {
  @Input() step = 1;
  @Output() clicked = new EventEmitter<number>();
  count = 0;
  inc() {
    this.count += this.step;
    this.clicked.emit(this.count);
  }
}

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [CounterButton],
  template: `
    <h3>Component Output</h3>
    <counter-button [step]="2" (clicked)="onChildClicked($event)"></counter-button>
    <p>Parent received: {{ lastCount }}</p>
  `
})
export class App {
  lastCount = 0;
  onChildClicked(n: number) { this.lastCount = n; }
}

bootstrapApplication(App);
```

**Output:**
```text
Component Output
[ Clicked 0 times ]
Parent received: 0
```

### code snippet 3: Proyeksi Konten (`<ng-content>`)
```ts
import { bootstrapApplication } from '@angular/platform-browser';
import { Component } from '@angular/core';

@Component({
  selector: 'w3-card',
  standalone: true,
  styles: [`
    .card { border: 1px solid #ccc; border-radius: 8px; padding: 12px; max-width: 360px; }
    .card-header { font-weight: 600; margin-bottom: 6px; }
  `],
  template: `
    <div class="card">
      <div class="card-header"><ng-content select="[card-title]"></ng-content></div>
      <div class="card-body"><ng-content></ng-content></div>
    </div>
  `
})
export class CardComponent {}

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [CardComponent],
  template: `
    <h3>Content Projection (ng-content)</h3>
    <w3-card>
      <span card-title>Welcome</span>
      <p>Project any markup into a reusable shell component.</p>
    </w3-card>
  `
})
export class App {}

bootstrapApplication(App);
```

**Output:**
```text
Content Projection (ng-content)
Welcome
Project any markup into a reusable shell component.
```

### code snippet 4: Komponen Card Mata Kuliah
```ts
import { bootstrapApplication } from '@angular/platform-browser';
import { Component, Input } from '@angular/core';

@Component({
  selector: 'info-card',
  standalone: true,
  template: `<p><b>{{ matkul }}</b> - {{ sks }} SKS</p>`
})
export class InfoCard {
  @Input() matkul = '';
  @Input() sks = 0;
}

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [InfoCard],
  template: `
    <h3>Daftar Mata Kuliah</h3>
    <info-card matkul="Algoritma & Pemrograman" [sks]="3"></info-card>
    <info-card matkul="Pemrograman Web" [sks]="3"></info-card>
  `
})
export class App {}

bootstrapApplication(App);
```

**Output:**
```text
Daftar Mata Kuliah
Algoritma & Pemrograman - 3 SKS
Pemrograman Web - 3 SKS
```

### code snippet 5: Hook Siklus Hidup (`ngOnInit` & `ngOnDestroy`)
```ts
import { bootstrapApplication } from '@angular/platform-browser';
import { Component, OnInit, OnDestroy } from '@angular/core';

@Component({
  selector: 'app-root',
  standalone: true,
  template: `<p>Lifecycle: {{ status }}</p>`
})
export class App implements OnInit, OnDestroy {
  status = 'Menunggu';
  intervalId: any;
  ngOnInit() {
    this.status = 'Aktif (ngOnInit)';
    this.intervalId = setInterval(() => {}, 1000);
  }
  ngOnDestroy() {
    clearInterval(this.intervalId);
  }
}

bootstrapApplication(App);
```

**Output:**
```text
Lifecycle: Aktif (ngOnInit)
```

## Security and Privacy
Jangan mengubah objek input di dalam komponen anak. Lakukan pengambilan data di layanan.

## Technical Summary
Standalone component mencantumkan dependensinya di dalam bagian `imports`, serta `ngOnChanges` dan `ngAfterViewInit` tersedia sebagai hook siklus hidup lainnya.

## Specifications
Angular modern (CLI 18+/20+/22+), TypeScript, standalone component architecture.

## Compatibility
| Teknologi | Dukungan / padanan |
|---|---|
| AngularJS (1.x) | Directive / `.component()` |
| Vue | `props`, `emit`, `<slot>` |
| React | `props`, callback, `children` |
| Web Components | Custom Elements & Shadow DOM |

## Reference
- W3Schools. (2026). *Angular Components*. https://www.w3schools.com/angular/
