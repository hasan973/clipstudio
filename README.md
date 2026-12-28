# ClipStudio V5 — paket hosting gratis

Paket ini menyiapkan situs ClipStudio dengan FFmpeg WebAssembly di-host bersama situs (same-origin), bukan memanggil worker FFmpeg dari CDN. Ini menghindari masalah worker lintas-domain yang muncul pada versi sebelumnya.

## Cara menerbitkan gratis lewat GitHub Pages

1. Masuk ke GitHub dan buat repository baru bernama `clipstudio`.
2. Unggah **seluruh isi folder ZIP** ini ke repository (pastikan `index.html`, `package.json`, folder `scripts`, dan `.github` berada di bagian paling atas/root repository).
3. Buka **Settings → Pages**. Pada bagian Build and deployment, pilih **GitHub Actions** jika belum terpilih.
4. Buka tab **Actions**. Workflow “Deploy ClipStudio V5” akan berjalan otomatis setelah file masuk ke branch `main`.
5. Setelah workflow selesai dengan status sukses, buka alamat Pages yang ditampilkan GitHub. Alamatnya biasanya berbentuk `https://USERNAME.github.io/clipstudio/`.

Tidak perlu membeli hosting. Saat proses build, GitHub mengunduh paket FFmpeg resmi lalu menyalin file JavaScript, worker, dan WebAssembly ke situs.

## Catatan

- Gunakan alamat HTTPS hasil hosting; membuka `index.html` langsung dari penyimpanan HP (`file://`) tidak cocok untuk worker FFmpeg.
- Saat ekspor pertama, browser perlu mengunduh mesin FFmpeg sekitar 30 MB. Gunakan Wi-Fi bila memungkinkan.
- Proses encoding video memerlukan memori dan daya perangkat. Video panjang/resolusi tinggi bisa lambat atau gagal pada ponsel dengan memori terbatas.
- File video diproses di browser pada perangkat; tidak diunggah ke server hosting oleh aplikasi ini.
- Paket ini belum diuji pada semua model Android/browser. Pastikan uji dengan video pendek terlebih dahulu.
