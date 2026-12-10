# Nurai Fashion — Next.js

Versi Next.js dari aplikasi sewa gaun Nurai Fashion (sebelumnya Laravel 13 + Inertia/React + Filament).
Desain storefront dipindahkan apa adanya (komponen React + Tailwind CSS v4 yang sama), panel admin Filament
dibangun ulang dengan Next.js + Tailwind.

## Tech stack

| Bagian | Sebelumnya (Laravel) | Sekarang |
| --- | --- | --- |
| Framework | Laravel 13 + Inertia | **Next.js 16** (App Router, Cache Components) |
| UI storefront | React 19 + Tailwind 4 (Vite) | React 19 + **Tailwind CSS 4** (komponen yang sama) |
| Admin panel | Filament 5 | Halaman `/admin` custom (Next.js + Tailwind) |
| Database | MySQL + Eloquent | **PostgreSQL + Drizzle ORM** |
| Session keranjang | Session Laravel | Cookie httpOnly bertanda tangan (JWT, `jose`) |
| Login admin | Filament auth | JWT cookie + bcrypt (hash password Laravel tetap valid) |
| PDF (invoice, refund, laporan) | DomPDF | `@react-pdf/renderer` |
| Konversi gambar ke WEBP | Intervention Image | `sharp` |
| Scheduler `orders:cancel-expired` | Laravel scheduler | Route `/api/cron/cancel-expired-orders` + cron |
| Notifikasi order | Telegram (HTTP) | Telegram (dikirim lewat `after()`, tidak memperlambat checkout) |

## Menjalankan secara lokal

```bash
npm install
cp .env.example .env          # isi SESSION_SECRET & CRON_SECRET (string acak ≥ 32 karakter)
npm run db:push               # buat tabel
npm run db:seed -- admin@email.com "Nama Admin" passwordRahasia
npm run db:sample             # (opsional) data contoh
npm run dev                   # http://localhost:3000, admin di /admin
```

Tanpa server Postgres, `.env.example` memakai **PGlite** (`DATABASE_URL="pglite:./.pglite"`), yaitu Postgres
embedded untuk development. Untuk staging/produksi isi `DATABASE_URL` dengan PostgreSQL sungguhan.
PGlite hanya bisa dibuka satu proses: hentikan `npm run dev` sebelum menjalankan script `db:*`.

## Memindahkan data dari MySQL lama

1. Siapkan database Postgres kosong, isi `DATABASE_URL`, lalu `npm run db:push`.
2. Isi `MYSQL_URL` (database Laravel lama) di `.env`.
3. `npm run db:migrate-mysql` — menyalin semua tabel dengan ID yang sama dan menyetel ulang sequence.
   Datetime MySQL dibaca sebagai Asia/Jakarta (sesuai `config/app.php` Laravel).
4. Salin file upload: `storage/app/public/*` (Laravel) → `storage/uploads/` (di sini). Path gambar di database
   tidak berubah dan tetap dilayani di URL `/storage/...`.
5. Akun admin lama tetap bisa login dengan password yang sama.

## Struktur

```
src/
  app/(store)/…           halaman storefront (Home, Collections, Product, Cart, Checkout, Payment, TnC, About)
  app/api/…               endpoint keranjang, periode sewa, checkout, invoice, cron
  app/admin/…             panel admin (login, dashboard, order, dress, master data, utilities, users)
  app/storage/[...path]   melayani file upload
  views/ Components/ Sections/ Layouts/   UI React dari versi Laravel (dipindahkan apa adanya)
  admin/                  komponen UI admin (Tailwind)
  lib/                    logika bisnis: db, rental (ketersediaan & harga), session, auth, pdf, telegram
scripts/                  seed, data contoh, migrasi MySQL → Postgres
```

`src/lib/inertia.tsx` adalah pengganti kecil untuk `@inertiajs/react` (`router`, `Link`, `usePage`, `Head`),
sehingga komponen lama berjalan hampir tanpa perubahan. File UI hasil pindahan diberi `// @ts-nocheck`
karena aslinya JavaScript tanpa tipe.

## Deploy

**Disarankan:** Vercel (aplikasi) + Supabase (PostgreSQL + Storage) atau Neon (PostgreSQL).

- Set env: `DATABASE_URL`, `SESSION_SECRET`, `CRON_SECRET`, `APP_TIMEZONE`, `TELEGRAM_*`.
  Pooler Supabase mode transaction (port 6543) → `DATABASE_PREPARE=false`.
- **Upload file:** implementasi saat ini menyimpan ke disk (`storage/uploads`). Cocok untuk VPS/Docker
  (`npm run build && npm start`). Untuk Vercel (filesystem tidak persisten) ganti isi `src/lib/storage.ts`
  ke Supabase Storage / S3 / Vercel Blob — fungsi lain tidak perlu diubah.
- **Cron:** panggil `GET /api/cron/cancel-expired-orders` tiap 5 menit dengan header
  `Authorization: Bearer <CRON_SECRET>` (Vercel Cron, GitHub Actions, atau crontab).
- Untuk beberapa instance, set `NEXT_SERVER_ACTIONS_ENCRYPTION_KEY` yang sama di semua instance.

## Perubahan perilaku dibanding versi Laravel

Perbaikan bug yang sengaja dilakukan saat migrasi:

- Minimal hari sewa di keranjang/checkout dulu memakai angka tetap 5 (kolom `min_rental_days` tidak ada di
  tabel dress). Sekarang memakai **Minimal Hari Order** dari Utilities, sama seperti di panel admin.
- Checkout yang gagal validasi dulu berhenti di layar debug (`dd()`). Sekarang error tampil di halaman checkout.
- `addon_total` dulu tidak pernah tersimpan (kolom tidak ada), sehingga invoice menampilkan Add-On Rp0.
  Sekarang tersimpan dan tampil di invoice.
- Batas pemakaian promo (`max_uses`) dulu tidak pernah berlaku karena `used` tidak pernah bertambah.
  Sekarang bertambah setiap order memakai promo (script migrasi menghitung ulang dari data lama).
- Download PDF refund invoice dulu bisa diakses tanpa login. Sekarang wajib login admin.
- Kode order dihitung dari nomor urut terakhir di bulan itu (dulu dari jumlah order, bisa dobel jika ada order dihapus).
- Edit add-on dress tidak lagi menghapus lalu membuat ulang add-on, sehingga referensi add-on di order lama tetap ada.
- Hook React kondisional di `HeroSection` diperbaiki (bisa crash saat banner kosong).

Catatan: halaman pembayaran `/orders/{id}/payment` masih bisa dibuka siapa saja yang tahu ID-nya (sama seperti
versi Laravel). Pertimbangkan memakai token acak di URL bila data pemesan dianggap sensitif.

Halaman "Sales Analytics" Filament (yang merujuk widget yang tidak ada) digabung ke Dashboard.
