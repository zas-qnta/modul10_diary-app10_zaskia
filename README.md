<div align="center">

# Diary App

**Aplikasi catatan harian pribadi dengan autentikasi JWT dan isolasi data per pengguna**

Modul Praktikum 10 · Mobile Programming · Teknik Informatika UMMI

## Tentang Proyek

Diary App adalah aplikasi catatan harian pribadi yang terdiri dari **REST API** (`diary-api10`) dan **aplikasi mobile** (`diary-app10`). Setiap pengguna mendaftar, login, lalu mengelola catatannya sendiri. Catatan milik satu pengguna tidak dapat dibaca, diubah, atau dihapus oleh pengguna lain.

Proyek ini dibuat untuk mempelajari tiga hal utama:

| Konsep | Penerapan di proyek ini |
|---|---|
| **Authentication** | Login dengan email dan password, lalu server menerbitkan token JWT |
| **Authorization** | Setiap query diary dibatasi `user_id` yang diambil dari token terverifikasi |
| **Penyimpanan password** | Password di-hash dengan `bcryptjs` (cost 12), tidak pernah disimpan sebagai teks asli |

## Fitur

- Registrasi dan login dengan validasi input di sisi server
- Password disimpan sebagai hash bcrypt, dengan batas 8 karakter hingga 72 byte
- Token JWT (HS256) dengan masa berlaku 1 jam
- CRUD catatan harian dengan mood berupa emoji
- Isolasi data antar pengguna pada tingkat query SQL
- Protected routes pada aplikasi mobile (Expo Router `Stack.Protected`)
- Token disimpan di perangkat dengan `expo-secure-store`
- Logout yang menghapus token dan mereset seluruh state Redux
- Tombol tampilkan/sembunyikan password pada form login dan register

## Teknologi

| Lapisan | Teknologi |
|---|---|
| Backend | Node.js, Express 5, mysql2, cors, dotenv, bcryptjs, jsonwebtoken, nodemon |
| Database | MySQL, database `diary_app10` (tabel `users` dan `diaries`) |
| Mobile | React Native, Expo, Expo Router, Redux Toolkit, react-redux, expo-secure-store, @expo/vector-icons |
| Pengujian | Postman |

## Struktur Proyek

```
modul10/
├── diary-api10/                  # Backend REST API
│   ├── src/
│   │   ├── db.js                 # Koneksi pool MySQL
│   │   ├── auth.js               # Register, login, middleware JWT, profil
│   │   ├── diaries.js            # CRUD catatan (terlindungi)
│   │   └── server.js             # Entry point Express
│   ├── schema.sql                # Skema database
│   ├── .env                      # Konfigurasi lingkungan (jangan di-commit)
│   └── package.json
│
└── diary-app10/                  # Aplikasi mobile
    ├── app/
    │   ├── _layout.tsx           # Redux Provider dan protected routes
    │   ├── (auth)/               # Grup untuk pengguna belum login
    │   │   ├── login.tsx
    │   │   └── register.tsx
    │   └── (private)/            # Grup untuk pengguna sudah login
    │       ├── index.tsx         # Home dan daftar catatan
    │       ├── create.tsx
    │       ├── detail/[id].tsx
    │       └── edit/[id].tsx
    ├── src/
    │   ├── api.ts                # Pemanggil API dan tipe data
    │   ├── session.ts            # Penyimpanan token (SecureStore)
    │   ├── authSlice.ts          # State autentikasi
    │   ├── diarySlice.ts         # State dan thunk CRUD diary
    │   ├── store.ts              # Konfigurasi Redux store
    │   └── ui.tsx                # Komponen dan gaya bersama
    └── .env                      # Alamat API
```

## Alur Kerja

```
Login  ──►  Express  ──►  MySQL (cek hash bcrypt)
                 │
                 ◄── JWT bertanda tangan

React Native ──►  Authorization: Bearer <token>
                 │
                 ▼
          Middleware JWT  ──►  req.userId
                 │
                 ▼
          MySQL (WHERE user_id = ?)  ──►  JSON  ──►  Redux  ──►  UI
```

## Prasyarat

- Node.js LTS (disarankan 22 atau lebih baru) dan npm
- MySQL Server (atau XAMPP) yang sedang aktif
- Postman Desktop untuk pengujian API
- Expo Go atau emulator Android, atau cukup browser di laptop

## Konfigurasi Database

Database bernama `diary_app10` memakai karakter set `utf8mb4` agar emoji pada kolom `mood` dapat tersimpan.

**Tabel `users`**

