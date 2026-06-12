# 🎓 SIMKA — Sistem Monitoring Kegiatan Siswa

Sistem informasi berbasis web untuk mengelola, memantau, dan mengevaluasi kegiatan siswa secara terintegrasi.

![HTML](https://img.shields.io/badge/HTML5-Frontend-orange)
![CSS](https://img.shields.io/badge/CSS3-Styling-blue)
![JavaScript](https://img.shields.io/badge/JavaScript-Interactive-yellow)
![LocalStorage](https://img.shields.io/badge/Database-LocalStorage-green)

---

## 📖 Deskripsi

SIMKA (Sistem Monitoring Kegiatan Siswa) merupakan aplikasi web yang digunakan untuk mengelola berbagai aktivitas pembinaan siswa dalam satu platform terpusat.

Aplikasi ini memungkinkan administrator untuk:

* Mengelola data siswa
* Memantau kehadiran kegiatan
* Mengelola kegiatan Rabuan
* Mengelola kegiatan Mentoring
* Mengelola kegiatan Operasional
* Mengelola Bina Jasmani (Binjas)
* Melihat visualisasi data dan statistik
* Menampilkan timeline kegiatan dalam bentuk Gantt Chart

Seluruh data disimpan menggunakan Local Storage sehingga dapat digunakan tanpa konfigurasi database server.

---

# 🚀 Fitur Utama

## 📊 Dashboard Monitoring

Menampilkan informasi:

* Total siswa
* Total rapat Rabuan
* Total sesi Mentoring
* Total sesi Bina Jasmani
* Statistik kehadiran
* Grafik performa siswa

---

## 📋 Modul Rabuan

Fitur:

* Tambah rapat Rabuan
* Simpan agenda rapat
* Simpan notulensi PDF
* Menyimpan link Google Drive
* Riwayat rapat

---

## 📚 Modul Mentoring

Fitur:

* Tambah sesi mentoring
* Data mentor/tutor
* Materi pembelajaran
* Kebutuhan logistik
* Riwayat mentoring

---

## 🏕️ Modul Operasional

Manajemen kegiatan lapangan dengan 3 tahapan:

### 1. Pra Operasional

* Perencanaan kegiatan
* Pendataan peserta
* Perbekalan regu
* Peralatan pribadi

### 2. Operasional

* Monitoring status kegiatan
* Upload laporan
* Dokumentasi kegiatan

### 3. Pasca Operasional

* Pemeriksaan alat
* Evaluasi perlengkapan
* Checklist kondisi peralatan

---

## 💪 Modul Bina Jasmani

Mendukung pencatatan:

* Lari 12 Menit
* Push Up
* Sit Up
* Pull Up

Fitur:

* Input nilai siswa
* Perbandingan dengan standar
* Grafik performa
* Rekap perkembangan

---

## ✅ Modul Kehadiran

Fitur:

* Input presensi siswa
* Status Hadir
* Status Izin
* Status Sakit
* Status Alpha

Disertai statistik dan rekapitulasi kehadiran.

---

## 🎓 Data Siswa

CRUD data siswa:

* Tambah siswa
* Lihat siswa
* Edit siswa
* Hapus siswa

Data yang disimpan:

* Nama
* NIS
* Kelas / Regu
* Jenis Kelamin

---

## 📈 Visualisasi Data

Menggunakan Chart.js untuk menampilkan:

* Grafik Kehadiran
* Grafik Binjas
* Persentase Kehadiran
* Statistik Performa Siswa

---

## 🗓️ Timeline Kegiatan

Menampilkan jadwal seluruh kegiatan dalam bentuk:

* Timeline
* Gantt Chart
* Daftar kegiatan berdasarkan tanggal

---

# 🛠️ Teknologi yang Digunakan

| Komponen         | Teknologi      |
| ---------------- | -------------- |
| Frontend         | HTML5          |
| Styling          | CSS3           |
| Interaktif       | JavaScript ES6 |
| Visualisasi      | Chart.js       |
| Penyimpanan Data | LocalStorage   |
| Font             | Syne & DM Sans |

---

# 📂 Struktur Sistem

```text
SIMKA
│
├── Dashboard
├── Visualisasi Lengkap
├── Timeline / Gantt Chart
│
├── Rabuan
├── Mentoring
├── Operasional
├── Bina Jasmani
│
├── Kehadiran
├── Data Siswa
│
└── Database Viewer
```

---

# 📊 Database

SIMKA menggunakan Local Storage Browser sebagai database sederhana.

Data yang disimpan:

```text
siswa
kehadiran
rabuan
mentoring
operasional
binjas
peralatan
perbekalan
laporan
```

Keuntungan:

* Tidak memerlukan MySQL
* Tidak memerlukan XAMPP
* Mudah dijalankan
* Cocok untuk pembelajaran

---

# 🔒 Keamanan Data

Fitur keamanan yang diterapkan:

* Validasi input form
* Konfirmasi penghapusan data
* Penyimpanan data terpisah berdasarkan modul
* Export database ke format JSON

---

# 📤 Export Data

Sistem menyediakan fitur:

```text
Export Database JSON
```

untuk melakukan backup seluruh data yang tersimpan.

---

# 📥 Import dan Penyimpanan

Data tersimpan otomatis pada browser menggunakan:

```javascript
localStorage
```

Sehingga data tetap tersedia selama cache browser tidak dihapus.

---

# 🎨 Tampilan Antarmuka

Desain menggunakan konsep:

* Modern Dashboard
* Dark Mode Interface
* Responsive Layout
* Sidebar Navigation
* Data Visualization

Palet warna utama:

* Teal
* Amber Gold
* Indigo
* Rose

---

# 📚 Konsep Pemrograman yang Digunakan

✔ CRUD (Create Read Update Delete)

✔ Local Storage Database

✔ DOM Manipulation

✔ Event Handling

✔ Chart Visualization

✔ Dashboard Analytics

✔ Responsive Design

✔ Timeline Management

✔ Modular System

---

# 👨‍💻 Developer

Proyek ini dibuat sebagai implementasi pembelajaran Pemrograman Web untuk membangun sistem monitoring kegiatan siswa berbasis HTML, CSS, dan JavaScript.

---

# 📄 Lisensi

Digunakan untuk kebutuhan pendidikan, pembelajaran, dan pengembangan proyek akademik.
