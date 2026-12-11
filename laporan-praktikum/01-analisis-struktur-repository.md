# 1. Analisis Struktur Repository

Repository ini memakai pola **monorepo** dengan fitur *workspaces* dari Bun. Di `package.json` root terdapat:

```json
"workspaces": ["apps/*", "packages/*"]
```

artinya setiap folder di dalam `apps/` dan `packages/` dianggap sebagai satu paket tersendiri, tetapi dependensinya di-install sekali dari root dan dikunci dalam satu file `bun.lock`.

## 1.1 Struktur Root

```
maranatha-eshop-test-p2/
├── apps/
│   ├── api/                 # backend (Hono + MySQL/Drizzle)
│   └── web/                 # frontend (SvelteKit)
├── packages/
│   └── shared/              # skema zod + tipe bersama
├── docs/superpowers/
│   ├── specs/2026-12-02-toko-online-design.md
│   └── plans/2026-12-02-toko-online.md
├── scripts/smoke.sh         # uji E2E cepat pakai curl
├── .env.example             # contoh variabel environment
├── .gitignore
├── docker-compose.yml       # MySQL, MySQL test, MinIO, dan service deploy
├── package.json             # definisi workspace + script root
├── bun.lock                 # lockfile tunggal untuk semua workspace
├── tsconfig.base.json       # konfigurasi TypeScript dasar
├── README.md
├── AGENTS.md
└── TASK_FOR_YOU.md
```

Script yang tersedia di `package.json` root:

| Script | Perintah sebenarnya | Fungsi |
|---|---|---|
| `bun run dev` | `bun run --filter '*' dev` | menjalankan script `dev` di semua workspace (api di :8787, web di :5173) |
| `bun run build` | `bun run --filter '*' build` | build semua workspace |
| `bun run test` | `bun test apps/api/tests` | menjalankan test API dari root |
| `bun run db:migrate` | `bun run --filter api db:migrate` | menjalankan script migrasi milik workspace `api` |
| `bun run db:seed` | `bun run --filter api db:seed` | mengisi data contoh |

`tsconfig.base.json` dipakai bersama oleh `apps/api` dan `packages/shared` (lewat `extends`). Isinya mengaktifkan `strict: true`, `noUncheckedIndexedAccess: true`, `noEmit: true` (TypeScript hanya untuk pengecekan, tidak menghasilkan file JS karena Bun bisa langsung menjalankan `.ts`), `moduleResolution: "bundler"`, dan `types: ["bun-types"]`.

## 1.2 Struktur Direktori Frontend (`apps/web`)

```
apps/web/
├── src/
│   ├── app.html                 # template HTML dasar SvelteKit
│   ├── app.css                  # hanya berisi @import 'tailwindcss'
│   ├── app.d.ts                 # deklarasi tipe global SvelteKit
│   ├── hooks.server.ts          # reverse proxy /api/* ke API (dipakai saat production)
│   ├── lib/
│   │   ├── api.ts               # semua fungsi fetch ke backend
│   │   ├── format.ts            # formatIDR() -> format Rupiah
│   │   ├── index.ts             # (kosong, hanya komentar)
│   │   ├── assets/favicon.svg
│   │   ├── components/
│   │   │   └── ProductCard.svelte   # kartu produk (gambar, nama, harga)
│   │   └── stores/
│   │       ├── cart.svelte.ts       # state keranjang + simpan ke localStorage
│   │       └── member.svelte.ts     # state member yang sedang login
│   └── routes/
│       ├── +layout.svelte       # header (Home, Produk, Cart + badge, Login/Logout) dan footer
│       ├── +error.svelte
│       ├── +page.server.ts      # load 4 produk pertama (featured) secara SSR
│       ├── +page.svelte         # halaman Home
│       ├── products/
│       │   ├── +page.server.ts  # load semua produk aktif (SSR)
│       │   ├── +page.svelte
│       │   └── [id]/
│       │       ├── +page.server.ts  # load detail produk, 404 jika tidak ada
│       │       └── +page.svelte     # detail + tombol tambah ke cart
│       ├── cart/+page.svelte        # isi keranjang (client-side)
│       ├── checkout/+page.svelte    # form checkout + ringkasan
│       ├── order/[code]/
│       │   ├── +page.server.ts      # load order berdasarkan kode (SSR)
│       │   └── +page.svelte         # status order + instruksi transfer
│       ├── login/+page.svelte       # login member
│       ├── register/+page.svelte    # daftar member
│       └── admin/+page.svelte       # login admin + daftar order pending (approve/cancel)
├── static/robots.txt
├── vite.config.ts       # konfigurasi Vite + SvelteKit + Tailwind + proxy /api
├── tsconfig.json        # extends "$app/tsconfig"
├── package.json         # termasuk alias import "#lib" -> ./src/lib
├── .npmrc               # engine-strict=true
├── .gitignore
├── Dockerfile
└── README.md            # README bawaan template "sv" (belum diubah)
```

