# pam-2026-p5-ifs18005-be

Back-end Delcom Todos menggunakan Ktor (Kotlin).

## Prasyarat
- IntelliJ IDEA
- JDK 17+
- PostgreSQL

## Setup

### 1. Buat database PostgreSQL
```sql
CREATE DATABASE db_pam_p5;
```

Lalu jalankan `data.sql` untuk membuat tabel:
```bash
psql -U postgres -d db_pam_p5 -f data.sql
```

### 2. Konfigurasi environment
Salin `.env.example` menjadi `.env` dan sesuaikan nilai-nilainya:
```bash
cp .env.example .env
```

### 3. Jalankan proyek
Buka di IntelliJ IDEA, tunggu Gradle sync selesai, lalu jalankan `Application.kt`.

Server berjalan di: `http://localhost:8000`

## Struktur API

| Method | Endpoint | Auth | Keterangan |
|--------|----------|------|------------|
| POST | /auth/register | - | Daftar akun |
| POST | /auth/login | - | Login |
| POST | /auth/refresh-token | - | Refresh token |
| POST | /auth/logout | - | Logout |
| GET | /users/me | ✓ | Info akun saya |
| PUT | /users/me | ✓ | Update akun |
| PUT | /users/me/password | ✓ | Ganti password |
| PUT | /users/me/photo | ✓ | Upload foto profil |
| GET | /todos | ✓ | Semua todo saya |
| POST | /todos | ✓ | Tambah todo |
| GET | /todos/{id} | ✓ | Detail todo |
| PUT | /todos/{id} | ✓ | Update todo |
| PUT | /todos/{id}/cover | ✓ | Upload cover todo |
| DELETE | /todos/{id} | ✓ | Hapus todo |

## Testing
Gunakan file `app.http` di IntelliJ IDEA (HTTP Client plugin).

> **Catatan:** Ganti `ifs18005` dengan username kamu di seluruh proyek.
