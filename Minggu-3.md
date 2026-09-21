# Minggu 3 — REST Service dengan MySQL

Lanjutan Minggu 2: **endpoint tidak berubah sama sekali**, tapi data tidak
lagi hilang saat server restart — sekarang di MySQL. Koleksi Postman dari
Minggu 2 harus tetap hijau tanpa satu request pun diedit.

## Install

### 1. MySQL (pilih salah satu)

```bash
# macOS (Homebrew)
brew install mysql && brew services start mysql

# Docker
docker run --name soa-mysql -e MYSQL_ROOT_PASSWORD=root -p 3306:3306 -d mysql:8
```

Windows: [MySQL Installer](https://dev.mysql.com/downloads/installer/)
atau XAMPP/Laragon.

### 2. Project

```bash
npm install
cp .env.example .env        # sesuaikan kredensial MySQL
npm run db:migrate          # buat database, tabel, isi data awal
npm run dev                 # http://localhost:3001
```

## Materi

### Apa yang berubah, apa yang tidak

Yang berubah **hanya isi controller**: array in-memory diganti repository
yang bicara ke MySQL. File routes, struktur folder, status code, dan seluruh
koleksi Postman tetap sama persis — itu bukti kalian membangun antarmuka,
bukan sekadar kode.

### Connection pool

Satu koneksi per request itu mahal. Pool menyimpan koneksi yang hidup dan
menyebarluaskannya — standar untuk aplikasi web dengan database.

### Repository pattern

Semua SQL dikumpulkan di satu lapisan (`src/data/`), controller tidak
menulis SQL sama sekali. Kalau Minggu 4 Sequelize menggantikan SQL manual,
yang diganti hanya lapisan ini.

### Prepared statement & SQL Injection

```js
pool.query("SELECT * FROM buku WHERE judul LIKE ?", [`%${keyword}%`])
```

Nilai dikirim **terpisah** dari SQL, jadi isi variabel tidak pernah bisa
menjadi SQL. `"'; DROP TABLE buku; --"` yang dikirim user hanya jadi teks
yang dicari — bukan perintah.

### Normalisasi

Karakter buku menjadi tabel sendiri dengan foreign key, bukan array JSON di
dalam baris. `ON DELETE CASCADE` membuat penghapusan buku otomatis
membersihkan karakternya.

### Dua lapis validasi

Lapisan pertama (`validate()`) menolak input salah sebelum menyentuh
database dengan pesan yang enak dibaca. Lapisan kedua (`UNIQUE KEY`,
`NOT NULL`) di database menangkap yang lolos — termasuk dua request identik
yang datang nyaris bersamaan. Controller menerjemahkan error database itu
menjadi `409`, bukan `500`.

### async/await

Setiap query database asynchronous. `asyncHandler` membungkus controller
supaya error dari `await` diteruskan ke error handler, bukan menggantung
request.

## Mengetes

Koleksi Postman Minggu 2 dijalankan langsung tanpa diubah — 28 request,
49 assertion, semua hijau. Data sekarang bertahan setelah restart.
