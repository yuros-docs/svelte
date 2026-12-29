---
date: 2026-12-28T10:36:00+07:00
title: "Angular Home"
group: "Angular"
sorts: 1
terms: "programing"
owner: [Nama Kamu]
description: "Pengenalan dasar dan prasyarat materi Angular modern"
---

## General
Angular adalah kerangka kerja untuk membangun aplikasi klien dalam HTML dan TypeScript. Pelajari Angular secara perlahan dengan halaman-halaman yang mudah diikuti dan contoh-contoh yang dapat dijalankan. Contoh-contoh tersebut menggunakan komponen mandiri, alur kontrol modern, serta Router dan HttpClient bawaan, yang mencakup materi berikut:
- Pengetahuan dasar HTML, CSS, dan JavaScript
- Pengetahuan dasar tentang TypeScript.

## Attribute
- `@Component` : dekorator untuk mendefinisikan komponen Angular
- `selector` : selektor tag HTML komponen (contoh: `app-root`)
- `standalone: true` : komponen mandiri tanpa memerlukan NgModules
- `template` : kode HTML yang dirender oleh komponen

## Example

### code snippet 1: Komponen Dasar Hello Angular
```ts
import { bootstrapApplication } from '@angular/platform-browser';
import { Component } from '@angular/core';

@Component({
  selector: 'app-root',
  standalone: true,
  template: `<h1>Hello Angular!</h1>`
})
export class App {}

bootstrapApplication(App);
```

**Output:**
```text
Hello Angular!
```

### code snippet 2: Menampilkan Pesan dengan Properti
```ts
import { bootstrapApplication } from '@angular/platform-browser';
import { Component } from '@angular/core';

@Component({
  selector: 'app-root',
  standalone: true,
  template: `
    <h1>{{ judul }}</h1>
    <p>{{ deskripsi }}</p>
  `
})
export class App {
  judul = 'Belajar Angular';
  deskripsi = 'Framework modern berbasis TypeScript.';
}

bootstrapApplication(App);
```

**Output:**
```text
Belajar Angular
Framework modern berbasis TypeScript.
```

### code snippet 3: Menampilkan Daftar Topik Utama
```ts
import { bootstrapApplication } from '@angular/platform-browser';
import { Component } from '@angular/core';

@Component({
  selector: 'app-root',
  standalone: true,
  template: `
    <h3>Topik Angular</h3>
    <ul>
      @for (t of topik; track t) {
        <li>{{ t }}</li>
      }
    </ul>
  `
})
export class App {
  topik = ['Templates', 'Components', 'Data Binding', 'Directives'];
}

bootstrapApplication(App);
```

**Output:**
```text
Topik Angular
- Templates
- Components
- Data Binding
- Directives
```

### code snippet 4: Struktur Dasar Host di `index.html`
```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Angular App</title>
</head>
<body>
  <app-root></app-root>
</body>
</html>
```

**Output:**
```text
(Memuat komponen root Angular di dalam tag <app-root>)
```

### code snippet 5: Interaksi Tombol Sederhana di Halaman Awal
```ts
import { bootstrapApplication } from '@angular/platform-browser';
import { Component } from '@angular/core';

@Component({
  selector: 'app-root',
  standalone: true,
  template: `
    <h2>{{ pesan }}</h2>
    <button (click)="pesan = 'Selamat Belajar Angular!'">Mulai</button>
  `
})
export class App {
  pesan = 'Halo, Pengguna Baru';
}

bootstrapApplication(App);
```

**Output:**
```text
Halo, Pengguna Baru
[ Mulai ]
(Setelah diklik: Selamat Belajar Angular!)
```

## Security and Privacy
Angular secara otomatis melakukan *escaping* pada interpolasi `{{ }}` untuk mencegah serangan XSS (*Cross-Site Scripting*).

## Technical Summary
Aplikasi Angular dijalankan menggunakan `bootstrapApplication()` yang memuat komponen akar (*root component*) ke dalam tag `<app-root>` pada file `index.html`.

## Specifications
Angular modern (CLI 18+/20+/22+), TypeScript, Node.js, berjalan di browser.

## Compatibility
| Teknologi | Dukungan / padanan |
|---|---|
| AngularJS (1.x) | `ng-app` |
| Vue | `createApp()` |
| React | `createRoot()` |
| TypeScript | sintaks class & decorator |

## Reference
- W3Schools. (2026). *Angular Tutorial*. https://www.w3schools.com/angular/
