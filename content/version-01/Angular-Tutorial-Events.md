---
date: 2026-12-28T10:36:00+07:00
title: "Angular Events"
group: "Angular"
sorts: 9
terms: "programing"
owner: Rosalina
description: "Penanganan aktivitas pengguna, event filtering, dan debounced input di Angular"
---

## General
Angular event ini memungkinkan templat merespons tindakan pengguna.

- `(event)` menjalankan metode komponen, dan `$event` adalah peristiwa asli
- Gunakan `$event.stopPropagation()` atau `$event.preventDefault()` jika diperlukan
- Jaga agar penangan tetap ringkas dan pindahkan pekerjaan berat ke layanan

## Attribute
- `(click)` : merespons aksi klik tombol atau elemen
- `(input)` : merespons perubahan teks input
- `(keyup.enter)` : alias tombol untuk menjalankan penangan hanya untuk tombol Enter
- `$event` : objek peristiwa asli

## Example

### code snippet 1: Event Dasar
```ts
import { bootstrapApplication } from '@angular/platform-browser';
import { Component } from '@angular/core';

@Component({
  selector: 'app-root',
  standalone: true,
  template: `
    <h3>Events</h3>
    <p>Count: {{ count }}</p>
    <button (click)="increment()">Click me</button>
    <div style="margin-top:12px">
      <input placeholder="Type..." (input)="onInput($event)" (keyup)="lastKey = $any($event).key">
      <p>Value: {{ value }}</p>
      <p>Last key: {{ lastKey }}</p>
    </div>
  `
})
export class App {
  count = 0;
  value = '';
  lastKey = '';
  increment() { this.count++; }
  onInput(e: Event) { this.value = (e.target as HTMLInputElement).value; }
}

bootstrapApplication(App);
```

**Output:**
```text
Events
Count: 0
[ Click me ]
[ Type... ]
Value:
Last key:
```

### code snippet 2: Penyaringan Event (`keyup.enter`)
```ts
import { bootstrapApplication } from '@angular/platform-browser';
import { Component } from '@angular/core';
import { CommonModule } from '@angular/common';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [CommonModule],
  template: `
    <h3>Event Filtering (keyup.enter)</h3>
    <input type="text" placeholder="Add item and press Enter"
           [value]="draft"
           (input)="draft = $any($event.target).value"
           (keyup.enter)="add()">
    <button (click)="add()">Add</button>
    <ul>
      <li *ngFor="let it of items; let i = index">{{ i + 1 }}. {{ it }}</li>
    </ul>
  `
})
export class App {
  draft = '';
  items = ['Buy milk', 'Learn Angular'];
  add() {
    const v = (this.draft || '').trim();
    if (!v) return;
    this.items = [...this.items, v];
    this.draft = '';
  }
}

bootstrapApplication(App);
```

**Output:**
```text
Event Filtering (keyup.enter)
[ Add item and press Enter ] [ Add ]
1. Buy milk
2. Learn Angular
```

### code snippet 3: Input dengan Debounce
```ts
import { bootstrapApplication } from '@angular/platform-browser';
import { Component } from '@angular/core';

@Component({
  selector: 'app-root',
  standalone: true,
  template: `
    <h3>Debounced Input</h3>
    <input type="text" placeholder="Type here" (input)="onInput($event)">
    <p>Immediate: {{ immediate }}</p>
    <p>Debounced (400ms): {{ debounced }}</p>
  `
})
export class App {
  immediate = '';
  debounced = '';
  private handle: any;
  onInput(e: Event) {
    const v = (e.target as HTMLInputElement)?.value ?? '';
    this.immediate = v;
    clearTimeout(this.handle);
    this.handle = setTimeout(() => this.debounced = v, 400);
  }
}

bootstrapApplication(App);
```

**Output:**
```text
Debounced Input
[ Type here ]
Immediate: Angular
Debounced (400ms): Angular
```

### code snippet 4: Membaca Judul Tugas dengan `$event`
```ts
import { bootstrapApplication } from '@angular/platform-browser';
import { Component } from '@angular/core';

@Component({
  selector: 'app-root',
  standalone: true,
  template: `
    <h3>Catatan Revisi Tugas</h3>
    <input (input)="updateTeks($event)" placeholder="Tulis judul tugas..." />
    <p>Judul: {{ judul || '(kosong)' }}</p>
  `
})
export class App {
  judul = '';
  updateTeks(event: Event) {
    this.judul = (event.target as HTMLInputElement).value;
  }
}

bootstrapApplication(App);
```

**Output:**
```text
Catatan Revisi Tugas
[ Tulis judul tugas... ]
Judul: (kosong)
```

### code snippet 5: Mendeteksi Tombol Keyboard Terakhir
```ts
import { bootstrapApplication } from '@angular/platform-browser';
import { Component } from '@angular/core';

@Component({
  selector: 'app-root',
  standalone: true,
  template: `
    <input placeholder="Tekan tombol apa saja" (keyup)="lastKey = $any($event).key">
    <p>Tombol terakhir: {{ lastKey || '(belum ada)' }}</p>
  `
})
export class App {
  lastKey = '';
}

bootstrapApplication(App);
```

**Output:**
```text
[ Tekan tombol apa saja ]
Tombol terakhir: (belum ada)
```

## Security and Privacy
Jaga agar penangan tetap ringkas dan pindahkan pekerjaan berat ke layanan. Gunakan `$event.stopPropagation()` atau `$event.preventDefault()` jika diperlukan.

## Technical Summary
Debouncing menunggu hingga pengetikan berhenti. Penundaan selama 300–500 ms biasanya sudah cukup; pertimbangkan RxJS untuk kasus-kasus yang lebih kompleks.

## Specifications
Angular modern (CLI 18+/20+/22+), TypeScript, DOM Events API.

## Compatibility
| Teknologi | Dukungan / padanan |
|---|---|
| AngularJS (1.x) | `ng-click`, `ng-keyup` |
| Vue | `@click`, `@keyup.enter` |
| React | `onClick`, `onChange`, `onKeyUp` |
| HTML/JS | `addEventListener()` |

## Reference
- W3Schools. (2026). *Angular Events*. https://www.w3schools.com/angular/
