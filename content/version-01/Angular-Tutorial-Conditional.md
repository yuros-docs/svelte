---
date: 2026-12-28T10:36:00+07:00
title: "Angular Conditional"
group: "Angular"
sorts: 10
terms: "programing"
owner: Rosalina
description: "Rendering bersyarat (tampilan web) di Angular menggunakan @if, @else if, @else, dan @switch"
---

## General
Angular ini menampilkan atau menyembunyikan bagian-bagian dari template berdasarkan status.

- `@if`, `@else if`, `@else` menangani kondisi
- `@switch` memilih satu tampilan di antara banyak tampilan
- Membaca sinyal dengan memanggilnya, seperti `show()`
- `@if` menghapus elemen, sedangkan `[hidden]` hanya menyembunyikannya
- `*ngIf` dan `[ngSwitch]` masih didukung

## Attribute
- `@if` / `@else if` / `@else` : alur kontrol kondisi modern Angular
- `@switch` / `@case` / `@default` : memilih satu tampilan di antara banyak tampilan
- `signal()` : state reaktif modern yang dibaca dengan memanggilnya seperti `show()`
- `[hidden]` : menyembunyikan elemen tetapi tetap ada di dalam DOM

## Example

### code snippet 1: `@if` dasar
```ts
import { bootstrapApplication } from '@angular/platform-browser';
import { Component, signal } from '@angular/core';

@Component({
  selector: 'app-root',
  standalone: true,
  template: `
    <h3>Conditional Rendering</h3>
    <button (click)="show.set(!show())">Toggle</button>
    @if (show()) { <p>Now you see me!</p> } @else { <p>Now I'm hidden.</p> }
  `
})
export class App {
  show = signal(true);
}

bootstrapApplication(App);
```

**Output:**
```text
Conditional Rendering
[ Toggle ]
Now you see me!
```

### code snippet 2: Multi-state dengan `@if`
```ts
import { bootstrapApplication } from '@angular/platform-browser';
import { Component, signal } from '@angular/core';

@Component({
  selector: 'app-root',
  standalone: true,
  template: `
    <h3>Multi-state with @if</h3>
    <button (click)="loading.set(true); error.set(false)">Start Loading</button>
    <button (click)="error.set(true); loading.set(false)">Set Error</button>
    <button (click)="loading.set(false); error.set(false)">Reset</button>
    @if (!loading() && !error()) {
      <p>Content loaded successfully.</p>
    } @else if (loading()) {
      <p>Loading...</p>
    } @else {
      <p style="color:crimson">Something went wrong.</p>
    }
  `
})
export class App {
  loading = signal(false);
  error = signal(false);
}

bootstrapApplication(App);
```

**Output:**
```text
Multi-state with @if
[ Start Loading ] [ Set Error ] [ Reset ]
Content loaded successfully.
```

### code snippet 3: `@switch` dengan `<select>`
```ts
import { bootstrapApplication } from '@angular/platform-browser';
import { Component, signal } from '@angular/core';

@Component({
  selector: 'app-root',
  standalone: true,
  template: `
    <h3>Conditional Rendering with @switch</h3>
    <label>
      Status:
      <select (change)="status.set($any($event.target).value)">
        <option value="loading">loading</option>
        <option value="success">success</option>
        <option value="error">error</option>
      </select>
    </label>
    @switch (status()) {
      @case ('loading') { <p>Loading...</p> }
      @case ('success') { <p>Success!</p> }
      @case ('error') { <p style="color:crimson">Error!</p> }
      @default { <p>Unknown status</p> }
    }
  `
})
export class App {
  status = signal<'loading' | 'success' | 'error' | string>('loading');
}

bootstrapApplication(App);
```

**Output:**
```text
Conditional Rendering with @switch
Status: [ loading v ]
Loading...
```

### code snippet 4: `@switch` Sederhana (Predikat Nilai)
```ts
import { bootstrapApplication } from '@angular/platform-browser';
import { Component } from '@angular/core';

@Component({
  selector: 'app-root',
  standalone: true,
  template: `
    <button (click)="nilai = 'A'">A</button>
    <button (click)="nilai = 'B'">B</button>
    <button (click)="nilai = 'C'">C</button>

    @switch (nilai) {
      @case ('A') { <p>Predikat: Sangat Baik</p> }
      @case ('B') { <p>Predikat: Baik</p> }
      @default { <p>Predikat: Cukup</p> }
    }
  `
})
export class App {
  nilai = 'A';
}

bootstrapApplication(App);
```

**Output:**
```text
[ A ] [ B ] [ C ]
Predikat: Sangat Baik
```

### code snippet 5: Menyembunyikan Elemen dengan `[hidden]`
```ts
import { bootstrapApplication } from '@angular/platform-browser';
import { Component } from '@angular/core';

@Component({
  selector: 'app-root',
  standalone: true,
  template: `
    <button (click)="isVisible = !isVisible">Toggle</button>
    <div [hidden]="!isVisible">Hidden but in DOM</div>
  `
})
export class App {
  isVisible = true;
}

bootstrapApplication(App);
```

**Output:**
```text
[ Toggle ]
Hidden but in DOM
```

## Security and Privacy
Selalu sediakan `@default` untuk nilai yang tidak terduga, dan gunakan switch untuk nilai sederhana seperti string.

## Technical Summary
Sintaks alur kontrol `@if` dan `@switch` terintegrasi langsung ke dalam compiler Angular tanpa perlu mengimpor `CommonModule`.

## Specifications
Angular modern (Angular 17+/18+/20+/22+), TypeScript, Signals API.

## Compatibility
| Teknologi | Dukungan / padanan |
|---|---|
| AngularJS (1.x) | `ng-if`, `ng-switch` |
| Vue | `v-if`, `v-else-if`, `v-else` |
| React | Operator ternary `? :` dan `&&` |
| JavaScript | `if / else`, `switch` |

## Reference
- W3Schools. (2026). *Angular Conditional*. https://www.w3schools.com/angular/
