# Minggu 5 — Form Validation dengan Joi

Endpoint buku tidak berubah dari Minggu 2-4. Yang berubah: validasi manual
(`validate()` + `aturanBuku`) diganti **schema Joi** — dan bentuk error
tetap sama: objek per field, isinya array. Satu endpoint demo baru:
`POST /api/v1/contoh/validasi`.

## Install

1. MySQL yang menyala (lihat [Minggu 3](Minggu-3))
2. Di folder `w5`:

```bash
npm install
cp .env.example .env        # sesuaikan kredensial MySQL
npm run db:migrate          # database soa_minggu5, tabel, data awal
npm run dev                 # http://localhost:3001
```

## Materi

### Semua error sekaligus

Default Joi berhenti di error pertama. `abortEarly: false` membuat satu
request yang salah di lima field melaporkan kelima-limanya — bedanya
satu form yang bisa diperbaiki sekali kirim vs lima kali bolak-balik.

### Pesan bahasa Indonesia

- `.label("Judul")` — nama field di pesan
- `.messages({ "string.min": "..." })` — pesan per **kode error** Joi

Custom message tidak muncul? Kodenya salah — temukan lewat
`error.details[0].type`.

### Aturan lintas field

Aturan per-field tidak bisa menyatakan hubungan antar field:

- `Joi.ref("pengguna_password")` — konfirmasi harus sama dengan password
- `.with("app_name", "app_token")` — A dikirim → B wajib ikut

### stripUnknown & mass assignment

`stripUnknown: true` membuang field asing (`isAdmin`, `diskon`) dari
`value` — pertahanan mass assignment Minggu 2 kini satu opsi Joi. Lapis di
belakangnya (setter model, constraint DB) tidak dihapus.

### Validasi parsial PATCH

`validasiParsial()` membangun schema baru dari field yang dikirim lewat
`schema.extract()` — label dan pesannya ikut. Field yang tidak dikirim
tidak dianggap error, dan `.default()` tidak boleh menyelinap
(PATCH tanpa stok tidak boleh mengisi stok 0 diam-diam).

### Tiga lapis validasi

1. **Joi** — bentuk & batasan input → `400` + pesan per field
2. **Model Sequelize** (`validate`, `unique`) — penulisan kode yang lolos → `400`/`409`
3. **Database** (`UNIQUE KEY`, `NOT NULL`) — dua request bersamaan → `409`

Lapisan bukan pengulangan; masing-masing menjaga jalur yang berbeda.

## Mengetes

Koleksi `SOA-Minggu5.postman_collection.json` dengan environment `local` —
**34 request, 63 assertion, hijau semua**: 28 request lama identik
Minggu 2-4, plus folder **4 - Validasi Joi** (6 request demo).
