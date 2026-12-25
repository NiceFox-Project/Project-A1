# CLAUDE.md: Peraturan Wajib Pengerjaan Game

File ini wajib dibaca dan dipatuhi setiap kali mengerjakan game di repo ini.

## 0. Membaca peraturan dan riwayat (WAJIB, sebelum bekerja)
- **Baca ulang file ini setiap 24 jam.** Jika sudah lebih dari 24 jam sejak terakhir membaca, baca lagi sebelum mengerjakan apa pun, untuk menangkap peraturan baru yang mungkin ditambahkan pihak lain.
- **Sebelum membuat file baru atau mengubah file yang ada, cek riwayat commit file tersebut di GitHub.** Pastikan tidak ada commit dari pihak lain yang belum diketahui. Jika ada, sesuaikan pekerjaan dengan isi commit itu dulu sebelum mengubah apa pun.
- Jika SHA file di GitHub berbeda dari yang diharapkan, atau ada commit yang tidak dikenal, jangan menimpa. Beri tahu user dan tunggu arahan.
- Tujuannya: menghindari konflik dan pekerjaan ganda akibat update dari contributor lain, yang bisa memperlambat progres project.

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
- **Dilarang memakai efek glow** (box-shadow cahaya) pada GUI. Tombol dan panel cukup polos semi-transparan. Efek tekan boleh berupa perubahan ukuran kecil atau warna.
- NPC tidak boleh memakai rok atau sarung. Wajah NPC hanya berupa mata (tanpa hidung, mulut, telinga), dan perbedaannya ada pada desain mata.

## 3. Struktur file game
- **Semua file kode game wajib berada di satu folder: `game/`.** File catatan tetap di `notes/`, aturan di `CLAUDE.md` (root).
- **Sejak 2026-12-20, seluruh kode game ada di `game/index.html`** (lihat bagian 3b). Pemisahan per file yang dulu diminta sudah tidak dipakai. Jika ada bagian baru, tulis di dalam `index.html` pada blok yang sesuai.
- Jangan membuat file kode baru di `game/` tanpa diminta.

## 3b. Penyatu game: index.html
- **Gabungan semua sistem game ada di `game/index.html`.** File inilah yang dijalankan sebagai game.
- **`main.html` sudah dihapus dari repo** (commit `a51a7f2`, 2026-12-20). Jangan membuat ulang atau memuatnya kembali.
- `index.html` berisi seluruh kode (GUI, karakter, map, sistem, kontrol, kamera, interaksi, loop utama) dalam satu file, tanpa memuat file lain lewat fetch.
- Setiap perubahan atau fitur baru wajib ikut masuk ke `index.html`, supaya isinya selalu sama dengan game yang dijalankan.
- Aturan lain tetap berlaku untuk `index.html`: persetujuan user sebelum commit (bagian 6), dan tanda tangan developer (bagian 6b).

## 4. File harus saling terhubung
- Semua kode game berada dalam satu `index.html`, sehingga tidak ada file lain yang perlu dimuat.
- Nama fungsi, variabel global, dan event yang dipakai bersama wajib sama di seluruh `index.html`, dan didokumentasikan di header file (blok komentar kontrak).
- Jangan memakai path absolut dan jangan memuat file dari luar folder `game/` kecuali library three.js dari CDN.

## 5. Siap digabung nanti
- Tulis kode yang modular di dalam `index.html`: setiap bagian dibungkus blok sendiri, hindari variabel global yang bentrok, dan hindari efek samping yang tidak perlu.

## 6. Persetujuan sebelum commit ke repo (WAJIB)
- **Kirim dulu file ke user** (lewat present_files) sebagai bahan review.
- **Jangan commit atau push ke GitHub** sebelum user menyetujui file tersebut.
- Setelah user menyetujui ("acc"), cek riwayat commit file tersebut (lihat bagian 0), lalu baru kirim ke repo.
- Berlaku juga untuk perubahan kecil dan update file yang sudah ada.
- **Pengecualian**: file catatan (`notes/arah-game-manajemen-restoran.md` dan `CLAUDE.md`) langsung di-commit tanpa menunggu acc, tetap dengan cek riwayat commit lebih dulu. Setiap perintah user disimpulkan menjadi peraturan (masuk `CLAUDE.md`) atau arah game (masuk note), lalu dicatat.

## 6b. Tanda tangan developer (WAJIB)
- **Setiap commit wajib mencantumkan nama developer yang memberi prompt**, lewat baris `Developer: <nama>` di akhir pesan commit. Juga di komentar header `index.html` yang di-commit.
- **Nama ditanyakan hanya sekali**, yaitu saat pertama kali bekerja dengan user baru. Setelah itu tidak perlu bertanya lagi setiap commit atau push.
- **Identifikasi lewat IP perangkat**: saat nama developer dicatat, catat juga IP perangkat yang memberi prompt. Jika IP perangkat yang memberi prompt sama dengan yang tercatat, berarti developer yang sama, dan Claude boleh langsung commit atau push tanpa bertanya.
- **Jika IP berbeda atau belum tercatat**, Claude wajib bertanya dulu nama developer sebagai pertanyaan wajib dan tidak boleh commit atau push sebelum dijawab. Setelah dijawab, nama dan IP baru dicatat.
- Jangan menebak atau mengisi nama dari sumber lain (misalnya nama akun GitHub, nama di memori, atau nama dari file lain). Nama harus datang langsung dari user di percakapan ini.
- Berlaku untuk semua commit, termasuk file catatan dan perubahan kecil.

## 7. Cara kerja
- Sebelum menambah bagian baru, cek dulu kode yang sudah ada di `index.html` dan ikuti pola yang sudah dipakai.
- Jika perubahan satu bagian memengaruhi bagian lain, update bagian yang terdampak juga.
- Jangan menambah file catatan atau dokumentasi baru kecuali diminta. Catatan arah game tetap di `notes/arah-game-manajemen-restoran.md`.

## 8. Bahasa
- **Komentar kode**: bebas memakai bahasa yang paling nyaman untuk sesama Claude (boleh Inggris atau Indonesia).
- **Teks UI di dalam game**: wajib Bahasa Indonesia dulu. Bahasa lain (termasuk untuk terjemahan) hanya ditambahkan setelah game jadi, atas permintaan user.
