<p align="center"><img src="logo.png" width="110" alt="Logo Zenn Cube"></p>
<h1 align="center">Zenn Cube</h1>
<p align="center">Timer rubik 3x3, solver, dan rumus CFOP lengkap. Ringan di HP dan bisa dipakai tanpa internet.</p>

## Fitur

- **Timer** gaya csTimer: tahan sampai hijau, lepas, ketuk untuk berhenti. Ada inspeksi 15 detik (opsional), +2, dan DNF.
- **Scramble**: tombol acak dan tombol pensil untuk menulis scramble sendiri.
- **Riwayat**: PB, sum, rata-rata, ao5, ao12, ao50, ao100, grafik, dan cadangan data.
- **Solver**: isi warna di jaring kubus, lalu pilih Penuh, Cross putih, F2L, OLL, atau PLL.
- **Rumus**: 41 F2L, 57 OLL, 21 PLL, lengkap dengan gambar dan animasi langkah.
- Suara klik, backsound, wallpaper sendiri, tema terang / gelap / ikut sistem.

## Cara online-kan lewat HP (GitHub Pages)

1. Ekstrak file ZIP di HP.
2. Buka [github.com](https://github.com) di Chrome, masuk ke akunmu, lalu buat repository baru bernama `zenn-cube` dengan pilihan **Public**.
3. Di halaman repository, pilih **uploading an existing file** (atau **Add file → Upload files**), pilih **semua file** hasil ekstrak, lalu **Commit changes**.
   Kalau tombolnya tidak muncul, aktifkan **Situs desktop** di menu Chrome.
4. Buka **Settings → Pages**. Pada **Branch** pilih `main` dan folder `/ (root)`, lalu **Save**.
5. Tunggu 1–2 menit. Aplikasimu ada di `https://NAMAKAMU.github.io/zenn-cube/`
6. Buka alamat itu, lalu menu Chrome **⋮ → Tambahkan ke layar utama / Instal aplikasi**.

## Ganti logo

Siapkan gambar **PNG persegi, 512 x 512**, beri nama persis `logo.png`, lalu upload ke repository untuk menimpa yang lama.
Logo di dalam aplikasi langsung berubah saat dibuka online. Ikon di layar utama HP kadang perlu dihapus lalu dipasang ulang.

## Isi file

| File | Isinya |
| --- | --- |
| `index.html` | susunan layar |
| `style.css` | warna dan tampilan |
| `app.js` | timer, riwayat, tombol, setelan |
| `cube.js` | gerakan kubus, scramble, gambar |
| `solver.js`, `worker.js` | solver |
| `algs.js` | daftar rumus (bisa kamu ganti dengan rumus favoritmu) |
| `audio.js` | suara klik dan backsound |
| `sw.js`, `manifest.json` | mode offline dan pasang ke layar utama |

## Catatan

- Backsound mulai setelah layar pembuka diketuk, karena browser HP tidak mengizinkan suara otomatis.
- Riwayat, wallpaper, dan lagu pilihanmu tersimpan di HP itu saja. Unduh cadangan riwayat dari **Setelan**.
- Scramble dipegang dengan putih di atas dan hijau di depan. Solver dan rumus memakai kuning di atas.

## Credit

Dibuat oleh **Zenn** · Credit: **Shnndy**
