---
date: 2026-12-28T10:36:00+07:00
title: "Angular First App"
group: "Angular"
sorts: 4
terms: "programing"
owner: Rosalina
description: "Panduan membuat aplikasi Angular pertama di src/main.ts dan index.html"
---

## General
Sekarang setelah lingkungan Anda siap, mari buat aplikasi Angular sederhana. Aplikasi Angular 20 memulai dengan komponen akar mandiri di dalam berkas `src/main.ts` dan menampilkannya di tempat selektornya muncul pada `src/index.html`.

- Pemuatan ulang langsung: Saat aplikasi sedang berjalan (dijalankan dengan perintah `ng serve`), browser akan memuat ulang secara otomatis saat menyimpan perubahan.
- Komponen adalah kelas yang mengontrol tampilan (templatenya).
- Setiap komponen memiliki selektor (seperti `app-root`) yang Anda letakkan di HTML.
- Komponen root ditampilkan di dalam `<app-root>` di `index.html`.

## Attribute
- `src/main.ts` : menjalankan aplikasi dengan `bootstrapApplication`
- `src/app/app.component.ts` : komponen akar, jika digunakan
- `src/app/` : menyimpan komponen dan fitur Anda
- `src/index.html` : halaman utama yang berisi `<app-root>`
- `src/styles.css` : menyimpan gaya global
- `angular.json` : mengonfigurasi proses build, serve, dan test
- `package.json` : mencantumkan skrip dan dependensi

## Example

### code snippet 1: Langkah 1 — Buka `src/main.ts`
```ts
import { bootstrapApplication } from '@angular/platform-browser';
import { Component } from '@angular/core';

@Component({
  selector: 'app-root',
  standalone: true,
  template: `<h1>Hello, World!</h1>`
})
class App {}

bootstrapApplication(App);
```

**Output:**
```text
Hello, World!
```

### code snippet 2: Langkah 2 — Elemen host di `index.html`
```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <title>My Angular App</title>
    <base href="/">
    <meta name="viewport" content="width=device-width, initial-scale=1">
  </head>
  <body>
    <!-- Elemen host -->
    <app-root></app-root>
  </body>
</html>
```

**Output:**
```text
(Menjadi wadah tampilan bagi komponen dengan selector 'app-root')
```

### code snippet 3: Langkah 3 — Mengikat beberapa data
```ts
import { bootstrapApplication } from '@angular/platform-browser';
import { Component } from '@angular/core';

@Component({
  selector: 'app-root',
  standalone: true,
  template: `<h1>Hello, {{ name }}!</h1>`
})
class App {
  name = 'Angular 20';
}

bootstrapApplication(App);
```

**Output:**
```text
Hello, Angular 20!
```

### code snippet 4: Gaya CSS Sederhana di Komponen
```ts
import { bootstrapApplication } from '@angular/platform-browser';
import { Component } from '@angular/core';

@Component({
  selector: 'app-root',
  standalone: true,
  styles: [`h1 { color: steelblue; }`],
  template: `<h1>Aplikasi Pertamaku</h1>`
})
class App {}

bootstrapApplication(App);
```

**Output:**
```text
Aplikasi Pertamaku (teks berwarna biru steelblue)
```

### code snippet 5: Menampilkan Informasi Struktur Proyek
```ts
import { bootstrapApplication } from '@angular/platform-browser';
import { Component } from '@angular/core';

@Component({
  selector: 'app-root',
  standalone: true,
  template: `
    <h3>Struktur Proyek</h3>
    <p>Entry: {{ entry }}</p>
    <p>HTML Utama: {{ html }}</p>
    <p>Style Global: {{ style }}</p>
  `
})
class App {
  entry = 'src/main.ts';
  html = 'src/index.html';
  style = 'src/styles.css';
}

bootstrapApplication(App);
```

**Output:**
```text
Struktur Proyek
Entry: src/main.ts
HTML Utama: src/index.html
Style Global: src/styles.css
```

## Security and Privacy
Pastikan `<base href="/">` berada di dalam `<head>` agar routing berfungsi nantinya. Buat ekspresi tetap sederhana dan gunakan properti daripada memanggil metode secara langsung di templat demi kinerja.

## Technical Summary
Interpolasi memperbarui tampilan secara otomatis saat properti komponen berubah.

## Specifications
Angular modern (Angular 20+), TypeScript, Node.js, berjalan di `http://localhost:4200`.

## Compatibility
| Teknologi | Dukungan / padanan |
|---|---|
| AngularJS (1.x) | `ng-app` di tag `<body>` |
| Vue | `createApp(App).mount('#app')` |
| React | `createRoot(...).render(<App />)` |
| HTML5 | Elemen custom tag `<app-root>` |

## Reference
- W3Schools. (2026). *Angular First App*. https://www.w3schools.com/angular/
