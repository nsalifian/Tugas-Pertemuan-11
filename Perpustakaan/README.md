## Deskripsi

Proyek ini merupakan tugas pengembangan aplikasi perpustakaan menggunakan Laravel. Aplikasi menyediakan dashboard statistik, komponen kartu buku yang dapat digunakan kembali (Reusable Blade Component), serta fitur pencarian dan filter buku yang lebih lengkap.

---

## Fitur yang Dikerjakan

### 1. Dashboard Perpustakaan

Menampilkan ringkasan informasi penting mengenai data perpustakaan, antara lain:

* Total Buku
* Buku Tersedia
* Buku Habis
* Total Anggota
* Anggota Aktif
* Anggota Nonaktif
* 5 Buku Terbaru
* 5 Anggota Terbaru
* Quick Links ke menu utama

**Route:** `/dashboard`

**Controller:** `DashboardController@index`

---

### 2. Blade Component Buku Card

Membuat komponen Blade reusable untuk menampilkan informasi buku dalam bentuk card.

#### Informasi yang Ditampilkan

* Cover/Icon Buku
* Judul Buku
* Pengarang
* Harga
* Stok
* Badge Kategori
* Status Ketersediaan

#### Action Button

* Detail
* Edit

Button akan ditampilkan jika parameter:

```php
$showActions = true
```

**Component:** `BukuCard`

---

### 3. Search & Filter Buku Advanced

Menambahkan fitur pencarian dan filter data buku.

#### Pencarian Berdasarkan

* Judul Buku
* Pengarang
* Penerbit

#### Filter Berdasarkan

* Kategori
* Tahun Terbit
* Ketersediaan Buku

  * Semua
  * Tersedia
  * Habis

**Route:** `/buku/search`

**Controller Method:**

```php
public function search(Request $request)
{
    $query = Buku::query();

    // Filter implementation

    $bukus = $query->latest()->get();

    return view('buku.index', compact('bukus'));
}
```

---

## Teknologi yang Digunakan

* Laravel
* PHP
* MySQL
* Blade Template Engine
* Bootstrap / CSS

---

## Cara Menjalankan Project

1. Clone repository

```bash
git clone <repository-url>
```

2. Masuk ke folder project

```bash
cd nama-project
```

3. Install dependency

```bash
composer install
```

4. Copy file environment

```bash
cp .env.example .env
```

5. Generate application key

```bash
php artisan key:generate
```

6. Konfigurasi database pada file `.env`

7. Jalankan migrasi database

```bash
php artisan migrate
```

8. Jalankan server Laravel

```bash
php artisan serve
```

9. Buka browser

```bash
http://127.0.0.1:8000
```

---

## Struktur Tugas

```
app/
├── Http/
│   └── Controllers/
│       ├── DashboardController.php
│       └── BukuController.php

resources/
├── views/
│   ├── dashboard/
│   ├── buku/
│   └── components/
│       └── buku-card.blade.php
```

---

## Author

Nama: Naufal Setyabagas Alifian
NIM: 60324033
