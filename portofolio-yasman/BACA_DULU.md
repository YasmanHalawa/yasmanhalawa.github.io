# Website Portofolio — Yasman Halawa

Website statis (HTML + CSS + JavaScript murni), tanpa proses build dan tanpa database.

```
portofolio-yasman/
├── index.html              ← seluruh isi halaman
├── assets/css/style.css    ← tampilan (warna di bagian :root paling atas)
├── assets/css/icons.css    ← ikon (sudah ditanam, jangan diedit manual)
├── assets/js/main.js       ← menu ponsel, animasi, menu aktif
└── assets/img/foto-yasman.jpg
```

## Mencoba di laptop
Klik dua kali `index.html`, atau buka folder ini di VS Code lalu jalankan ekstensi *Live Server*.

## Yang perlu dilengkapi (cari di index.html)
1. **Dashboard gambut**: cari `Dashboard pemantauan · segera hadir`, ganti `href="#"` dengan alamat dashboard,
   lalu hapus `is-soon` dan `aria-disabled="true"`.
2. **Tautan artikel**: tambahkan tautan DOI/URL untuk artikel Coding 2026, TELKA 2025, dan Coding 2024
   (contohnya sudah ada pada artikel JOSH 2024).
3. **Profil akademik**: GitHub sudah terpasang. Tambahkan tautan Google Scholar dan SINTA di bagian Kontak
   (salin salah satu `<a class="c-item">`).
4. **CV**: simpan `cv-yasman-halawa.pdf` di folder `assets/`, lalu tambahkan tombol di bagian hero:
   `<a class="btn btn-ghost" href="assets/cv-yasman-halawa.pdf" download>Unduh CV</a>`
5. **Proyek baru** (klien, Evenesia, dsb.): salin satu blok `<article class="row">` di bagian *Proyek Lainnya*.

## Memasang di hosting
**A. Sebagai website statis (paling mudah)**
- Di CloudPanel/aaPanel: buat situs *Static HTML* untuk domain Anda, unggah semua isi folder ini
  ke folder publik situs, lalu aktifkan SSL Let's Encrypt.
- Bisa juga gratis di GitHub Pages, Netlify, atau Vercel sambil menunggu VPS.

**B. Di dalam proyek Laravel 12**
1. Salin folder `assets/` ke `public/assets/`.
2. Salin isi `index.html` ke `resources/views/portofolio.blade.php`.
3. Di `routes/web.php`: `Route::view('/', 'portofolio');`
4. Jika memakai Blade, ganti `href="assets/..."` menjadi `href="{{ asset('assets/...') }}"`.
   Cara B berguna bila nanti isi proyek/publikasi ingin dikelola dari database dan halaman admin.
