# Arah Game: Manajemen Restoran

Status: draft, belum final (perlu dikonfirmasi)

## Keputusan dan perintah dari user (dicatat berurutan)
- **Teknologi**: three.js, berjalan di browser tanpa build step.
- **Orientasi**: LANDSCAPE. Tidak ada notifikasi "putar perangkat". Bila HP portrait, layar game diputar 90 derajat otomatis di `index.html`.
- **Desain**: orisinal, dilarang memakai desain template. Jika ragu soal gaya visual, tanya dulu.
- **Glow**: dilarang di semua GUI (tombol, joystick, panel, HUD). Efek tekan cukup mengecilkan tombol sedikit.
- **Struktur file**: seluruh kode game ada di `game/index.html`. `main.html` sudah dihapus (2026-12-20). `gui.html`, `karakter.html`, `map.html`, dan `sistem.html` adalah salinan lama dan tidak dipakai lagi.
- **Persetujuan**: setiap file game dikirim dulu ke user untuk direview. Belum boleh di-commit ke GitHub sebelum disetujui. Catatan (note dan CLAUDE.md) langsung di-commit.
- **Bahasa**: komentar kode bebas (Inggris atau Indonesia). Teks UI di dalam game Bahasa Indonesia dulu. Bahasa lain ditambahkan setelah game jadi.
- **GUI, joystick**: lingkaran semi-transparan abu-abu, diameter 126 px, gagang 50 px. Tanpa glow.
- **GUI, tombol jump**: bulat, 72 px, semi-transparan, ikon SVG panah ke atas dengan garis di bawah. Di kanan bawah.
- **GUI, tombol tas (inventori)**: bulat, 46 px, di kiri tombol jump, sejajar tengahnya. Ikon SVG ransel. Saat panel terbuka, warnanya berubah ochre. Keyboard: I atau B membuka dan menutup, Esc menutup.
- **GUI, panel tas**: kartu di tengah layar berjudul "Tas", 12 slot (6 kolom). Ditutup lewat tombol X, tombol tas, atau mengetuk area gelap di luarnya. Isinya masih kosong, diatur lewat `RestoranGUI.inventori.set(...)`.
- **GUI, tombol aksi**: kontekstual, muncul hanya saat player dekat sesuatu yang bisa dilakukan. Tepat di atas tombol jump di kanan bawah. Untuk dapur, tombol aksi tampil di tengah bawah layar. Keyboard: E atau Enter.
- **Float card**: kartu berwarna gelap dengan ikon dan teks, selalu menghadap kamera, melayang pelan, berdenyut saat player dekat. Dipakai di tiga tempat:
  - Di atas pelanggan: "Ambil pesanan" (saat pelanggan menunggu pesanan), "Antar hidangan" (saat hidangannya sudah dibawa), "Menunggu hidangan" (hanya penanda, tidak bisa diketuk).
  - Di atas kompor: "Masak pesanan" (saat membawa tiket) atau hitung mundur "Memasak... N dtk" (tidak bisa diketuk).
  - Di atas meja saji: "Ambil hidangan" (saat ada hidangan siap).
- **Ketuk, bukan tombol**: ambil pesanan, antar hidangan, masak, dan ambil hidangan dilakukan dengan mengetuk float card atau objek yang terkait (pelanggan, kompor, meja saji). Ketukan adalah tap singkat tanpa menggeser jari, supaya tidak bentrok dengan putar kamera. Tombol di tengah bawah juga tersedia untuk masak dan ambil hidangan.
- **Jarak**: ketukan dari jauh tidak berfungsi. Pesan singkat muncul: "Dekati meja X dulu.", "Dekati kompor dulu.", atau "Dekati meja saji dulu."
- **Karakter player**: manager memakai jas teal, kemeja krem, dasi dan sapu tangan ochre, celana slate, pantofel gelap. Rambut disisir rapi, kepala menempel ke torso tanpa leher.
- **Warna baju bisa diganti**: per bagian (jas, revers, kemeja, dasi, celana, sepatu). **Tema baju**: default, hitam, merah, biru, hijau, krem.
- **Cara jalan karakter player**: mirip NPC (langkah santai). Saat berlari, lengan dan siku ikut bergerak.
- **Pose lompat** (diperbarui 2026-12-20):
  - Kedua tangan terangkat ke samping, siku ditekuk sedikit, sedikit lebih tinggi saat naik.
  - Kaki kanan ditekuk banyak: paha terangkat ke depan, lutut sekitar 92° saat naik lalu mengendur ke sekitar 69° saat turun.
  - Kaki kiri hanya ditekuk sedikit: lutut sekitar 17–23°.
  - Saat mendarat: jongkok singkat, makin dalam bila jatuh makin cepat. Lompatan sangat singkat (turun trotoar) tidak memicu pose lompat.
