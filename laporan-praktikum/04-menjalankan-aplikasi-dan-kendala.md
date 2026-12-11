# 4. Menjalankan Aplikasi Secara Lokal, Kendala, dan Solusi

## 4.1 Prasyarat

- Bun ≥ 1.1 (saya memakai 1.4.4 di Linux dan 1.4.5 di Windows)
- Docker (untuk MySQL 8 di port 3306 dan 3308)
- Git
- `curl` dan `python3` jika ingin menjalankan `scripts/smoke.sh` (di Windows bisa lewat Git Bash)

## 4.2 Langkah yang Saya Jalankan

Langkah di bawah mengikuti README, ditambah perbaikan untuk kendala yang saya temui (dijelaskan di 4.4).

```bash
# 0. clone repository hasil fork
git clone https://github.com/<username>/2472053-maranatha-eshop-test-p2.git
cd 2472053-maranatha-eshop-test-p2

# 1. nyalakan MySQL dev (3306) dan MySQL test (3308)
docker compose up -d mysql mysql-test

# 2. salin file environment
cp .env.example .env
cp .env apps/api/.env          # tambahan, lihat kendala 2

# 3. install dependensi semua workspace
bun install

# 4. buat tabel + isi data contoh
cd apps/api && bunx drizzle-kit migrate && cd ../..   # pengganti "bun run db:migrate", lihat kendala 1
bun run db:seed

# 5. jalankan api + web
bun run dev
```

Setelah `bun run dev`, log menunjukkan:

```
api dev: Started development server: http://localhost:8787
web dev:   VITE v8.4.0  ready in 681 ms
web dev:   ➜  Local:   http://localhost:5173/
```

## 4.3 Hasil Pengecekan

**Database setelah migrasi dan seed:**

```
Tables_in_maranatha: __drizzle_migrations, members, order_items, orders, products
products: 8 baris (id 1 "Kaos Katun Maranatha" 85000 stok 40, ... id 8 "Gantungan Kunci" 25000 stok 35)
members : 1 baris (demo@maranatha.dev)
```

**API dan halaman web:**

| Pengecekan | Hasil |
|---|---|
| `GET http://localhost:8787/health` | `{"ok":true}` |
| `GET /api/products` | daftar 8 produk dalam JSON |
| Halaman `/`, `/products`, `/products/1`, `/cart`, `/checkout`, `/login`, `/register`, `/admin` | semua HTTP 200 |
| Login admin dengan password salah | `{"error":"WRONG_PASSWORD"}` |
| `GET /api/admin/orders` tanpa cookie | `{"error":"UNAUTHORIZED"}` |
| Login member `demo@maranatha.dev` / `demo1234` | `{"name":"Member Demo"}` |
| Order dengan qty 100 | `{"error":"VALIDATION"}` (batas maksimal 99) |

**Smoke test E2E** (`bash scripts/smoke.sh http://localhost:5173`):

```
order created: ORD-CVLAEPE7
status: paid
SMOKE OK
```

Isi tabel `orders` setelah smoke test: subtotal 85000, shipping_fee 15000, total 100000, status `paid`, `paid_at` terisi. Ini sesuai dengan aturan bahwa ongkir diambil dari `SHIPPING_FLAT_FEE` dan total dihitung di server.

**Test API** (`docker compose up -d mysql-test`, lalu `cd apps/api && bun test`): 42 test, 41 pass, 1 fail (penjelasan di kendala 4).

## 4.4 Kendala yang Ditemui dan Solusi yang Dicoba

### Kendala 1 — `bun run db:migrate` selesai tanpa error, tetapi tabel tidak terbentuk

**Gejala.** `bun run db:migrate` menampilkan `api db:migrate: Exited with code 0`, tetapi langkah berikutnya `bun run db:seed` gagal:

```
error: Table 'maranatha.products' doesn't exist
code: "ER_NO_SUCH_TABLE"
```

**Penyebab.** Script `db:migrate` menjalankan `bun run src/db/migrate.ts`. File tersebut hanya mendefinisikan dan meng-*export* fungsi `runMigrations()`, tetapi tidak memanggilnya. Berbeda dengan `src/seed.ts` yang memiliki blok `if (import.meta.main) { seed()... }`, `migrate.ts` tidak punya blok seperti itu, sehingga file selesai dieksekusi tanpa melakukan apa-apa. Fungsi `runMigrations()` hanya dipanggil dari `tests/setup.ts`, jadi test tetap berjalan normal.

