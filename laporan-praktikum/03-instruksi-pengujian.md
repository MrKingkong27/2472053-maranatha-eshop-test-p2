# 3. Mempelajari Instruksi Pengujian (`TASK_FOR_YOU.md`)

`TASK_FOR_YOU.md` berisi tugas lanjutan untuk melengkapi proyek dari sisi pengujian. Garis besarnya ada tiga bagian yang disarankan dikerjakan berurutan:

1. Test lengkap mengikuti **piramida testing** (unit → integration → E2E).
2. **CI/CD** dengan GitHub Actions.
3. **Dokumentasi test** di `docs/testing.md`.

Di bagian awal file juga disebutkan cara mengerjakan: fork repo, kerjakan di fork sendiri, repo fork wajib public, dan harus ada riwayat commit progres (repo tanpa commit progres dianggap salin-tempel).

## 3.1 Konsep Piramida Testing

```
        /\        E2E          — 1–2 skenario utama (smoke)
       /  \       Integration  — API + DB nyata (sudah ada, lengkapi)
      /____\      Unit         — fungsi murni & lib (tambahkan, paling banyak)
```

Menurut pemahaman saya, idenya adalah: test yang paling banyak sebaiknya unit test karena cepat dan tidak bergantung pada apa pun; integration test jumlahnya sedang karena butuh database; dan E2E paling sedikit karena paling lambat dan butuh seluruh aplikasi menyala.

Kondisi repository saat ini dibandingkan piramida tersebut:

| Lapisan | Kondisi sekarang |
|---|---|
| Unit | belum ada sama sekali |
| Integration | ada 7 file test + `setup.ts` di `apps/api/tests/` (total 42 test) |
| E2E | belum ada Playwright; hanya `scripts/smoke.sh` |

Jadi bentuk piramidanya sekarang masih terbalik di bagian bawah (unit kosong), dan tugas ini meminta melengkapinya.

## 3.2 Tugas 1a — Unit Test (`apps/api/tests/unit/`)

Targetnya kode yang tidak butuh database. Kebutuhan dan spesifikasi per modul:

| Modul | Yang harus diuji |
|---|---|
| `src/lib/order-code.ts` | format `ORD-` + 8 karakter dan tidak memakai `I/O/0/1`. Karena kodenya acak (pakai `crypto`), yang diuji adalah bentuk dan alfabetnya dengan regex, diulang untuk banyak sampel |
| `src/lib/auth.ts` | `adminToken` sama untuk secret yang sama dan berbeda untuk secret berbeda; `adminPasswordMatches` benar/salah dan tetap aman jika panjang string berbeda |
| `src/lib/member-session.ts` | `memberToken(secret, id)` konsisten; `memberIdFromCookie` mengembalikan id yang benar atau `null` untuk cookie yang salah |
| `src/lib/s3.ts` | `createS3Presigner` dengan mock: menolak content-type selain gambar (`INVALID_CONTENT_TYPE`) dan key berbentuk `products/<uuid>-<nama>` |
| `src/env.ts` | env lengkap menghasilkan objek `Env` yang valid; jika ada yang hilang melempar `env <KEY> is required` |
| `packages/shared` | `createOrderSchema`: email tidak valid, qty > 99, alamat < 10 karakter, dan field harga dari client ikut dibuang |

Konvensi yang diminta: satu file per modul (contoh `tests/unit/order-code.test.ts`), tidak boleh menyentuh DB atau jaringan, dan **tidak boleh meng-import `src/index.ts`** karena file itu langsung membaca env dan membuat koneksi database saat di-import.

## 3.3 Tugas 1b — Integration Test (`apps/api/tests/`)

Test integrasi yang sudah ada memakai MySQL nyata di port 3308 lewat helper di `tests/setup.ts`:

- `setupTestDb()` — set `DATABASE_URL` ke DB test, jalankan migrasi dan seed, buat pool;
- `resetToSeed()` — hapus isi semua tabel lalu seed ulang, mengembalikan id member demo;
- `teardownTestDb()` — menutup pool.

Daftar test yang sudah ada saat saya jalankan:

