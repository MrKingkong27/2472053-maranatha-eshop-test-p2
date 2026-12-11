# Laporan Praktikum: Analisis Aplikasi E-Commerce

| | |
|---|---|
| Nama | Teofilus Juan Puapadang |
| NRP | 2472053 |
| Program Studi | Teknik Informatika, Universitas Kristen Maranatha |
| Repository sumber | https://github.com/ronaldocristover/maranatha-eshop-test-p2 |

Folder ini berisi hasil analisis saya terhadap aplikasi toko online "Maranatha" yang ada di repository sumber. Semua isi laporan saya tulis berdasarkan isi kode dan dokumen di repository, lalu saya cocokkan dengan hasil menjalankan aplikasinya secara lokal (bukan hanya dari README).

## Isi Laporan

1. [Analisis Struktur Repository](01-analisis-struktur-repository.md) (tugas 3a)
2. [Analisis Teknologi yang Digunakan](02-analisis-teknologi.md) (tugas 3b)
3. [Mempelajari Instruksi Pengujian (TASK_FOR_YOU.md)](03-instruksi-pengujian.md) (tugas 3c)
4. [Menjalankan Aplikasi Secara Lokal, Kendala, dan Solusi](04-menjalankan-aplikasi-dan-kendala.md) (bagian Catatan)

## Gambaran Singkat Aplikasi

Aplikasinya adalah toko online sederhana dengan pembayaran transfer bank manual. Alurnya:

1. Pembeli memilih produk, memasukkan ke keranjang (disimpan di `localStorage` browser), lalu checkout dengan mengisi nama, email, telepon, dan alamat.
2. Backend membuat order dengan status `pending` dan menghitung total di server, lalu pembeli diarahkan ke halaman `/order/<kode>` yang berisi instruksi transfer (bank, nomor rekening, atas nama).
3. Admin login di `/admin` memakai satu password dari `.env`, lalu memilih **approve** (status jadi `paid`) atau **cancel** (status jadi `cancelled`).

Proyeknya berbentuk monorepo Bun yang berisi 3 workspace: `apps/api` (backend Hono + MySQL/Drizzle), `apps/web` (frontend SvelteKit), dan `packages/shared` (skema zod dan tipe yang dipakai bersama).

## Lingkungan yang Saya Pakai Saat Menguji

Aplikasi saya jalankan di dua lingkungan. Hasil di bagian 4.1–4.4 berasal dari lingkungan 1, sedangkan bagian 4.5 berisi hasil menjalankan aplikasi di laptop Windows saya.

| Komponen | Lingkungan 1 | Lingkungan 2 (laptop) |
|---|---|---|
| OS | Linux (Ubuntu 24.04) | Windows, PowerShell 5.1 |
| Bun | 1.4.4 | 1.4.5 |
| MySQL | 8.0 (port 3306 untuk dev, 3308 untuk test) | 8 (container Docker Desktop, port 3306 dan 3308) |