- **Membawa 1 piring** (diperbarui 2026-12-20): tangan kanan ditekuk dan diangkat dekat kepala, piring berisi nasi goreng di atas telapak. Bagian tubuh lain normal. Saat membawa tepat 1 piring, karakter wajib berjalan, tidak boleh berlari.
- **Membawa lebih dari 1 piring** (perintah user, 2026-12-20): nantinya memakai alat khusus. Belum dibahas dan belum dibuat. Sementara itu, piring ditumpuk di depan badan dan boleh berlari.
- **Kamera**: third person. Geser layar untuk memutar, cubit atau scroll untuk zoom. Kamera memendek otomatis jika menembus dinding atau pohon. Atap restoran tetap terlihat utuh, dan hanya memudar saat benar-benar menghalangi pandangan kamera ke player (misalnya kamera di atas atap).
- **Gerak player**: joystick untuk jalan, dorong penuh untuk lari. Keyboard: WASD atau panah, Shift lari, Space lompat. Player bisa melompati benda rendah seperti pagar tanaman dan bangku.
- **Jalur panah di lantai** (diperbarui 2026-12-20): hanya muncul saat membawa hidangan yang siap diantar, menuju meja pelanggan yang tepat (yang terdekat bila membawa lebih dari satu). Jalur menghindari dinding, pohon, meja, dan perabot. Jalur hilang saat player sudah dekat meja.
- **Map**: dimulai dari map kosong, lalu dikembangkan menjadi lingkungan perumahan: jalan, rumah, dan detail lainnya. Lahan restoran dibiarkan kosong dulu, isinya ditambah bertahap.
- **Pohon**: harus jauh lebih banyak dan dinamis (beragam jenis, ukuran, dan warna), bukan satu jenis berulang.
- **Kendaraan**: harus bisa bergerak, bukan hanya parkir. Tidak boleh ada mobil yang diam. Belokan harus halus. Desain beragam dan tidak kaku, dengan detail. Tidak mau truk box.
- **Rumah**: lebih acak dan punya lebih dari satu desain.
- **NPC**: pejalan kaki di trotoar. Desainnya beragam. Sendi lutut dan siku supaya geraknya terlihat berjalan, bukan berlari. Tidak ada yang memakai rok atau sarung. Wajah hanya mata, desain mata berbeda-beda.
- **Awal permainan**: game dimulai dari restoran kecil. Pada tahap awal, karakter manager mengurus restoran sendirian.
- **Perekrutan karyawan**: nanti pemain bisa merekrut karyawan untuk mempermudah pekerjaan. Karyawan dibagi dua jenis: pelayan dan koki.
- **Dapur dan pelanggan otomatis** (2026-12-15): letak dapur diserahkan ke Claude, dipilih sudut kiri belakang restoran. Pelanggan datang otomatis, bukan dipanggil pemain.
  - Dapur: kompor dengan tudung asap dan 4 tungku, meja siap, bak cuci, kulkas, dan pembatas yang menghadap ruang makan. Ada jalan masuk di sisi kanan, dan celah sempit di sisi kiri pembatas (masih muat dilewati player).
  - Putaran: pelanggan datang, duduk di meja kosong, player mengetuk pelanggan untuk ambil pesanan, mengetuk kompor untuk masak, mengambil hidangan di meja saji, lalu mengetuk pelanggan untuk antar hidangan. Pelanggan makan, lalu membayar dan pulang. Satu menu (nasi goreng) untuk sementara.
  - Pelanggan memakai model NPC yang bisa berjalan dan duduk.