| File | Jumlah test | Yang diuji |
|---|---|---|
| `admin-auth.test.ts` | 6 | password salah/benar, cookie HttpOnly SameSite, endpoint terlindungi, token dari secret lain, logout |
| `admin-orders.test.ts` | 8 | approve → paid + stok berkurang, approve dua kali → `INVALID_STATE`, stok kurang → `OUT_OF_STOCK`, cancel, filter list |
| `admin-products.test.ts` | 6 | butuh cookie, create, validasi, patch, presign upload (tipe file ditolak/diterima) |
| `db.test.ts` | 4 | seed 8 produk, seed idempoten, `orders.code` unik, member demo |
| `member-auth.test.ts` | 6 | register + cookie, password pendek, login benar/salah, `/me`, logout |
| `orders.test.ts` | 7 | total dihitung server, order member, produk tidak ada/nonaktif, stok kurang, validasi, kode tidak ada |
| `products.test.ts` | 5 | hanya produk aktif, detail, 404, health |

Celah yang diminta untuk dilengkapi:

- retry kode order ketika terjadi tabrakan (`ER_DUP_ENTRY`) — sulit dipicu secara alami, sehingga disarankan memasukkan kode duplikat secara manual atau memisahkan logika generator ke helper yang bisa diuji;
- order dari member yang login harus menyimpan `memberId`, sedangkan order guest `memberId` bernilai `null`;
- update produk oleh admin harus terlihat di list publik dengan nilai baru, dan produk yang diarsipkan (`isActive = false`) hilang dari list publik;
- batas qty: `99` diterima, `100` ditolak; `productId` negatif atau nol → `VALIDATION`;
- `createdAt` dan `paidAt` di response harus berupa string ISO.

Aturan mainnya: tetap memakai pola yang sudah ada, yaitu `buildApp({ pool, env, uploads })` + `app.request(...)`, `resetToSeed()` untuk isolasi antar test, dan token dipalsukan langsung dengan `adminToken`/`memberToken` + nama cookie (bukan login sungguhan). Tidak boleh membuat pola kedua.

## 3.4 Tugas 1c — Component/E2E Test Web dengan Playwright

Langkah persiapan yang diminta:

- `bunx playwright install` lalu membuat `apps/web/playwright.config.ts` dengan `webServer` yang menjalankan `bun run dev` dan `baseURL` `http://localhost:5173`;
- skenario ditaruh di `apps/web/e2e/` dan diuji lewat klik di browser (tidak meng-assert hal internal).

Skenario minimal:

1. halaman Home dan halaman produk menampilkan kartu produk (hasil SSR);
2. tambah produk ke cart → badge bertambah → jumlah tetap ada setelah reload (karena disimpan di `localStorage`);
3. checkout → diarahkan ke `/order/:code` → status `pending` dan instruksi transfer tampil;
4. login admin → approve order → halaman order menampilkan `paid`;
5. register member → login → logout.

Playwright membutuhkan api, web, dan MySQL menyala. Dari kode web saya lihat ada atribut `data-testid="cart-badge"` di `+layout.svelte` yang bisa dipakai sebagai selector untuk skenario nomor 2.

## 3.5 Definisi Selesai untuk Bagian 1

- `cd apps/api && bun test` hijau (unit + integration);
- `bunx playwright test` hijau di `apps/web`;
- svelte-check tanpa error;
- waktu total unit + integration kurang dari 30 detik.

## 3.6 Tugas 2 — CI/CD dengan GitHub Actions

File yang dibuat: `.github/workflows/ci.yml`, dipicu oleh `push` ke `main` dan semua `pull_request`.

- **2a. Job API**: `ubuntu-latest` dengan service `mysql:8` (database `maranatha_test`, port `3308:3306`, healthcheck `mysqladmin ping`), lalu `actions/checkout@v4`, `oven-sh/setup-bun@v2`, `bun install`, dan `cd apps/api && bun test`. Tambahan yang diminta: step typecheck `bunx tsc --noEmit -p apps/api` (script `typecheck` belum ada, jadi perlu ditambahkan di `apps/api/package.json` dan root), menjalankan svelte-check untuk web (di job yang sama atau job `web` terpisah), dan cache `~/.bun/install/cache`.
- **2b. Job E2E** terpisah: nyalakan MySQL, jalankan migrasi dan seed, jalankan aplikasi, lalu `bunx playwright test`; jika gagal, upload screenshot/trace dengan `actions/upload-artifact` (`if: failure()`).
- **2c. CD (opsional)**: build dan push image Docker api dan web ke GHCR saat push ke `main` dengan tag `sha` dan `latest`, deploy (atau dokumentasi langkah manual `docker compose --profile deploy up -d`), dan badge status CI di README.

Definisi selesai: setiap PR memicu CI yang hijau tanpa setup manual, dan jika gagal langkah yang merah terlihat jelas, dengan total waktu di bawah 5 menit.

## 3.7 Tugas 3 — Dokumentasi Test (`docs/testing.md`)

Dokumen ditulis dalam Bahasa Indonesia dan harus berisi:

