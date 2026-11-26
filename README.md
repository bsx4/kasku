# Kas Rumah Tangga — versi GitHub + sinkron keluarga

Aplikasi catatan keuangan rumah tangga yang bisa dipasang di HP (Android/iPhone), tetap bisa dipakai saat offline, dan tersinkron otomatis antara Anda dan pasangan lewat Firebase (gratis).

| File | Fungsi |
|---|---|
| `index.html` | Aplikasinya |
| `firebase-config.js` | **Diisi** dengan konfigurasi Firebase Anda |
| `firestore.rules` | Aturan keamanan: **ganti** dengan email Anda & istri |
| `sw.js`, `manifest.json`, `icon-*.png` | Agar bisa diinstal & jalan offline |

Tanpa langkah Firebase, aplikasi tetap jalan, tapi data hanya tersimpan di satu perangkat.

---

## 1. Buat proyek Firebase (± 10 menit, sekali saja)

1. Buka **https://console.firebase.google.com**, masuk dengan akun Google, klik **Create a project**. Beri nama, misalnya `kas-rumah`. Google Analytics boleh dimatikan.
2. **Login:** menu **Build → Authentication → Get started**.
   - Tab **Sign-in method**: aktifkan **Email/Password**, lalu aktifkan juga **Google**.
   - Tab **Settings → Authorized domains**: klik **Add domain**, isi `namaanda.github.io` (alamat GitHub Pages Anda, tanpa `https://` dan tanpa nama folder).
3. **Database:** menu **Build → Firestore Database → Create database**.
   - Lokasi: pilih **asia-southeast2 (Jakarta)**. Lokasi tidak bisa diubah lagi setelah dibuat.
   - Mode: **production mode**.
4. **Aturan keamanan:** di Firestore, buka tab **Rules**.
   - Hapus isinya, lalu tempel isi file `firestore.rules`.
   - Ganti dua email contoh dengan email Anda dan email istri, ditulis dengan huruf kecil.
   - Klik **Publish**.
5. **Konfigurasi aplikasi:** klik ikon gerigi → **Project settings → Your apps**.
   - Klik ikon **`</>`** (Web), beri nama, lalu **Register app**. Firebase Hosting tidak perlu dicentang.
   - Salin nilai `apiKey`, `authDomain`, `projectId`, dst. ke file `firebase-config.js`.

> `apiKey` Firebase memang dirancang untuk terlihat publik. Yang melindungi data adalah aturan di langkah 4: hanya email yang terdaftar dan sudah diverifikasi yang bisa membaca atau menulis.

## 2. Unggah ke GitHub Pages

1. Di github.com buat repositori baru, misalnya `kas-rumah`, lalu pilih **Public**. Ini gratis, dan data Anda tetap tidak terlihat karena tersimpan di Firebase, bukan di GitHub.
2. Klik **Add file → Upload files**, seret semua file di folder ini (termasuk `firebase-config.js` yang sudah diisi), lalu klik **Commit changes**.
3. Buka **Settings → Pages → Branch: `main` / `(root)` → Save**. Tunggu 1–2 menit sampai muncul alamat `https://namaanda.github.io/kas-rumah/`.

## 3. Mulai dipakai berdua

1. **Anda dulu:** buka alamatnya di Chrome HP, ketuk **Masuk untuk sinkron** di kanan atas.
   - Pilih **Masuk dengan Google**, atau isi email + sandi lalu ketuk **Daftar**.
   - Kalau daftar dengan email + sandi, buka email verifikasi dari Firebase, lalu ketuk akun → **Saya sudah verifikasi**.
2. **Pindahkan data lama (opsional):** di versi Claude, buka **Pengaturan → Salin cadangan**. Lalu di versi ini, buka **Pengaturan → Pulihkan dari teks**.
   - Atau ketuk **Hapus data contoh** untuk mulai dari kosong.
3. **Istri:** buka alamat yang sama di HP-nya dan masuk dengan emailnya. Isi buku kas bersama akan muncul otomatis.
4. **Instal:** di Chrome, ketuk menu **⋮ → Instal aplikasi** (atau *Tambahkan ke layar utama*).

## Catatan penting

- **Offline:** catatan yang dibuat tanpa sinyal tersimpan di HP dan otomatis terkirim begitu online.
- **Mencatat bersamaan:** setiap transaksi disimpan terpisah, jadi tidak saling menimpa. Pengecualiannya pengaturan (anggaran, target, tagihan): kalau diubah dua orang pada detik yang sama, yang terakhir disimpan yang berlaku.
- **Kuota gratis Firebase:** sekitar 50.000 baca dan 20.000 tulis per hari, cukup untuk pemakaian keluarga selama bertahun-tahun.
- **Menambah anggota keluarga:** tambahkan emailnya di aturan Firestore, lalu klik **Publish**.
- **Mengubah aplikasi:** unggah ulang `index.html` ke GitHub. Di HP, tutup lalu buka aplikasinya dua kali agar versi baru terpakai.
- **Cadangan:** tetap unduh file cadangan secara berkala dari menu **Pengaturan**.
