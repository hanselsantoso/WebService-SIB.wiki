# Minggu 2 — REST Service Dasar dengan Express

Minggu pertama yang hands-on. Bentuk project yang ditetapkan minggu ini
dipakai ulang sampai Minggu 14: **routes menentukan URL, controllers
menentukan apa yang terjadi**.

## Install

1. Lanjutkan dari [Minggu 1](Minggu-1) — Node, nodemon, VS Code, Postman sudah siap
2. Di folder `w2`:

```bash
npm install
cp .env.example .env
npm run dev          # http://localhost:3001
```

## Materi

### Tiga tempat data masuk

| Sumber | Bentuknya | Untuk apa |
|---|---|---|
| `req.query` | `/buku?keyword=jojo&limit=5` | filter, cari, paging |
| `req.params` | `/buku/3/karakter/2` | menunjuk resource mana |
| `req.body` | isi kiriman, tidak di URL | data yang dibuat/diubah |

Semua yang datang dari HTTP itu **string**: `"40" + 1` adalah `"401"`, dan
`"100" < "45"` adalah `true`. Karena itu `Number()` pada setiap nilai dari
`params`/`query` bukan opsional.

### Satu URL, banyak method

> URL menunjuk **benda**. Method menunjuk **perbuatan** terhadap benda itu.

```text
GET    /api/v1/buku      → daftar
POST   /api/v1/buku      → tambah
GET    /api/v1/buku/1    → satu buku
PUT    /api/v1/buku/1    → ganti seluruhnya
PATCH  /api/v1/buku/1    → ubah sebagian
DELETE /api/v1/buku/1    → hapus
```

Method lain pada path yang sama dijawab **405** beserta header `Allow` —
alamatnya ada, methodnya yang tidak didukung.

### Status code dipilih dengan sengaja

- Daftar kosong hasil pencarian itu **200** (pencarian berhasil, hasilnya nol), sedangkan `/buku/999` itu **404** (resource spesifik tidak ada)
- Data bentrok (judul kembar) itu **409**, bukan 400 — bentuknya benar, keadaannya yang bentrok
- Tidak pernah **200 untuk error** — mesin hanya membaca status line

### Validasi & mass assignment

Validasi manual melaporkan **semua error sekaligus**, dikelompokkan per
field. Menyimpan `req.body` langsung adalah celah **mass assignment** —
field asing seperti `isAdmin` ikut tersimpan. Selalu bangun ulang objek dari
field yang dipilih sendiri.

## Mengetes

Impor `w2/postman/SOA-Minggu2.postman_collection.json` +
`local.postman_environment.json` ke Postman, lalu jalankan Runner —
**28 request, 49 assertion, semua hijau** sebelum kalian mengubah apa pun.