Beberapa hal yang saya perhatikan dari struktur frontend:

- **Tidak ada `svelte.config.js`.** Konfigurasi SvelteKit (adapter dan `compilerOptions`) ditaruh langsung di dalam `vite.config.ts` pada pemanggilan `sveltekit({...})`. Ini berbeda dari kebanyakan proyek SvelteKit yang biasa saya lihat.
- **Halaman dibagi dua jenis.** Halaman yang punya `+page.server.ts` (`/`, `/products`, `/products/[id]`, `/order/[code]`) datanya diambil di server (SSR) langsung ke API internal. Halaman `/cart`, `/checkout`, `/login`, `/register`, dan `/admin` mengambil data dari browser lewat path relatif `/api/...` di dalam `$effect`.
- **Alias import `#lib`** didefinisikan di bagian `"imports"` pada `apps/web/package.json`, jadi file bisa di-import seperti `import { cart } from '#lib/stores/cart.svelte.ts'`.
- File store diberi akhiran `.svelte.ts` karena memakai *runes* Svelte 5 (`$state`) di luar komponen.

## 1.3 Struktur Direktori Backend (`apps/api`)

```
apps/api/
├── src/
│   ├── index.ts         # entry point: baca DATABASE_URL, buat pool, panggil buildApp, export {port, fetch}
│   ├── app.ts           # buildApp(deps): pasang semua route di bawah /api + middleware admin
│   ├── env.ts           # interface Env + envFromProcess() (validasi env wajib)
│   ├── seed.ts          # isi 8 produk + 1 member demo (dilewati jika produk sudah ada)
│   ├── db/
│   │   ├── schema.ts    # definisi tabel Drizzle
│   │   ├── client.ts    # createDb(url): pool mysql2 + instance drizzle
│   │   └── migrate.ts   # runMigrations(): jalankan migrasi dari folder ./drizzle
│   ├── lib/
│   │   ├── auth.ts            # token & cookie admin, middleware requireAdmin
│   │   ├── member-session.ts  # token & cookie member
│   │   ├── order-code.ts      # generateOrderCode() -> "ORD-XXXXXXXX"
│   │   └── s3.ts              # presigned POST upload ke S3/MinIO
│   └── routes/
│       ├── products.ts        # produk publik
│       ├── orders.ts          # buat & lihat order
│       ├── member-auth.ts     # register/login/logout/me member
│       ├── admin-auth.ts      # login/logout/me admin
│       ├── admin-orders.ts    # daftar, detail, approve, cancel order
│       └── admin-products.ts  # CRUD produk + presign upload
├── drizzle/
│   ├── 0000_little_alex_power.sql   # migrasi pertama (CREATE TABLE)
│   └── meta/ (_journal.json, 0000_snapshot.json)
├── tests/               # 7 file test + setup.ts (bun:test, MySQL nyata di port 3308)
├── drizzle.config.ts    # konfigurasi drizzle-kit
├── tsconfig.json        # extends ../../tsconfig.base.json
├── package.json
└── Dockerfile
```

