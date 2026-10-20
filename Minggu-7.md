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

### Contoh isi access token

Berikut contoh **decoded payload** fiktif, bukan token aktif:

```json
{
  "pengguna": {
    "id": 1,
    "pengguna_nama": "admin",
    "roles": "admin"
  },
  "iat": 1792450000,
  "exp": 1792450030
}
```

`pengguna.id`, `pengguna_nama`, dan `roles` berasal dari akun. `iat`
(`issued at`) dan `exp` (`expiration`) adalah Unix seconds yang dibuat
jsonwebtoken. Access token di project kedaluwarsa 30 detik setelah
diterbitkan.

Header JWT berisi `{"alg":"HS256","typ":"JWT"}`. Bentuk compact:

```text
base64url(header).base64url(payload).base64url(signature)
```

Letaknya saat dikirim lewat HTTP:

```text
Authorization: Bearer <JWT>
                └─────┘└────────────────────────────────────────────┘
                 scheme  token UTUH: SEG1.SEG2.SEG3
                         ├───┘ ├───┘ ├───┘
                         header payload signature
```

`Authorization` adalah nama **HTTP header**. `Bearer` adalah skema
autentikasi, bukan bagian token. Token adalah semua string setelah `Bearer`;
signature merupakan segmen ketiga di dalam token, bukan HTTP header terpisah.

| Lokasi | Isi |
|---|---|
| Response `POST /auth/login` → JSON `accessToken` | JWT utuh: `SEG1.SEG2.SEG3` |
| Request protected route → HTTP `Authorization` | `Bearer ` + JWT utuh |
| JWT segmen 1 (`token.split('.')[0]`) | JWT header, Base64URL dari `{"alg":"HS256","typ":"JWT"}` |
| JWT segmen 2 (`token.split('.')[1]`) | Payload, Base64URL dari JSON pengguna + `iat`/`exp` |
| JWT segmen 3 (`token.split('.')[2]`) | Signature HMAC-SHA256; diverifikasi dengan `ACCESS_TOKEN_SECRET` |

Di Postman, buka response Login untuk melihat `accessToken`, lalu lihat tab
Headers pada request Profil: nilainya harus berbentuk `Bearer eyJ...`.
`eyJ...` adalah awal JWT segmen pertama; titik pertama memulai payload,
titik kedua memulai signature. Decode segmen header dan payload untuk
membaca JSON-nya; signature dipakai untuk verifikasi, bukan untuk
menyembunyikan isi token.

Ketiga bagian dapat dibaca/di-decode; signature bukan enkripsi. Signature
HS256 memakai `ACCESS_TOKEN_SECRET` untuk membuktikan token tidak diubah
dan diterbitkan oleh pihak yang memegang secret. Jangan letakkan password,
hash, API key, atau data pribadi di payload. Kirim token lewat HTTPS:

```http
Authorization: Bearer <accessToken>
```

Refresh token membawa identitas serupa tetapi memakai secret berbeda,
expiry satu hari, dan disimpan dalam cookie `httpOnly`.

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
