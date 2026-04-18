Berikut **README.md siap copas** untuk proyek kamu 👇

---

```markdown
# 📚 Smart Library API

REST API sederhana untuk sistem perpustakaan digital yang dibangun menggunakan **Node.js**, **Express**, dan **PostgreSQL (Neon Database)**. API ini mendukung fitur manajemen penulis, kategori, anggota, buku, dan peminjaman.

---

## 🚀 Fitur Utama

- CRUD Author (Penulis)
- CRUD Category (Kategori)
- CRUD Member (Anggota)
- CRUD Book (Buku)
- Loan System (Peminjaman Buku)
- Auto update stok buku saat dipinjam

---

## 🛠️ Teknologi

- Node.js
- Express.js
- PostgreSQL (Neon)
- dotenv
- nodemon

---

## 📁 Struktur Folder

```

src/
├── controllers/
├── models/
├── routes/
└── index.js

````

---

## ⚙️ Instalasi & Setup

1. Clone repository:

```bash
git clone https://github.com/USERNAME/smart-library-api.git
cd smart-library-api
````

2. Install dependencies:

```bash
npm install
```

3. Buat file `.env`:

```env
DATABASE_URL=your_database_url_here
PORT=3000
```

4. Jalankan server:

```bash
npm run dev
```

Server akan berjalan di:

```
http://localhost:3000
```

---

## 📌 Endpoint API

### 🔹 Authors

* GET `/api/authors`
* POST `/api/authors`

### 🔹 Categories

* GET `/api/categories`
* POST `/api/categories`

### 🔹 Members

* GET `/api/members`
* POST `/api/members`

### 🔹 Books

* GET `/api/books`
* POST `/api/books`

### 🔹 Loans

* POST `/api/loans`

---

## 🧪 Contoh Request

### ➕ Tambah Author

```json
POST /api/authors
{
  "name": "Tere Liye",
  "nationality": "Indonesia"
}
```

---

### ➕ Tambah Book

```json
POST /api/books
{
  "isbn": "978-12345",
  "title": "Bumi",
  "author_id": "UUID_AUTHOR",
  "category_id": "UUID_CATEGORY",
  "total_copies": 5
}
```

---

### ➕ Peminjaman Buku

```json
POST /api/loans
{
  "book_id": "UUID_BOOK",
  "member_id": "UUID_MEMBER",
  "due_date": "2026-04-30"
}
```

---

## 🌐 Deployment

API ini dapat dideploy menggunakan **Vercel**:

1. Push project ke GitHub
2. Import project di Vercel
3. Tambahkan Environment Variable:

   * `DATABASE_URL`
4. Deploy

---

## ⚠️ Catatan

* Pastikan database sudah terhubung dengan benar
* Gunakan UUID hasil POST untuk relasi data
* File `.env` jangan di-upload ke GitHub

---

## 👨‍💻 Author

Kelompok 01
Mata Kuliah PPB - Modul 4

---
