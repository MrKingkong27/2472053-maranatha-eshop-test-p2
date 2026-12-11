# 2. Analisis Teknologi yang Digunakan

Versi yang saya tulis di bawah adalah versi yang benar-benar ter-install menurut `bun.lock` (bukan hanya rentang versi di `package.json`).

## 2.1 Ringkasan

| Bagian | Teknologi | Versi terpasang |
|---|---|---|
| Runtime & package manager | Bun | ≥ 1.1 (diuji dengan 1.4.4) |
| Bahasa | TypeScript | 5.9.3 (api, shared), 6.0.3 (web) |
| Frontend framework | SvelteKit | 3.4.1 |
| UI library | Svelte (mode runes) | 5.59.2 |
| Build tool / dev server | Vite | 8.4.0 |
| CSS | Tailwind CSS (+ `@tailwindcss/vite`) | 4.3.5 |
| Adapter deploy web | `@sveltejs/adapter-bun` | 1.0.3 |
| Typecheck web | svelte-check | 4.7.9 |
| Backend framework | Hono | 4.13.23 |
| Database | MySQL | 8 |
| ORM | Drizzle ORM | 0.44.7 |
| Tool migrasi | drizzle-kit | 0.31.11 |
| Driver MySQL | mysql2 | 3.26.0 |
| Validasi data | Zod | 4.6.7 |
| Upload file | AWS SDK v3 (`client-s3`, `s3-presigned-post`) + MinIO | 3.1183.0 |
| Test | `bun:test` (bawaan Bun) | – |
| Container | Docker + Docker Compose | – |

## 2.2 Teknologi Frontend

**SvelteKit** adalah framework aplikasi web berbasis Svelte. Di proyek ini SvelteKit dipakai untuk:

- *routing* berbasis folder (`src/routes/products/[id]/+page.svelte` otomatis menjadi URL `/products/1`, dst.);
- *server-side rendering* (SSR) lewat file `+page.server.ts`, misalnya daftar produk dan status order dirender di server supaya langsung tampil saat halaman dibuka;
- `hooks.server.ts` sebagai *reverse proxy*: semua request ke `/api/*` diteruskan ke backend (`API_INTERNAL_URL`) beserta cookie-nya. Ini dipakai saat production, karena di mode dev peran yang sama dipegang oleh proxy Vite.

**Svelte 5 (runes)**. Di `vite.config.ts` mode runes dipaksa aktif untuk semua file di luar `node_modules`. Jadi state ditulis dengan `$state`, nilai turunan dengan `$derived`, props dengan `$props`, dan efek samping dengan `$effect`. Contohnya di `cart.svelte.ts`, isi keranjang disimpan di `$state<CartMap>({})` lalu ditulis ke `localStorage` dengan key `cart` setiap kali berubah. Jumlah barang di badge header diambil dari getter `cart.count`.

**Vite** adalah dev server dan bundler. Selain menjalankan SvelteKit, Vite di proyek ini punya konfigurasi proxy:

```ts
server: { proxy: { '/api': { target: process.env.API_INTERNAL_URL ?? 'http://localhost:8787', changeOrigin: true } } }
```

sehingga browser cukup memanggil `/api/...` di port 5173 dan Vite yang meneruskannya ke API di port 8787. Dengan cara ini tidak perlu pengaturan CORS dan cookie tetap satu domain.

**Tailwind CSS v4** dipakai untuk styling lewat class utilitas langsung di markup (contoh `rounded-lg border border-neutral-200 p-4`). Di v4 tidak ada `tailwind.config.js`; cukup `@import 'tailwindcss'` di `app.css` dan plugin `@tailwindcss/vite`.

**adapter-bun** mengubah hasil build SvelteKit menjadi server yang dijalankan oleh Bun (`build/index.js`). Adapter ini mewajibkan build dijalankan dengan runtime Bun (`bun run --bun vite build`).

