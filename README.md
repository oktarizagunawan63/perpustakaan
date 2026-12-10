# Sistem Informasi Perpustakaan Kampus

Aplikasi web sistem informasi perpustakaan berbasis PHP native dengan fitur peminjaman buku fisik dan e-book.

## 📋 Deskripsi

Sistem perpustakaan digital yang memungkinkan anggota untuk:
- Browse dan cari koleksi buku online
- Pinjam buku fisik dan e-book
- Baca e-book langsung di browser
- Track status peminjaman dan denda
- Usulkan buku baru

Petugas perpustakaan dapat:
- Kelola koleksi buku dan kategori
- Proses peminjaman dan pengembalian
- Kelola anggota perpustakaan
- Generate laporan peminjaman (PDF)
- Monitor denda dan kondisi buku

## 🛠️ Teknologi

- **Backend**: PHP 8.3 Native (tanpa framework)
- **Database**: MySQL 8.0
- **Frontend**: HTML5, CSS3, JavaScript (Vanilla)
- **Server**: PHP Built-in Development Server
- **Tools**: Laragon (untuk MySQL)

## 📦 Fitur Utama

### Dashboard Anggota
- ✅ Registrasi dan login anggota
- ✅ Katalog buku dengan pencarian dan filter
- ✅ Peminjaman buku fisik dan e-book
- ✅ Baca e-book dalam format PDF di browser
- ✅ Tracking peminjaman aktif dan riwayat
- ✅ Notifikasi jatuh tempo dan denda
- ✅ Usulan buku baru
- ✅ Manajemen profil dan foto

### Dashboard Admin/Petugas
- ✅ Sidebar menu vertical dengan icons
- ✅ Approve/reject peminjaman buku fisik
- ✅ Proses pengembalian dan hitung denda otomatis
- ✅ Manajemen koleksi buku (CRUD)
- ✅ Upload sampul dan file PDF buku
- ✅ Manajemen kategori buku
- ✅ Manajemen data anggota
- ✅ Review usulan buku dari anggota
- ✅ Generate laporan peminjaman (PDF)
- ✅ Monitoring denda belum lunas

### Fitur Tambahan
- ✅ Responsive design (mobile-friendly)
- ✅ Scroll-to-top button
- ✅ Session management terpisah per port
- ✅ Output buffering untuk PDF download
- ✅ CSRF protection
- ✅ Flash messages untuk notifikasi
- ✅ Format tanggal dan rupiah Indonesia

## 🚀 Cara Menjalankan

### Prasyarat
1. **Laragon** sudah terinstall dan berjalan
2. **MySQL** aktif di Laragon
3. **PHP 8.x** tersedia di Laragon

### Langkah Instalasi

#### 1. Extract Project
Extract folder `Perpustakaan` ke drive D: sehingga path-nya `D:\Perpustakaan`

#### 2. Jalankan Server

**Opsi A: Jalankan Semua Sekaligus**
```bash
jalankan_semua.bat
```

**Opsi B: Jalankan Terpisah**
```bash
# Terminal 1 - Admin Dashboard
jalankan_admin.bat

# Terminal 2 - User Dashboard  
jalankan_user.bat
```

Script batch akan otomatis:
- ✅ Cek dan nyalakan MySQL (jika belum)
- ✅ Import database `database.sql` (jika belum ada)
- ✅ Jalankan PHP built-in server
- ✅ Buka browser otomatis

#### 3. Akses Aplikasi

**Dashboard Admin:**
- URL: http://localhost:9000/admin
- Email: `admin@perpus.test`
- Password: `admin123`

**Dashboard Anggota:**
- URL: http://localhost:9001
- Email: `rina@perpus.test`
- Password: `anggota123`

### Akun Demo Lainnya

**Anggota 2:**
- Email: `dimas@perpus.test`
- Password: `anggota123`

**Anggota 3:**
- Email: `salsa@perpus.test`
- Password: `anggota123`

## 📁 Struktur Folder

```
Perpustakaan/
├── admin/                    # Halaman dashboard admin
│   ├── anggota.php          # Kelola anggota
│   ├── buku.php             # Kelola buku
│   ├── denda.php            # Kelola denda
│   ├── index.php            # Dashboard utama admin
│   ├── kategori.php         # Kelola kategori
│   ├── laporan.php          # Generate laporan PDF
│   ├── sirkulasi.php        # Peminjaman & pengembalian
│   └── usulan.php           # Review usulan buku
├── assets/                   # Asset statis
│   ├── foto/                # Foto profil anggota
│   ├── sampul/              # Sampul buku
│   ├── app.js               # JavaScript utama
│   ├── rak.svg              # Logo perpustakaan
│   └── style.css            # Stylesheet utama
├── berkas/                   # File PDF e-book
│   └── *.pdf                # Koleksi e-book
├── partials/                 # Template component
│   ├── auth_head.php        # Header untuk halaman auth
│   ├── footer.php           # Footer global
│   ├── header.php           # Header & navigation
│   └── pdf.php              # Template PDF
├── video/                    # Project video demo (opsional)
├── akun.php                  # Halaman profil anggota
├── baca.php                  # PDF reader untuk e-book
├── berkas.php                # Download/view PDF handler
├── buku.php                  # Detail buku
├── config.php                # Konfigurasi & helper functions
├── daftar.php                # Registrasi anggota baru
├── database.sql              # Database schema + sample data
├── index.php                 # Homepage
├── jalankan_admin.bat        # Script jalankan server admin
├── jalankan_semua.bat        # Script jalankan kedua server
├── jalankan_user.bat         # Script jalankan server user
├── katalog.php               # Halaman katalog buku
├── login.php                 # Halaman login
├── logout.php                # Logout handler
├── pinjam.php                # Form peminjaman buku
├── pinjaman.php              # Daftar pinjaman anggota
└── README.md                 # Dokumentasi ini
```

