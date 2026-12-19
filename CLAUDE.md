# CLAUDE.md: Peraturan Wajib Pengerjaan Game

File ini wajib dibaca dan dipatuhi setiap kali mengerjakan game di repo ini.

## 1. Teknologi
- Game ini memakai **three.js** untuk rendering 3D di web.
- Semua kode harus berjalan di browser tanpa build step kecuali diminta lain.
- Jangan menambah library lain tanpa persetujuan.

## 2. Desain wajib orisinal
- **Dilarang memakai desain template** (layout, tema warna, UI kit, atau tampilan default dari template/generator yang umum).
- Setiap bagian GUI, map, dan karakter harus punya identitas visual sendiri yang sesuai dengan tema restoran game ini.
- Jika ragu, tanyakan dulu ke user sebelum menerapkan gaya visual, jangan pilih gaya generik.

## 2b. Orientasi, ikon, dan aturan visual
- Game **LANDSCAPE**. Jangan menampilkan notifikasi "putar perangkat", cukup buat tampilannya landscape.
- **Dilarang memakai emoji** sebagai ikon. Pakai SVG atau ikon custom.
- NPC tidak boleh memakai rok atau sarung. Wajah NPC hanya berupa mata (tanpa hidung, mulut, telinga), dan perbedaannya ada pada desain mata.

## 3. Pisahkan file per bagian
- **Semua file kode game wajib berada di satu folder: `game/`.** File catatan tetap di `notes/`, aturan di `CLAUDE.md` (root).
- Setiap bagian game wajib punya file sendiri, misalnya:
  - `map.html` : layout ruang, dapur, area masuk, dan logika perluasan area
  - `gui.html` : HUD, panel menu/stok/karyawan/upgrade, popup rekap dan kalah
  - `karakter.html` : pemain, pelanggan, dan karyawan
  - `sistem.html` : menu dan resep, kedatangan pelanggan, bahan baku, keuangan
  - `alur.html` : state permainan (awal, loop harian, progres level, kalah)
- Jangan menaruh semua kode dalam satu file, kecuali diminta.
- Jika ada bagian baru, buat file baru dengan nama yang jelas sesuai fungsinya.

## 3b. Penyatu game: index.html (bukan main.html)
- **Gabungan semua sistem game ada di `game/index.html`.** File inilah yang dijalankan sebagai game.
- **`main.html` tidak dipakai lagi.** Jangan memakainya, jangan memuatnya, dan jangan menambah fitur ke sana.
- `index.html` berisi seluruh kode (GUI, karakter, map, sistem, kontrol, kamera, interaksi, loop utama) dalam satu file, tanpa memuat file lain lewat fetch.
- Setiap perubahan atau fitur baru wajib ikut masuk ke `index.html`, supaya isinya selalu sama dengan game yang dijalankan.
- Aturan lain tetap berlaku untuk `index.html`: persetujuan user sebelum commit (bagian 6), dan tanda tangan developer (bagian 6b).

## 4. File harus saling terhubung
- Semua file wajib bisa berjalan bersama dalam satu folder game.
- Setiap file wajib bisa membaca file lain yang dibutuhkan, lewat path relatif di dalam folder `game/` (misalnya `./map.html`) atau cara impor yang sudah disepakati.
- Jangan memakai path absolut, dan jangan mengandalkan file yang tidak ada di folder game.
- Nama fungsi, variabel global, dan event yang dipakai bersama wajib sama di semua file, dan didokumentasikan di bagian atas file yang mendefinisikannya.

## 5. Siap digabung nanti
- Karena semua file nantinya akan digabung menjadi satu game, tulis kode yang modular: hindari variabel global yang bentrok dan efek samping yang tidak perlu.
- Setiap file cukup jelas sehingga bisa dipindah ke build akhir tanpa perlu ditulis ulang.

## 6. Persetujuan sebelum commit ke repo (WAJIB)
- **Kirim dulu file ke user** (lewat SendUserFile) sebagai bahan review.
- **Jangan commit atau push ke GitHub** sebelum user menyetujui file tersebut.
- Setelah user menyetujui, baru file dikirim ke repo.
- Berlaku juga untuk perubahan kecil dan update file yang sudah ada.
- **Pengecualian**: file catatan (`notes/arah-game-manajemen-restoran.md` dan `CLAUDE.md`) langsung di-commit tanpa menunggu acc. Setiap perintah user disimpulkan menjadi peraturan (masuk `CLAUDE.md`) atau arah game (masuk note), lalu dicatat.

## 6b. Tanda tangan developer (WAJIB)
- **Setiap commit wajib mencantumkan nama developer yang memberi prompt**, lewat baris `Developer: <nama>` di akhir pesan commit. Juga di komentar header setiap file game yang di-commit.
- **Nama ditanyakan hanya sekali**, yaitu saat pertama kali bekerja dengan user baru. Setelah itu tidak perlu bertanya lagi setiap commit atau push.
- **Identifikasi lewat IP perangkat**: saat nama developer dicatat, catat juga IP perangkat yang memberi prompt. Jika IP perangkat yang memberi prompt sama dengan yang tercatat, berarti developer yang sama, dan Claude boleh langsung commit atau push tanpa bertanya.
- **Jika IP berbeda atau belum tercatat**, Claude wajib bertanya dulu nama developer sebagai pertanyaan wajib dan tidak boleh commit atau push sebelum dijawab. Setelah dijawab, nama dan IP baru dicatat.
- Jangan menebak atau mengisi nama dari sumber lain (misalnya nama akun GitHub, nama di memori, atau nama dari file lain). Nama harus datang langsung dari user di percakapan ini.
- Berlaku untuk semua commit, termasuk file catatan dan perubahan kecil.

## 7. Cara kerja
- Sebelum menambah bagian baru, cek dulu file yang sudah ada dan ikuti pola yang sudah dipakai.
- Jika perubahan satu file memengaruhi file lain, update file yang terdampak juga.
- Jangan menambah file catatan atau dokumentasi baru kecuali diminta. Catatan arah game tetap di `notes/arah-game-manajemen-restoran.md`.

## 8. Bahasa
- **Komentar kode**: bebas memakai bahasa yang paling nyaman untuk sesama Claude (boleh Inggris atau Indonesia).
- **Teks UI di dalam game**: wajib Bahasa Indonesia dulu. Bahasa lain (termasuk untuk terjemahan) hanya ditambahkan setelah game jadi, atas permintaan user.
