---
date: 2026-12-28
title: "Angular SSR & Hydration"
group: 3D
sorts: 32
terms: "programing"
owner: Rifky Zainul Muttaqin
description: "Panduan dasar Server-Side Rendering (SSR) dan Hydration di Angular untuk mempercepat tampilan awal, meningkatkan SEO, dan menjaga konsistensi data antara server dan browser."
---

## General

**Server-Side Rendering (SSR)** memungkinkan halaman aplikasi Angular dirender terlebih dahulu di sisi server menjadi HTML utuh sebelum dikirim ke browser pengguna. Hasilnya, tampilan awal halaman jadi lebih cepat muncul dan lebih ramah untuk mesin pencari (SEO).

Setelah HTML dari server tampil di browser, proses **Hydration** akan mengambil alih untuk menghidupkan kembali interaktivitas halaman (seperti klik tombol atau *event listener*) tanpa harus merender ulang seluruh elemen DOM dari awal.

## Attribute

* **SSR (`Server-Side Rendering`)**: Merender komponen Angular di server dan mengirimkan HTML statis yang sudah jadi ke browser.
* **Hydration**: Proses menyambungkan kembali logika Angular dan *event listener* ke DOM hasil render server tanpa menghancurkannya terlebih dahulu.
* **`provideClientHydration()`**: Fungsi penyedia (*provider*) yang ditambahkan di konfigurasi aplikasi untuk mengaktifkan fitur *hydration*.
* **`isPlatformBrowser()`**: Fungsi bantu untuk mengecek apakah kode sedang berjalan di browser (bukan di server), berguna sebelum mengakses objek seperti `window` atau `localStorage`.
* **`TransferState`**: Mekanisme untuk mengirim data yang sudah diambil di server ke sisi klien agar browser tidak perlu mengambil ulang data yang sama dari API.

## Example

### Mengaktifkan Hydration di konfigurasi aplikasi (`app.config.ts`)

```ts
import { ApplicationConfig } from '@angular/core';
import { provideClientHydration } from '@angular/platform-browser';

export const appConfig: ApplicationConfig = {
  providers: [provideClientHydration()]
};
```

### Mengecek platform sebelum memakai API browser

Saat SSR aktif, objek seperti `window` atau `localStorage` tidak tersedia di server. Gunakan `isPlatformBrowser()` agar aplikasi tidak error:

```ts
import { Component, Inject, PLATFORM_ID } from '@angular/core';
import { isPlatformBrowser } from '@angular/common';

@Component({
  selector: 'app-info-layar',
  template: `<p>Lebar layar saat ini: {{ lebarLayar }} px</p>`
})
export class InfoLayarComponent {
  lebarLayar = 0;

  constructor(@Inject(PLATFORM_ID) private idPlatform: Object) {
    if (isPlatformBrowser(this.idPlatform)) {
      this.lebarLayar = window.innerWidth;
    }
  }
}
```

### Mengirim data dari server ke browser dengan `TransferState`

```ts
import { Component, Inject, OnInit, PLATFORM_ID } from '@angular/core';
import { isPlatformServer } from '@angular/common';
import { TransferState, makeStateKey } from '@angular/core';

const KUNCI_DATA = makeStateKey<string>('pesanDariServer');

@Component({
  selector: 'app-status',
  template: `<p>{{ pesan }}</p>`
})
export class StatusComponent implements OnInit {
  pesan = 'Memuat...';

  constructor(
    private penyimpanState: TransferState,
    @Inject(PLATFORM_ID) private idPlatform: Object
  ) {}

  ngOnInit() {
    if (this.penyimpanState.hasKey(KUNCI_DATA)) {
      this.pesan = this.penyimpanState.get(KUNCI_DATA, '');
    } else if (isPlatformServer(this.idPlatform)) {
      this.pesan = 'Data ini disiapkan langsung dari server!';
      this.penyimpanState.set(KUNCI_DATA, this.pesan);
    }
  }
}
```

### Menggunakan *lifecycle hook* khusus browser (`afterNextRender`)

Jika ada kode yang memang hanya boleh berjalan setelah halaman selesai dirender di browser:

```ts
import { Component, afterNextRender } from '@angular/core';

@Component({
  selector: 'app-salam-browser',
  template: `<p>Halo, komponen siap digunakan!</p>`
})
export class SalamBrowserComponent {
  constructor() {
    afterNextRender(() => {
      console.log('Kode ini hanya berjalan di browser.');
    });
  }
}
```

### Membuat proyek Angular baru dengan dukungan SSR langsung

```bash
ng new proyek-ssr --ssr
```

## Security and Privacy

* **Pisahkan data sensitif**: Jangan menyimpan informasi rahasia (seperti *API key* privat atau kredensial server) di dalam `TransferState` karena datanya akan disematkan langsung ke HTML dan bisa dilihat oleh siapa saja di browser.
* **Hati-hati dengan state pengguna**: Pastikan data milik satu pengguna di server tidak ikut bocor atau ter-cache ke pengguna lain saat proses SSR berlangsung.

## Technical Summary

Dengan SSR, Angular menghasilkan HTML lengkap di server sehingga browser bisa langsung menampilkan konten lebih cepat. Setelah itu, `provideClientHydration()` memastikan Angular memakai ulang DOM yang sudah ada alih-alih menghapus dan menggambarnya ulang. Untuk mencegah error di lingkungan server yang tidak punya DOM browser, pengembang perlu memanfaatkan pengecekan platform (`isPlatformBrowser` / `isPlatformServer`) atau `afterNextRender()`, serta memakai `TransferState` agar permintaan data tidak terjadi dua kali.

## Spesifications

Framework Angular modern dengan paket `@angular/ssr`, `@angular/platform-server`, dan dukungan `provideClientHydration()` dari `@angular/platform-browser`.

## Compability

| Fitur | Dukungan | Keterangan |
| :--- | :--- | :--- |
| Server-Side Rendering (SSR) | Didukung | Melalui `@angular/ssr` dan server Node.js (misalnya Express) |
| Client Hydration | Didukung | Diaktifkan lewat `provideClientHydration()` |
| API Khusus Browser (`window`, `document`) | Terbatas saat SSR | Harus dibungkus dengan `isPlatformBrowser()` atau `afterNextRender()` |
| `TransferState` | Didukung | Mencegah *double fetch* antara server dan klien |

## Reference

* W3Schools. Angular, SSR & Hydration. https://www.w3schools.com/angular/angular_ssr_hydration.asp