# Minggu 6 — 3rd Party API dengan Axios

Lima minggu ini service kita hanya MELAYANI. Minggu ini ia juga
MENGINJAK — memanggil API orang lain (Kitsu). Sekarang ada dependensi
yang tidak kita kendalikan, tidak bisa kita perbaiki, dan tidak bisa kita
percepat. Endpoint buku tidak berubah; yang baru: resource `contohAxios`
dan notifikasi webhook. Folder ContohAxios butuh **internet**.

## Install

1. MySQL yang menyala (lihat [Minggu 3](Minggu-3))
2. Di folder `w6`:

```bash
npm install
cp .env.example .env        # sesuaikan kredensial MySQL
npm run db:migrate          # database soa_minggu6, tabel, data awal
npm run dev                 # http://localhost:3001
```

## Materi

### Service sebagai client

Di `buku`, semua kegagalan adalah salah kita atau salah client. Di
`contohAxios`, ada pihak ketiga yang bisa gagal sendirian — karena itu
penanganan errornya berbeda.

### Reshape: kontrak milik kita

Kitsu mengembalikan puluhan field (JSON:API, `data[i].attributes`). Controller memetakan ke DELAPAN field
yang kita pilih (`KONTRAK_ANIME`). Consumer hanya bergantung pada delapan
itu; kalau upstream berubah besok, yang kita perbaiki satu fungsi. Test
Postman **payload upstream tidak bocor** menegakkan kontrak ini — dan
aturan inilah yang nanti membuat API project kalian bukan passthrough.

### Null-safe

```js
trailer: item.attributes?.youtubeVideoId
  ? `https://youtu.be/${item.attributes.youtubeVideoId}` : null
```

Tidak semua anime punya trailer. Tanpa `?.`, satu item tanpa trailer =
500 untuk data yang bukan salah kita. Data pihak ketiga tidak pernah boleh
diasumsikan lengkap.

### Timeout & peta gagal

- `timeout: 5000` WAJIB — tanpa itu, upstream yang menggantung memegang
  request kalian terbuka selamanya.
- Upstream tak menjawab → **504**; upstream menjawab error → **502**;
  upstream melarang (429) → diteruskan; bug kalian → **500**.
- Retry SATU kali hanya untuk 5xx — bad request (4xx) tetap bad request.

### Rahasia di .env

```js
headers: { "X-API-Key": process.env.API_KEY_CUACA }
```

Key di `.env`, placeholder di `.env.example`. Key yang pernah di-commit
adalah key yang harus diganti — public repo dipindai bot terus-menerus.

### Webhook

POST keluar tanpa response yang ditunggu. `kirimNotifikasi()` di
`src/utils/notifikasi.js` — dipanggil TANPA await dari `storeBuku`, catch-nya
sengaja tidak melakukan apa-apa selain log. Buku yang berhasil dibuat tetap
ada walau Discord down. `DISCORD_WEBHOOK_URL` kosong = dilewati diam-diam.

## Mengetes

Koleksi `SOA-Minggu6.postman_collection.json`, environment `local`.
Folder lama hijau seperti Minggu 5; folder **5 - ContohAxios** memanggil
Kitsu — kalau upstream-nya sedang down, response `502` dari endpoint
kalian justru bukti penanganan gagalnya bekerja. Tanpa internet, pakai
`UPSTREAM_ANIME` yang menunjuk ke mock lokal (lihat TUGAS Latihan 7).