Pola yang dipakai di backend adalah **dependency injection**. Setiap file route berupa fungsi, misalnya `productRoutes(deps)`, yang menerima objek `deps` berisi `pool` (koneksi MySQL), `env` (konfigurasi), dan `uploads` (presigner S3). Route tidak membaca `process.env` secara langsung. Karena itu di test, `buildApp({ pool, env, uploads })` bisa dipanggil dengan konfigurasi palsu dan diuji lewat `app.request(...)` tanpa membuka port jaringan.

Urutan pemasangan route di `app.ts` sengaja dibuat seperti ini:

```ts
app.route("/api", adminAuthRoutes(deps));          // /admin/login, /logout, /me
app.use("/api/admin/*", requireAdmin(deps.env));   // middleware cek cookie admin
app.route("/api", adminOrderRoutes(deps));
app.route("/api", adminProductRoutes(deps));
```

Route login admin didaftarkan **sebelum** middleware supaya `/api/admin/login` tetap bisa diakses tanpa cookie, sedangkan semua route admin lain yang didaftarkan sesudahnya wajib punya cookie `admin_session`.

Daftar endpoint yang saya temukan dari folder `routes/`:

| Method | Path | Akses | Keterangan |
|---|---|---|---|
| GET | `/health` | publik | cek API hidup, balas `{ ok: true }` |
| GET | `/api/products` | publik | daftar produk yang `isActive = true` |
| GET | `/api/products/:id` | publik | detail produk, 404 jika tidak ada/tidak aktif |
| POST | `/api/orders` | publik | buat order (guest atau member) |
| GET | `/api/orders/:code` | publik | lihat order + instruksi transfer, tanpa email/telepon |
| POST | `/api/auth/register` | publik | daftar member, langsung dapat cookie |
| POST | `/api/auth/login` | publik | login member |
| POST | `/api/auth/logout` | publik | hapus cookie member |
| GET | `/api/auth/me` | cookie member | profil member |
| POST | `/api/admin/login` | publik | login admin dengan password |
| POST | `/api/admin/logout` | publik | hapus cookie admin |
| GET | `/api/admin/me` | cookie admin | cek sesi admin |
| GET | `/api/admin/orders?status=` | cookie admin | daftar order (bisa filter status), termasuk email/telepon |
| GET | `/api/admin/orders/:id` | cookie admin | detail order + item |
| POST | `/api/admin/orders/:id/approve` | cookie admin | `pending` → `paid`, kurangi stok dalam transaksi |
| POST | `/api/admin/orders/:id/cancel` | cookie admin | `pending` → `cancelled` |
| GET | `/api/admin/products` | cookie admin | semua produk (termasuk yang nonaktif) |
| POST | `/api/admin/products` | cookie admin | tambah produk |
| PATCH | `/api/admin/products/:id` | cookie admin | ubah sebagian field produk |
| POST | `/api/admin/uploads/presign` | cookie admin | minta URL upload gambar (S3/MinIO) |

Semua error dikembalikan dengan bentuk yang sama, yaitu `{ "error": "KODE" }`, misalnya `VALIDATION`, `NOT_FOUND`, `UNAUTHORIZED`, `WRONG_PASSWORD`, `WRONG_CREDENTIALS`, `EMAIL_TAKEN`, `PRODUCT_UNAVAILABLE`, `OUT_OF_STOCK`, `INVALID_STATE`, dan `INVALID_CONTENT_TYPE`.

## 1.4 Struktur Shared Package (`packages/shared`)

```
packages/shared/
├── src/index.ts     # satu-satunya file sumber
├── package.json     # name: "shared", exports "." -> ./src/index.ts
└── tsconfig.json
```

Package ini bernama `shared` (bukan `@maranatha/shared`) dan dipasang di api maupun web sebagai dependensi `"shared": "workspace:*"`. Tidak ada proses build; file `.ts` langsung di-import. Karena `exports` hanya mendefinisikan `"."`, semua skema harus diambil dari `import ... from "shared"`.

Isi `src/index.ts`:

