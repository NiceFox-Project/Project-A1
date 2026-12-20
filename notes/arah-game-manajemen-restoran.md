# Arah Game: Manajemen Restoran

Status: draft, belum final (perlu dikonfirmasi)

## Keputusan dan perintah dari user (dicatat berurutan)
- **Teknologi**: three.js, berjalan di browser tanpa build step.
- **Orientasi**: LANDSCAPE. Tidak ada notifikasi "putar perangkat", cukup tampilannya landscape. Bila HP portrait, layar game diputar 90 derajat otomatis di `main.html`.
- **Desain**: orisinal, dilarang memakai desain template. Jika ragu soal gaya visual, tanya dulu.
- **Struktur file**: file source game dipisah per bagian (gui, map, karakter, sistem, alur), semuanya di folder `game/`. File note tidak dipisah-pisah.
- **Persetujuan**: setiap file game dikirim dulu ke user untuk direview. Belum boleh di-commit ke GitHub sebelum disetujui. Catatan (note dan CLAUDE.md) langsung di-commit.
- **Bahasa**: komentar kode bebas (Inggris atau Indonesia). Teks UI di dalam game Bahasa Indonesia dulu. Bahasa lain ditambahkan setelah game jadi.
- **GUI, joystick**: lingkaran semi-transparan abu-abu. Gagang polos. Di sisi luar ada cahaya ambient lembut. Tidak ada tekstur.
- **GUI, tombol jump**: bulat, semi-transparan, ikon SVG chevron dengan garis di bawah (opsi 6). Dilarang memakai emoji untuk ikon.
- **Karakter player**: manager yang memakai jas (bukan kurir). Tanpa peci atau topi koki. Acuan warna dan gaya tulang diambil dari modul Player di postman.html.
  - Jas teal gelap, kemeja krem, dasi dan sapu tangan ochre, celana slate, pantofel gelap.
  - Rambut disisir rapi.
  - Kepala menempel langsung ke torso (tanpa leher), kaki tersambung ke badan lewat blok panggul.
  - Detail depan (kemeja, revers, dasi) berada di bagian dada, tidak di bawah dagu.
  - Tidak ada bola penanda di sendi.
- **Warna baju bisa diganti**: per bagian (jas, revers, kemeja, dasi, celana, sepatu). Default sudah ditentukan.
- **Tema baju**: player memilih satu tema, dan semua bagian baju berubah sekaligus dengan warna yang serasi. Tema awal: default, hitam, merah, biru, hijau, krem.
- **Cara jalan karakter player**: mirip NPC (langkah santai, lutut menekuk saat kaki diayun ke depan, siku tertekuk).
- **Kamera**: third person, dikerjakan di `game/main.html` (sudah di-acc dan di-commit). Geser layar untuk memutar kamera, cubit atau scroll untuk zoom. Kamera memendek otomatis jika menembus dinding. Atap restoran jadi tembus pandang saat player masuk.
- **Fungsi jump**: sudah jalan di `game/main.html`. Player bisa melompati benda rendah seperti pagar tanaman dan bangku. Joystick: jalan, dorong penuh untuk lari. Keyboard: WASD atau panah, Shift lari, Space lompat.
- **Animasi lompat**: sudah di `game/karakter.html` (di-acc dan di-commit). Tiga fase: naik (lengan terangkat, lutut menekuk), turun (kaki terulur), mendarat (jongkok sebentar, makin dalam bila jatuh makin cepat). Lompatan sangat singkat (turun trotoar) tidak memicu pose lompat.
- **Tombol aksi**: tombol kontekstual di GUI, di atas tombol jump, muncul hanya saat player dekat sesuatu yang bisa dilakukan (ambil pesanan, masak, antar, terima bayaran, dst). Teksnya sesuai aksi. Ada pesan singkat di atas layar untuk umpan balik. Titik interaksi didaftarkan lewat `RestoranInteraksi.daftar(...)` di `main.html`. Keyboard: E atau Enter. Sudah di-acc dan di-commit.
- **Dapur dan pelanggan otomatis** (perintah user, 2026-12-15): letak dapur diserahkan ke Claude, dipilih sudut kiri belakang restoran. Pelanggan datang otomatis, bukan dipanggil pemain. Sudah di-acc dan di-commit.
  - Dapur: kompor dengan tudung asap, meja siap, bak cuci, kulkas, dan pembatas yang menghadap ruang makan. Ada jalan masuk di sisi kanan, dan celah sempit di sisi kiri pembatas (masih muat dilewati player).
  - Putaran pertama (`sistem.html`): pelanggan datang, duduk di meja kosong, player ambil pesanan di meja, masak di dapur, ambil hidangan, antar ke meja, pelanggan makan, lalu membayar dan pulang. Satu menu (nasi goreng) dan satu pelanggan per kedatangan untuk sementara.
  - Pelanggan memakai model NPC yang bisa berjalan dan duduk (`RestoranMap.buatPelanggan`).
  - Sudah diuji di browser tanpa tampilan: seluruh putaran lewat tombol aksi, tanpa galat.
