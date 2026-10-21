# Excel Tools — Penggabung & Pemisah (Split) Excel

Aplikasi web modern berbasis client-side untuk mengolah data file Excel (.xlsx, .xls) dan CSV tanpa perlu server atau upload data ke pihak ketiga (100% aman dan berjalan di browser).

---

## Fitur Utama

### 1. Gabung Excel (Merge)
- Menggabungkan beberapa file Excel / CSV menjadi satu file.
- Struktur kolom otomatis mengikuti urutan dan nama kolom pada **file pertama**.
- Pemetaan kolom otomatis jika urutan kolom pada file berikutnya berbeda.
- Opsi pengurutan data (*sorting*) berdasarkan kolom yang dipilih.
- Pratinjau (*preview*) data hasil gabungan sebelum diunduh.
- **Edit Nama Hasil Unduhan**:
  - Kolom input nama file hasil gabungan yang dapat disesuaikan sesuka hati.
  - Opsi toggle sertakan/hilangkan *timestamp* (tanggal & jam).
  - *Live preview* nama file output real-time untuk unduhan `.xlsx` maupun `.csv`.
- Unduh hasil dalam format `.xlsx` atau `.csv`.

### 2. Split Excel (Fitur Canggih & Fleksibel 🚀)
- **Pengaturan Baris Data & Header Fleksibel**:
  - Pengguna dapat menentukan **baris ke berapa yang menjadi header kolom** dan **baris ke berapa data sebenarnya dimulai** (misal baris 1 & 2 berisi judul laporan/banner, dan data dimulai dari baris ke-3).
  - Dilengkapi fitur **Cuplikan Baris (Row Snippet)** yang menampilkan isi baris-baris awal file sumber dengan tombol cepat untuk menetapkan header atau awal data dalam 1 klik.
- **Split Multi-Kolom dengan Pengaturan Urutan (Order)**:
  - Dapat memisahkan file berdasarkan **1 atau lebih kolom acuan**.
  - Dilengkapi tombol geser urutan (▲ / ▼) untuk mengatur prioritas pemisahan (*hierarchical grouping*) dan susunan nama file output.
  - Setiap kolom acuan memiliki konfigurasi aturan karakter independen.
- **Pengaturan Posisi Nama Referensi Sesuai Kemauan Pengguna**:
  - **Di Awal (Depan)**: `[Referensi]_[Nama Kustom]_[Waktu].xlsx` (contoh: `3201_rekap_kecamatan_20261012.xlsx`).
  - **Di Akhir (Belakang)**: `[Nama Kustom]_[Referensi]_[Waktu].xlsx` (contoh: `rekap_kecamatan_3201_20261012.xlsx`).
  - **Pola Format Kustom Bebas**: Susun pola nama file secara fleksibel menggunakan tag placeholder `{ref}`, `{custom}`, `{timestamp}`, `{date}` (contoh: `{custom}-{ref}`, `Laporan_{ref}_{date}`, dll.).
  - Opsi toggle *timestamp* (tanggal & jam) untuk hasil nama file yang bersih dan ringkas.
  - *Live preview* nama file dan penjelasan format secara *real-time*.
- **Edit Nama File Hasil Satuan di Tabel**:
  - Tombol edit pensil pada setiap baris hasil split untuk mengubah nama file output individual secara langsung (*inline edit*) sebelum diunduh.
  - File ZIP maupun unduhan satuan otomatis mengikuti nama file yang telah diedit.
- **Tipe Data Output Teks Murni (Anti Notasi E & Anti Konversi Tanggal 🛡️)**:
  - Seluruh pembacaan berkas (upload), penggabungan, pemisahan, dan ekspor (.xlsx & .csv) diatur bertipe **teks murni (`text format` `@`)**.
  - Mencegah sel dengan format kode seperti `1,1,1`, kode rincian/klasifikasi, atau angka acuan terkonversi otomatis menjadi tanggal.
  - Menjamin angka berdigit panjang (seperti NIK 16 digit, nomor KK, nomor telepon/HP, ID pelanggan, barcode) **tidak berubah menjadi notasi ilmiah `E`** (misal `3.201E+15`) dan angka 0 di depan tetap aman terjaga.
- **Fleksibilitas Pemotongan Karakter**:
  - Ambil sejumlah digit/karakter dari kiri (contoh: 2 digit kode provinsi, 4 digit kode kecamatan).
  - Atau gunakan seluruh isi kolom tanpa pemotongan.
- **Opsi Unduhan Fleksibel**:
  - **Unduh Semua (.ZIP)**: Satu kali klik untuk mengunduh seluruh file hasil split dalam arsip ZIP dengan nama kustom. Menggunakan pemrosesan *asynchronous chunking* non-blocking sehingga browser tidak akan membeku (*unresponsive*) bahkan saat memproses ratusan file sekaligus.
  - **Unduh Satu per Satu**: Unduh file individual langsung dari tabel hasil (.xlsx atau .csv).
  - **Pratinjau Data**: Lihat data isi baris untuk masing-masing grup split sebelum mengunduh.

### 3. Animasi Indikator Proses (Upload & Unduh ✨)
- **Animasi Saat Upload Berkas**:
  - Modal animasi pemrosesan file yang muncul otomatis saat file diseret atau dipilih.
  - Ikon upload panah melayang dinamis (*upward bouncing icon*) dengan cincin rotasi gradien.
  - Indikator progres membaca file demi file secara *real-time* (misal: *Membaca berkas 2 dari 5: data.xlsx*).
  - Area *Drop Zone* aktif berdenyut dengan indikator pemrosesan.
- **Animasi Saat Unduh Berkas**:
  - Modal animasi berdesain *glassmorphism* modern dengan *backdrop blur*.
  - Ikon unduh interaktif (*bouncing download arrow*, *spinning gradient ring*, & *pulsing glow*).
  - Indikator bar progres visual dengan persentase *real-time* (pada pengompresan ZIP dan unduh berurutan).
  - Memberikan feedback visual yang jelas dan responsif saat browser memproses data besar.

### 4. Tampilan File Terunggah Minimalis & Kompak
- **Tata Letak Grid Responsif**: Menggunakan multi-kolom responsif sehingga tidak memanjang ke bawah ketika mengunggah puluhan hingga ratusan berkas sekaligus.
- **Scrollbar Halus & Ketinggian Terkendali**: Batas ketinggian maksimal (*max-height: 230px*) dengan scrollbar halus terintegrasi menjaga antarmuka tetap rapi dan ringkas.
- **Kartu Berkas Ringkas**: Informasi ukuran file, jumlah baris, dan jumlah kolom tertata rapi dengan pemisah titik minimalis, teks nama file terpotong elegan jika terlalu panjang (*ellipsis*), serta *tooltip* nama lengkap saat kursor diarahkan ke file.

---

## Cara Menjalankan

Cukup buka file `index.html` langsung di browser favorit Anda (Google Chrome, Microsoft Edge, Mozilla Firefox, Safari) tanpa perlu menginstal runtime tambahan.