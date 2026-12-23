# Sistem Informasi Monitoring Pengajuan Anggaran — BPKAD Provinsi Kalimantan Selatan

Aplikasi web berbasis **Laravel 12 (100% murni Laravel)** untuk pemantauan rencana anggaran rapat tahunan, pengajuan anggaran Perangkat Daerah (OPD), verifikasi & riwayat status bertanggal, kelengkapan dokumen LPJ, bukti pengajuan barang, notifikasi batas waktu, serta 5 laporan resmi cetak PDF berkop surat BPKAD Provinsi Kalimantan Selatan.

## Fitur Utama (Sesuai 9 Poin Evaluasi & Pengembangan)

1. **Riwayat Status Pengajuan Bertanggal**: Setiap alur perubahan status mencatat tanggal eksplisit (`tanggal_status`), tahapan proses, catatan verifikasi, dan petugas verifikator.
2. **Informasi Proses Pengajuan Lengkap**: Menampilkan tanggal diajukan (`tanggal`), tahapan proses yang sedang berlangsung (`tahapan_proses`), dan tanggal penyelesaian (`tanggal_selesai`).
3. **Kelengkapan Dokumen LPJ**: Pencatatan status LPJ, unggah/unduh dokumen LPJ, batas waktu LPJ, serta penanggung jawab LPJ dari dinas terkait yang tampil langsung pada halaman Rekapitulasi dan Laporan.
4. **Bukti Pengajuan dalam Bentuk Barang**: Mendukung klasifikasi jenis pengajuan (`Barang`, `Jasa`, `Kegiatan / Operasional`) serta unggah bukti/dokumentasi dan spesifikasi barang.
5. **Tanggal Penerimaan Berkas**: Pencatatan tanggal masuk/diterimanya berkas pengajuan (`tanggal_terima_berkas`).
6. **Monitoring Batas Waktu & Notifikasi Dinas**: Pemindaian otomatis keterlambatan proses & LPJ, daftar notifikasi in-app, pengiriman pengingat manual, tautan pengingat WhatsApp, serta informasi penanggung jawab LPJ dinas.
7. **Informasi Sumber Dana, Alokasi, Mekanisme Pencatatan & Rapat Tahunan**: Mencatat tahun anggaran, sumber dana (APBD Murni, APBD Perubahan, DAU, DAK, DBH, Hibah, BLUD), alokasi anggaran, mekanisme pencatatan (SIPD-RI/DPA-SKPD, LS, UP, GU, TU), serta keterkaitan rapat tahunan.
8. **Rencana Pengajuan Anggaran (Rapat Tahunan)**: Modul khusus untuk mencatat rencana anggaran hasil rapat tahunan (Musrenbang, KUA-PPAS, TAPD, Rakor OPD) yang dapat langsung dikonversi menjadi pengajuan anggaran.
9. **Arsitektur 100% Framework Laravel**: Dibangun menggunakan struktur murni Laravel (Routes, Middleware RBAC, Eloquent Models, Migrations, Seeders, Controllers, Blade Views, CSRF Protection, dan Private Storage).

## Akun Bawaan (Hasil Seeder)

| Role | Username | Password | Hak Akses |
|---|---|---|---|
| **Admin** | `admin` | `Admin123!` | Akses penuh: kelola pengguna, rencana rapat, pengajuan, ubah status, verifikasi LPJ, kirim notifikasi, serta Edit/Hapus pada seluruh 5 laporan |
| **Pegawai** | `pegawai` | `Pegawai123!` | Mengajukan rencana & pengajuan, mengunggah bukti barang & dokumen LPJ milik sendiri, memantau progres & notifikasi milik sendiri |
| **Pimpinan** | `pimpinan` | `Pimpinan123!` | Mode pemantauan pimpinan (*read-only*) untuk seluruh OPD, rekapitulasi, export CSV, dan cetak PDF seluruh 5 laporan resmi |

## Menjalankan Secara Lokal (Laragon)

1. Pastikan Laragon **Apache** (PHP 8.2+) dan **MySQL** berjalan, dan virtual host mengarah ke `C:/laragon/www/monitoring-anggaran-bpkad/public`.
2. Jalankan migrasi & data contoh:
   ```powershell
   php artisan migrate:fresh --seed
   ```
3. Buka di browser: `http://monitoring-anggaran-bpkad.test/`

> **Catatan Backup**: Versi PHP Native sebelumnya disimpan terpisah secara aman di `C:\laragon\www\monitoring-anggaran-bpkad-native-backup` (termasuk dump database lama `backup_native_db.sql`) sehingga direktori proyek ini 100% bersih dan murni Laravel.
