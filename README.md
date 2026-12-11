# STONES HERE.

Website statis untuk GitHub Pages. Tidak memerlukan database atau proses build.

## Aktifkan GitHub Pages

1. Buat repository **Public** baru di GitHub, misalnya `stones-here`.
2. Di repository tersebut, buka **Settings → Pages**. Pada **Build and deployment**, pilih **GitHub Actions**.
3. Buka folder proyek ini di terminal, lalu jalankan:

   ```powershell
   git init -b main
   git add index.html assets .github/workflows/pages.yml .gitignore README.md
   git commit -m "Add STONES HERE website"
   git remote add origin https://github.com/USERNAME/REPOSITORY.git
   git push -u origin main
   ```

4. Ganti `USERNAME` dan `REPOSITORY` pada URL remote dengan akun dan nama repository GitHub kamu.
5. Buka tab **Actions** dan tunggu workflow **Deploy static site to GitHub Pages** selesai.
6. URL website akan muncul di **Settings → Pages**. Umumnya formatnya `https://USERNAME.github.io/REPOSITORY/`.

Setiap push ke branch `main` akan menerbitkan ulang website secara otomatis. File katalog/foto dari Unsplash dan font dari Google Fonts memerlukan koneksi internet. Harga, produk, dan ulasan di website masih contoh; ganti dengan data toko yang sebenarnya sebelum dipublikasikan.
