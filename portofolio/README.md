# KY-DEV APK Share

Website untuk mengunggah APK dan membagikan tautan unduh unik. Hanya administrator yang dapat mengunggah; penerima tautan dapat mengunduh tanpa login. Antarmuka tersedia dalam 10 bahasa.

## Hosting gratis di Netlify saja

Website, fungsi login, dan file tersimpan di Netlify menggunakan Netlify Blobs. Tidak perlu akun Cloudflare/R2 atau environment variables. Username dan password administrator diperiksa oleh fungsi server; password tidak disimpan sebagai teks biasa, hanya sebagai hash.

Netlify membatasi request/response fungsi yang tidak di-stream ke 6 MB. Karena file biner dikodekan saat melewati fungsi, ukuran APK dibatasi **4 MiB per file** agar upload dan download tetap di bawah batas platform. Aplikasi APK yang lebih besar tidak dapat diunggah dengan konfigurasi ini.

### Deploy

1. Unggah folder proyek ke repository GitHub/GitLab. Sertakan `netlify.toml`, `netlify/`, `public/`, dan `package.json`.
2. Di Netlify, pilih **Add new site → Import an existing project**, lalu pilih repository tersebut.
3. Pastikan **Base directory** kosong (root proyek). `netlify.toml` sudah mengatur folder publik (`public`) dan fungsi (`netlify/functions`); build command boleh dikosongkan.
4. Deploy, buka alamat HTTPS yang diberikan Netlify, lalu login sebagai administrator menggunakan username `KY-DEV` dan password `KY DEV123`.

### Deploy ulang setelah mengubah kode

- **Situs terhubung ke Git:** simpan perubahan, commit, lalu push ke branch yang terhubung ke Netlify. Netlify akan membuat deploy baru. Periksa tab **Deploys** dan tunggu status deploy terbaru menjadi **Published**.
- **Deploy melalui CLI:** dari root proyek, pasang Node.js 20+, lalu jalankan:

  ```powershell
  npm install
  npx netlify-cli login
  npx netlify-cli link
  npx netlify-cli deploy --prod
  ```

  Saat `netlify link` meminta pilihan, pilih situs Netlify yang sudah ada. Jalankan perintah deploy dari root proyek, bukan dari folder `public`, agar fungsi server ikut terunggah.

Jangan hanya mengunggah folder `public` lewat drag-and-drop; itu tidak menyertakan fungsi server. Gunakan Git atau Netlify CLI.

Jangan masukkan kunci pemilik asli ke kode website, repository, atau chat. Jika sebelumnya mengikuti panduan R2, cabut/revoke API token R2 lama di Cloudflare; kode ini tidak lagi menggunakannya. Bila ada `MAX_UPLOAD_BYTES` lama yang lebih besar, aplikasi otomatis membatasi unggahan ke 4 MiB.

### Kuota dan biaya

Netlify Free memiliki kuota penggunaan bulanan. Fungsi, bandwidth upload/download, dan deploy dapat memakai kuota itu. Jika habis, fungsi atau situs bisa berhenti sampai kuota diperbarui atau paket diubah. Agar tetap tanpa tagihan, gunakan paket Free dan jangan membeli/aktifkan credit pack atau layanan berbayar. Periksa halaman billing Netlify secara berkala; penggunaan gratis tidak berarti tanpa batas.

## Menjalankan lokal

Gunakan Node.js 20 atau lebih baru:

```powershell
npm install
npm run dev
```

Netlify Dev membuka website di `http://localhost:8888`. Jangan jalankan situs ini memakai server statis seperti Live Server atau membuka `public/index.html` langsung; cara tersebut hanya menyajikan HTML dan tidak menjalankan fungsi API untuk login, upload, dan download. Setelah mengubah atau memindahkan file di `netlify/functions/`, deploy ulang situs Netlify agar fungsi terbaru aktif.

## Catatan file dan privasi

File yang diunggah harus berekstensi `.apk`, tidak lebih dari 4 MiB, dan memiliki signature ZIP yang valid. Pemeriksaan ini tidak memastikan aplikasi bebas malware atau berasal dari penerbit tepercaya. Netlify Blobs menyimpan file secara persisten. Siapa pun yang memiliki tautan unik dapat mengunduh APK tersebut.
