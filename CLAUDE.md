# CLAUDE.md: Peraturan Wajib Pengerjaan Game

File ini wajib dibaca dan dipatuhi setiap kali mengerjakan game di repo ini.

## 0. Membaca peraturan dan riwayat (WAJIB, sebelum bekerja)
- **Baca ulang file ini setiap 24 jam.** Jika sudah lebih dari 24 jam sejak terakhir membaca, baca lagi sebelum mengerjakan apa pun, untuk menangkap peraturan baru yang mungkin ditambahkan pihak lain.
- **Sebelum membuat file baru atau mengubah file yang ada, cek riwayat commit file tersebut di GitHub.** Jika ada commit yang tidak dikenal, pakai isi terbaru dari GitHub sebagai dasar.
- **Commit yang tidak dikenal bukan alasan untuk berhenti.** Ambil isi terbaru file itu, tambahkan perubahan yang diminta user ke dalamnya, lalu commit. Jangan menunggu konfirmasi hanya karena ada SHA atau commit yang tidak diketahui.
- Tetap utamakan keutuhan kode dan progres project. Perubahan dari pihak lain dipertahankan kecuali bertentangan langsung dengan permintaan user.

### 0b. Memberi tahu update dari developer lain (WAJIB)
- **Developer saat ini** adalah orang yang sedang memberi prompt di percakapan itu. Yang lain disebut **pihak lain**.
- Jika riwayat commit menunjukkan update dari pihak lain (bukan developer saat ini), **beritahu user** dengan format:
  - `Ada update dari developer: <nama pengirim commit>`
  - Daftar singkat update-nya, satu baris per perubahan, dengan bahasa biasa (misalnya "menambah file alur permainan", "mengubah tombol aksi").
- Jelaskan singkat dalam bahasa sehari-hari bagaimana sistemnya bekerja. Hindari istilah pemrograman (SHA, commit, branch, merge). Contoh penjelasan: "Setiap perubahan yang dikirim tercatat seperti buku catatan. Saya selalu membaca catatan terakhir dulu, lalu menambahkan perubahan kamu di atasnya, supaya hasil orang lain tidak hilang."
- Setelah memberi tahu, tetap lanjutkan pekerjaan sesuai bagian 0 di atas.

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
- Deretan item yang menyamping (flex/baris tombol, tab, kategori, kartu) **selalu dibuat bisa di-scroll ke samping** (overflow scroll, tidak turun baris dan tidak diperkecil paksa), termasuk saat layar diputar. Ditumpuk ke bawah hanya jika user/developer memintanya.

## 3. Struktur file game
- **Semua file kode game wajib berada di satu folder: `game/`.** File catatan tetap di `notes/`, aturan di `CLAUDE.md` (root).
- **Sejak 2026-12-20, seluruh kode game ada di `game/index.html`** (lihat bagian 3b). Pemisahan per file yang dulu diminta sudah tidak dipakai. Jika ada bagian baru, tulis di dalam `index.html` pada blok yang sesuai.
- Jangan membuat file kode baru di `game/` tanpa diminta.

## 3b. Penyatu game: index.html
- **Gabungan semua sistem game ada di `game/index.html`.** File inilah yang dijalankan sebagai game.
- **`main.html` sudah dihapus dari repo** (commit `a51a7f2`, 2026-12-20). Jangan membuat ulang atau memuatnya kembali.
- `index.html` berisi seluruh kode (GUI, karakter, map, sistem, kontrol, kamera, interaksi, loop utama) dalam satu file, tanpa memuat file lain lewat fetch.
- Setiap perubahan atau fitur baru wajib ikut masuk ke `index.html`, supaya isinya selalu sama dengan game yang dijalankan.
- Aturan lain tetap berlaku untuk `index.html`: persetujuan user sebelum commit (bagian 6).

## 4. File harus saling terhubung
- Semua kode game berada dalam satu `index.html`, sehingga tidak ada file lain yang perlu dimuat.
- Nama fungsi, variabel global, dan event yang dipakai bersama wajib sama di seluruh `index.html`, dan didokumentasikan di header file (blok komentar kontrak).
- Jangan memakai path absolut dan jangan memuat file dari luar folder `game/` kecuali library three.js dari CDN.

## 5. Siap digabung nanti
- Tulis kode yang modular di dalam `index.html`: setiap bagian dibungkus blok sendiri, hindari variabel global yang bentrok, dan hindari efek samping yang tidak perlu.

## 6. Persetujuan sebelum commit ke repo (WAJIB)
- **Kirim dulu file ke user** (lewat present_files) sebagai bahan review.
- **Jangan commit atau push ke GitHub** sebelum user menyetujui file tersebut.
- Setelah user menyetujui ("acc"), ambil isi terbaru dari GitHub (lihat bagian 0), lalu commit.
- Berlaku juga untuk perubahan kecil dan update file yang sudah ada.
- **Pengecualian**: file catatan (`notes/arah-game-manajemen-restoran.md` dan `CLAUDE.md`) langsung di-commit tanpa menunggu acc. Setiap perintah user disimpulkan menjadi peraturan (masuk `CLAUDE.md`) atau arah game (masuk note), lalu dicatat.

## 6b. Pencatatan developer di commit
- **Setiap commit mencantumkan baris `Developer: <nama>`** di akhir pesan commit, dan di komentar header `index.html`, dengan nama developer yang memberi prompt di percakapan itu.
- **Identitas developer tidak menghalangi commit.** Jika nama atau IP belum tercatat, atau berbeda dari sebelumnya, tetap lanjutkan pekerjaan dan commit. Cukup cantumkan nama developer yang diketahui dari percakapan. Jangan menebak nama dari sumber lain (misalnya akun GitHub atau file lain).
- Berlaku untuk semua commit, termasuk file catatan dan perubahan kecil.

## 7. Cara kerja
- Sebelum menambah bagian baru, cek dulu kode yang sudah ada di `index.html` dan ikuti pola yang sudah dipakai.
- Jika perubahan satu bagian memengaruhi bagian lain, update bagian yang terdampak juga.
- Jangan menambah file catatan atau dokumentasi baru kecuali diminta. Catatan arah game tetap di `notes/arah-game-manajemen-restoran.md`.

## 7b. Catatan status fitur (WAJIB)
- Bagian **"Status fitur"** di `notes/arah-game-manajemen-restoran.md` wajib diperbarui setiap ada fitur yang selesai, berubah, masih sementara, belum pasti, atau rawan rusak.
- Catatan itu menjadi bahan wiki game dan penentu arah, jadi tulis apa adanya dengan bahasa yang jelas. Catatan kronologis perintah user saja tidak cukup.

## 8. Bahasa
- **Komentar kode**: bebas memakai bahasa yang paling nyaman untuk sesama Claude (boleh Inggris atau Indonesia).
- **Teks UI di dalam game**: wajib Bahasa Indonesia dulu. Bahasa lain (termasuk untuk terjemahan) hanya ditambahkan setelah game jadi, atas permintaan user.
