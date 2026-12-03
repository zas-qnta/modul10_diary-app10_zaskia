Modul 10 — Diary App (diary-api10 & diary-app10)
Aplikasi catatan harian pribadi berbasis REST API dan aplikasi mobile yang menerapkan autentikasi berbasis JWT, hashing password dengan bcryptjs, serta isolasi data antar pengguna berdasarkan user_id.

Struktur Proyek
Folder utama modul 10 berisi dua bagian proyek, yaitu diary-api10 untuk layanan backend REST API (Express, MySQL, JWT, bcryptjs) dan diary-app10 untuk aplikasi mobile berbasis Expo / React Native serta Redux Toolkit.

Teknologi yang Digunakan
Backend: Node.js, Express, mysql2, cors, dotenv, bcryptjs, jsonwebtoken, nodemon

Database: MySQL (database diary_app10 dengan tabel users dan diaries)

Frontend: React Native, Expo, Expo Router, Redux Toolkit, expo-secure-store

Konfigurasi Database
Gunakan database bernama diary_app10 pada MySQL dengan dua tabel utama:

Tabel users: menyimpan id (primary key auto increment), name, email unik, password_hash, dan created_at.

Tabel diaries: menyimpan id (primary key auto increment), user_id yang berelasi foreign key ke users.id, title, diary_date, body, mood, created_at, dan updated_at.

Menjalankan Backend (diary-api10)
Masuk ke folder diary-api10 lalu pasang paket express versi 5, mysql2, cors, dotenv, bcryptjs, dan jsonwebtoken, serta nodemon sebagai dev dependency.

Siapkan file konfigurasi lingkungan di folder backend yang memuat pengaturan port server, host dan port database, user serta password database, nama database diary_app10, dan nilai JWT_SECRET yang kuat.

Jalankan server pengembangan backend agar layanan berjalan di port 3000.

Menjalankan Frontend (diary-app10)
Masuk ke folder diary-app10 lalu pasang paket expo, @reduxjs/toolkit, dan react-redux, serta modul Expo seperti expo-secure-store, @expo/vector-icons, react-native-safe-area-context, react-native-screens, dan expo-router.

Jalankan proyek Expo dengan pembersihan cache agar aplikasi mobile siap dibuka di perangkat, emulator, atau browser.

Ringkasan Endpoint dan Pengujian
Registrasi akun (POST /api/auth/register): mendaftarkan pengguna baru dengan respons berhasil 201, validasi input tidak lengkap atau tidak sesuai 400, serta penolakan email yang sudah terdaftar 409.

Login akun (POST /api/auth/login): memverifikasi kredensial pengguna dan mengembalikan token JWT dengan status 200.

Profil pengguna aktif (GET /api/auth/me): mengambil data akun yang sedang login menggunakan header Bearer Token dengan status 200, atau 401 apabila token tidak disertakan, tidak valid, atau kedaluwarsa.

Pembuatan catatan (POST /api/diaries): menambahkan catatan harian baru milik pengguna yang terautentikasi dengan status 201.

Daftar catatan pengguna (GET /api/diaries): menampilkan seluruh catatan yang hanya milik pengguna aktif berdasarkan user_id dengan status 200.

Detail, ubah, dan hapus catatan (GET /api/diaries/:id, PUT /api/diaries/:id, DELETE /api/diaries/:id): memproses catatan milik pengguna aktif dengan status 200, serta mengembalikan 404 jika catatan tidak ditemukan atau bukan milik pengguna tersebut.