| Nama | Jenis | Dipakai untuk |
|---|---|---|
| `productSchema` / `Product` | skema zod + tipe | bentuk data produk |
| `ORDER_STATUSES`, `orderStatusSchema` / `OrderStatus` | array `as const` + enum zod | status `pending`, `paid`, `cancelled` |
| `orderItemSchema` / `OrderItem` | skema + tipe | item di dalam order (snapshot nama & harga) |
| `paymentInfoSchema` / `PaymentInfo` | skema + tipe | info bank untuk transfer |
| `orderSchema` / `Order` | skema + tipe | order versi pembeli (tanpa email/telepon) |
| `adminOrderSchema` / `AdminOrder` | skema + tipe | order versi admin (`orderSchema` + email + telepon) |
| `createOrderSchema` / `CreateOrderInput` | skema + tipe | validasi body `POST /api/orders` |
| `adminProductInputSchema` / `AdminProductInput` | skema + tipe | validasi tambah/ubah produk |

Aturan validasi checkout di `createOrderSchema`: nama 1–120 karakter, email valid maks. 160, telepon 6–30 karakter, alamat 10–500 karakter, `items` 1–50 baris, `productId` bilangan bulat positif, dan `qty` 1–99. Skema ini **tidak** punya field harga, sehingga kalau browser mengirim harga, field itu dibuang oleh zod dan total tetap dihitung ulang di server.

## 1.5 Konfigurasi Database

Database yang dipakai adalah **MySQL 8**. Konfigurasinya tersebar di beberapa file:

| File | Isi terkait database |
|---|---|
| `.env.example` | `DATABASE_URL=mysql://root:root@localhost:3306/maranatha` dan `DATABASE_URL_TEST=mysql://root:root@localhost:3308/maranatha_test` |
| `apps/api/drizzle.config.ts` | `dialect: "mysql"`, `schema: "./src/db/schema.ts"`, `out: "./drizzle"`, URL dari `DATABASE_URL` (default ke localhost:3306) |
| `apps/api/src/db/schema.ts` | definisi 4 tabel |
| `apps/api/src/db/client.ts` | `createPool({ uri, allowPublicKeyRetrieval: true })` lalu dibungkus `drizzle()` |
| `apps/api/src/db/migrate.ts` | fungsi `runMigrations()` yang membaca folder `./drizzle` |
| `apps/api/drizzle/0000_little_alex_power.sql` | SQL hasil generate drizzle-kit |
| `apps/api/package.json` | script `db:migrate` dan `db:seed` dengan default `DATABASE_URL` ke localhost:3306 |
| `apps/api/tests/setup.ts` | URL test di-*hardcode*: `mysql://root:root@localhost:3308/maranatha_test` |
| `docker-compose.yml` | service `mysql` (3306) dan `mysql-test` (3308) |

Opsi `allowPublicKeyRetrieval: true` dipakai karena MySQL 8 secara default memakai autentikasi `caching_sha2_password`, yang tanpa TLS butuh pengambilan public key dari server.

Struktur tabel (dari `schema.ts` dan file migrasi):

| Tabel | Kolom penting | Catatan |
|---|---|---|
| `products` | `id`, `name` (120), `description`, `price`, `stock`, `image_url` (500), `is_active`, `created_at` | `price` dan `stock` bertipe `int unsigned` |
| `members` | `id`, `name`, `email` (unique), `password_hash`, `created_at` | password disimpan dalam bentuk hash |
| `orders` | `id`, `code` (unique, contoh `ORD-CVLAEPE7`), `member_id` (boleh NULL), data pelanggan, `subtotal`, `shipping_fee`, `total`, `status` enum, `created_at`, `paid_at` | `member_id` NULL berarti order guest |
| `order_items` | `id`, `order_id`, `product_id` (boleh NULL), `product_name`, `unit_price`, `qty`, `line_total` | nama & harga disalin (snapshot) saat order dibuat |

Relasi (foreign key):

- `orders.member_id` → `members.id`
- `order_items.order_id` → `orders.id` dengan `ON DELETE CASCADE` (hapus order ikut menghapus itemnya)
- `order_items.product_id` → `products.id` dengan `ON DELETE SET NULL` (jika produk dihapus, riwayat item tetap ada)