- **Pesanan bisa ditumpuk** (2026-12-16): player bisa mengambil pesanan dari beberapa meja (tiket bertumpuk), memasaknya bersamaan (sampai 4 tungku), mengambil beberapa hidangan sekaligus, lalu mengantar ke meja masing-masing. Batas bawaan 4 tiket dan 4 hidangan.
- **HUD** (2026-12-16): panel kecil di kiri atas: kas, hari ke-, level, rating. Kas naik atau turun dengan animasi dan selisihnya muncul sebentar. Baru kas yang tersambung ke sistem. Hari, level, dan rating menunggu `alur.html`, diisi lewat `RestoranGUI.hud.set({ hari, level, rating })`.

## Sistem
- Menu dan resep: tiap menu punya resep (bahan dan waktu masak); menu baru dibuka lewat level. Saat ini baru satu menu.
- Pelanggan dan antrian: kedatangan mengikuti jam ramai dan sepi; antrian punya batas kesabaran. Saat ini pelanggan datang tiap 7–13 detik.
- Dapur dan bahan baku: bahan habis membuat menu tidak bisa dibuat.
- Keuangan: pemasukan dari penjualan; pengeluaran berupa bahan, gaji, sewa, dan perawatan.

## Karakter
- Pemain: manager restoran, memakai jas. Mengatur menu, keuangan, dan upgrade.
- Pelanggan: tipe (cepat, pemilih, sensitif harga), kesabaran menunggu, rating setelah makan. Saat ini 6 tipe penampilan.
- Karyawan (direkrut bertahap, dua jenis, belum dibuat):
  - Koki: memasak sesuai resep, kecepatan tergantung skill.
  - Pelayan: mengantar pesanan dan menerima pembayaran.
  - Keduanya digaji harian.

## Map
- Lahan restoran 40 x 28 m, kosong, di sisi utara jalan utama.
- Jalan utama (timur-barat) dan dua jalan samping, trotoar, zebra cross.
- Rumah di barisan selatan dan di sisi kiri-kanan jalan samping, lengkap dengan halaman, pagar tanaman, dan kotak surat. 6 desain rumah, diacak per rumah.
- Taman selatan dengan kolam, bangku, dan pohon. Halte dan lampu jalan. Tidak ada mobil parkir.
- Pohon: sekitar 460 pohon dengan 6 jenis, ukuran dan warna acak. Lebih rapat dan besar di tepi map.
- Kendaraan bergerak: 15 kendaraan di 6 rute, lajur kiri, 7 tipe (sedan, hatchback, SUV, pickup, truk bak, angkot, van).
- NPC pejalan kaki: 18 orang berjalan bolak-balik di trotoar, berhenti sebentar di ujung rute.
- Restoran kecil: bangunan 18 x 11 m di tengah lahan, menghadap jalan utama. Isi: 2 meja (masing-masing 4 kursi), counter, kasir, rak, papan menu, tanaman pot, dan dapur di sudut kiri belakang. Atap limas dengan puncak 4,6 m.

## GUI (ringkasan)
- HUD di kiri atas: kas, hari, level, rating.
- Joystick di kiri bawah. Tombol tas dan tombol jump di kanan bawah. Tombol aksi di atas tombol jump, atau di tengah bawah untuk dapur.
- Pesan singkat di bawah HUD.
- Panel tas di tengah layar.
- Belum ada: panel menu dan resep, stok bahan, karyawan, upgrade, popup rekap harian, layar kalah.

## Struktur file game
- `game/index.html`: seluruh game (GUI, karakter, map, sistem, kontrol, kamera, navigasi, interaksi, loop). File yang dijalankan.
- `game/gui.html`, `game/karakter.html`, `game/map.html`, `game/sistem.html`: salinan lama dari bagian yang kini sudah ada di `index.html`. Tidak dipakai lagi. `map.html` masih versi atap lama.
- `game/alur.html`: state permainan (awal, loop harian, progres level, kalah). Belum ada.
- Aturan lengkap ada di `CLAUDE.md`.

