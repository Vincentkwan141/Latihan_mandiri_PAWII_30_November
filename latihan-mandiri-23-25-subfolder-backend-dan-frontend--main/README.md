# Latihan Mandiri Pertemuan 23–24–25: CRUD Full Stack

Pengerjaan tugas melengkapi fitur edit dan hapus Mahasiswa serta CRUD Program Studi.

## Identitas Diri

- Nama: Vincent Kwan
- NPM: 2428240141

## Stack

- Frontend: React (Vite), React Router, Axios
- Backend: Node.js, Express, JWT, MongoDB (Mongoose)

## Menjalankan Project

1. Pastikan Node.js dan akses MongoDB tersedia.
2. Di folder `backend`, salin `.env.example` menjadi `.env`, lalu isi `MONGODB_URI` dan `JWT_SECRET` dengan nilai milik Anda. Jangan unggah `.env`.
3. Jalankan `npm install` lalu `npm start` di folder `backend`.
4. Daftarkan akun lewat `POST /auth/register`, lalu login melalui aplikasi atau endpoint `POST /auth/login`.
5. Di folder `frontend/react`, salin `.env.example` menjadi `.env` dan sesuaikan `VITE_API_BASE_URL` jika backend tidak berjalan di `http://localhost:3000`.
6. Jalankan `npm install` lalu `npm run dev` di folder `frontend/react`, kemudian buka alamat yang ditampilkan Vite.
7. Daftar Mahasiswa dan Prodi dapat dilihat tanpa login. Operasi tambah, edit, dan hapus memerlukan login.

## Pengujian API Prodi

Impor `backend/Postman/CRUD Prodi - Latihan Mandiri.postman_collection.json` ke Postman. Atur variabel collection `username` dan `password`, jalankan **Login**, lalu jalankan request di folder **Prodi** sesuai urutan. Request yang memerlukan token akan memakai token hasil login.

## Berkas Pengumpulan

Lengkapi collection Postman dengan hasil pengujian di lingkungan Anda dan tambahkan laporan screenshot fitur tambah, edit, dan hapus sebelum dikumpulkan melalui LMS.