- **HUD** (perintah user, 2026-12-16): panel kecil di kiri atas layar yang menampilkan kas, hari ke-, level, dan rating. Kas naik atau turun dengan animasi dan selisihnya muncul sebentar. Sudah di-acc dan di-commit. Baru kas yang tersambung ke sistem. Hari, level, dan rating menunggu `alur.html` (nilai awal hari 1 dan level 1, rating tersembunyi sampai ada yang mengisi), diisi lewat `RestoranGUI.hud.set({ hari, level, rating })`.
- **Pesanan bisa ditumpuk** (perintah user, 2026-12-16): player bisa mengambil pesanan dari beberapa meja sekaligus (tiket bertumpuk), memasaknya bersamaan, mengambil beberapa hidangan sekaligus (piring bertumpuk), lalu mengantar ke meja masing-masing dalam satu kali jalan. Sudah di-acc dan di-commit.
  - Kompor punya 4 tungku, sampai 4 pesanan dimasak bersamaan. Hidangan siap diletakkan di pembatas dapur.
  - Batas bawaan 4 tiket dan 4 hidangan (satu angka di `sistem.html`).
- **Membawa lebih dari 1 piring** (perintah user, 2026-12-20): nantinya akan memakai alat khusus. Alatnya belum dibahas dan belum dibuat. Sementara itu perilaku yang sekarang tidak diubah.
- **Map**: dimulai dari map kosong, lalu dikembangkan menjadi lingkungan perumahan: jalan, rumah, dan detail lainnya. Lahan restoran dibiarkan kosong dulu, isinya (meja, dapur, dst) ditambah bertahap.
- **Pohon**: harus jauh lebih banyak dan dinamis (beragam jenis, ukuran, dan warna), bukan satu jenis berulang.
- **Kendaraan**: harus bisa bergerak, bukan hanya parkir. Tidak boleh ada mobil yang diam. Belokan harus halus.
- **Rumah**: lebih acak dan punya lebih dari satu desain.
- **Restoran kecil**: dibangun di lahan kosong. Di dalamnya ada 2 meja makan, tiap meja muat 4 kursi.
- **NPC**: ada pejalan kaki yang berjalan di trotoar. Desainnya beragam. Sendi lutut dan siku supaya geraknya terlihat berjalan, bukan berlari. Tidak ada yang memakai rok atau sarung. Wajah hanya mata, desain mata berbeda-beda.
- **Kendaraan**: desain beragam dan tidak kaku, dengan detail. Tidak mau truk box.
- **Awal permainan**: game dimulai dari restoran kecil. Pada tahap awal, karakter manager mengurus restoran sendirian.
- **Perekrutan karyawan**: nanti pemain bisa merekrut karyawan untuk mempermudah pekerjaan. Karyawan dibagi dua jenis: pelayan dan koki.

## Konsep inti
- Game manajemen restoran (bahasa Indonesia).
- Platform: web, three.js, landscape.

## Alur game (draft)

### 1. Awal permainan
- Pemain mulai dengan restoran kecil: satu meja, satu dapur sederhana, dana terbatas.
- Di tahap awal, manager mengurus restoran sendirian (menerima pelanggan, memasak, dan melayani).
- Tutorial singkat: menerima pelanggan, memilih menu, melayani pesanan.

### 2. Loop harian
1. Pagi: atur menu, stok bahan, dan jumlah karyawan.
2. Siang/malam: pelanggan datang, pesan, antre; dapur memasak; pelayan mengantar.
3. Akhir hari: rekap pemasukan dan pengeluaran (bahan, gaji, sewa), serta penilaian pelanggan.
4. Keputusan: pakai keuntungan untuk upgrade atau simpan.