**Solusi yang dicoba.**

1. Menjalankan migrasi memakai drizzle-kit yang sudah ada di devDependencies dan sudah punya `drizzle.config.ts`:
   ```bash
   cd apps/api
   bunx drizzle-kit migrate
   ```
   Hasil: `[✓] migrations applied successfully!`, lalu `bun run db:seed` berhasil (`seed done`). **Solusi ini yang saya pakai.**
2. Alternatif yang juga berhasil saya coba: memanggil fungsinya secara langsung dari folder `apps/api` (butuh `DATABASE_URL`, yang terbaca otomatis dari `apps/api/.env` pada kendala 2):
   ```bash
   bun -e "import { runMigrations } from './src/db/migrate.ts'; await runMigrations()"
   ```

Catatan: masalah yang sama kemungkinan juga terjadi pada service `migrate-seed` di profile `deploy`, karena service itu juga menjalankan `bun run src/db/migrate.ts`.

### Kendala 2 — API berhenti dengan `DATABASE_URL is required`

**Gejala.** Saat `bun run dev`, web menyala di port 5173 tetapi API langsung berhenti:

```
api dev: error: DATABASE_URL is required
      at .../apps/api/src/index.ts:6:23
```

Akibatnya halaman web membalas HTTP 500 karena SSR tidak bisa mengambil data dari API.

**Penyebab.** Bun otomatis membaca file `.env` dari *working directory* saat program dijalankan. Script root `bun run --filter '*' dev` menjalankan script `dev` milik API dari dalam folder `apps/api`, sehingga `.env` yang ada di root tidak terbaca. (Script `db:migrate` dan `db:seed` tidak kena masalah ini karena sudah punya nilai default `DATABASE_URL` di dalam script-nya.)

**Solusi yang dicoba.** Menyalin `.env` ke folder API:

```bash
cp .env apps/api/.env
```

Setelah itu `bun run dev` berhasil dan API menyala di port 8787. File `apps/api/.env` tetap tidak ikut ter-commit karena pola `.env` di `.gitignore` berlaku untuk semua folder.

### Kendala 3 — Perintah svelte-check dari dokumentasi tidak ditemukan

**Gejala.** Perintah `bun run check --filter web` (dari `AGENTS.md` dan `TASK_FOR_YOU.md`) menghasilkan `error: Script not found "check"`.

**Penyebab.** Pada Bun, opsi `--filter` harus ditulis sebelum nama script. Jika ditulis setelahnya, Bun mencari script `check` di `package.json` root, padahal script itu hanya ada di `apps/web/package.json`.

**Solusi yang dicoba.** `bun run --filter web check` (atau `cd apps/web && bun run check`). Perintah berjalan, dengan hasil:

```
ERROR "src/hooks.server.ts" 1:15 "Module '"@sveltejs/kit"' has no exported member 'Handle'."
ERROR "src/hooks.server.ts" 7:40 "Binding element 'event' implicitly has an 'any' type."
ERROR "src/hooks.server.ts" 7:47 "Binding element 'resolve' implicitly has an 'any' type."
COMPLETED 497 FILES 3 ERRORS 0 WARNINGS 1 FILES_WITH_PROBLEMS
```

Error ini hanya pada pengecekan tipe; aplikasi web tetap berjalan normal di mode dev.

### Kendala 4 — 1 test gagal saat seluruh test dijalankan

**Gejala.** `cd apps/api && bun test` menghasilkan 41 pass dan 1 fail:

```
(fail) db schema + seed > products seeded with 8 active rows, unsplash images, positive price
Expected: 8
Received: 10
```

**Penyebab.** Urutan dan isolasi test. File `admin-products.test.ts` dijalankan lebih dulu dan menambah 2 produk ke database test, sedangkan `db.test.ts` langsung menghitung jumlah produk tanpa memanggil `resetToSeed()` terlebih dahulu.

**Solusi yang dicoba.** Menjalankan file tersebut sendirian:

```bash
bun test tests/db.test.ts
# 4 pass, 0 fail
```

Hasilnya lulus, sehingga dapat disimpulkan masalahnya ada di isolasi antar file test, bukan di skema atau seed. Saya tidak mengubah kode test karena perbaikan test termasuk dalam `TASK_FOR_YOU.md` (bagian 1b dan poin "test flaky" di bagian 3).

### Kendala 5 — Stok produk tidak berkurang setelah order di-approve

