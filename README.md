# 🎓 Bun CRUD Mahasiswa

Aplikasi manajemen data mahasiswa berbasis web menggunakan **Bun.js**, **MySQL**, dan **Tailwind CSS**. Backend langsung merender HTML tanpa REST API.

## ✨ Fitur

- CRUD Data Mahasiswa (Create, Read, Update, Delete)
- CRUD Data Jurusan
- Sidebar navigasi admin panel
- UI menggunakan Tailwind CSS

## 🛠️ Teknologi

| Teknologi | Fungsi |
|-----------|--------|
| Bun.js | Runtime backend |
| MySQL | Database |
| Tailwind CSS | UI styling |

## 📁 Struktur Project

```
bun-crud-mahasiswa/
│
├── index.ts          # Server utama & routing
├── db.ts             # Koneksi database
│
├── views/
│   ├── layout.html       # Template layout + sidebar
│   ├── mahasiswa.html    # Halaman list mahasiswa
│   ├── form.html         # Form tambah/edit mahasiswa
│   ├── jurusan.html      # Halaman list jurusan
│   └── jurusan-form.html # Form tambah/edit jurusan
│
├── sql/
│   └── database.sql  # Script database
│
└── public/
```

## Cara Menjalankan

### 1. Clone Repository

```bash
git clone 
cd bun-crud-mahasiswa
```

### 2. Install Bun

```bash
curl -fsSL https://bun.sh/install | bash
```

### 3. Install Dependencies

```bash
bun install
```

### 4. Setup Database

Buka **phpMyAdmin** atau MySQL client, lalu jalankan:

```sql
CREATE DATABASE kampus_pwlsesi6;
USE kampus_pwlsesi6;

CREATE TABLE mahasiswa (
  id INT AUTO_INCREMENT PRIMARY KEY,
  nama VARCHAR(100),
  jurusan VARCHAR(100),
  angkatan INT
);

CREATE TABLE jurusan (
  id INT AUTO_INCREMENT PRIMARY KEY,
  nama_jurusan VARCHAR(100)
);

INSERT INTO mahasiswa (nama, jurusan, angkatan) VALUES
('Andi', 'Sistem Informasi', 2022),
('Siti', 'Informatika', 2023);

INSERT INTO jurusan (nama_jurusan) VALUES
('Sistem Informasi'),
('Informatika'),
('Teknik Komputer');
```

### 5. Konfigurasi Database

Buka file `db.ts` dan sesuaikan konfigurasi:

```typescript
export const db = mysql.createPool({
  host: "localhost",
  user: "root",
  password: "",
  database: "kampus_pwlsesi6"
});
```

### 6. Jalankan Server

```bash
bun run index.ts
```

### 7. Buka Browser

```
http://localhost:3000
```

## 📌 Catatan

- Pastikan **MySQL** sudah berjalan sebelum menjalankan server
- Jika menggunakan **Laragon**, pastikan Laragon sudah distart
- Default MySQL Laragon