# KELAS 8I TMC — Prototipe Web v0.1

Prototipe front-end yang dapat dijalankan langsung di browser tanpa instalasi.

## Cara menjalankan
1. Ekstrak folder `kelas-8i-tmc`.
2. Buka `index.html` di browser modern (Chrome/Edge/Firefox).
3. Masukkan kode akses demo: `8ITMC2026`.
4. Untuk mencoba pengelolaan konten, klik **Mode Admin**.

Akun admin demo:
- Email: `admin@tmc.demo`
- Password: `tmcadmin8i`

## Fitur yang bisa dicoba
- Beranda, daftar mata pelajaran, tugas, materi & catatan, kalender deadline, arsip, dan tentang.
- Pencarian konten dan filter berdasarkan kategori/mapel.
- Detail postingan.
- Mode admin demo untuk menambah, mengedit, mengarsipkan, memulihkan, dan menghapus postingan.
- Unggah beberapa foto sekaligus (format JPG/PNG/WEBP; demo membatasi tiap foto hingga 10 MB dan mengompresnya sebelum disimpan).
- Data contoh dan perubahan admin disimpan di `localStorage` browser yang sama.
- Sesi akses disimpan di `sessionStorage` selama sesi tab.

## Batasan penting
Ini **belum merupakan sistem produksi**. Kode akses dan akun admin demo diperiksa di JavaScript browser, data disimpan lokal di perangkat yang sama, dan tidak ada sinkronisasi antarperangkat. Karena itu, jangan gunakan kode/akun contoh untuk data sungguhan dan jangan publikasikan versi ini sebagai website kelas yang aman.

Sebelum digunakan seluruh kelas, perlu implementasi backend sesuai dokumen proyek:
- Supabase Auth untuk admin.
- Supabase Database + Row Level Security.
- Edge Function/backend untuk validasi kode akses kelas dan otorisasi.
- Supabase Storage privat untuk foto/file.
- URL akses file yang aman dan sesi siswa yang tervalidasi.
- Deployment Vercel setelah pengujian.

## File
- `index.html` — struktur halaman.
- `styles.css` — tampilan responsif.
- `app.js` — interaksi, data demo, dan logika prototipe.
