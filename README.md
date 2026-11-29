# intern-link

Platform rekrutmen magang yang menghubungkan mahasiswa dengan HRD perusahaan: satu alur untuk mencari lowongan, melamar, memantau status, dan menjalani wawancara lewat chat real-time.

**Demo:** https://intern-link-ykh2.vercel.app

Frontend Next.js berjalan di Vercel. API PHP + MySQL dan chat server Node + MongoDB berjalan sebagai service terpisah.

## Fitur

**Mahasiswa**

- Profil kampus: universitas, jurusan, semester, bio, dan skill
- Upload CV PDF sekali, dipakai untuk semua lamaran
- Browse dan filter lowongan berdasarkan kata kunci dan jenis kerja
- Lamaran dengan surat motivasi, plus pelacakan status
- Chat wawancara real-time setelah dipanggil HRD

**HRD**

- Profil perusahaan (wajib diisi sebelum bisa memasang lowongan)
- CRUD lowongan: buat, edit, tutup, hapus
- Daftar pelamar per lowongan dengan preview CV di browser
- Catatan internal per kandidat dan perubahan status
- Chat wawancara real-time dengan kandidat

## Tangkapan layar

Landing page:

![Landing page](docs/screenshots/landing.jpg)

| Dashboard HRD | Kelola lowongan |
| --- | --- |
| ![Dashboard HRD](docs/screenshots/dashboard.jpg) | ![Kelola lowongan](docs/screenshots/lowongan.jpg) |

| Review pelamar | Chat wawancara |
| --- | --- |
| ![Review pelamar](docs/screenshots/pelamar.jpg) | ![Chat wawancara](docs/screenshots/chat.jpg) |

| Dashboard mahasiswa | Cari lowongan |
| --- | --- |
| ![Dashboard mahasiswa](docs/screenshots/mahasiswa-dashboard.jpg) | ![Cari lowongan](docs/screenshots/mahasiswa-lowongan.jpg) |

## Arsitektur

```text
Browser
  |
  +-- Next.js 16 (App Router, Tailwind 4)     -> Vercel
  |
  +-- PHP REST API (Bearer token)             -> MySQL  magang_db
  |     Auth, profil, lowongan, lamaran, CV, email
  |
  +-- Node.js + Socket.IO                     -> MongoDB magang_chat
        Chat wawancara real-time
```

Frontend tidak pernah menyentuh database. Semua data lewat PHP API atau chat server, dan token dikirim sebagai header `Authorization: Bearer`.

## Status lamaran

```text
pending -> ditinjau -> dipanggil -> diterima
pending -> ditinjau -> ditolak
pending -> dipanggil -> ditolak
```

Transisi dijaga di backend, bukan di UI. Status `dipanggil` membuat chat room dan mengirim email notifikasi; `diterima` dan `ditolak` menutup room.

## Menjalankan secara lokal

Butuh Node.js 20+, PHP 8.2+ dengan ekstensi `pdo_mysql`, MySQL 8, dan MongoDB 7.

**1. Database**

```bash
mysql -u root -e "CREATE DATABASE IF NOT EXISTS magang_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"
mysql -u root magang_db < backend-php/config/schema.sql
```

MongoDB tidak perlu disiapkan manual, koleksi chat dibuat saat room pertama kali dipakai.

**2. Environment**

Salin `.env.example` menjadi `.env`, lalu sesuaikan:

```env
NEXT_PUBLIC_API_URL=http://localhost:8000
NEXT_PUBLIC_SOCKET_URL=http://localhost:3000
CLIENT_URL=http://localhost:3001
DB_HOST=127.0.0.1
DB_NAME=magang_db
DB_USER=root
DB_PASS=
MONGODB_URI=mongodb://127.0.0.1:27017/magang_chat
NODE_URL=http://127.0.0.1:3000
UPLOAD_DIR=/absolut/path/backend-php/uploads/cv
```

`CLIENT_URL` adalah daftar origin yang diizinkan CORS, dipisah koma. Untuk pengembangan, nilai di `backend-php/.env` dan `backend-node/.env` harus memuat origin frontend lokal.

**3. Jalankan tiga terminal**

```bash
php -S 127.0.0.1:8000 backend-php/index.php
```

```bash
cd backend-node && node index.js
```

```bash
npm install && npm run dev -- --port 3001
```

Cek kesehatan service:

```bash
curl http://127.0.0.1:8000/health   # {"success":true,"data":{"status":"ok"}}
curl http://127.0.0.1:3000/health   # {"status":"ok"}
```

Docker Compose juga tersedia sebagai alternatif kalau MySQL dan MongoDB ingin ikut dalam container.

## API

Base URL: `http://localhost:8000`

| Method | Endpoint | Akses |
| --- | --- | --- |
| `POST` | `/auth/register` | publik |
| `POST` | `/auth/login` | publik |
| `POST` | `/auth/forgot-password` | publik |
| `POST` | `/auth/reset-password` | publik |
| `GET` | `/health` | publik |
| `GET` `PUT` | `/mahasiswa/profil` | mahasiswa |
| `POST` | `/mahasiswa/cv/upload` | mahasiswa |
| `GET` | `/mahasiswa/cv/download` | mahasiswa |
| `GET` | `/mahasiswa/lamaran` | mahasiswa |
| `POST` | `/lamaran` | mahasiswa |
| `GET` | `/hrd/profil` `PUT` | hrd |
| `GET` `POST` | `/hrd/lowongan` | hrd |
| `PUT` `DELETE` | `/hrd/lowongan/{id}` | hrd |
| `GET` | `/hrd/lowongan/{id}/pelamar` | hrd |
| `PUT` | `/hrd/lamaran/{id}/status` | hrd |
| `GET` | `/hrd/cv/{id}` | hrd |
| `GET` | `/lowongan` `/lowongan/{id}` | publik |

Chat server (port 3000): `GET /health`, `GET /api/rooms/{roomId}`, `POST /api/rooms/create`, `PUT /api/rooms/{roomId}/close`, plus event Socket.IO untuk pesan dan presence.

## Catatan implementasi

- Password disimpan dengan `password_hash()` bcrypt; sesi memakai token 32 byte acak dari `random_bytes`.
- Seluruh query memakai prepared statement; tidak ada string SQL yang disusun dari input.
- Upload CV dibatasi PDF maksimal 5 MB dan divalidasi MIME, dengan nama file dibangkitkan server.
- Reset password memakai token sekali pakai yang kedaluwarsa dalam 1 jam.
- Email transaksional dikirim lewat SMTP Resend.

## Struktur

```text
app/                 Next.js App Router (publik, mahasiswa, hrd)
components/          Komponen UI dan chat
lib/                 Klien API, auth, socket, toast
backend-php/         PHP REST API, controller, schema MySQL
backend-node/        Node + Socket.IO chat server, model Mongoose
docs/                Dokumentasi web dan deployment
```

## Dokumentasi lain

- [docs/WEB_DOCUMENTATION.md](docs/WEB_DOCUMENTATION.md) — alur halaman, status lamaran, dan daftar endpoint
- [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md) — deployment Vercel, API, dan chat server