**svelte-check** dipakai untuk pengecekan tipe dan error di file `.svelte` dan `.ts` milik web (script `check`).

Fungsi lain di frontend: `Intl.NumberFormat('id-ID', { currency: 'IDR' })` di `format.ts` untuk menampilkan harga dalam format Rupiah.

## 2.3 Teknologi Backend

**Hono** adalah framework web yang ringan untuk membuat API. Di proyek ini Hono dipakai untuk mendefinisikan route (`routes.get`, `routes.post`, `routes.patch`), mengelompokkan route dengan `app.route("/api", ...)`, membuat middleware (`requireAdmin`), membaca dan menulis cookie (`hono/cookie`), serta mengembalikan JSON (`c.json(...)`). Hono tidak menjalankan server sendiri; `src/index.ts` meng-*export* `{ port, fetch: app.fetch }` dan Bun yang menjalankan server HTTP-nya. Keuntungan lain Hono adalah `app.request()` yang dipakai di test untuk memanggil endpoint tanpa jaringan.

**Zod** dipakai untuk validasi input. Body request diparse dengan `schema.safeParse(...)`; jika gagal, API mengembalikan `400 { error: "VALIDATION" }`. Skema yang sama dipakai juga oleh frontend sebagai tipe TypeScript (lewat `z.infer`), sehingga bentuk data antara web dan api konsisten.

**Modul `crypto`** (bawaan Node/Bun) dipakai untuk keamanan sederhana:

- `createHmac("sha256", secret)` untuk membuat token cookie admin (`admin_session`, berlaku 8 jam) dan member (`member_session`, berlaku 30 hari);
- `timingSafeEqual` untuk membandingkan password admin supaya waktu perbandingan tidak bocor;
- `crypto.getRandomValues` untuk membuat kode order `ORD-` + 8 karakter dari alfabet tanpa huruf/angka yang mirip (`I`, `O`, `0`, `1`).

**`Bun.password`** dipakai untuk meng-*hash* dan memverifikasi password member saat register/login.

**AWS SDK v3 + MinIO** untuk upload gambar produk. API tidak menerima file secara langsung; API hanya membuat *presigned POST* (`createPresignedPost`) dengan batasan tipe file (jpeg/png/webp), ukuran maksimal 5 MB, dan masa berlaku 600 detik. Browser kemudian meng-upload langsung ke S3/MinIO. MinIO adalah penyimpanan objek yang kompatibel dengan API S3, dipakai sebagai pengganti S3 saat development.

## 2.4 Database yang Digunakan

**MySQL 8** adalah database relasional yang menyimpan data produk, member, order, dan item order. Pemilihan database relasional cocok karena ada relasi yang jelas (order punya banyak item, item mengacu ke produk) dan ada kebutuhan **transaksi**. Contohnya saat admin approve, API menjalankan `db.transaction(...)` berisi:

1. `SELECT ... FOR UPDATE` pada order (mengunci baris supaya tidak di-approve dua kali bersamaan);
2. `UPDATE products SET stock = stock - qty WHERE id = ? AND stock >= qty` untuk setiap item (stok tidak bisa jadi negatif);
3. ubah status order menjadi `paid` dan isi `paid_at`.

Jika salah satu langkah gagal (misalnya stok kurang), seluruh transaksi dibatalkan dan API mengembalikan `409 OUT_OF_STOCK`.

Ada dua database: `maranatha` (port 3306) untuk development dan `maranatha_test` (port 3308) khusus untuk test, sehingga test yang menghapus dan mengisi ulang data tidak merusak data development.

## 2.5 ORM / Library Akses Database

**Drizzle ORM** adalah ORM untuk TypeScript. Tabel didefinisikan sebagai kode TypeScript di `schema.ts` (contoh `mysqlTable("products", { ... })`), sehingga hasil query sudah bertipe. Penamaan di kode memakai camelCase (`imageUrl`) sementara kolom di MySQL memakai snake_case (`image_url`). Query ditulis dengan fungsi seperti `db.select().from(schema.products).where(eq(schema.products.isActive, true))`, dan untuk query khusus bisa memakai template `sql\`...\``.

