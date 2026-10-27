# Minggu 8 — API Key, Metering & Rate Limit

Project semester berlanjut. JWT Minggu 7 mengenali pengguna yang login;
API key mengenali aplikasi/developer pemanggil. Minggu ini request yang
memakai API key dicatat dan dibatasi menurut tier.

## Install

Di folder `w8`:

```bash
npm install
cp .env.example .env        # MySQL + secret JWT dari Minggu 7
npm run db:migrate
npm run dev                 # http://localhost:3002
```

> `db:migrate` menjalankan seed yang me-reset data demo lokal. Jangan
> jalankan terhadap database produksi atau data yang ingin dipertahankan.

## Materi

- **JWT vs API key**: JWT mengidentifikasi pengguna; API key mengidentifikasi
  aplikasi. Gunakan header `Authorization: Bearer ...` untuk JWT dan
  `x-api-key: ...` untuk API key.
- **Penerbitan key**: register Minggu 7 membuat API key acak untuk akun.
- **Metering**: `api_log` mencatat pemilik key, endpoint, method, dan waktu.
- **Tier**: `basic` mendapat 5 request per 10 detik; `premium` mendapat 20.
- **Rate limit**: urutan middleware `checkApiKey → rateLimitApi → logApi →
  controller`. Saat kuota habis, response `429` menyertakan `Retry-After`.
- **Billing policy demo**: request yang lolos rate limit dihitung, termasuk
  response controller 4xx/5xx. Key tidak valid dan request 429 tidak dihitung.
  `GET /usage/me` dikecualikan agar pengecekan usage tidak menambah meternya.
- **Batas demo**: query count database mengajarkan konsep; untuk beban
  concurrency produksi perlu limiter atomik (mis. Redis) dan retensi log.

## Endpoint baru

| Method | Path | Fungsi |
|---|---|---|
| GET | `/api/v1/usage/me` | melihat tier dan pemakaian key sendiri |
| GET | `/api/v1/usage/buku` | contoh endpoint billable, perlu `x-api-key` |

## Postman

Impor `w8/postman/SOA-Minggu8.postman_collection.json` dan environment
`local`. Jalankan seluruh collection dari awal: request register menangkap
API key untuk folder metering. Koleksi menguji key hilang/palsu, usage,
lima request basic diterima, lalu request berikutnya ditolak 429 dengan
`Retry-After`.

Mulai Minggu 7 tidak ada tugas mingguan terpisah: fitur API key dan metering
ini memperluas project semester yang sama.