**Gejala.** Setelah smoke test, order berstatus `paid`, tetapi stok produk id 1 tetap 40 (seharusnya menjadi 39). Isi `order_items`:

```
order_id  product_id  product_name          qty  line_total
1         NULL        Kaos Katun Maranatha  1    85000
```

**Penyebab.** Di `src/routes/orders.ts`, item order disimpan dengan `productId: null`. Di `src/routes/admin-orders.ts`, saat approve, item yang `productId`-nya `null` dilewati (`if (item.productId === null) continue;`), sehingga perintah `UPDATE products SET stock = stock - qty` tidak pernah dijalankan untuk order yang dibuat lewat web. Test `admin-orders.test.ts` tetap lulus karena test tersebut memasukkan item order langsung lewat SQL lengkap dengan `product_id`.

**Tindakan.** Saya mencatat ini sebagai temuan dan tidak mengubah kode aplikasi, karena praktikum ini meminta analisis dan menjalankan aplikasi. Temuan ini relevan untuk tugas integration test di `TASK_FOR_YOU.md` (bagian 1b).

### Kendala 6 — Endpoint upload gambar error 500 saat aplikasi berjalan

**Gejala.** Setelah login admin, `POST /api/admin/uploads/presign` dengan `{"filename":"a.png","contentType":"image/png"}` membalas `Internal Server Error`. Log API:

```
TypeError: undefined is not an object (evaluating 'deps.uploads.createPresignedUpload')
```

**Penyebab.** `src/index.ts` memanggil `buildApp({ pool, env: envFromProcess() })` tanpa properti `uploads`, padahal `admin-products.ts` membutuhkan `deps.uploads`. Fungsi `createS3Presigner` sudah ada di `src/lib/s3.ts` tetapi tidak dipasang di entry point. Di test, endpoint ini lulus karena test memberikan presigner palsu.

**Tindakan.** Dicatat sebagai temuan. Fitur upload gambar tidak dipakai pada alur utama (checkout → approve), sehingga tidak menghalangi aplikasi untuk dijalankan.

## 4.5 Menjalankan di Laptop Windows

Setelah analisis, aplikasi juga saya jalankan di laptop saya sendiri (Windows, PowerShell 5.1, Docker Desktop, Bun 1.4.5). Langkah yang akhirnya berhasil:

```powershell
cd "$HOME\Documents"
git clone https://github.com/MrKingkong27/2472053-maranatha-eshop-test-p2.git
cd 2472053-maranatha-eshop-test-p2

docker compose up -d mysql mysql-test
Copy-Item .env.example .env
Copy-Item .env apps\api\.env
bun install

cd apps\api
bun -e "import { runMigrations } from './src/db/migrate.ts'; await runMigrations(); console.log('migrate done')"
bun run src/seed.ts
cd ..\..
bun run dev
```

Untuk seed saya langsung memakai `bun run src/seed.ts` dari folder `apps/api` (bukan `bun run db:seed`), karena `DATABASE_URL` sudah terbaca dari `apps/api/.env`.

**Hasil di laptop:**

| Pengecekan | Hasil |
|---|---|
| `http://localhost:5173` | halaman Home tampil dengan bagian "Produk Terbaru" (4 produk pertama) |
| `http://localhost:5173/products` | 8 produk tampil dengan nama dan harga sesuai data seed |
| Tambah produk ke cart → Checkout → isi form | diarahkan ke `/order/ORD-...` dengan status `pending` dan instruksi transfer BCA |
| Login `/admin` (password `admin123`) → Approve | order berhasil di-approve |
| Buka lagi halaman order | status berubah menjadi `paid` |

Kendala yang muncul di laptop:

### Kendala 7 — Perintah `bun` tidak dikenali

**Gejala.** `bun install` dan `bunx drizzle-kit migrate` menghasilkan `The term 'bun' is not recognized as the name of a cmdlet, function, script file, or operable program.`

**Penyebab.** Bun belum ter-install di laptop, dan setelah di-install, PowerShell yang sudah terbuka belum membaca PATH yang baru.

**Solusi yang dicoba.** Install Bun dengan `powershell -c "irm bun.sh/install.ps1 | iex"`, lalu membuka ulang PowerShell. Jika masih belum dikenali, menambahkan PATH untuk sesi itu dengan `$env:Path += ";$HOME\.bun\bin"`. Setelah itu `bun --version` menampilkan `1.4.5`.

