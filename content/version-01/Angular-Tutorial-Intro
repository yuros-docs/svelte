---
date: 2026-12-28T10:36:00+07:00
title: "Angular Intro"
group: "Angular"
sorts: 2
terms: "programing"
owner: Rosalina
description: "Pengantar tentang Angular dan cara kerjanya"
---

## General
Angular membantu dalam membangun aplikasi satu halaman yang dapat diskalakan dengan TypeScript. Angular adalah kerangka kerja front-end berfitur lengkap untuk membangun aplikasi web.

- Dibangun dengan TypeScript
- Menggunakan komponen dan templat
- Menyertakan routing, formulir, HTTP, dan injeksi dependensi
- Mendukung API mandiri (tidak memerlukan NgModules)
- Sangat cocok untuk aplikasi satu halaman (SPA)

Cara Kerja Angular: Angular mengkompilasi templat Anda menjadi kode JavaScript yang efisien dan memperbarui DOM saat status komponen Anda berubah.
- Deklarasikan UI dengan templat berbasis HTML
- Ikat data dengan interpolasi dan direktif
- Tangani peristiwa dan masukan pengguna
- Mengambil data dengan HttpClient (Observables)
- Menavigasi dengan Router

## Attribute
- `bootstrapApplication()` : memulai aplikasi Angular mandiri
- `@Component` : dekorator penanda kelas komponen
- `template` : UI berbasis HTML
- `{{ }}` : mengikat data dengan interpolasi

## Example

### code snippet 1: Welcome to Angular
```ts
import { bootstrapApplication } from '@angular/platform-browser';
import { Component } from '@angular/core';

@Component({
  selector: 'app-root',
  standalone: true,
  template: `<h2>Welcome to Angular!</h2>`
})
export class App {}

bootstrapApplication(App);
```

**Output:**
```text
Welcome to Angular!
```

### code snippet 2: Informasi Dasar Framework
```ts
import { bootstrapApplication } from '@angular/platform-browser';
import { Component } from '@angular/core';

@Component({
  selector: 'app-root',
  standalone: true,
  template: `
    <h3>Tentang {{ nama }}</h3>
    <p>Bahasa utama: {{ bahasa }}</p>
    <p>Jenis aplikasi: {{ jenis }}</p>
  `
})
export class App {
  nama = 'Angular';
  bahasa = 'TypeScript';
  jenis = 'Single Page Application (SPA)';
}

bootstrapApplication(App);
```

**Output:**
```text
Tentang Angular
Bahasa utama: TypeScript
Jenis aplikasi: Single Page Application (SPA)
```

### code snippet 3: Daftar Fitur Utama Angular
```ts
import { bootstrapApplication } from '@angular/platform-browser';
import { Component } from '@angular/core';

@Component({
  selector: 'app-root',
  standalone: true,
  template: `
    <h3>Fitur Bawaan Angular</h3>
    <ul>
      @for (f of fitur; track f) {
        <li>{{ f }}</li>
      }
    </ul>
  `
})
export class App {
  fitur = ['Routing', 'Forms', 'HttpClient', 'Dependency Injection'];
}

bootstrapApplication(App);
```

**Output:**
```text
Fitur Bawaan Angular
- Routing
- Forms
- HttpClient
- Dependency Injection
```

### code snippet 4: Prasyarat Belajar
```ts
import { bootstrapApplication } from '@angular/platform-browser';
import { Component } from '@angular/core';

@Component({
  selector: 'app-root',
  standalone: true,
  template: `
    <h3>Hal-hal yang Harus Anda Ketahui</h3>
    <p>{{ syarat.join(', ') }}</p>
  `
})
export class App {
  syarat = ['HTML', 'CSS', 'JavaScript', 'Panduan Dasar TypeScript'];
}

bootstrapApplication(App);
```

**Output:**
```text
Hal-hal yang Harus Anda Ketahui
HTML, CSS, JavaScript, Panduan Dasar TypeScript
```

### code snippet 5: Pembaruan DOM Otomatis
```ts
import { bootstrapApplication } from '@angular/platform-browser';
import { Component } from '@angular/core';

@Component({
  selector: 'app-root',
  standalone: true,
  template: `
    <p>Status: {{ status }}</p>
    <button (click)="ubahStatus()">Ubah Status</button>
  `
})
export class App {
  status = 'Siap belajar';
  ubahStatus() {
    this.status = 'Sedang mempelajari Angular Intro';
  }
}

bootstrapApplication(App);
```

**Output:**
```text
Status: Siap belajar
[ Ubah Status ]
(Setelah diklik: Status: Sedang mempelajari Angular Intro)
```

## Security and Privacy
Pastikan hanya menampilkan data tepercaya dan hindari menonaktifkan mekanisme sanitasi bawaan Angular tanpa validasi.

## Technical Summary
Angular mengkompilasi templat Anda menjadi kode JavaScript yang efisien dan memperbarui DOM saat status komponen Anda berubah.

## Specifications
Angular modern (CLI 18+/20+/22+), TypeScript, Node.js, berjalan di browser.

## Compatibility
| Teknologi | Dukungan / padanan |
|---|---|
| AngularJS (1.x) | JavaScript ES5 |
| Vue | Vue 3 Composition API |
| React | React Function Components |
| TypeScript | ES6+ & Decorators |

## Reference
- Angular. (2026). *Angular Documentation*. https://angular.dev/
- W3Schools. (2026). *Angular Intro*. https://www.w3schools.com/angular/