## Pertanyaan terbuka
- Mode: idle/simulasi atau aktif (pemain ikut melayani)?
- Target durasi per sesi?
- Apakah ada kondisi menang, atau game berjalan tanpa akhir?
- Perluasan restoran: hanya di lahan yang ada, atau bisa membeli lahan di sekitarnya?
- Apakah tema baju juga berpengaruh ke gameplay, atau hanya tampilan?
- Apakah kendaraan dan NPC boleh menabrak player, atau hanya hiasan? (Saat ini kendaraan mendorong player.)
- Syarat merekrut karyawan: level tertentu, biaya, atau keduanya?
- Apakah pelayan dan koki bisa dipakai bersamaan dengan pemain, atau pemain bisa berpindah peran?
- Pelanggan datang berombongan (lebih dari satu orang)? Kesabaran dan hukuman bila terlalu lama menunggu?
- Alat khusus untuk membawa lebih dari 1 piring: bentuknya seperti apa, dan bagaimana cara mengambilnya?
- Isi tas: barang apa saja yang masuk, dan apakah piring atau tiket ikut masuk ke tas?

## Catatan
- Dibuat: 2026-12-13
- Diperbarui: 2026-12-23 (semua referensi `main.html` diganti dengan `index.html`, `main.html` sudah dihapus. Dicatat perubahan yang belum tercatat: tombol dan panel tas, pose lompat baru, membawa 1 piring wajib berjalan, jalur panah hanya saat membawa hidangan, float card dan ketuk, glow dihapus dari GUI, struktur file.)
- Alur dan sistem di atas adalah draft, akan direvisi bersama.

## Tombol "Menu" di panel Profil (26 Des 2026)
- Perintah Alwi: tambah tombol baru bernama "Menu" di dalam panel Profil (di samping Tas dan Build). Untuk sekarang cukup tampilan saja, belum ada fungsi klik.
- Alur game restoran akan dijelaskan Alwi menyusul; fungsi tombol Menu mengikuti penjelasan itu.

## Tombol fitur di panel Profil (26 Des 2026)
- Perintah Alwi: tambah tombol Pekerja, Restoran, dan Upgrade di panel Profil (selain Tas, Build, Menu). Sementara baru tampilan.
- Tiap tombol dianggap satu slot pekerjaan: developer lain mengerjakan fitur masing-masing, jadi isi tiap tombol dikerjakan terpisah (pasang fungsi pada id tombolnya: menu-menu, menu-pekerja, menu-restoran, menu-upgrade).
- Langkah berikutnya: tentukan apa saja yang bisa dikerjakan di tiap tombol.

## Daftar menu makanan internasional (26 Des 2026)
Perintah Alwi: buat daftar menu internasional dari menu-menu terkenal, minimal 10 menu per negara (lebih banyak lebih baik). Ini bahan awal untuk tombol Menu. Daftar boleh terus ditambah.

