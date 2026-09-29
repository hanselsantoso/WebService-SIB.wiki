# Minggu 1 — Pengantar Web Service & Review JavaScript

Bagian paling ringan sekaligus paling menentukan: **belum ada Express yang
ditulis mahasiswa**, tapi semua fitur JavaScript yang dipakai setiap minggu
setelahnya direview di sini.

## Install

1. **Node.js 24 LTS** dari [nodejs.org](https://nodejs.org) → cek dengan `node --version`
2. **nodemon** — `npm install -g nodemon`
3. **VS Code** — extension yang direkomendasikan:
   *Node.js Extension Pack*, *node-snippets*, *JavaScript (ES6) code
   snippets*, *JavaScript Booster*, *Prettier*
4. **Postman desktop** dari [postman.com/downloads](https://www.postman.com/downloads/) — buat akun gratis. **Jangan versi web**, karena tidak bisa menjangkau `localhost`.

## Materi

### Apa itu web service

Buka `https://kitsu.io/api/edge/anime?filter%5Btext%5D=jojo&page%5Blimit%5D=3` — tidak ada halaman,
hanya JSON. Itulah web service. Lewat DevTools → Network, kenali delapan
bagian anatomi pertukaran HTTP: method, URL, query parameters, request
headers, status code, response headers, response body, response time.

Pengguna web service adalah **program lain**, bukan manusia — karena itu
selama satu semester tidak ada frontend.

### HTTP verb & status code

| Verb | Artinya | | Kode | Artinya |
|---|---|---|---|---|
| GET | membaca | | 200 | OK |
| POST | membuat | | 201 | Created |
| PUT | mengganti seluruhnya | | 400 | client salah |
| PATCH | mengubah sebagian | | 401 | tidak terautentikasi |
| DELETE | menghapus | | 404 | tidak ada |

> `4xx` = **client yang salah**, `5xx` = **kalian yang salah**. Service yang
> menjawab `200` untuk error itu berbohong pada setiap mesin yang memanggilnya.

### Review JavaScript

`let`/`const`, template literal, arrow function, destructuring, default
value, spread — semua direview. Lalu empat **array functions** yang dipakai
di setiap controller mulai Minggu 2:

- `map` — transformasi setiap elemen
- `find` — match **pertama**, atau `undefined`
- `filter` — semua match, selalu array (mungkin kosong)
- `reduce` — melipat array menjadi satu nilai

### async/await — pandangan pertama

Cukup intuisinya: kode asynchronous tidak berjalan berurutan baris demi
baris. `await` berhenti di tempatnya sampai nilai siap. Minggu 3 konsep ini
menjadi wajib karena setiap query database asynchronous.

## Demo

Folder `w1` di repository berisi demo kecil Express (tanpa database):

```bash
npm install && npm run dev    # http://localhost:3000
```

Tidak ada tugas yang dikumpulkan minggu ini.
