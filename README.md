<div align="center">

<img src="muse-social-preview.jpg" width="100%" alt="Muse Banner">

# MUSE
### Multi Account Social Media Manager

**Manage multiple social media accounts in one place.**

</div>

---


<div align="center">

# Muse Multi-Account — Windows

**Banyak akun Muse. Satu aplikasi Windows.**

Kelola hingga **10 akun Muse (muse.ai)** dalam sesi terpisah tanpa saling menimpa.

![Windows](https://img.shields.io/badge/Windows-10%20%2F%2011-168BFF?style=for-the-badge&logo=windows&logoColor=white)
![Electron](https://img.shields.io/badge/Electron-37-4787F5?style=for-the-badge&logo=electron&logoColor=white)
![Version](https://img.shields.io/badge/version-1.1.1-22D3EE?style=for-the-badge)
![License](https://img.shields.io/badge/license-MIT-2563EB?style=for-the-badge)

[Download](https://github.com/teanajakapitana-wq/muse-multi-account-windows/releases/tag/v1.1.1-windows) · [Releases](https://github.com/teanajakapitana-wq/muse-multi-account-windows/releases) · [Source Code](https://github.com/teanajakapitana-wq/muse-multi-account-windows)

</div>

---

## Overview

Muse Multi-Account Windows adalah aplikasi desktop berbasis **Electron** untuk membuka dan mengelola beberapa akun Muse dari satu komputer Windows. Setiap akun menggunakan sesi penyimpanan terpisah sehingga cookie dan status login tidak saling menimpa.

Proyek ini merupakan port Windows dari aplikasi Android Muse Multi-Account v0.22. Aplikasi ini adalah pembungkus web untuk **muse.ai**, bukan aplikasi resmi atau produk yang berafiliasi dengan Muse.

## Features

- **Hingga 10 akun terpisah** — setiap akun memiliki jendela dan session partition sendiri.
- **Dashboard terpusat** — ringkasan jumlah akun, status online, balasan hari ini, dan pesan belum dibaca.
- **Tambah dan kelola akun** — tambah, ubah nama, ubah warna, dan hapus akun.
- **Pindah akun cepat** — gunakan account switcher tanpa harus kembali ke dashboard.
- **Notifikasi aktivitas** — notifikasi ketika Muse selesai menjawab pada sesi yang tidak sedang dibuka.
- **Mute per akun** — bisukan notifikasi akun tertentu.
- **Pemantauan token** — pembacaan sisa token dari halaman Usage Muse secara best-effort.
- **Taskbar badge** — indikator jumlah balasan yang belum dibaca.
- **File transfer** — unggah lampiran dan simpan unduhan ke folder Downloads.
- **Pemeriksaan pembaruan** — cek rilis terbaru melalui GitHub Releases.

> Beberapa fungsi seperti deteksi selesai menjawab dan pembacaan token bergantung pada struktur halaman Muse. Jika Muse mengubah tampilan atau alurnya, fungsi tersebut mungkin perlu penyesuaian.

## Download

<div align="center">

### Muse Multi-Account Windows v1.1.1

[**Download installer dan portable dari GitHub Releases**](https://github.com/teanajakapitana-wq/muse-multi-account-windows/releases/tag/v1.1.1-windows)

</div>

| Paket | Keterangan |
| --- | --- |
| `.exe` Installer | Instal seperti aplikasi Windows biasa. |
| `.zip` Portable | Ekstrak ZIP, lalu jalankan aplikasi dari folder hasil ekstrak. |

**Persyaratan:** Windows 10 atau Windows 11, 64-bit.

**Catatan SmartScreen:** Installer saat ini belum ditandatangani dengan sertifikat code-signing. Windows dapat menampilkan peringatan SmartScreen ketika pertama kali dijalankan. Pastikan file diunduh dari halaman Releases repository ini dan tinjau sumbernya sebelum melanjutkan.

## Installation

1. Buka [halaman Releases](https://github.com/teanajakapitana-wq/muse-multi-account-windows/releases).
2. Unduh file installer `.exe` atau paket portable `.zip`.
3. Untuk installer, jalankan file dan ikuti wizard.
4. Untuk portable, ekstrak ZIP lalu jalankan `Muse Multi-Account.exe`.
5. Tambahkan akun Muse dari dashboard dan login seperti biasa.

## How to Use

### Add an account

1. Klik **＋ Tambah akun Muse** di dashboard.
2. Masukkan nama akun.
3. Klik **Tambah & buka**.
4. Login pada jendela Muse yang terbuka.
5. Ulangi untuk akun lain hingga batas 10 akun.

### Switch accounts

Gunakan tombol nama akun pada jendela sesi untuk berpindah ke akun lain tanpa kembali ke dashboard.

### Manage accounts

Klik kanan kartu akun pada dashboard untuk mengubah nama, memilih warna, atau menghapus akun. Menghapus akun juga menghapus sesi login akun tersebut dan tindakan ini tidak dapat dibatalkan.

### Check token usage

Klik **Cek token** pada kartu akun. Aplikasi mencoba membaca informasi dari halaman **Settings → General → Usage** pada sesi akun tersebut.

Pembacaan ini bersifat **best-effort**, bukan integrasi API resmi. Jika data tidak terbaca, aplikasi menampilkan status bahwa token belum terbaca, bukan mengarang angka.

## Session Storage & Privacy

Setiap akun menggunakan Electron session partition terpisah (`persist:acc-01` hingga `persist:acc-10`). Data aplikasi disimpan di:

```text
%APPDATA%\Muse Multi-Account
```

Data sesi berada di perangkat pengguna. Jangan membagikan folder data aplikasi karena dapat berisi informasi sesi dan login. Saat menghapus akun, sesi akun tersebut ikut dihapus.

## Known Limitations

- Maksimal 10 akun pada versi saat ini.
- Hanya mendukung Windows 10/11 64-bit.
- Setiap jendela akun menggunakan memori tambahan; penggunaan RAM meningkat seiring jumlah akun yang dibuka.
- Aplikasi bukan produk resmi Muse dan bergantung pada kompatibilitas situs muse.ai.
- Deteksi notifikasi, tombol Enter, dan pembacaan token dapat memerlukan penyesuaian jika Muse mengubah antarmuka web.
- Installer belum memiliki sertifikat code-signing.

## Build from Source

### Requirements

- Windows 10/11 64-bit
- Node.js 22
- npm

### Commands

```bash
git clone https://github.com/teanajakapitana-wq/muse-multi-account-windows.git
cd muse-multi-account-windows
npm ci
npm start
```

Build installer dan portable:

```bash
npm run dist
```

Build output tersedia di folder `dist/`.

## Automated Build

GitHub Actions menjalankan build Windows pada push ke branch `main` ketika file aplikasi, aset, konfigurasi package, atau workflow berubah. Workflow juga dapat dijalankan manual melalui tab **Actions**.

Hasil build berupa installer `.exe` dan paket portable `.zip`, kemudian diunggah ke GitHub Release.

## Project Structure

```text
muse-multi-account-windows/
├── .github/
│   └── workflows/
│       └── build-windows.yml
├── assets/
│   ├── icon-foreground.png
│   ├── icon.ico
│   └── icon.png
├── renderer/
│   ├── index.html
│   ├── renderer.js
│   └── styles.css
├── src/
│   ├── injected/
│   ├── badge.js
│   ├── main.js
│   ├── preload-account.js
│   ├── preload-dashboard.js
│   ├── store.js
│   └── updater.js
├── .gitignore
├── package.json
├── package-lock.json
└── README.md
```

## Contributing

Bug report, ide, dan saran pengembangan dapat disampaikan melalui [GitHub Issues](https://github.com/teanajakapitana-wq/muse-multi-account-windows/issues). Sertakan versi aplikasi, versi Windows, dan langkah untuk mereproduksi masalah. Jangan sertakan password, cookie, token, atau data akun pribadi.

## License

Proyek ini menggunakan lisensi MIT sesuai metadata package.

---

<div align="center">

**Muse Multi-Account — Windows**

<sub>Dark interface · Electric blue identity · Multi-session workflow</sub>

</div>