## 🗄️ Database

### Tabel Utama
- `users` - Data anggota dan admin
- `buku` - Koleksi buku perpustakaan
- `kategori` - Kategori buku (DDC 615)
- `peminjaman` - Transaksi peminjaman
- `antrean` - Antrian buku yang habis
- `favorit` - Buku favorit anggota
- `pemberitahuan` - Notifikasi untuk anggota
- `usulan` - Usulan buku dari anggota

### Import Database
Database akan otomatis di-import saat pertama kali jalankan script batch. Atau manual via phpMyAdmin:
```sql
mysql -u root < database.sql
```

## ⚙️ Konfigurasi

Edit `config.php` untuk mengubah:

```php
// Database
define('DB_HOST', 'localhost');
define('DB_USER', 'root');
define('DB_PASS', '');
define('DB_NAME', 'db_perpustakaan');

// Perpustakaan
define('NAMA_PERPUS', 'Perpustakaan Kampus');
define('MAKS_PINJAM', 3);           // Max 3 buku sekaligus
define('LAMA_PINJAM', 7);           // Default 7 hari
define('DENDA_PER_HARI', 1000);     // Rp 1.000/hari
define('BATAS_AMBIL', 3);           // 3 hari ambil buku
```

## 🎯 Fitur Bisnis

### Aturan Peminjaman
- Maksimal **3 buku** dipinjam sekaligus
- Durasi pinjam: **7 atau 14 hari**
- Bisa diperpanjang **1 kali**
- E-book berakhir otomatis (tanpa denda)
- Buku fisik:
  - Keterlambatan: **Rp 1.000/hari**
  - Rusak: **Rp 25.000**
  - Hilang: **Rp 50.000** atau ganti buku

### Alur Peminjaman Buku Fisik
1. Anggota pesan buku di katalog
2. Petugas approve/reject permintaan
3. Anggota ambil buku di meja sirkulasi (3 hari)
4. Sistem hitung jatuh tempo otomatis
5. Anggota kembalikan buku sebelum jatuh tempo
6. Petugas cek kondisi & hitung denda (jika ada)

### Alur Peminjaman E-book
1. Anggota pinjam e-book di katalog
2. Langsung aktif, bisa baca di browser
3. Otomatis berakhir saat jatuh tempo
4. Tidak ada denda

## 🔒 Keamanan

- ✅ Password di-hash dengan `password_hash()` PHP
- ✅ CSRF token untuk semua form
- ✅ Prepared statements PDO (SQL injection prevention)
- ✅ Input validation & sanitization
- ✅ Session management terpisah per port
- ✅ Role-based access control (admin/anggota)
- ✅ File upload validation (type, size)

## 📱 Responsive Design

- ✅ Desktop (>1080px)
- ✅ Tablet (820px - 1080px)
- ✅ Mobile (<820px)
- ✅ Admin sidebar collapse di mobile

## 🐛 Troubleshooting

### Server tidak jalan
```bash
# Cek apakah port sudah dipakai
netstat -ano | findstr :9000
netstat -ano | findstr :9001

# Kill process yang pakai port
taskkill /PID <PID> /F
```

### Database tidak connect
1. Pastikan MySQL di Laragon sudah jalan
2. Cek service MySQL: `services.msc` → cari "MySQL"
3. Test koneksi: `mysql -u root` di terminal Laragon

### PDF tidak bisa dibuka
1. Cek folder `berkas/` ada file PDF-nya
2. Cek permission folder (read access)
3. Pastikan sudah login dan punya akses

### CSS/JS tidak load
1. Hard refresh browser: `Ctrl + Shift + R`
2. Clear browser cache
3. Cek versi di URL: `style.css?v=6`

## 📸 Screenshot

### Dashboard Anggota
- Homepage dengan katalog terbaru
- Pencarian dan filter buku
- Detail buku dengan info lengkap
- Status peminjaman aktif

### Dashboard Admin
- Sidebar menu vertical di kiri
- Badge notifikasi untuk urgent items
- Tabel peminjaman dengan filter status
- Form manajemen buku dengan upload

## 📄 Lisensi

Project ini dibuat untuk keperluan tugas kuliah.

## 👨‍💻 Pengembang

Dikembangkan dengan ❤️ menggunakan PHP Native

---

**Catatan:**
- Project ini tidak menggunakan framework
- Semua kode ditulis dari nol (native PHP)
- Database design mengikuti normalisasi
- UI/UX mengikuti prinsip accessibility
- Code style mengikuti PSR best practices
