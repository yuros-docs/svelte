---
date: 2026-12-28T10:36:00+07:00
title: "Angular Get Started"
group: "Angular"
sorts: 3
terms: "programing"
owner: Rosalina
description: "Langkah instalasi Node.js, Angular CLI, dan menjalankan proyek Angular"
---

## General
Untuk menggunakan Angular, memerlukan npm yang sudah disertakan dalam Node.js. Perangkat Angular (CLI dan build tools) berjalan di Node.js dan menggunakan npm untuk memasang paket.

- Angular bekerja paling baik dengan rilis LTS (Long Term Support) saat ini (18 atau 20).
- Angular CLI adalah alat resmi untuk membuat, membangun, dan menyajikan aplikasi Angular.
- Menginstalnya secara global membuat perintah `ng` tersedia di mana saja dan dapat menggunakan `npx` tanpa instalasi global.

## Attribute
- `node -v` : menampilkan versi Node.js
- `npm -v` : menampilkan versi npm, yaitu pengelola paket Node
- `ng version` : verifikasi instalasi untuk memastikan `ng` ada di PATH
- `ng new` : membuat proyek beserta file dan foldernya
- `ng serve --open` : memulai server pengembangan lokal dan membuka browser secara otomatis

## Example

### code snippet 1: Periksa Node.js
```bash
node -v   # contohnya v20.x.x
npm -v    # contohnya 10.x.x
```

**Output:**
```text
v20.x.x
10.x.x
```

### code snippet 2: Instal dan Verifikasi Angular CLI
```bash
npm install -g @angular/cli
ng version
```

**Output:**
```text
Angular CLI: 18.x.x
Node: 20.x.x
Package Manager: npm 10.x.x
```

### code snippet 3: Buat Aplikasi Angular
```bash
ng new my-angular-app
# atau tanpa pemasangan global
npx @angular/cli@latest new my-angular-app
```

**Output:**
```text
CREATE my-angular-app/angular.json
CREATE my-angular-app/package.json
CREATE my-angular-app/src/main.ts
Packages installed successfully.
```

### code snippet 4: Jalankan Aplikasi Angular
```bash
cd my-angular-app
ng serve
# membuka browser secara otomatis
ng serve --open
```

**Output:**
```text
✔ Compiled successfully.
Local: http://localhost:4200
```

### code snippet 5: Mengatasi Izin Skrip PowerShell di Windows
```powershell
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
```

**Output:**
```text
(Perintah npm dan npx kini dapat dijalankan tanpa blokir skrip di PowerShell)
```

## Security and Privacy
Instal paket `@angular/cli` dan dependensi hanya dari registry resmi npm. Saat mengalami kesalahan izin, gunakan `npx` atau jalankan terminal dengan hak akses yang sesuai.

## Technical Summary
`cd` akan membawa ke folder proyek baru, sedangkan `ng serve` memulai server pengembangan lokal di `http://localhost:4200` dan memantau perubahan secara otomatis.

## Specifications
Node.js (LTS 18 atau 20), npm, Angular CLI, PowerShell / Command Prompt / Bash.

## Compatibility
| Teknologi | Dukungan / padanan |
|---|---|
| AngularJS (1.x) | `<script src="angular.min.js">` |
| Vue | `npm create vue@latest` |
| React | `npm create vite@latest` |
| Node.js | npm / npx |

## Reference
- W3Schools. (2026). *Angular Get Started*. https://www.w3schools.com/angular/