Semua nominal uang disimpan sebagai bilangan bulat Rupiah (`int unsigned`), tidak memakai desimal. Selain 4 tabel di atas, drizzle juga membuat tabel `__drizzle_migrations` untuk mencatat migrasi yang sudah dijalankan.

Data seed (`src/seed.ts`) berisi 8 produk (Kaos Katun Maranatha Rp85.000 stok 40, Kemeja Flanel Rp175.000 stok 25, Tote Bag Kanvas, Mug Keramik, Topi Baseball, Hoodie Fleece, Stiker Pack, Gantungan Kunci) dengan gambar dari Unsplash, serta 1 member demo `demo@maranatha.dev` / `demo1234`. Seed akan dilewati jika tabel `products` sudah berisi data.

## 1.6 File Konfigurasi Environment

File environment adalah `.env.example` di root. File ini disalin menjadi `.env` (yang sudah di-ignore oleh `.gitignore`, jadi tidak ikut ter-commit).

| Variabel | Nilai contoh | Dibaca oleh | Wajib? |
|---|---|---|---|
| `API_PORT` | 8787 | `src/index.ts` | tidak (default 8787) |
| `DATABASE_URL` | mysql://root:root@localhost:3306/maranatha | `src/index.ts`, migrate, seed | wajib (API berhenti jika kosong) |
| `DATABASE_URL_TEST` | mysql://...:3308/maranatha_test | – | tidak dipakai kode; test memakai URL hardcode di `tests/setup.ts` |
| `ADMIN_PASSWORD` | admin123 | `env.ts` | wajib |
| `ADMIN_SESSION_SECRET` | ganti-dengan-string-acak-panjang | `env.ts` | wajib (kunci HMAC untuk cookie admin dan member) |
| `SHIPPING_FLAT_FEE` | 15000 | `env.ts` | tidak (default 0) |
| `BANK_NAME`, `BANK_ACCOUNT_NUMBER`, `BANK_ACCOUNT_HOLDER` | BCA, 1234567890, PT Maranatha | `env.ts` | wajib (ditampilkan di instruksi transfer) |
| `S3_BUCKET` | maranatha | `env.ts` | wajib |
| `S3_REGION` | us-east-1 | `env.ts` | tidak (default us-east-1) |
| `S3_ENDPOINT` | http://localhost:9000 | `env.ts` | tidak; jika diisi, client S3 memakai mode path-style (untuk MinIO) |
| `S3_ACCESS_KEY_ID`, `S3_SECRET_ACCESS_KEY` | minioadmin | `env.ts` | wajib |
| `S3_PUBLIC_BASE_URL` | http://localhost:9000/maranatha | `env.ts` | wajib (awalan URL gambar yang bisa diakses browser) |
| `API_INTERNAL_URL` | http://localhost:8787 | `apps/web` (`vite.config.ts`, `lib/api.ts`, `hooks.server.ts`) | tidak (default localhost:8787) |

Fungsi `envFromProcess()` di `env.ts` akan melempar error `env <KEY> is required` saat API start jika salah satu variabel wajib kosong.

## 1.7 File Konfigurasi Docker

Ada tiga file Docker: `docker-compose.yml`, `apps/api/Dockerfile`, dan `apps/web/Dockerfile`.

**`docker-compose.yml`** dibagi menggunakan *profiles*:

| Service | Image / build | Port host | Profile | Fungsi |
|---|---|---|---|---|
| `mysql` | `mysql:8` | 3306 | (default) | database development, data disimpan di volume `mysql_data`, ada healthcheck `mysqladmin ping` |
| `mysql-test` | `mysql:8` | 3308 | (default) | database khusus test, database `maranatha_test`, tanpa volume |
| `minio` | `minio/minio` | 9000, 9001 | `dev` | penyimpanan objek pengganti S3 untuk upload gambar (9001 = console) |
| `minio-init` | `minio/mc` | – | `dev` | membuat bucket `maranatha` dan membuatnya bisa diunduh publik |
| `api` | build `apps/api/Dockerfile` | 8788 → 8787 | `deploy` | backend versi deploy, healthcheck ke `/health` |
| `web` | build `apps/web/Dockerfile` | 3002 → 3000 | `deploy` | frontend versi production, `API_INTERNAL_URL=http://api:8787` |
| `migrate-seed` | build `apps/api/Dockerfile` | – | `deploy` | menjalankan migrasi + seed sekali saat stack dinyalakan |