**drizzle-kit** adalah alat CLI pendamping Drizzle untuk membuat file migrasi SQL dari `schema.ts` (hasilnya `drizzle/0000_little_alex_power.sql`) dan menjalankannya (`drizzle-kit migrate`), dengan konfigurasi di `drizzle.config.ts`.

**mysql2** adalah driver yang benar-benar membuka koneksi ke MySQL. Drizzle berjalan di atas *connection pool* dari mysql2 (`createPool`). Pool yang sama diteruskan ke setiap route melalui `deps.pool`.

## 2.6 Runtime dan Package Manager

**Bun** berperan sebagai beberapa alat sekaligus:

| Peran | Pemakaian di proyek |
|---|---|
| Runtime JavaScript/TypeScript | menjalankan `src/index.ts` langsung tanpa compile (`bun run --watch src/index.ts`) |
| Package manager | `bun install` untuk semua workspace, lockfile `bun.lock` |
| Monorepo runner | `bun run --filter '*' dev` menjalankan script di beberapa workspace sekaligus |
| Test runner | `bun test` dengan modul `bun:test` (`describe`, `test`, `expect`, `beforeAll`) |
| Library bawaan | `Bun.password` untuk hash password |
| Bundler | `bun build` (script build api) |

`package.json` root mensyaratkan `"engines": { "bun": ">=1.1" }`, dan `apps/web/.npmrc` berisi `engine-strict=true`. README menegaskan Bun menggantikan kombinasi Node.js + npm, jadi proyek ini tidak memakai `npm install`.

**TypeScript** dipakai di seluruh kode. Di api dan shared tidak ada langkah compile ke JS (`noEmit: true`), karena Bun bisa menjalankan `.ts` secara langsung; TypeScript hanya berperan sebagai pengecekan tipe.

## 2.7 Docker dan Fungsinya dalam Proyek

Docker di proyek ini punya tiga fungsi:

1. **Menyediakan dependensi saat development.** README hanya mewajibkan Docker untuk menjalankan MySQL, jadi mahasiswa tidak perlu meng-install MySQL di laptop. `docker compose up -d mysql` menyalakan database dev, dan `docker compose up -d mysql-test` menyalakan database test di port 3308. Jika ingin mencoba upload gambar, `docker compose --profile dev up -d minio minio-init` menyalakan MinIO dan membuat bucket-nya.
2. **Deployment.** Dengan `docker compose --profile deploy build` lalu `up -d`, seluruh aplikasi berjalan di container: `api` (host port 8788), `web` (host port 3002), dan `migrate-seed` yang menyiapkan tabel dan data contoh. Semua service berkomunikasi lewat network `maranatha-net`, misalnya web memanggil API di `http://api:8787`.
3. **Konsistensi lingkungan.** Image `oven/bun:1` dan `bun install --frozen-lockfile` memastikan versi runtime dan dependensi sama di setiap komputer, sehingga mengurangi masalah "di laptop saya jalan, di laptop lain tidak".

Healthcheck di compose (`mysqladmin ping` untuk MySQL dan fetch `/health` untuk API) dipakai agar service yang bergantung baru dinyalakan setelah service sebelumnya benar-benar siap.

## 2.8 Tools Pendukung Lain

- **`scripts/smoke.sh`** memakai `curl` dan `python3` untuk uji E2E cepat lewat HTTP.
- **Unsplash** sebagai sumber URL gambar produk pada data seed.
- **Git/GitHub** untuk version control; repository ini belum memiliki konfigurasi CI (folder `.github/workflows` belum ada), dan pembuatannya menjadi bagian dari `TASK_FOR_YOU.md`.