### 3. Progres
- Naik level setelah memenuhi target (pelanggan, rating, omzet).
- Setiap level membuka menu, area, atau peralatan baru.
- Tantangan berkala.
- Karyawan mulai bisa direkrut seiring progres, untuk mengurangi pekerjaan manager.

### 4. Kondisi kalah
- Kas minus berhari-hari atau tidak mampu bayar sewa.
- Setelah kalah: rekap dan opsi ulang atau lanjut dari checkpoint.

## Sistem
- Menu dan resep: tiap menu punya resep (bahan dan waktu masak); menu baru dibuka lewat level.
- Pelanggan dan antrian: kedatangan mengikuti jam ramai dan sepi; antrian punya batas kesabaran.
- Dapur dan bahan baku: bahan habis membuat menu tidak bisa dibuat.
- Keuangan: pemasukan dari penjualan; pengeluaran berupa bahan, gaji, sewa, dan perawatan.

## Karakter
- Pemain: manager restoran, memakai jas. Mengatur menu, keuangan, dan upgrade. Di awal, manager juga melakukan semua pekerjaan restoran sendiri.
- Pelanggan: tipe (cepat, pemilih, sensitif harga), kesabaran menunggu, rating setelah makan.
- Karyawan (direkrut bertahap, dua jenis):
  - Koki: memasak sesuai resep, kecepatan tergantung skill.
  - Pelayan: mengantar pesanan dan menerima pembayaran.
  - Keduanya digaji harian.

## Map
- Tahap 1 (selesai): map kosong (lantai, batas area, pencahayaan).
- Tahap 2 (map.html, sudah di-acc dan di-commit): lingkungan perumahan.
  - Lahan restoran 40 x 28 m, kosong, di sisi utara jalan utama.
  - Jalan utama (timur-barat) dan dua jalan samping (utara), trotoar, zebra cross.
  - Rumah di barisan selatan dan di sisi kiri-kanan jalan samping, lengkap dengan halaman, pagar tanaman, dan kotak surat.
  - 6 desain rumah: klasik, pelana depan dengan teras, dua lantai dengan balkon, modern atap datar, bentuk L, dan pondok dengan veranda dan dormer. Ukuran, warna dinding, atap, pintu, dan cerobong diacak per rumah.
  - Taman selatan dengan kolam, bangku, dan pohon.
  - Halte, lampu jalan. Tidak ada mobil parkir.
  - Pohon: sekitar 460 pohon dengan 6 jenis (bulat, pinus bertingkat, cemara ramping, semak rendah, berbunga, palem), ukuran dan warna acak. Lebih rapat dan besar di tepi map, lebih kecil dan banyak semak di dalam. Tidak menutupi jalan, rumah, atau lahan restoran. Pohon tidak bergoyang (geometri digabung demi performa).
  - Kendaraan bergerak: 15 kendaraan di 6 rute, lajur kiri. 7 tipe: sedan, hatchback, SUV, pickup, truk bak terbuka, angkot, van. Bentuk memakai kap dan kaca miring, ada bumper, grill, lampu, plat, spion, garis pintu, dan velg. Warna dan aksesori (rak atap, ban serep, muatan) diacak. Ada belokan di persimpangan dengan arah yang dihaluskan, mobil melambat jika ada kendaraan di depan (hampir tidak berhenti), roda berputar. Kendaraan muncul dan hilang pelan di ujung jalur.
  - NPC pejalan kaki: 18 orang berjalan bolak-balik di trotoar utama dan trotoar jalan samping, berhenti sebentar di ujung rute lalu berbalik. Ada sendi lutut dan siku, langkah santai.
  - 8 tipe NPC: pria berkaos, wanita berambut panjang (bercelana), anak kecil, lansia bertongkat, pekerja berhelm dan rompi, hoodie, wanita berhijab lengan panjang (bercelana), bapak bertubuh besar membawa belanja. Warna kulit, baju, dan rambut diacak.
  - Wajah NPC hanya mata, 8 desain mata (titik, putih dengan pupil, garis mengantuk, lonjong, senyum ^, bulat berkilau, bulu mata, miring).
  - Restoran kecil (map.html, sudah di-acc dan di-commit): bangunan 18 x 11 m di tengah lahan, menghadap jalan utama. Pintu depan terbuka, jendela kaca, kanopi bergaris, papan nama "RESTORAN". Isi: 2 meja (masing-masing 4 kursi, dua di tiap sisi panjang) lengkap dengan piring, cangkir, vas, dan lampu gantung; counter dengan kasir, rak, papan menu, dan tanaman pot. Atap otomatis tembus pandang saat kamera melihat dari atas. Posisi meja dan kursi tersedia lewat `RestoranMap.restoran.meja`.
  - Dapur restoran (map.html, sudah di-acc dan di-commit): sudut kiri belakang. Kompor dan tudung asap, meja siap, bak cuci, kulkas, dan pembatas menghadap ruang makan. Posisinya tersedia lewat `RestoranMap.restoran.dapur`.