- Indonesia (14): nasi goreng, sate ayam, rendang, soto ayam, gado-gado, bakso, mie goreng, ayam goreng, nasi uduk, rawon, pempek, gudeg, ikan bakar, es campur
- Jepang (13): sushi, ramen, tempura, udon, takoyaki, okonomiyaki, yakitori, tonkatsu, onigiri, katsu curry, sashimi, gyoza, miso soup
- Italia (13): pizza margherita, spageti carbonara, lasagna, risotto, tiramisu, gelato, bruschetta, fettuccine alfredo, ravioli, panna cotta, minestrone, ossobuco, calzone
- Prancis (12): croissant, ratatouille, escargot, coq au vin, crepe, quiche lorraine, French onion soup, bouillabaisse, macaron, creme brulee, steak frites, baguette
- Meksiko (12): taco, burrito, quesadilla, nachos, guacamole, enchilada, tamale, churros, pozole, chilaquiles, fajitas, elote
- India (13): butter chicken, biryani, naan, samosa, tandoori chicken, palak paneer, dosa, chole bhature, dal makhani, tikka masala, gulab jamun, pani puri, lassi
- Thailand (12): pad thai, tom yum, green curry, som tam, mango sticky rice, tom kha gai, pad kra pao, massaman curry, satay, khao pad, thai milk tea, larb
- Korea Selatan (12): kimchi, bibimbap, bulgogi, tteokbokki, korean fried chicken, japchae, samgyeopsal, kimbap, sundubu jjigae, ramyeon, naengmyeon, hotteok
- Tiongkok (13): bebek peking, dim sum, mapo tofu, kung pao chicken, chow mein, hot pot, xiaolongbao, char siu, sweet and sour pork, mie lamian, bakpao, congee, wonton soup
- Amerika Serikat (12): hamburger, hot dog, mac and cheese, BBQ ribs, fried chicken, buffalo wings, clam chowder, apple pie, pancake, philly cheesesteak, cornbread, brownies
- Turki (11): doner kebab, iskender kebab, baklava, pide, lahmacun, manti, menemen, kofte, simit, turkish delight, turkish tea
- Spanyol (11): paella, tapas, gazpacho, tortilla espanola, patatas bravas, jamon iberico, churros con chocolate, croquetas, pulpo a la gallega, sangria, crema catalana
- Vietnam (11): pho, banh mi, goi cuon, bun cha, bun bo hue, com tam, banh xeo, cha gio, ca phe sua da, che, mi quang
- Yunani (10): gyros, souvlaki, moussaka, greek salad, spanakopita, tzatziki, dolmades, baklava yunani, pastitsio, loukoumades
- Maroko dan Timur Tengah (12): tagine, couscous, hummus, falafel, shawarma, kebab kofta, tabbouleh, mansaf, kabsa, shakshuka, baba ganoush, kunafa
- Inggris (10): fish and chips, sunday roast, shepherd's pie, full english breakfast, bangers and mash, scones, yorkshire pudding, beef wellington, cornish pasty, sticky toffee pudding
- Jerman (10): bratwurst, schnitzel, pretzel, sauerkraut, currywurst, sauerbraten, kartoffelsalat, spaetzle, black forest cake, apfelstrudel
- Brasil (10): feijoada, pao de queijo, picanha, brigadeiro, coxinha, moqueca, acaraje, farofa, caipirinha tanpa alkohol, acai bowl
- Malaysia dan Singapura (11): nasi lemak, laksa, char kway teow, hainanese chicken rice, roti canai, satay malaysia, bak kut teh, chili crab, mee goreng mamak, cendol, kaya toast

Total 19 negara/wilayah, 222 menu. Catatan: kategori (makanan utama, camilan, minuman, hidangan penutup), harga, dan bahan belum ditentukan.

## Halaman tiap tombol di panel Profil (27 Des 2026)
- Saat tombol (Tas, Build, Menu, Pekerja, Restoran, Upgrade) diklik, area panel Profil menjadi milik tombol itu, dengan tombol kembali dan tutup.
- Sementara tampil teks "button click <nama>" di tengah. Kartu Tas terpisah dihapus; 12 slot tas pindah ke halaman Tas.
- Animasi (perintah Alwi): saat diklik, tombol geser ke kiri satu per satu dengan jeda pendek, lalu isi masuk dari kanan ke kiri. Saat kembali, isi keluar ke kanan dan tombol muncul dari kiri ke kanan satu per satu.

## Isi halaman tombol (27 Des 2026)
- Perintah Alwi: ukuran slot Tas tetap, jumlahnya ditambah dari 12 menjadi 30 (6 kolom x 5 baris).
- Halaman tombol yang sudah punya isi tidak menampilkan teks "button click"; teks itu hanya untuk halaman yang masih kosong.

## Notifikasi teks dihapus (27 Des 2026)
- Perintah Alwi: semua notifikasi teks di tengah atas layar dihapus (petunjuk kamera dan pesan singkat). Menggantikan aturan "pesan singkat" sebelumnya.

## Meja makan dikosongkan (27 Des 2026)
- Perintah Alwi: tidak ada barang statis di atas meja makan (piring, cangkir, vas bunga, taplak). Piring hanya muncul bersama hidangan yang diantar.

## Animasi makan pelanggan (27 Des 2026)
- Perintah Alwi: pelanggan punya animasi makan selama hidangannya ada di meja.