- **peta test**: tabel file test → apa yang diuji → jenis → kebutuhan (DB/jaringan);
- **cara menjalankan** per jenis test, prasyarat (`docker compose up -d mysql-test`), dan variabel yang relevan (`DATABASE_URL_TEST`, port 3308);
- **cara menulis test baru** dengan contoh dari `tests/admin-auth.test.ts` dan pola Playwright;
- **konvensi penamaan**: `tests/unit/*.test.ts` vs `tests/*.test.ts`, `*.spec.ts` untuk Playwright;
- **kontrak error**: daftar kode error dan bentuk `{ error: "CODE" }` yang harus di-assert persis;
- **pemecahan masalah umum**: `ER_ACCESS_DENIED`, migrasi tidak ditemukan (harus dijalankan dari `apps/api`), port 3308 bentrok, test flaky;
- tautan ke `docs/testing.md` dari README dan `AGENTS.md`.

Definisi selesainya: mahasiswa baru bisa menjalankan dan menambah test hanya dengan membaca dokumen tersebut, dan tidak ada klaim yang bertentangan dengan perilaku kode.

## 3.8 Catatan Saya Setelah Mencoba Menjalankan Test yang Ada

Saya menjalankan test yang sudah ada sesuai instruksi (`cd apps/api && bun test`) untuk memahami kondisi awal sebelum tugas pengujian dikerjakan. Hasilnya **41 pass, 1 fail** dari 42 test (7 file, ±1,8 detik). Beberapa hal yang menurut saya penting diketahui sebelum mengerjakan `TASK_FOR_YOU.md`:

1. **`db.test.ts` gagal jika dijalankan bersama file lain.** Test "products seeded with 8 active rows" mengharapkan 8 produk tetapi menerima 10. Saat file itu dijalankan sendirian (`bun test tests/db.test.ts`) hasilnya 4 pass. Penyebabnya, `admin-products.test.ts` berjalan lebih dulu dan menambah produk, sementara `db.test.ts` tidak memanggil `resetToSeed()` sebelum menghitung. Ini berhubungan langsung dengan poin "test flaky" dan isolasi test di tugas 1b dan 3.
2. **Ada perbedaan antara test approve dan alur order sebenarnya.** Di `admin-orders.test.ts`, item order dimasukkan langsung dengan SQL beserta `product_id`, sehingga test "stock decremented" lulus. Tetapi di `src/routes/orders.ts`, saat order dibuat lewat `POST /api/orders`, item disimpan dengan `productId: null`. Karena di proses approve item yang `productId`-nya `null` dilewati (`continue`), stok produk **tidak berkurang** ketika order yang dibuat dari web di-approve. Saya membuktikannya saat menjalankan `scripts/smoke.sh`: status order menjadi `paid`, tetapi stok produk id 1 tetap 40. Integration test tambahan di tugas 1b (misalnya: buat order lewat API → approve → cek stok) akan menangkap masalah ini.
3. **Perintah svelte-check di dokumentasi salah urutan.** `bun run check --filter web` menghasilkan `Script not found "check"`; yang berhasil adalah `bun run --filter web check`. Hasilnya masih ada **3 error** di `src/hooks.server.ts` (`Module '"@sveltejs/kit"' has no exported member 'Handle'` dan dua error `implicitly has an 'any' type`), jadi syarat "svelte-check tanpa error" di bagian 1d belum terpenuhi pada kondisi awal.
4. **`DATABASE_URL_TEST` di `.env.example` tidak dipakai kode.** URL database test di-*hardcode* di `tests/setup.ts`. Ini perlu ditulis dengan jujur di `docs/testing.md` supaya tidak bertentangan dengan perilaku kode.
5. **Endpoint presign upload hanya teruji lewat test.** Di test, `uploads` diisi presigner palsu, sedangkan `src/index.ts` memanggil `buildApp({ pool, env })` tanpa `uploads`. Saat saya coba `POST /api/admin/uploads/presign` di aplikasi yang berjalan (sudah login admin), API membalas `500 Internal Server Error` dengan log `undefined is not an object (evaluating 'deps.uploads.createPresignedUpload')`.

## 3.9 Perbedaan Format Pengumpulan

Format pengumpulan di `TASK_FOR_YOU.md` (`<NIM> - <nama repo> (harus public)`) berbeda dengan format di lembar praktikum. Untuk praktikum ini saya mengikuti format dari lembar praktikum, yaitu file `NRP - Nama Lengkap.txt` berisi `NRP - Nama Lengkap - Nama Repository - Link GitHub`.