### Kendala 8 — `docker compose up` gagal karena Docker Engine belum berjalan

**Gejala.** `docker compose up -d mysql mysql-test` gagal dengan pesan yang diakhiri `...dockerDesktopLinuxEngine: The system cannot find the file specified.`

**Penyebab.** Aplikasi Docker Desktop belum dibuka, sehingga Docker Engine belum aktif dan perintah `docker` tidak bisa terhubung ke engine.

**Solusi yang dicoba.** Membuka Docker Desktop dan menunggu sampai di pojok kiri bawah muncul status **Engine running**, lalu menjalankan ulang `docker compose up -d mysql mysql-test`. Pada percobaan pertama image `mysql:8` (±246 MB) diunduh terlebih dahulu.

### Kendala 9 — `bunx drizzle-kit migrate` gagal dengan `PUBLIC_KEY_RETRIEVAL_NOT_ALLOWED`

**Gejala.** Solusi kendala 1 yang berhasil di lingkungan 1 ternyata gagal di laptop:

```
Error: Server requested authentication using caching_sha2_password, which needs the server's RSA public key. ...
code: 'PUBLIC_KEY_RETRIEVAL_NOT_ALLOWED'
```

Karena migrasi gagal, `bun run src/seed.ts` juga gagal dengan `Table 'maranatha.products' doesn't exist`.

**Penyebab.** MySQL 8 di container yang baru dibuat memakai autentikasi `caching_sha2_password`. Tanpa TLS, client harus boleh mengambil public key dari server. Koneksi yang dibuat drizzle-kit tidak mengaktifkan opsi `allowPublicKeyRetrieval`, sedangkan fungsi `runMigrations()` di `src/db/migrate.ts` dan `createDb()` di `src/db/client.ts` sudah memakai `allowPublicKeyRetrieval: true`. Di lingkungan 1 perintah drizzle-kit masih lolos karena MySQL di sana sudah pernah diakses dengan password sebelumnya, sehingga server tidak perlu mengirim public key lagi.

**Solusi yang dicoba.** Memakai alternatif kedua dari kendala 1, yaitu memanggil `runMigrations()` langsung dari folder `apps/api`:

```powershell
bun -e "import { runMigrations } from './src/db/migrate.ts'; await runMigrations(); console.log('migrate done')"
bun run src/seed.ts
```

Hasilnya migrasi dan seed berhasil, lalu `bun run dev` berjalan normal.

### Kendala 10 — Gambar 3 produk tidak tampil

**Gejala.** Di halaman Home dan `/products`, gambar **Tote Bag Kanvas**, **Stiker Pack**, dan **Gantungan Kunci** tidak muncul; yang tampil hanya teks alternatif (nama produk). Gambar 5 produk lainnya tampil normal.

**Penyebab.** URL gambar ketiga produk tersebut di `apps/api/src/seed.ts` sudah tidak tersedia. Saat dibuka langsung di browser, ketiganya membalas HTTP 404:

| Produk | URL di `seed.ts` | Status |
|---|---|---|
| Tote Bag Kanvas | `https://images.unsplash.com/photo-1544816155-12df9643f763?w=800` | 404 |
| Stiker Pack | `https://images.unsplash.com/photo-1572375992501-4d299f48eeaa?w=800` | 404 |
| Gantungan Kunci | `https://images.unsplash.com/photo-1602097635498-4a0b3e0e8b9c?w=800` | 404 |

Sebagai pembanding, URL gambar Mug Keramik (`photo-1514228742587-6b1558fcca3d`) masih bisa dibuka.

**Tindakan.** Dicatat sebagai temuan. Masalah ini hanya memengaruhi tampilan gambar; data produk, cart, checkout, dan approve tetap berjalan normal.

## 4.6 Kesimpulan

Aplikasi berhasil dijalankan secara lokal: database terbentuk dan terisi data contoh, API menyala di port 8787, web menyala di port 5173, semua halaman dapat dibuka, dan alur utama (buat order → admin approve → status `paid`) berhasil diuji dengan `scripts/smoke.sh`. Kendala yang menghalangi proses menjalankan aplikasi (kendala 1, 2, 7, 8, dan 9) dapat diatasi tanpa mengubah kode sumber. Kendala 3–6 dan 10 merupakan temuan dari hasil analisis dan pengujian yang saya catat untuk bahan pengerjaan tugas pengujian selanjutnya.
