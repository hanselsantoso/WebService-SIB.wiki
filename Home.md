# Praktikum Web Service (SOA) — ISTTS

S1 Sistem Informasi Bisnis · Ong, Hansel Santoso, S.SI., M.Kom.

Mata kuliah ini membangun **web service (REST API)** selama satu semester:
satu domain, struktur project yang sama, endpoint yang **tidak pernah berubah**
sejak Minggu 2 — hanya implementasinya yang berlapis.

## Stack

- **Node.js 24 LTS** + **Express 4**
- **MySQL** — raw query (Minggu 3), Sequelize (Minggu 4)
- **Postman** — satu-satunya "frontend" sepanjang semester

## Alur satu semester

| Minggu | Materi | Tambahan baru |
|---|---|---|
| 1 | [[Pengantar Web Service & Review JavaScript\|Minggu 1]] | Node, nodemon, Postman |
| 2 | [[REST Service Dasar dengan Express\|Minggu 2]] | Express, struktur routes/controllers |
| 3 | [[REST Service dengan MySQL\|Minggu 3]] | mysql2/promise, pool, prepared statement |
| 4 | [[ORM — Model & Relasi Sequelize|Minggu 4]] | Sequelize, associations |
| 5 | [[Form Validation dengan Joi\|Minggu 5]] | Joi |
| 6 | [[3rd Party API dengan Axios\|Minggu 6]] | axios |
| 7 | [[Auth & Middleware dengan JWT|Minggu 7]] | bcryptjs, jsonwebtoken, cookie-parser |
| — | **UTS** | |
| 8 | [[API Key, Metering & Rate Limit|Minggu 8]] | API key, metering, tier quota |
| 9 | Database migration | sequelize-cli, seeders |
| 10 | Dokumentasi Postman & automated testing | examples, newman |
| 11 | File upload dengan multer | multer |
| 12 | Hosting | platform deploy, remote DB |
| 13 | OAuth2 | login pihak ketiga |
| 14 | GraphQL dengan Apollo | @apollo/server |
| — | **UAS** | |

Minggu 9 ke atas: materi menyusul di wiki ini saat folder minggunya dirilis.

## Untuk mahasiswa — repo ini hanya-baca untuk kalian

Repo ini berisi materi dan starter project. Kalian tidak bisa (dan tidak
perlu) commit/push ke sini — cukup `pull` untuk mendapat materi terbaru:

```bash
git clone https://github.com/hanselsantoso/WebService-SIB.git
git pull   # update materi minggu-minggu berikutnya
```

Jika perlu menyimpan salinan project kalian, gunakan **repository sendiri**
di GitHub; jangan push ke repository materi ini. `node_modules/` dan `.env`
tidak pernah masuk git. Mulai Minggu 7 tidak ada tugas mingguan terpisah;
materi hanya melanjutkan project semester yang sama.

## Cara pakai repository

Setiap minggu punya folder (`w1`, `w2`, ...) dengan materi dan source code.
Mulai Minggu 7 tidak ada tugas terpisah: materi berikutnya menambah fitur
ke project semester yang sama.

| File | Isi |
|---|---|
| `README.md` | Cara menjalankan + daftar endpoint |
| `PANDUAN.md` | Cara install + penjelasan materi minggu tersebut |
| `TUGAS.md` | Berkas historis Minggu 2–6; tidak dibuat untuk Minggu 7 ke depan |
| `postman/` | Koleksi Postman untuk mengetes semua endpoint |

## Instalasi umum (sekali di awal semester)

```bash
node --version            # harus v24.x
npm install -g nodemon
```

Plus [VS Code](https://code.visualstudio.com/) dan
[Postman **desktop**](https://www.postman.com/downloads/) — versi web tidak
bisa menjangkau `localhost`. Detail per minggu ada di halaman masing-masing.

## Halaman minggu

- [[Minggu 1]] — Pengantar Web Service & Review JavaScript
- [[Minggu 2]] — REST Service Dasar dengan Express
- [[Minggu 3]] — REST Service dengan MySQL