| Kolom | Tipe | Keterangan |
|---|---|---|
| `id` | INT, auto increment | Primary key |
| `name` | VARCHAR(100) | Nama pengguna |
| `email` | VARCHAR(254) | Unik |
| `password_hash` | VARCHAR(255) | Hash bcrypt |
| `created_at` | TIMESTAMP | Waktu pendaftaran |

**Tabel `diaries`**

| Kolom | Tipe | Keterangan |
|---|---|---|
| `id` | INT, auto increment | Primary key |
| `user_id` | INT | Foreign key ke `users.id` |
| `title` | VARCHAR(150) | Judul catatan |
| `diary_date` | DATE | Tanggal catatan |
| `body` | TEXT | Isi catatan |
| `mood` | VARCHAR(20) | Emoji atau teks singkat, default 🙂 |
| `created_at` | TIMESTAMP | Waktu dibuat |

Relasi: satu pengguna memiliki banyak catatan (`users.id` 1 → N `diaries.user_id`).

Jalankan skema dengan MySQL Workbench (File → Open SQL Script) atau lewat terminal:

```bash
mysql -u root -p < diary-api10/schema.sql
```

## Menjalankan Backend

```bash
cd diary-api10
npm install
```

Jika memulai dari project kosong, paket yang dipasang adalah:

```bash
npm install express@5 mysql2 cors dotenv bcryptjs jsonwebtoken
npm install -D nodemon
npm pkg set type=module
```

Buat file `.env` di folder `diary-api10`:

```env
PORT=3000
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=
DB_NAME=diary_app10
JWT_SECRET=isi_dengan_string_acak_minimal_32_karakter
```

Buat nilai `JWT_SECRET` yang kuat dengan perintah berikut, lalu salin hasilnya ke `.env`:

```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

Jalankan server pengembangan:

```bash
npm run dev
```

Server aktif di `http://localhost:3000`. Buka `http://localhost:3000/health` untuk memastikan server dan database terhubung. Responsnya `{"status":"ok"}`.

> **Catatan:** server menolak berjalan jika `JWT_SECRET` kosong, kurang dari 32 karakter, atau masih berupa nilai contoh.

## Menjalankan Aplikasi Mobile

```bash
cd diary-app10
npm install
```

Jika memulai dari project baru:

```bash
npx create-expo-app@latest diary-app10 --template tabs
cd diary-app10
npm install @reduxjs/toolkit react-redux
npx expo install expo-secure-store @expo/vector-icons
```

Buat file `.env` di folder `diary-app10`. Nilainya bergantung pada tempat aplikasi dijalankan:

| Target | `EXPO_PUBLIC_API_URL` |
|---|---|
| Browser di laptop | `http://localhost:3000` |
| Emulator Android | `http://10.0.2.2:3000` |
| HP fisik (satu Wi-Fi dengan laptop) | `http://IP-LAPTOP:3000` (cek dengan `ipconfig`) |

```env
EXPO_PUBLIC_API_URL=http://localhost:3000
```

Jalankan Expo dengan membersihkan cache:

```bash
npx expo start -c
```

Tekan `w` untuk membuka di browser, `a` untuk emulator Android, atau pindai kode QR dengan Expo Go.

> **Catatan:** `Stack.Protected` membutuhkan Expo SDK 53 atau lebih baru. Di web, token hanya disimpan di memori sehingga reload browser memerlukan login ulang. Di perangkat native, sesi dipulihkan dari SecureStore.

## Ringkasan Endpoint

Semua endpoint di bawah `/api/diaries` dan `/api/auth/me` membutuhkan header `Authorization: Bearer <token>`.

| Method | Endpoint | Token | Fungsi | Status |
|---|---|:---:|---|---|
| GET | `/health` | Tidak | Memeriksa server dan database | 200 |
| POST | `/api/auth/register` | Tidak | Mendaftarkan akun baru | 201, 400, 409 |
| POST | `/api/auth/login` | Tidak | Login dan menerima token JWT | 200, 401 |
| GET | `/api/auth/me` | Ya | Profil pengguna yang sedang login | 200, 401 |
| GET | `/api/diaries` | Ya | Daftar catatan milik pengguna | 200, 401 |
| GET | `/api/diaries/:id` | Ya | Detail satu catatan | 200, 401, 404 |
| POST | `/api/diaries` | Ya | Membuat catatan baru | 201, 400, 401 |
| PUT | `/api/diaries/:id` | Ya | Mengubah catatan (data lengkap) | 200, 400, 401, 404 |
| DELETE | `/api/diaries/:id` | Ya | Menghapus catatan | 200, 401, 404 |

Respons `404` pada `/api/diaries/:id` berarti catatan tidak ditemukan **atau** bukan milik pengguna tersebut. Server sengaja tidak membedakan keduanya agar keberadaan catatan orang lain tidak terbuka.

