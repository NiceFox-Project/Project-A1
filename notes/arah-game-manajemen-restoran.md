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
Perintah Alwi: buat daftar menu internasional dari menu-menu terkenal, minimal 10 menu per negara (lebih banyak lebih baik); target total 600 menu atau lebih. Ini bahan awal untuk tombol Menu. Daftar boleh terus ditambah.


- Indonesia (28): nasi goreng, sate ayam, rendang, soto ayam, gado-gado, bakso, mie goreng, ayam goreng, nasi uduk, rawon, pempek, gudeg, ikan bakar, es campur, ayam geprek, mie aceh, coto makassar, papeda, sate padang, soto betawi, ketoprak, nasi kuning, lontong sayur, martabak manis, martabak telur, siomay, es teler, klepon
- Jepang (25): sushi, ramen, tempura, udon, takoyaki, okonomiyaki, yakitori, tonkatsu, onigiri, katsu curry, sashimi, gyoza, miso soup, unagi don, oyakodon, soba, chawanmushi, karaage, taiyaki, dorayaki, matcha parfait, shabu-shabu, sukiyaki, kaiseki set, mochi ice cream
- Italia (23): pizza margherita, spageti carbonara, lasagna, risotto, tiramisu, gelato, bruschetta, fettuccine alfredo, ravioli, panna cotta, minestrone, ossobuco, calzone, osso buco milanese, arancini, cannoli, focaccia, gnocchi, saltimbocca, cacio e pepe, pesto genovese, affogato, panettone
- Prancis (12): croissant, ratatouille, escargot, coq au vin, crepe, quiche lorraine, French onion soup, bouillabaisse, macaron, creme brulee, steak frites, baguette
- Meksiko (22): taco, burrito, quesadilla, nachos, guacamole, enchilada, tamale, churros, pozole, chilaquiles, fajitas, elote, mole poblano, cochinita pibil, birria, tacos al pastor, sopes, tlayuda, pico de gallo, horchata, tres leches meksiko, menudo
- India (23): butter chicken, biryani, naan, samosa, tandoori chicken, palak paneer, dosa, chole bhature, dal makhani, tikka masala, gulab jamun, pani puri, lassi, rogan josh, vindaloo, pav bhaji, idli sambar, aloo gobi, paneer tikka, chicken 65, rasmalai, jalebi, masala chai
- Thailand (12): pad thai, tom yum, green curry, som tam, mango sticky rice, tom kha gai, pad kra pao, massaman curry, satay, khao pad, thai milk tea, larb
- Korea Selatan (12): kimchi, bibimbap, bulgogi, tteokbokki, korean fried chicken, japchae, samgyeopsal, kimbap, sundubu jjigae, ramyeon, naengmyeon, hotteok
- Tiongkok (23): bebek peking, dim sum, mapo tofu, kung pao chicken, chow mein, hot pot, xiaolongbao, char siu, sweet and sour pork, mie lamian, bakpao, congee, wonton soup, zhajiangmian, dan dan noodles, twice cooked pork, fish-fragrant eggplant, zongzi, mooncake, tangyuan, hainan chicken, lanzhou noodles, sichuan hot chicken
- Amerika Serikat (22): hamburger, hot dog, mac and cheese, BBQ ribs, fried chicken, buffalo wings, clam chowder, apple pie, pancake, philly cheesesteak, cornbread, brownies, gumbo, jambalaya, po' boy, key lime pie, chicago deep dish, new york pizza, cobb salad, s'mores, milkshake, biscuits and gravy
- Turki (11): doner kebab, iskender kebab, baklava, pide, lahmacun, manti, menemen, kofte, simit, turkish delight, turkish tea
- Spanyol (11): paella, tapas, gazpacho, tortilla espanola, patatas bravas, jamon iberico, churros con chocolate, croquetas, pulpo a la gallega, sangria, crema catalana
- Vietnam (11): pho, banh mi, goi cuon, bun cha, bun bo hue, com tam, banh xeo, cha gio, ca phe sua da, che, mi quang
- Yunani (10): gyros, souvlaki, moussaka, greek salad, spanakopita, tzatziki, dolmades, baklava yunani, pastitsio, loukoumades
- Maroko dan Timur Tengah (12): tagine, couscous, hummus, falafel, shawarma, kebab kofta, tabbouleh, mansaf, kabsa, shakshuka, baba ganoush, kunafa
- Inggris (10): fish and chips, sunday roast, shepherd's pie, full english breakfast, bangers and mash, scones, yorkshire pudding, beef wellington, cornish pasty, sticky toffee pudding
- Jerman (10): bratwurst, schnitzel, pretzel, sauerkraut, currywurst, sauerbraten, kartoffelsalat, spaetzle, black forest cake, apfelstrudel
- Brasil (10): feijoada, pao de queijo, picanha, brigadeiro, coxinha, moqueca, acaraje, farofa, caipirinha tanpa alkohol, acai bowl
- Malaysia dan Singapura (11): nasi lemak, laksa, char kway teow, hainanese chicken rice, roti canai, satay malaysia, bak kut teh, chili crab, mee goreng mamak, cendol, kaya toast
- Filipina (12): adobo, sinigang, lechon, kare-kare, pancit, halo-halo, lumpia, sisig, tapsilog, bibingka, bulalo, leche flan
- Taiwan (12): bubble tea, beef noodle soup, lu rou fan, ayam goreng taiwan, oyster omelette, stinky tofu, gua bao, scallion pancake, mochi, pineapple cake, danzai noodles, mango shaved ice
- Hong Kong (12): wonton noodle, char siu bao, egg tart, roast goose, milk tea hong kong, pineapple bun, congee ikan, clay pot rice, egg waffle, turnip cake, siu mai, yuenyeung
- Pakistan dan Bangladesh (12): nihari, haleem, seekh kebab, chapli kebab, karahi ayam, halwa puri, bhuna khichuri, hilsa curry, samosa chaat, kheer, falooda, paratha
- Sri Lanka dan Nepal (12): kottu roti, hoppers, lamprais, dal bhat, momo, thukpa, sel roti, gorkhali lamb, kiribath, wattalapam, pol sambol, chatamari
- Iran dan Persia (12): chelo kebab, ghormeh sabzi, fesenjan, tahdig, ash reshteh, zereshk polo, dizi, kuku sabzi, faloodeh, bastani, joojeh kebab, mirza ghasemi
- Mesir (12): koshari, ful medames, ta'ameya, molokhia, mahshi, fattah, hawawshi, om ali, basbousa, feteer meshaltet, shakshuka mesir, sahlab
- Ethiopia dan Afrika Timur (12): doro wat, injera, kitfo, tibs, shiro, ugali, nyama choma, sukuma wiki, mandazi, pilau, samaki wa kupaka, chai masala
- Nigeria dan Afrika Barat (12): jollof rice, suya, egusi soup, pounded yam, akara, moin moin, puff puff, fufu, pepper soup, kelewele, banku, waakye
- Afrika Selatan (12): braai, bobotie, biltong, bunny chow, boerewors, pap en vleis, malva pudding, koeksisters, chakalaka, sosatie, vetkoek, rooibos latte
- Rusia dan Ukraina (12): borscht, pelmeni, blini, beef stroganoff, pirozhki, olivier salad, shashlik, solyanka, varenyky, chicken kiev, holubtsi, medovik
- Polandia dan Eropa Timur (12): pierogi, bigos, zurek, kielbasa, golabki, placki ziemniaczane, goulash, langos, chimney cake, schnitzel ceko, svickova, paprikash
- Skandinavia (12): swedish meatballs, gravlax, smorrebrod, lutefisk, janssons frestelse, kanelbulle, raggmunk, fiskbullar, frikadeller, rye bread, cloudberry jam, aebleskiver
- Belanda dan Belgia (12): stroopwafel, poffertjes, bitterballen, stamppot, haring, belgian waffle, moules frites, carbonnade flamande, waterzooi, speculoos, frites mayo, chocolat belge
- Swiss dan Austria (12): fondue keju, raclette, rosti, wiener schnitzel, sachertorte, kaiserschmarrn, tafelspitz, zürcher geschnetzeltes, birchermuesli, apfelstrudel austria, knodel, tarte flambee
- Portugal (12): bacalhau, pastel de nata, francesinha, caldo verde, piri piri chicken, arroz de pato, sardinha assada, bifana, pao com chourico, polvo a lagareiro, ovos moles, arroz doce
- Argentina dan Uruguay (12): asado, empanada, chimichurri steak, milanesa, locro, provoleta, dulce de leche, alfajores, choripan, medialunas, chivito, mate
- Peru dan Chili (12): ceviche, lomo saltado, aji de gallina, causa, anticuchos, pachamanca, papa a la huancaina, chicha morada, empanada chilena, pastel de choclo, completo, cazuela
- Kolombia dan Venezuela (12): bandeja paisa, arepa, empanada kolombia, ajiaco, sancocho, pabellon criollo, cachapa, tequenos, arroz con coco, buñuelos, hallaca, tres leches
- Kuba dan Karibia (12): ropa vieja, cubano sandwich, jerk chicken, ackee and saltfish, roti trinidad, doubles, rice and peas, pernil, tostones, plantain goreng, callaloo, coconut bread
- Kanada (12): poutine, butter tart, nanaimo bar, tourtiere, bannock, montreal bagel, smoked meat montreal, maple syrup pancake, beavertails, peameal bacon, ketchup chips, lobster roll
- Australia dan Selandia Baru (12): meat pie, lamington, pavlova, vegemite toast, fish and chips aussie, barramundi, anzac biscuit, sausage sizzle, hangi, kumara chips, fairy bread, flat white
- Hawaii dan Pasifik (12): poke bowl, loco moco, kalua pork, spam musubi, haupia, shave ice, laulau, lomi salmon, poi, malasada, plate lunch, coconut shrimp
- Israel (12): sabich, jachnun, malawach, shakshuka israel, hummus masabacha, falafel pita, israeli salad, schnitzel israel, rugelach, babka, kubeh, halva
- Lebanon dan Suriah (12): kibbeh, fattoush, manakish, mujaddara, labneh, warak enab, shish taouk, kafta, ful lebanon, maamoul, knafeh jibneh, jallab
- Georgia dan Armenia (12): khachapuri, khinkali, lobio, satsivi, churchkhela, pkhali, dolma armenia, lahmajoun, khorovats, ghapama, gata, tan
- Mongolia dan Asia Tengah (12): plov, manti uzbek, lagman, samsa, beshbarmak, buuz, khuushuur, tsuivan, shashlik asia tengah, norin, kurt, non uzbek
- Kamboja, Laos, Myanmar (12): fish amok, lok lak, nom banh chok, khao soi, laap laos, tam mak hoong, mohinga, laphet thoke, shan noodles, nasi jagung khmer, kuy teav, sticky rice laos
- Irlandia dan Skotlandia (12): irish stew, colcannon, soda bread, boxty, coddle, haggis, cullen skink, scotch egg, cranachan, shortbread, black pudding, full irish breakfast

Total 48 negara/wilayah, 646 menu. Catatan: kategori (makanan utama, camilan, minuman, hidangan penutup), harga, dan bahan belum ditentukan.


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