- Berikutnya: gudang dan penyimpanan bahan, lalu detail kehidupan sekitar lainnya (NPC menyeberang di zebra cross).
- Setiap meja harus terhubung ke jalur pelayan; perluasan area lewat upgrade.

## GUI
- HUD (kiri atas): kas, hari ke-, level, rating. Sudah jalan di `gui.html`. Baru kas yang tersambung ke sistem, sisanya menunggu `alur.html`.
- Joystick virtual (kiri bawah) dan tombol jump (kanan bawah).
- Tombol aksi kontekstual (kanan bawah, di atas tombol jump) dan pesan singkat di tengah atas layar (di bawah HUD).
- Panel: menu dan resep, stok bahan, karyawan, upgrade (meja, dapur, peralatan).
- Popup: rekap akhir hari, notifikasi tantangan dan level baru, layar kalah.

## Struktur file game
Semua file kode ada di folder `game/` (`game/gui.html`, `game/map.html`, `game/karakter.html`, dst). Perintah user: semua kode game dalam satu folder.
Setiap bagian punya file sendiri. Aturan lengkap ada di `CLAUDE.md`.
- `gui.html`: joystick, tombol jump, tombol aksi, pesan singkat, HUD, panel, popup
- `map.html`: lingkungan, lahan restoran, dan logika perluasan area
- `karakter.html`: model manager, animasi, dan sistem tema baju
- `sistem.html`: pelanggan otomatis, pesanan bertumpuk, dapur dengan beberapa tungku, kas (sudah di-acc dan di-commit). Menu dan resep, stok bahan menyusul.
- `main.html`: penyatu game (kontrol player, tabrakan, kamera, interaksi, loop). Memuat gui, karakter, map, dan sistem lewat path relatif.
- `alur.html`: state permainan (awal, loop harian, progres level, kalah). Belum ada.
- Nama dan format file bisa berubah sesuai keputusan.

## Pertanyaan terbuka
- Mode: idle/simulasi atau aktif (pemain ikut melayani)?
- Target durasi per sesi?
- Apakah ada kondisi menang, atau game berjalan tanpa akhir?
- Apakah pemain bisa ikut memasak atau melayani langsung?
- Perluasan restoran: hanya di lahan yang ada, atau bisa membeli lahan di sekitarnya?
- Kamera third person: jarak, sudut, dan apakah ada mode first person?
- Apakah tema baju juga berpengaruh ke gameplay, atau hanya tampilan?
- Apakah kendaraan dan NPC boleh menabrak atau mengenai player (collider dinamis), atau hanya hiasan?
- Syarat merekrut karyawan: level tertentu, biaya, atau keduanya?
- Apakah pelayan dan koki bisa dipakai bersamaan dengan pemain, atau pemain bisa berpindah peran?
- Pelanggan datang berombongan (lebih dari satu orang)? Kesabaran dan hukuman bila terlalu lama menunggu?

## Catatan
- Dibuat: 2026-12-13
- Diperbarui: 2026-12-20 (membawa lebih dari 1 piring akan memakai alat khusus; sebelumnya, 2026-12-16: HUD dan pesanan bertumpuk di-acc dan di-commit, dapur dan pelanggan otomatis, tombol aksi, animasi lompat, awal dari restoran kecil dengan manager sendirian, perekrutan karyawan koki dan pelayan)
- Alur dan sistem di atas adalah draft, akan direvisi bersama.
