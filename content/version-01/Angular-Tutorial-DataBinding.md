---
date: 2026-12-28T10:36:00+07:00
title: "Angular Data Binding"
group: "Angular"
sorts: 7
terms: "programing"
owner: Rosalina
description: "Pengikatan data satu arah dan dua arah di Angular"
---

## General
Pengikatan data menghubungkan status komponen ke templat.

- Interpolasi `{{ value }}` menampilkan teks
- Pengikatan properti `[prop]="value"` menetapkan properti DOM
- Pengikatan peristiwa `(event)="handler($event)"` merespons tindakan pengguna
- Pengikatan dua arah `[(ngModel)]="value"` menampilkan dan memperbarui data

## Attribute
- `{{ value }}` : menampilkan teks
- `[prop]="value"` : menetapkan properti DOM
- `(event)="handler($event)"` : merespons tindakan pengguna
- `[(ngModel)]="value"` : menjaga sinkronisasi antara halaman dan komponen (memerlukan `FormsModule`)
- `[attr.*]` : digunakan untuk atribut yang tidak memiliki properti yang sesuai
- `[class.active]` / `[style.color]` : mengaktifkan kelas CSS dan menetapkan gaya

## Example

### code snippet 1: Pengikatan Data Dasar
```ts
import { bootstrapApplication } from '@angular/platform-browser';
import { Component } from '@angular/core';

@Component({
  selector: 'app-root',
  standalone: true,
  template: `
    <h3>Data Binding</h3>
    <input [value]="name" (input)="name = $any($event.target).value" placeholder="Type your name">
    <p>Hello {{ name }}!</p>
    <button (click)="count = count + 1">Clicked {{ count }} times</button>
    <button [disabled]="isDisabled">Can't click me</button>
  `
})
export class App {
  name = 'Angular';
  count = 0;
  isDisabled = true;
}

bootstrapApplication(App);
```

**Output:**
```text
Data Binding
[ Angular ]
Hello Angular!
[ Clicked 0 times ] [ Can't click me ]
```

### code snippet 2: Pengikatan Dua Arah (`[(ngModel)]`)
```ts
import { bootstrapApplication } from '@angular/platform-browser';
import { Component } from '@angular/core';
import { FormsModule } from '@angular/forms';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [FormsModule],
  template: `
    <h3>Two-way Binding (ngModel)</h3>
    <label>Name: <input [(ngModel)]="name" placeholder="Type your name" /></label>
    <p>Hello {{ name || 'friend' }}!</p>
  `
})
export class App {
  name = 'Angular';
}

bootstrapApplication(App);
```

**Output:**
```text
Two-way Binding (ngModel)
Name: [ Angular ]
Hello Angular!
```

### code snippet 3: Two-way Binding dengan `<select>`
```ts
import { bootstrapApplication } from '@angular/platform-browser';
import { Component } from '@angular/core';
import { FormsModule } from '@angular/forms';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [FormsModule],
  template: `
    <label>
      Favorite:
      <select [(ngModel)]="favorite">
        <option value="Angular">Angular</option>
        <option value="TypeScript">TypeScript</option>
        <option value="JavaScript">JavaScript</option>
      </select>
    </label>
    <p>Favorite: {{ favorite }}</p>
  `
})
export class App {
  favorite = 'Angular';
}

bootstrapApplication(App);
```

**Output:**
```text
Favorite: [ Angular v ]
Favorite: Angular
```

### code snippet 4: Style & Property Binding Dinamis
```ts
import { bootstrapApplication } from '@angular/platform-browser';
import { Component } from '@angular/core';

@Component({
  selector: 'app-root',
  standalone: true,
  template: `
    <p [style.color]="hadir ? 'green' : 'red'">
      Status: {{ hadir ? 'Hadir' : 'Belum Absen' }}
    </p>
    <button [disabled]="hadir" (click)="hadir = true">Klik untuk Absen</button>
  `
})
export class App {
  hadir = false;
}

bootstrapApplication(App);
```

**Output:**
```text
Status: Belum Absen (warna merah)
[ Klik untuk Absen ]
```

### code snippet 5: Pengikatan Atribut (`[attr.colspan]`)
```ts
import { bootstrapApplication } from '@angular/platform-browser';
import { Component } from '@angular/core';

@Component({
  selector: 'app-root',
  standalone: true,
  template: `
    <label>Colspan: <input type="range" min="1" max="3" [value]="span" (input)="span = +$any($event.target).value"></label>
    <table border="1" style="margin-top:8px">
      <tr><th>A</th><th>B</th><th>C</th></tr>
      <tr><td [attr.colspan]="span">colspan={{ span }}</td></tr>
    </table>
  `
})
export class App {
  span = 2;
}

bootstrapApplication(App);
```

**Output:**
```text
Colspan: ---o---
| A         | B | C |
| colspan=2     |
```

## Security and Privacy
Jaga agar ekspresi tetap sederhana, jangan mengubah status di dalam pengikatan, dan jelaskan mengapa suatu elemen dinonaktifkan.

## Technical Summary
`[(ngModel)]` bekerja seperti `[value]` ditambah `(input)` dan memerlukan `FormsModule`.

## Specifications
Angular modern (CLI 18+/20+/22+), TypeScript, `FormsModule` untuk `ngModel`.

## Compatibility
| Teknologi | Dukungan / padanan |
|---|---|
| AngularJS (1.x) | `ng-model` |
| Vue | `v-model`, `:prop`, `@event` |
| React | `value` + `onChange` (controlled input) |
| DOM | Properti & atribut HTML |

## Reference
- W3Schools. (2026). *Angular Data Binding*. https://www.w3schools.com/angular/
