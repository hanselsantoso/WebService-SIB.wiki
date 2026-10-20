# Minggu 7 — Auth & Middleware dengan JWT

Lima minggu pertama, API terbuka. Minggu ini menambah autentikasi
(**siapa kamu?**) dan otorisasi (**kamu boleh apa?**).

## Install & konfigurasi

Di folder `w7`:

```bash
npm install
cp .env.example .env
```

Isi database, lalu buat dua secret JWT acak dan berbeda:

```bash
node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"
```

Jalankan perintah dua kali. Isikan hasilnya sebagai
`ACCESS_TOKEN_SECRET` dan `REFRESH_TOKEN_SECRET` di `.env`. Jangan commit
`.env`. Project menolak start jika secret kosong, placeholder, kurang dari
64 karakter, atau sama.

```bash
npm run db:migrate
npm run dev
```

Akun admin development dari seed: `admin` / `Admin123!`. Jangan gunakan
kredensial demo ini di deployment.

## Materi

- **bcrypt**: password di-hash, bukan dienkripsi. Hash tak bisa dibalik;
  `bcrypt.compare()` menguji tebakan. Salt otomatis membuat hash password
  identik tetap berbeda.
- **JWT**: ditandatangani, bukan dienkripsi. Payload base64 dapat dibaca;
  taruh hanya ID dan role, jangan data rahasia.
- **Access token**: umur 30 detik untuk demonstrasi; dikirim sebagai
  `Authorization: Bearer ...`.
- **Refresh token**: umur 1 hari, disimpan dalam cookie `httpOnly` dan
  `SameSite=Lax`; atribut `Secure` aktif di production.
- **verifyJWT**: menolak tanpa token (401), token tidak sah (403), atau
  memasang `req.pengguna` dan memanggil `next()`.
- **checkRoles**: otorisasi terpisah. Urutan route wajib
  `verifyJWT` lalu `checkRoles("admin")`.
- Login username salah dan password salah memakai pesan sama agar tidak
  memudahkan enumerasi akun. Dummy bcrypt hash mengurangi timing signal.
- Register selalu memberi role `visitor`; client tidak boleh membuat admin.
- Login username tak dikenal tetap menjalankan `bcrypt.compare()` memakai
  dummy hash untuk mengurangi kebocoran lewat perbedaan waktu respons.

Logout membersihkan cookie client, tetapi token yang sudah dicuri masih
berlaku sampai expiry. Pencabutan token sungguhan memerlukan penyimpanan
refresh token atau denylist server-side.

## Endpoint baru

| Method | Path | Materi |
|---|---|---|
| POST | `/api/v1/auth/register` | registrasi + hash password |
| POST | `/api/v1/auth/login` | access token + refresh cookie |
| POST | `/api/v1/auth/refresh` | access token baru |
| POST | `/api/v1/auth/logout` | hapus refresh cookie |
| GET | `/api/v1/auth/rahasia` | contoh admin-only |
| GET | `/api/v1/pengguna/profil` | contoh route JWT-protected |

Materi lengkap: folder [`w7`](https://github.com/hanselsantoso/WebService-SIB/tree/main/w7).

Tidak ada tugas terpisah mulai Minggu 7. Materi ini melanjutkan project
semester yang sudah dibuat; minggu berikutnya menambahkan fitur pada
project yang sama.

Koleksi Postman W7 menjalankan alur register/login/refresh/logout dan
menguji 401, token tidak valid, role admin/visitor. Seed admin hanya untuk
development lokal; ganti atau hapus sebelum deployment.