### Contoh Penggunaan

**Register**

```http
POST /api/auth/register
Content-Type: application/json

{
  "name": "Budi",
  "email": "budi@example.com",
  "password": "Latihan123!"
}
```

```json
{ "id": 1, "name": "Budi", "email": "budi@example.com" }
```

**Login**

```http
POST /api/auth/login
Content-Type: application/json

{
  "email": "budi@example.com",
  "password": "Latihan123!"
}
```

```json
{
  "token": "<jwt>",
  "user": { "id": 1, "name": "Budi", "email": "budi@example.com" }
}
```

**Membuat catatan**

```http
POST /api/diaries
Authorization: Bearer <token>
Content-Type: application/json

{
  "title": "Belajar JWT",
  "diary_date": "2026-12-03",
  "body": "Catatan pribadi di Postman.",
  "mood": "😊"
}
```

```json
{
  "id": 12,
  "user_id": 1,
  "title": "Belajar JWT",
  "diary_date": "2026-12-03",
  "body": "Catatan pribadi di Postman.",
  "mood": "😊",
  "created_at": "2026-12-03 09:27:21"
}
```

Field `user_id` tidak dikirim oleh client. Server mengisinya dari token.

## Keamanan

- **Hashing, bukan enkripsi.** Password di-hash dengan bcrypt (cost 12, salt otomatis), sehingga tidak dapat dikembalikan ke bentuk asli.
- **Parameterized query.** Semua query memakai placeholder `?` sehingga input pengguna tidak digabung ke string SQL.
- **Isolasi data.** Query `SELECT`, `UPDATE`, dan `DELETE` pada diary selalu memakai `WHERE id = ? AND user_id = ?`.
- **Identitas dari token.** `user_id` diambil dari token yang sudah diverifikasi, bukan dari body request.
- **Payload JWT minimal.** Token hanya membawa ID pengguna, tanpa password.
- **Respons bersih.** Hash password tidak pernah dikirim ke client.
- **Rahasia di luar repositori.** `.env` masuk `.gitignore`, dan `JWT_SECRET` tidak boleh dimasukkan ke aplikasi mobile.

## Pengujian dengan Postman

1. Buat collection baru, lalu uji `GET /health`.
2. `POST /api/auth/register` dengan akun contoh. Hasilnya `201`. Ulangi dengan email yang sama, hasilnya `409`.
3. `POST /api/auth/login`, lalu salin nilai `token` saja, tanpa tanda kutip.
4. Pada request berikutnya, buka tab Authorization, pilih **Bearer Token**, dan tempel token. Jangan mengetik kata `Bearer` di kotak Token.
5. Uji `GET /api/auth/me`, lalu seluruh operasi CRUD pada `/api/diaries`.
6. Tes negatif:
   - Request tanpa token menghasilkan `401`.
   - Token yang diubah satu karakternya menghasilkan `401`.
   - Mengakses catatan milik akun lain menghasilkan `404`.

## Pemecahan Masalah

| Masalah | Solusi |
|---|---|
| `Cannot find module` | Pastikan terminal berada di folder yang benar, lalu jalankan `npm install` |
| `Access denied` atau error 500 | Periksa service MySQL dan isi `.env` backend |
| `EADDRINUSE` | Hentikan server lama di port 3000, atau ubah port di kedua `.env` |
| `JWT_SECRET belum dikonfigurasi` | Isi `JWT_SECRET` dengan string acak minimal 32 karakter |
| `Network request failed` | Periksa IP, Wi-Fi, firewall, dan buka `/health` dari perangkat |
| `Unmatched Route` | Pastikan hanya ada satu folder `app` (bukan `src/app`) dan nama `[id].tsx` benar |
| `Stack.Protected` tidak dikenal | Gunakan Expo SDK 53 atau lebih baru |
| Emoji gagal tersimpan | Pastikan database dan tabel memakai `utf8mb4` |
| `401` pada semua request | Login ulang, lalu periksa format Bearer dan nilai `JWT_SECRET` |

## Batasan

Proyek ini adalah bahan latihan dan belum layak untuk produksi. Hal yang belum ada:

- HTTPS
- Pembatasan percobaan login (rate limiting)
- Refresh token dan pencabutan token di server. Logout hanya menghapus token di client, sehingga token yang sudah disalin tetap berlaku sampai kedaluwarsa.
- Reset password
- CORS masih terbuka untuk memudahkan praktikum lokal

Tambahkan hal-hal tersebut serta audit keamanan sebelum aplikasi dipakai secara nyata.
