# Minggu 4 — ORM — Model & Relasi Sequelize

Lanjutan Minggu 3: **endpoint dan bentuk response tidak berubah**, tapi SQL
manual diganti Sequelize. Koleksi Postman Minggu 2 harus tetap hijau tanpa
satu request pun diedit — itu bukti ORM mengganti implementasi tanpa
menyentuh antarmuka.

## Install

1. MySQL yang menyala (cara di [Minggu 3](Minggu-3) — Homebrew, XAMPP/Laragon, atau Docker)
2. Di folder `w4`:

```bash
npm install
cp .env.example .env        # sesuaikan kredensial MySQL
npm run db:migrate          # database soa_minggu4, tabel, data awal
npm run dev                 # http://localhost:3001
```

Langkah pertama setelah menyala: buka `http://localhost:3001/api/v1/buku`
lalu **lihat terminal** — muncul `[SQL] SELECT ...`. Itu Sequelize menulis
SQL kalian. Logging ini adalah alat belajar utama minggu ini; matikan
(`logging: false`) setelah selesai.

## Materi

### Apa yang berubah, apa yang tidak

| Minggu 3 (raw SQL) | Minggu 4 (ORM) |
|---|---|
| `pool.query("SELECT ...")` | `Buku.findAndCountAll({ where, order, limit, offset })` |
| dua query untuk buku + karakter | `findByPk(id, { include })` — satu query JOIN |
| `INSERT INTO ... VALUES (?, ?)` | `Buku.create(value)` |
| `src/data/` (repository) | `src/models/` — repo "dibeli tinggal pakai" |
| whitelist kolom sort | **tetap wajib — tidak hilang di ORM** |

Yang tidak berubah: URL, status code, bentuk response, urutan logika,
pertahanan mass assignment. Satu pengecualian yang disengaja: field virtual
`keterangan` kini dihitung model dan muncul di response — tanpa ada kolomnya.

### Model = peta tabel + perilaku

Satu model mendokumentasikan satu tabel di SATU tempat: tipe kolom
(`DataTypes`), aturan (`validate`), transformasi (`set`/`get`), field
turunan (`VIRTUAL`), dan relasi (`static associate`). Lihat
`src/models/Buku.js` — setiap fitur ada komentarnya.

### Relasi & eager loading

```js
Buku.hasMany(models.Karakter, { foreignKey: "buku_id", as: "karakter" });
Karakter.belongsTo(models.Buku, { foreignKey: "buku_id", as: "buku" });
```

`include: { model: Karakter, as: "karakter" }` menghasilkan SATU query
JOIN. Tanpa `include`, loop manual per baris = **N+1**: 100 buku = 101
round trip. Masalah performa paling umum di kode ORM — dan alasan utama
logging SQL disalin nyala di starter.

### Validasi sekarang tiga lapis

1. Controller (`validate()` manual) → `400` dengan pesan per field
2. Model (`validate`, `unique`) → `SequelizeValidationError` /
   `SequelizeUniqueConstraintError` → diterjemahkan controller jadi `400`/`409`
3. Database (`UNIQUE KEY`, `NOT NULL`) → menangkap dua request bersamaan

Tanpa penerjemahan di controller, input yang salah jadi `500` — padahal
yang salah client. Aturan `4xx` vs `5xx` tetap berlaku.

### Kapan raw query masih diperlukan

CRUD dan relasi → model. Laporan/agregasi kompleks (lihat `statistikBuku`
— bisa ditulis dengan `fn`/`col`, tapi jelasnya tetap versi SQL Minggu 3)
→ `sequelize.query()` dengan `replacements`. ORM bukan pengganti SQL; itu
sebabnya minggu lalu kalian menulisnya manual dulu.

## Mengetes

Koleksi `SOA-Minggu4.postman_collection.json` dijalankan dengan environment
`local` — **28 request, 49 assertion, hijau semua**, request identik dengan
Minggu 2.
