# Dokumentasi Website Klinik Gigi drg. Chika Auliya (Projek 1)

Final project website klinik gigi dari template **Medic Care (TemplateMo 566)**, dikerjakan mengikuti PPT Sub-CPMK 4.4, 4.5, dan Minggu 11 (Sub-CPMK 4.6).

## Cara Menjalankan

1. Ekstrak ZIP, buka folder hasil ekstrak di **Visual Studio Code**.
2. Buka `index.html`, klik **Go Live** (ekstensi Live Server) di pojok kanan bawah.
3. Website terbuka di http://127.0.0.1:5500/index.html
4. Jangan membuka dengan klik dua kali pada file (file:///), karena formulir dan peta tidak akan tampil.

## Teknologi

HTML, CSS, JavaScript, Bootstrap 5 + Bootstrap Icons, jQuery, Owl Carousel, Google Form + Google Sheets (data pendaftaran dan ulasan), Google Maps embed, WhatsApp click-to-chat (wa.me).

## Fitur yang Sudah Dikerjakan

**Sub-CPMK 4.5 — Menu dan tampilan**
- Semua menu Bahasa Indonesia: Beranda, Dokter Kami, Layanan, Alur Periksa, Tips Gigi, Buat Janji, Ulasan, Lokasi, Kontak.
- Bagian baru **Layanan Kami**: 4 kartu (Pemeriksaan, Scaling, Gigi Anak, Tambal Gigi), satu baris di laptop.
- File CSS sendiri `css/klinik-saya.css`: hover menu, tombol Buat Janji biru lonjong dengan animasi denyut maksimal 3 kali, kartu layanan terangkat + berubah warna saat disorot, perbaikan menu di laptop kecil, dan blok "kurangi gerakan" (prefers-reduced-motion) di paling bawah file.
- Judul besar: "Gigi sehat / kuat / bersih". Nama klinik diganti di dua tempat logo. Kredit TemplateMo di footer tetap ada.
- Bagian Testimonials diganti menjadi **Tips Kesehatan Gigi** (tanpa testimoni pasien, sesuai Permenkes 1787/2010); foto pasien bawaan template dihapus.

**Minggu 11 — Fitur klinik**
- **Foto diganti semua**: 3 foto slider + 2 foto galeri, nama file huruf kecil tanpa spasi, ukuran sesuai pedoman (slider ≤ 300 KB, galeri ≤ 150 KB), alt terisi. Sumber dan lisensi tercatat di `sumber-gambar.txt`. Tidak ada foto pasien.
- **Form pendaftaran**: form bawaan template disimpan sebagai komentar di kode (tidak dihapus) dan diganti Google Form di bagian "Daftar Janji Temu" + catatan privasi. Isi form mengikuti rancangan PPT: nama, nomor WhatsApp, layanan (drop-down), tanggal, keluhan singkat (opsional), persetujuan. Tanpa email dan NIK.
- **Form ulasan anonim** di bagian "Beri Masukan untuk Layanan Kami": 6 pertanyaan skala 1–5 + saran, tanpa data pribadi, hasil masuk Google Sheets untuk evaluasi internal.
- **Peta lokasi** di bagian Lokasi: peta embed + tombol "Buka petunjuk arah di Google Maps". Footer berisi alamat dan link "Lihat peta".
- **WhatsApp di 3 tempat**: nomor telepon di hero, ikon WhatsApp di footer, dan tombol melayang "Buat Janji via WhatsApp" di pojok kanan bawah. Pesan otomatis terisi (ada kolom Nama: dan Layanan:), tanpa meminta data sensitif.

## Yang Harus Diganti Sebelum Dikumpulkan

Bagian ini hanya bisa diisi pemilik akun, sudah ditandai komentar "GANTI ..." di dalam `index.html`:

1. **Link Google Form pendaftaran** — buat form di akun Google kelompok (Kirim → tab `<>` Sematkan), sudah terpasang form "Pendaftaran Janji Temu" milik kelompok.
2. **Link Google Form ulasan** — sama, ganti `GANTI-DENGAN-ID-FORM-ULASAN` di bagian Ulasan.
3. **Nomor WhatsApp** — sudah terpasang nomor WhatsApp 6281325954190 di 3 tempat (hero, footer, tombol melayang).
4. **Lokasi peta** — saat ini contoh lokasi Universitas Muhammadiyah Surabaya. Jika kelompok memakai alamat lain, ganti alamat peta dari menu Bagikan → Sematkan peta di Google Maps.
5. **Nama file kumpul**: ubah nama ZIP menjadi `kelompokX_minggu11.zip` (X = nomor kelompok).

## Urutan Demo yang Disarankan

Menu dan Layanan → foto (tunjukkan nama file dan ukurannya di tab Network DevTools) → form pendaftaran (isi data fiktif, tunjukkan baris baru di Google Sheets) → form ulasan → peta → tiga tombol WhatsApp → tampilan HP (tekan F12, lebar 375 px, uji menu ☰ dan tombol melayang).

Konsep yang mungkin ditanya dosen:
- Kenapa form bawaan diganti? Karena `action="#booking"` hanya memuat ulang halaman dan tidak menyimpan data; Google Form menyimpan jawaban ke Sheets.
- Bedanya link peta biasa dan embed? Link biasa ditolak browser di dalam iframe ("refused to connect"); harus memakai link Sematkan/Embed.
- Kenapa tidak menanyakan email/NIK? Prinsip data minimal (UU PDP No. 27/2022): kumpulkan hanya data yang dibutuhkan untuk janji temu.
- Kenapa tidak ada testimoni pasien? Permenkes 1787/2010 melarang testimoni pasien untuk promosi layanan kesehatan, jadi diganti Tips Kesehatan Gigi dan ulasan anonim untuk evaluasi internal.
