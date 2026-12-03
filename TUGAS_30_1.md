# Jawaban Tugas Praktikum 10 (30.1)

## 1. Hasil Uji Akun & Diary
- Register Akun A (Budi): HTTP 201 | Login A: HTTP 200
- Register Akun B (Siti): HTTP 201 | Login B: HTTP 200
- Diary Akun A dibuat: ID 6 & ID 7 (HTTP 201, 201)
- Diary Akun B dibuat: ID 8 & ID 9 (HTTP 201, 201)
- Update Diary A (ID 6) oleh Akun A: HTTP 200
- Akses lintas akun (Akun B mengakses/mengubah/menghapus Diary A ID 6): GET=404, PUT=404, DELETE=404 (diharapkan 404)
- GET /api/diaries tanpa token: HTTP 401 (diharapkan 401)
- Jumlah diary Akun A: 2 | Jumlah diary Akun B: 2

## 2. Penjelasan Konsep
- **Authentication vs Authorization:** Authentication memverifikasi *siapa* pengguna (login memeriksa email dan password), sedangkan Authorization menentukan *apa yang boleh diakses/dilakukan* pengguna tersebut (memastikan catatan diary hanya bisa dibaca, diubah, atau dihapus oleh pemiliknya).
- **Hashing vs Enkripsi:** Hashing (seperti `bcryptjs`) bersifat satu arah (*irreversible*) untuk mencocokkan password tanpa menyimpan teks asli; enkripsi bersifat dua arah (*reversible*) menggunakan kunci agar data dapat didekripsi kembali.
- **Alasan `WHERE user_id` Diperlukan:** Meskipun JWT sudah memverifikasi identitas (`req.userId`), menyertakan `user_id = ?` pada query SQL (`SELECT`, `UPDATE`, `DELETE`) memastikan operasi data tetap terkunci pada catatan milik pengguna yang sedang login sehingga ID catatan milik pengguna lain tidak dapat diakses atau dimodifikasi.
