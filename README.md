# albust.id Content Planner (PWA)

500 judul Reels + 100 ide Threads kontroversial (gaya debat) untuk **albust.id** (Financial, Mindset, Syariah x Crypto), dengan checklist "sudah dibuat", pencarian, filter, progres, streak, backup/restore, dan bisa dipasang sebagai aplikasi (PWA, jalan offline).

## Struktur file
| File | Isi |
|---|---|
| `index.html` | Tampilan dan logika aplikasi |
| `data/reels.json` | 500 judul Reels + caption |
| `data/threads.json` | 100 ide Threads |
| `sw.js` | Service worker (mode offline) |
| `manifest.json`, `icons/` | Pengaturan dan ikon PWA |

## Mengedit konten
Semua konten ada di folder `data/`, bukan di `index.html`. Setiap baris di `"data"` berbentuk:

```
[nomor, "KODE_KATEGORI", "Judul", "R", "Caption"]
```

- **nomor** harus berurutan mulai dari 1, tanpa loncat.
- **KODE_KATEGORI** harus ada di bagian `"cats"` file yang sama (misal `FD`, `MS`, `CR`).
- Format: `"R"` untuk Reels, `"T"` untuk Threads. Threads tidak memakai caption.
- Di dalam teks, baris baru ditulis `\n` dan tanda kutip ditulis `\"`.
- Setelah mengedit, cek dulu di [jsonlint.com](https://jsonlint.com). Satu koma atau kutip yang salah membuat aplikasi gagal memuat data.

File data selalu diambil dari server terlebih dulu, jadi perubahan langsung terlihat tanpa perlu menaikkan versi.

## Mengedit tampilan/kode
Setelah mengubah `index.html`, naikkan `VERSION` di `sw.js` (misal `v1.4.0` → `v1.4.1`) supaya pengguna otomatis mendapat versi baru.

## Cara publish ke GitHub Pages
1. Upload semua isi folder ini (`index.html`, `manifest.json`, `sw.js`, `.nojekyll`, folder `data/` dan `icons/`) ke root repository yang **Public**.
2. Buka **Settings → Pages**. Pada *Build and deployment* pilih **Deploy from a branch**, branch `main`, folder `/ (root)`, lalu Save.
3. Tunggu 1-2 menit. Untuk repo ini alamatnya: `https://tomcreativz.github.io/albust.id/`
4. Buka alamat itu di HP lewat Chrome/Safari, lalu **Install / Tambah ke Layar Utama**.

Aplikasi harus dibuka lewat alamat web (GitHub Pages atau server lokal). Kalau `index.html` dibuka langsung dari folder (dobel-klik), data tidak bisa dimuat.

## Sinkron antar perangkat
Progres bisa disamakan di semua perangkat lewat GitHub Gist privat (gratis):
1. Buka https://github.com/settings/tokens → **Generate new token (classic)** → centang hanya **gist** → Generate, lalu salin tokennya.
2. Di aplikasi: **Pengaturan → Sinkron antar perangkat** → tempel token → **Hubungkan**.
3. Ulangi langkah 2 di perangkat lain dengan token yang sama. Gist ditemukan otomatis.

Sinkron berjalan sendiri saat aplikasi dibuka dan beberapa detik setelah setiap perubahan. Kalau dua perangkat mengubah item yang berbeda, keduanya digabung; kalau item yang sama, perubahan paling akhir yang dipakai. Token hanya disimpan di browser perangkat itu. Jangan bagikan token ke orang lain.

## Catatan
- Progres tersimpan di perangkat (localStorage). Pakai **Pengaturan → Backup** untuk memindahkan antar perangkat. Backup lama tetap bisa dipulihkan.
- Streak dan estimasi selesai dihitung terpisah untuk Reels dan Threads.
- Semua path bersifat relatif, jadi aman dipakai di subfolder GitHub Pages.
