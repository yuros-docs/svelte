---
date: 2026-12-28T23:06:00+07:00
title: "Angular Security"
group: 3D
sorts: 31
terms: "programing"
owner: Rifky Zainul Muttaqin
description: "Panduan dasar keamanan di Angular untuk mencegah serangan XSS melalui sanitasi otomatis, penggunaan DOM API yang aman, dan DomSanitizer."
---

## General

Di Angular, semua nilai yang masuk ke dalam *template* secara default dianggap tidak aman (*untrusted*). Untuk melindungi aplikasi dari celah keamanan seperti **Cross-Site Scripting (XSS)**, Angular otomatis melakukan sanitasi pada nilai HTML, style, dan URL sebelum ditampilkan ke DOM. Jadi, skrip berbahaya seperti tag `<script>` atau atribut `onerror` bakal dibersihkan atau dinetralkan secara otomatis.

## Attribute

* **Sanitasi Otomatis**: Angular membersihkan nilai berpotensi berbahaya saat di-*bind* ke *template* (seperti `[innerHTML]`, `[href]`, atau `[style]`).
* **Konteks Keamanan (*Security Contexts*)**: Angular membagi perlindungan ke dalam beberapa konteks, yaitu `HTML`, `Style`, `URL`, dan `Resource URL`.
* **`DomSanitizer`**: Layanan bawaan Angular dari `@angular/platform-browser` yang dipakai kalau kita memang benar-benar perlu melewati sanitasi otomatis untuk konten yang sudah dipercaya.
* **`bypassSecurityTrustHtml()`**: Metode pada `DomSanitizer` untuk menandai string HTML sebagai konten aman.
* **`bypassSecurityTrustResourceUrl()`**: Metode untuk mengizinkan URL sumber daya (misalnya untuk `<iframe>` atau `<script>`).

## Example

### Sanitasi otomatis pada `[innerHTML]`

Angular bakal membuang tag `<script>` secara otomatis, tapi tetap merender teks biasa dan tag yang aman:

```typescript
import { Component } from '@angular/core';

@Component({
  selector: 'app-komentar',
  template: `<div [innerHTML]="isiKomentar"></div>`
})
export class KomentarComponent {
  isiKomentar = `Halo! <script>alert('Bahaya!')</script> <b>Selamat datang</b>.`;
}
```

### Interpolasi teks yang selalu aman

Memakai kurung kurawal ganda `{{ }}` akan menampilkan semua karakter HTML sebagai teks biasa sehingga tidak dieksekusi sebagai kode:

```typescript
import { Component } from '@angular/core';

@Component({
  selector: 'app-profil',
  template: `<p>Bio: {{ bioPengguna }}</p>`
})
export class ProfilComponent {
  bioPengguna = `<img src="x" onerror="alert('XSS')">`;
}
```

### Menggunakan `DomSanitizer` untuk HTML terpercaya

Hanya gunakan cara ini kalau isi HTML benar-benar berasal dari sumber yang sudah terverifikasi aman:

```typescript
import { Component } from '@angular/core';
import { DomSanitizer, SafeHtml } from '@angular/platform-browser';

@Component({
  selector: 'app-banner',
  template: `<div [innerHTML]="kontenAman"></div>`
})
export class BannerComponent {
  kontenAman: SafeHtml;

  constructor(private pembersih: DomSanitizer) {
    const htmlTerpercaya = `<h3>Promo Spesial!</h3>`;
    this.kontenAman = this.pembersih.bypassSecurityTrustHtml(htmlTerpercaya);
  }
}
```

### Mengizinkan URL `<iframe>` dengan `bypassSecurityTrustResourceUrl`

```typescript
import { Component } from '@angular/core';
import { DomSanitizer, SafeResourceUrl } from '@angular/platform-browser';

@Component({
  selector: 'app-video',
  template: `<iframe [src]="tautanVideo" width="400" height="250"></iframe>`
})
export class VideoComponent {
  tautanVideo: SafeResourceUrl;

  constructor(private pembersih: DomSanitizer) {
    const urlAsli = 'https://www.youtube.com/embed/dQw4w9WgXcQ';
    this.tautanVideo = this.pembersih.bypassSecurityTrustResourceUrl(urlAsli);
  }
}
```

### Menghindari manipulasi DOM langsung

Sebisa mungkin hindari memakai `document.getElementById()` atau `element.innerHTML` secara langsung karena itu melewati perlindungan keamanan bawaan Angular:

```typescript
// Hindari cara ini
// document.getElementById('pesan')!.innerHTML = inputDariUser;

// Gunakan property binding Angular agar tetap disanitasi
// <div [innerHTML]="inputDariUser"></div>
```

## Security and Privacy

* **Jangan asal melewati sanitasi**: Hindari penggunaan metode `bypassSecurityTrust*` pada data yang datang langsung dari input pengguna tanpa validasi ketat di sisi server.
* **Waspada terhadap XSS**: Selalu andalkan *data binding* bawaan Angular daripada memanipulasi DOM secara manual.
* **Content Security Policy (CSP)**: Terapkan *header* CSP di server untuk menambah lapisan perlindungan ekstra terhadap eksekusi skrip yang tidak sah.

## Technical Summary

Angular melindungi aplikasi dari serangan XSS dengan mengasumsikan semua nilai dinamis bersifat tidak tepercaya. Saat proses *rendering*, Angular otomatis mendeteksi konteks tempat data akan dimasukkan (HTML, Style, URL, atau Resource URL) dan menjalankan sanitasi yang sesuai sebelum menulisnya ke DOM. Penggunaan `DomSanitizer` hanya disarankan untuk kasus khusus dengan sumber data yang sudah dipastikan aman.

## Spesifications

Framework Angular (`@angular/platform-browser`) dengan dukungan *built-in XSS protection* dan layanan `DomSanitizer`.

## Compability

| Fitur Keamanan | Dukungan di Angular | Keterangan |
| --- | --- | --- |
| Sanitasi Otomatis (HTML/URL/Style) | Aktif secara default | Berlaku di semua versi Angular modern |
| `DomSanitizer` | Didukung | Tersedia melalui `@angular/platform-browser` |
| Interpolasi `{{ }}` | Selalu di-*escape* | Aman untuk menampilkan teks biasa |

## Reference

* W3Schools. Angular, Security. https://www.w3schools.com/angular/angular_security.asp