Service tanpa profile ikut menyala saat `docker compose up`, sedangkan yang ber-profile hanya menyala jika dipanggil dengan `--profile dev` atau `--profile deploy`. Compose juga mendefinisikan volume `mysql_data` dan `minio_data` serta network `maranatha-net` dengan subnet `192.168.96.0/20`. Urutan nyala diatur dengan `depends_on` + `condition: service_healthy` (api menunggu mysql sehat, web menunggu api sehat).

**Dockerfile api dan web** sama-sama memakai base image `oven/bun:1` dengan pola:

1. salin `package.json` root, `bun.lock`, dan `package.json` dari workspace yang dibutuhkan saja;
2. `bun install --frozen-lockfile` (versi dependensi harus persis sama dengan lockfile);
3. baru salin kode sumber `packages/shared` dan app-nya.

Urutan ini membuat layer install dependensi bisa di-*cache*, jadi kalau hanya kode yang berubah, Docker tidak perlu install ulang. Bedanya, Dockerfile web menjalankan `bun run build` (adapter-bun menghasilkan `build/index.js`) dan menjalankan server di port 3000, sedangkan Dockerfile api langsung menjalankan `bun run src/index.ts` di port 8787.

## 1.8 File Dokumentasi dan Instruksi Pengerjaan

| File | Isi |
|---|---|
| `README.md` | penjelasan singkat aplikasi, prasyarat (Bun ≥ 1.1 dan Docker), 5 langkah menjalankan, akun uji coba, alur belanja, struktur proyek, cara menjalankan test, dan cara deploy dengan Docker |
| `AGENTS.md` | panduan teknis yang lebih detail untuk kontributor: perintah development, arsitektur dan alur data, siklus hidup order, model autentikasi, upload, konvensi kode, dan cara testing |
| `TASK_FOR_YOU.md` | daftar tugas latihan: unit test, integration test, E2E Playwright, CI/CD GitHub Actions, dan dokumentasi test (dibahas di bagian 3) |
| `docs/superpowers/specs/2026-12-02-toko-online-design.md` | dokumen desain: tujuan, non-goals, anti-goals, pilihan stack, diagram alur (mermaid), rancangan data |
| `docs/superpowers/plans/2026-12-02-toko-online.md` | rencana implementasi bertahap |
| `apps/web/README.md` | README bawaan template `sv` (belum disesuaikan dengan proyek) |
| `scripts/smoke.sh` | bukan dokumen, tapi berfungsi sebagai instruksi uji cepat: buat order → login admin → approve → cek status `paid` |

Ada beberapa perbedaan kecil antara dokumen dan kode yang saya temukan saat membandingkan:

- Dokumen desain menyebut upload memakai *presigned PUT* (`@aws-sdk/s3-request-presigner`), sedangkan kode di `src/lib/s3.ts` memakai *presigned POST* (`@aws-sdk/s3-presigned-post`). Paket `s3-request-presigner` masih tercantum di `package.json` api tetapi tidak di-import di kode.
- Dokumen desain menyebut ada test Playwright untuk 1 skenario E2E, tetapi di repository belum ada; yang ada hanya `scripts/smoke.sh`. Hal ini juga diakui di `TASK_FOR_YOU.md` (web belum punya test).
- `AGENTS.md` dan `TASK_FOR_YOU.md` menulis perintah `bun run check --filter web`, tetapi di Bun 1.4.4 perintah itu gagal dengan pesan `Script not found "check"`. Urutan yang benar adalah `bun run --filter web check` (lihat bagian 4).
