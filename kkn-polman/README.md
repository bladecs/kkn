# Sistem Manajemen KKN Polman

Sistem Manajemen Kuliah Kerja Nyata (KKN) untuk Politeknik Negeri Bandung. Aplikasi ini berbasis **Laravel 12**, **PHP 8.2+**, **Blade**, **Tailwind CSS 4**, dan **Vite 7** untuk mengelola proses KKN mulai dari registrasi mahasiswa, pendaftaran, pengajuan proyek, pengelompokan, jadwal, logbook, hingga penilaian laporan akhir.

Dokumentasi teknis detail tersedia di [README_SISTEM.md](README_SISTEM.md).

## Daftar Isi

- [Tujuan dan Pengguna](#tujuan-dan-pengguna)
- [Fitur Utama](#fitur-utama)
- [Teknologi](#teknologi)
- [Struktur Direktor](#struktur-direktori)
- [Instalasi](#instalasi)
- [Konfigurasi Lingkungan](#konfigurasi-lingkungan)
- [Menjalankan Aplikasi](#menjalankan-aplikasi)
- [Alur Sistem](#alur-sistem)
- [Testing dan Kualitas Kode](#testing-dan-kualitas-kode)
- [Kekurangan Sistem dan Rencana Update](#kekurangan-sistem-dan-rencana-update)
- [Keamanan](#keamanan)
- [Lisensi](#lisensi)

## Tujuan dan Pengguna

Aplikasi ini menyederhanakan administrasi dan pemantauan KKN dalam satu sistem terintegrasi:

- **Mahasiswa:** registrasi, pendaftaran KKN, pengelolaan data diri, logbook, dan pengumpulan laporan akhir.
- **Dosen:** pengajuan proyek, pemantauan kelompok, penilaian logbook, dan penilaian laporan akhir.
- **Koordinator:** verifikasi pendaftaran dan proyek, pengaturan jadwal/skema, serta pembentukan kelompok.
- **Admin:** pengelolaan akun dan data pengguna.

## Fitur Utama

### Mahasiswa
- Registrasi dan autentikasi.
- Pendaftaran KKN beserta kloter, semester, dan IPK.
- Pembaruan data diri.
- Penyusunan logbook harian/mingguan beserta rincian kegiatan.
- Unggah laporan akhir PDF dan presentasi beserta tautan pendukung.

### Dosen
- Pengajuan lokasi dan proyek KKN.
- Penilaian atau permintaan revisi logbook.
- Penilaian atau permintaan revisi laporan akhir.

### Koordinator
- Verifikasi pendaftaran mahasiswa.
- Verifikasi proyek yang diajukan dosen.
- Pengelolaan jadwal dan skema per kloter.
- Pengecekan konflik tanggal.
- Pembentukan, pembaruan, dan penghapusan kelompok.
- Penugasan dosen pembimbing serta mahasiswa.

### Admin
- Dashboard administratif.
- Pengelolaan daftar pengguna dan pembuatan akun.

## Teknologi

- **Backend:** PHP 8.2+, Laravel 12
- **Frontend:** Blade, Tailwind CSS 4, Vite 7, Axios
- **Autentikasi:** Laravel Auth
- **Otorisasi:** Laravel middleware berbasis role
- **Database:** Mendukung database yang didukung Laravel; konfigurasi contoh dapat menggunakan MySQL/MariaDB atau SQLite
- **Testing:** PHPUnit 11
- **Queue:** Laravel queue dengan listener pengembangan
- **Tools:** Laravel Pint, Laravel Sail, Laravel Pail

## Struktur Direktori

```text
kkn-polman/
├── app/
│   ├── Http/Controllers/       # Auth, mahasiswa, dosen, koordinator, dan admin
│   ├── Http/Middleware/         # Middleware autentikasi dan role
│   └── Models/                  # Model Eloquent proses KKN
├── bootstrap/                   # Bootstrap aplikasi Laravel
├── config/                      # Konfigurasi framework dan aplikasi
├── database/
│   ├── migrations/              # Struktur seluruh tabel database
│   ├── seeders/                 # Data awal jurusan, prodi, kategori, dan user
│   └── factories/               # Factory data pengujian
├── public/                      # Entry frontend dan aset publik
├── resources/
│   ├── views/                   # Template Blade
│   ├── js/                      # JavaScript Vite
│   └── css/                     # Tailwind/CSS aplikasi
├── routes/
│   ├── web.php                  # Semua route pengguna web
│   └── api.php                  # Route API
├── storage/                     # File unggahan, log, dan cache
├── tests/
│   ├── Feature/                 # Pengujian alur aplikasi
│   └── Unit/                    # Pengujian unit
├── composer.json                # Dependensi dan script PHP
├── package.json                 # Dependensi dan build frontend
├── phpunit.xml                  # Konfigurasi pengujian
└── vite.config.js               # Konfigurasi Vite/Tailwind
```

## Instalasi

Menjalankan dari direktori proyek:

```bash
cd kkn-polman
composer install
npm install
cp .env.example .env
php artisan key:generate
```

Pastikan file `.env.example` tersedia setelah checkout. Bila tidak ada, buat `.env` dengan menyalin konfigurasi Laravel Laravel 12 lalu sesuaikan database dan aplikasi.

## Konfigurasi Lingkungan

Minimal, sesuaikan variabel berikut pada `.env`:

```dotenv
APP_NAME="Sistem Manajemen KKN"
APP_ENV=local
APP_DEBUG=true
APP_URL=http://127.0.0.1:8000

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=kkn_polman
DB_USERNAME=root
DB_PASSWORD=

FILESYSTEM_DISK=public
QUEUE_CONNECTION=database
SESSION_DRIVER=database
```

Jalankan migrasi dan seeder:

```bash
php artisan migrate
php artisan db:seed
```

Untuk penyimpanan laporan yang dapat diakses publik:

```bash
php artisan storage:link
```

> Kredensial akun bawaan bergantung pada `database/seeders/userSeeder.php`. Jangan gunakan akun atau password seeder sebagai kredensial produksi.

## Menjalankan Aplikasi

### Cara Pengembangan Lengkap

```bash
composer run dev
```

Perintah ini menjalankan server Laravel, queue listener, dan Vite secara bersamaan.

### Cara Manual

Terminal 1:

```bash
php artisan serve
```

Terminal 2:

```bash
npm run dev
```

Buka `http://127.0.0.1:8000`.

### Build Produksi

```bash
npm run build
php artisan optimize
```

## Alur Sistem

```text
Mahasiswa registrasi dan login
        │
        ▼
Mahasiswa mengajukan pendaftaran KKN
        │
        ▼
Koordinator memverifikasi pendaftaran
        │
        ├── ditolak ──> mahasiswa menerima status ditolak
        └── diterima ──> masuk proses pengelompokan
                            │
Dosen mengajukan proyek/lokasi <─────────────────┘
        │
        ▼
Koordinator memverifikasi proyek
        │
        ▼
Koordinator membuat jadwal dan skema
        │
        ▼
Koordinator membentuk kelompok dan menentukan dosen pembimbing
        │
        ▼
Mahasiswa mengisi logbook dan mengunggah laporan akhir
        │
        ▼
Dosen menilai atau meminta revisi
```

## Testing dan Kualitas Kode

Jalankan seluruh pengujian:

```bash
php artisan test
```

Jalankan format PHP:

```bash
vendor/bin/pint
```

Keadaan saat ini: repository memiliki contoh pengujian bawaan Laravel, tetapi pengujian perilaku untuk autentikasi, verifikasi, pengelompokan, unggah file, dan penilaian masih perlu diperluas secara signifikan.

## Kekurangan Sistem dan Rencana Update

Bagian ini merupakan evaluasi langsung terhadap struktur dan implementasi kode saat ini.

### 1. Tingkat Pengujian Rendah

**Temuan:**
- Terdapat hanya test bawaan untuk halaman awal serta unit test contoh.
- Belum ada pengujian untuk login, role, pendaftaran, upload file, pengelompokan, atau penilaian.

**Update yang diperlukan:**
- Tambahkan PHPUnit feature test untuk setiap role.
- Tambahkan test authorization pada route sensitif.
- Tambahkan test database menggunakan transaksi atau `RefreshDatabase`.
- Tambahkan test unggah PDF/PPT dan validasi file.
- Tambahkan pengujian integrasi alur pendaftaran hingga penilaian.

**Prioritas:** Tinggi

### 2. Belum Ada CI/CD

**Temuan:** Direktori workflow GitHub Actions tidak ditemukan.

**Update yang diperlukan:**
- Tambahkan workflow untuk menjalankan instalasi dependency, migration, PHPUnit, Pint, dan build Vite pada pull request.
- Tambahkan cache Composer dan npm.
- Tambahkan pemeriksaan keamanan dependency.
- Tambahkan deployment terpisah untuk environment staging dan produksi.

**Prioritas:** Tinggi

### 3. Konsistensi Autentikasi dan Data User

**Temuan:**
- Penyimpanan identitas campur aduk antara `id`, `nim`, dan `nip` pada session/controller.
- Beberapa validasi memanggil kolom pada tabel yang mungkin tidak sesuai model aktual.
- Logout dan role memiliki otorisasi yang cukup, tetapi pengelolaan identitas harus dipusatkan.

**Update yang diperlukan:**
- Gunakan `Auth::id()` sebagai sumber identitas utama.
- Gunakan relasi `User` dengan `Mahasiswa`/`Dosen` alih-alih data session manual.
- Standardkan tipe dan nama primary key.
- Tambahkan kebijakan Laravel Policy/Gate untuk otorisasi berbasis objek.
- Tambahkan masa berlaku session dan perlindungan password policy.

**Prioritas:** Tinggi

### 4. Validasi Bisnis Belum Konsisten

**Temuan:**
- Beberapa validasi numerik menerima nilai tanpa batas atau aturan yang jelas.
- Pembuatan jadwal berpotensi menyimpan `tgl_selesai` dengan nilai `tgl_mulai` karena baris implementasi saat ini belum konsisten dengan input.
- Pendaftaran belum selalu dibungkus dalam database transaction.
- Aturan duplikasi pendaftaran, kelompok, dan anggota belum seragam.

**Update yang diperlukan:**
- Gunakan Form Request untuk validasi dan otorisasi.
- Tambahkan rule IPK, semester, periode jadwal, kuota, dan pencegahan duplikasi.
- Gunakan database transaction pada setiap proses multi-table.
- Tambahkan unique constraint pada migrasi untuk kombinasi yang seharusnya unik.
- Tambahkan pengecekan mahasiswa belum terdaftar pada dua kelompok aktif sekaligus.

**Prioritas:** Tinggi

### 5. Penyimpanan dan Pemrosesan File

**Temuan:**
- Validasi laporan PDF memuat batas 20 MB, sedangkan presentasi hanya dibatasi ukuran tanpa validasi MIME/ekstensi yang jelas.
- File belum memiliki antivirus scanning, pembersihan, dan lifecycle management.
- Pembuatan database dapat sukses walaupun penyimpanan file gagal, sehingga perlu strategi pembersihan file sementara.

**Update yang diperlukan:**
- Validasi MIME dan ekstensi PDF/PPT/PPTX secara ketat.
- Pindahkan file ke private disk atau signed storage URL bila dokumen bersifat rahasia.
- Batasi nama file dan tingkatkan kebijakan retensi.
- Hapus file lama saat laporan direvisi atau data dihapus.
- Gunakan queue untuk pemeriksaan dan pemrosesan file bila diperlukan.

**Prioritas:** Tinggi

### 6. Penanganan Error dan Logging Perlu Dipersatukan

**Temuan:**
- Beberapa controller mengembalikan pesan exception mentah kepada pengguna.
- Kode penyimpanan ada yang mengembalikan redirect, sementara yang lain mengembalikan JSON.
- Error tidak selalu konsisten dalam bentuk dan status HTTP.

**Update yang diperlukan:**
- Jangan menampilkan exception internal kepada pengguna.
- Sediakan pesan umum untuk UI dan detail teknis pada log aplikasi.
- Gunakan API Resource/response JSON yang konsisten bila fitur API dikembangkan.
- Tambahkan request ID/correlation ID pada log.
- Integrasikan logger terpusat atau monitoring error.

**Prioritas:** Sedang

### 7. Dokumentasi Masih Campur atau Ganda

**Temuan:**
- `README.md` saat ini adalah template bawaan Laravel.
- `README_SISTEM.md` sangat detail, tetapi perlu diperbarui agar sinkron dengan kode aktual.

**Update yang diperlukan:**
- Pertahankan README ini sebagai panduan proyek.
- Sinkronkan `README_SISTEM.md` dengan nama model, route, migration, dan status terkini.
- Pisahkan dokumentasi API, diagram ERD, dan prosedur deployment bila proyek semakin besar.
- Tambahkan screenshot/diagram alur pengguna.

**Prioritas:** Sedang

### 8. Struktur Kode dan Konsistensi Naming

**Temuan:**
- Nama model dan file memakai campuran huruf besar, huruf kecil, dan PascalCase.
- Nama controller/dashboard memiliki beberapa ejaan yang perlu disempurnakan.
- Controller memiliki beberapa tanggung jawab sekaligus: data, validasi, transaksi, dan respons.

**Update yang diperlukan:**
- Gunakan nama Eloquent model dalam PascalCase dan satu nama standar.
- Pindahkan proses kompleks ke Service/Action class.
- Gunakan Form Request untuk input.
- Gunakan DTO/Resource untuk data lintas lapisan jika API berkembang.
- Tambahkan style guide repository serta pemeriksaan Pint otomatis.

**Prioritas:** Sedang

### 9. Fitur API dan Integrasi Belum Jelas

**Temuan:**
- Sistem saat ini berfokus pada route Blade web; `routes/api.php` masih belum memiliki dokumentasi fungsional yang jelas.
- Beberapa route AJAX dipasang pada route web dan tidak memiliki kontrak respons API terstandar.

**Update yang diperlukan:**
- Tentukan apakah sistem hanya web atau perlu API resmi.
- Tambahkan API versioning, Sanctum scope, dan OpenAPI/Swagger.
- Pisahkan endpoint render HTML dan endpoint JSON.
- Tambahkan pagination, filter, dan rate limit pada endpoint data besar.

**Prioritas:** Sedang

### 10. Belum Ada Backup dan Strategi Deployment

**Temuan:** Repository belum memuat Docker Compose, deployment script, atau prosedur backup database/file.

**Update yang diperlukan:**
- Tambahkan Docker Compose untuk PHP-FPM/Nginx, database, dan queue worker.
- Dokumentasikan kebutuhan PHP, Node.js, database, dan extension.
- Tambahkan migrasi otomatis yang aman dan rollback/deployment procedure.
- Jadwalkan backup database dan file publik secara berkala.
- Tambahkan health check dan pemantauan uptime.

**Prioritas:** Tinggi

### 11. Audit Trail Belum Lengkap

**Temuan:** Perubahan status pendaftaran, proyek, penilaian, dan jadwal belum memiliki histori audit yang terstandar.

**Update yang diperlukan:**
- Rekam aktor, waktu, nilai lama, nilai baru, dan alasan perubahan.
- Tambahkan tabel audit atau package activity log.
- Simpan riwayat revisi laporan dan logbook.
- Tambahkan pencatatan perubahan role serta akun pengguna.

**Prioritas:** Sedang

## Urutan Pekerjaan yang Direkomendasikan

1. Perbaiki bug validasi dan transaction pada proses bisnis inti.
2. Buat test regresi untuk autentikasi, role, pendaftaran, pengelompokan, dan penilaian.
3. Pusatkan otorisasi dan identitas pengguna.
4. Tambahkan CI untuk test dan build.
5. Amankan dan standarkan penyimpanan file.
6. Buat audit trail dan monitoring.
7. Tambahkan deployment, backup, dan dokumentasi operasional.
8. Refactor controller besar menjadi service/action dan Form Request.

## Kontribusi

1. Buat branch fitur dari `main`.
2. Jalankan migrasi dan test pada database pengembangan.
3. Ikuti PSR-12 dan format dengan Laravel Pint.
4. Tambahkan atau perbarui PHPUnit test untuk perubahan perilaku.
5. Pastikan aplikasi dan build frontend berhasil sebelum membuat pull request.

## Lisensi

Project framework Laravel menggunakan lisensi MIT. Lisensi khusus untuk sistem aplikasi KKN belum ditentukan pada repository ini dan sebaiknya ditambahkan sebelum distribusi publik.
