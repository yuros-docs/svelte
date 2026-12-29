---
date: 2026-12-28T10:36:00+07:00
title: "Angular Templates"
group: "Angular"
sorts: 5
terms: "programing"
owner: Rosalina
description: "materi Angular Templates dengan 10 sub materi"
---

## General
Template adalah kode HTML yang dirender oleh suatu komponen. Template menggabungkan HTML biasa dengan sintaks Angular untuk menampilkan data dan merespons peristiwa pengguna.

- Render awal: Angular membuat komponen dan menghubungkan ikatan antara DOM dan bidang-bidang komponen.
- Deteksi perubahan: Setelah peristiwa, timer, atau pekerjaan asinkron, Angular hanya memperbarui bagian yang berubah.
- Direktif: Membuat atau menghapus fragmen DOM berdasarkan status.
- Alur pengikatan: Interpolasi dan pengikatan properti mengirimkan data ke tampilan; pengikatan peristiwa mengirimkan peristiwa kembali.

10 cabang materi Angular Templates:
1. Interpolation
2. Reference Variables
3. Null-Safe Navigation (?.)
4. Structural Directives
5. ngTemplateOutlet
6. Statements and $event
7. Alias
8. Pipes (|)
9. Attribute Binding
10. TrackBy

## Attribute
- `{{ ... }}` : Interpolasi untuk teks
- `#box` : Variabel referensi templat; `box.value` membaca nilai input saat ini
- `?.` : Membaca nilai opsional dengan aman tanpa menimbulkan kesalahan null
- `*ngIf` / `*ngFor` : Direktif struktural untuk mengubah tata letak DOM
- `[ngTemplateOutlet]` : Menampilkan templat yang direferensikan
- `$event` : Objek peristiwa asli
- `as` : Alias lokal untuk nilai truthy dari kondisi
- `|` : Pipe untuk memformat tanggal, angka, dan teks
- `[attr.name]` : Menetapkan atribut HTML seperti atribut ARIA atau `colspan`
- `trackBy` : Memberikan identitas yang stabil kepada setiap item dalam daftar `*ngFor`

## Example

### code snippet 1: Interpolation (`{{ ... }}`)
Tampilkan nilai komponen dengan `{{ ... }}`.
```ts
import { bootstrapApplication } from '@angular/platform-browser';
import { Component } from '@angular/core';

@Component({
  selector: 'app-root',
  standalone: true,
  template: `
    <h3>{{ title }}</h3>
    <p>Hello {{ name }}!</p>
    <p>2 + 3 = {{ 2 + 3 }}</p>
    <p>Upper: {{ name.toUpperCase() }}</p>
  `
})
export class App {
  title = 'Templates & Interpolation';
  name = 'Angular';
}

bootstrapApplication(App);
```

**Output:**
```text
Templates & Interpolation
Hello Angular!
2 + 3 = 5
Upper: ANGULAR
```

### code snippet 2: Reference Variables (`#var`)
Berikan elemen `#var` lokal dan baca nilai atau panggil metode.
```ts
import { bootstrapApplication } from '@angular/platform-browser';
import { Component } from '@angular/core';

@Component({
  selector: 'app-root',
  standalone: true,
  template: `
    <input #box type="text" placeholder="Type something" (input)="current = box.value">
    <button (click)="box.focus()">Focus input</button>
    <p>Current: {{ current || '(empty)' }}</p>
  `
})
export class App {
  current = '';
}

bootstrapApplication(App);
```

**Output:**
```text
[ Type something ] [ Focus input ]
Current: (empty)
```

### code snippet 3: Null-Safe Navigation (`?.`)
Membaca nilai opsional dengan aman menggunakan `?.` dan menyediakan nilai default dengan `??`.
```ts
import { bootstrapApplication } from '@angular/platform-browser';
import { Component } from '@angular/core';

@Component({
  selector: 'app-root',
  standalone: true,
  template: `
    <button (click)="toggle()">Toggle user</button>
    <p>Email: {{ user?.profile?.email || '(none)' }}</p>
  `
})
export class App {
  user: { profile?: { email?: string } } | undefined = undefined;
  toggle() {
    this.user = this.user ? undefined : { profile: { email: 'a@example.com' } };
  }
}

bootstrapApplication(App);
```

**Output:**
```text
[ Toggle user ]
Email: (none)
(Setelah diklik: Email: a@example.com)
```

### code snippet 4: Structural Directives (`*ngIf` & `*ngFor`)
Gunakan singkatan `*` untuk direktif struktural; Angular akan mengembangkannya menjadi `<ng-template>`.
```ts
import { bootstrapApplication } from '@angular/platform-browser';
import { Component } from '@angular/core';
import { CommonModule } from '@angular/common';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [CommonModule],
  template: `
    <button (click)="ok = !ok">Toggle</button>
    <div *ngIf="ok; else other">OK</div>
    <ng-template #other>Not OK</ng-template>
    <ul>
      <li *ngFor="let item of items; index as i">{{ i }} - {{ item }}</li>
    </ul>
  `
})
export class App {
  ok = true;
  items = ['A', 'B', 'C'];
}

bootstrapApplication(App);
```

**Output:**
```text
[ Toggle ]
OK
- 0 - A
- 1 - B
- 2 - C
```

### code snippet 5: TrackBy
`trackBy` memberikan identitas yang stabil kepada setiap item dalam daftar `*ngFor`, sehingga Angular dapat menggunakan kembali elemen DOM.
```ts
import { bootstrapApplication } from '@angular/platform-browser';
import { Component } from '@angular/core';
import { CommonModule } from '@angular/common';

type Item = { id: number; name: string };

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [CommonModule],
  template: `
    <ul>
      <li *ngFor="let it of items; trackBy: trackById">{{ it.id }} - {{ it.name }}</li>
    </ul>
  `
})
export class App {
  items: Item[] = [
    { id: 1, name: 'Alpha' },
    { id: 2, name: 'Beta' },
    { id: 3, name: 'Gamma' }
  ];
  trackById(_i: number, it: Item) { return it.id; }
}

bootstrapApplication(App);
```

**Output:**
```text
- 1 - Alpha
- 2 - Beta
- 3 - Gamma
```

## Security and Privacy
Interpolasi meng-escape HTML demi keamanan. Gunakan `?.` untuk menghindari kesalahan null. Untuk menyisipkan HTML, gunakan `[innerHTML]` dengan hati-hati.

## Technical Summary
Ekspresi templat dijalankan dalam konteks komponen. Pastikan ekspresi tersebut berjalan cepat dan bebas efek samping; lakukan pemrosesan di dalam kelas.

## Specifications
Angular modern (CLI 18+/20+/22+), TypeScript, `CommonModule`.

## Compatibility
| Teknologi | Dukungan / padanan |
|---|---|
| AngularJS (1.x) | `ng-bind`, `ng-if`, `ng-repeat` |
| Vue | `{{ }}`, `v-if`, `v-for`, `ref` |
| React | JSX `{ }`, `.map()`, `useRef` |
| HTML5 | Atribut DOM & ARIA |

## Reference
- W3Schools. (2026). *Angular Templates*. https://www.w3schools.com/angular/
