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
- Perintah Alwi (1 Jan 2027): langit dibuat realistis (photo realistic).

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

## Kelompok gambar menu 2D (27 Des 2026)
Perintah Alwi: gambar menu berupa art 2D (bukan 3D, tidak hanya ikon SVG web). Menu yang mirip memakai satu gambar dasar, dibedakan lewat warna dan taburan.

- Piring nasi dengan lauk (33): nasi uduk, nasi kuning, lontong sayur, katsu curry, unagi don, oyakodon, kaiseki set, bibimbap, bun cha, com tam, couscous, mansaf, kabsa, full english breakfast, nasi lemak, hainanese chicken rice, tapsilog, lamprais, dal bhat, mahshi, fattah, waakye, pap en vleis, bandeja paisa, pabellon criollo, ackee and saltfish, poke bowl, loco moco, plate lunch, mujaddara, sticky rice laos, full irish breakfast, hainan chicken
- Nasi goreng / nasi berbumbu (21): nasi goreng, onigiri, risotto, biryani, pad kra pao, khao pad, jambalaya, paella, lu rou fan, clay pot rice, bhuna khichuri, tahdig, zereshk polo, koshari, pilau, jollof rice, arroz de pato, arroz con coco, rice and peas, plov, nasi jagung khmer
- Mi goreng / tumis (11): mie goreng, mie aceh, pad thai, japchae, chow mein, zhajiangmian, char kway teow, mee goreng mamak, pancit, kottu roti, dan dan noodles
- Mi kuah (24): bakso, ramen, udon, soba, ramyeon, naengmyeon, mie lamian, pho, bun bo hue, mi quang, laksa, beef noodle soup, danzai noodles, wonton noodle, thukpa, lagman, tsuivan, norin, nom banh chok, khao soi, mohinga, shan noodles, kuy teav, lanzhou noodles
- Sup (27): soto ayam, rawon, coto makassar, soto betawi, miso soup, minestrone, French onion soup, menudo, tom yum, tom kha gai, clam chowder, gazpacho, bak kut teh, sinigang, bulalo, ash reshteh, egusi soup, pepper soup, borscht, solyanka, zurek, caldo verde, cazuela, ajiaco, sancocho, cullen skink, wonton soup
- Kari / semur kental (52): rendang, gudeg, ossobuco, osso buco milanese, coq au vin, pozole, mole poblano, birria, butter chicken, palak paneer, dal makhani, tikka masala, rogan josh, vindaloo, green curry, massaman curry, tteokbokki, sundubu jjigae, mapo tofu, gumbo, tagine, sauerbraten, feijoada, moqueca, adobo, kare-kare, nihari, karahi ayam, hilsa curry, gorkhali lamb, ghormeh sabzi, fesenjan, dizi, molokhia, doro wat, shiro, beef stroganoff, bigos, goulash, svickova, paprikash, carbonnade flamande, waterzooi, zürcher geschnetzeltes, locro, aji de gallina, ropa vieja, lobio, satsivi, fish amok, irish stew, coddle
- Sate / tusuk (19): sate ayam, sate padang, yakitori, satay, souvlaki, kebab kofta, satay malaysia, seekh kebab, chelo kebab, joojeh kebab, suya, sosatie, shashlik, anticuchos, shish taouk, kafta, khorovats, shashlik asia tengah, paneer tikka
- Ayam goreng / panggang (14): ayam goreng, ayam geprek, karaage, tandoori chicken, korean fried chicken, bebek peking, fried chicken, buffalo wings, ayam goreng taiwan, roast goose, chicken kiev, piri piri chicken, jerk chicken, sichuan hot chicken
- Daging panggang / iris (34): saltimbocca, steak frites, cochinita pibil, bulgogi, samgyeopsal, char siu, BBQ ribs, iskender kebab, kofte, jamon iberico, sunday roast, schnitzel, picanha, lechon, sisig, chapli kebab, kitfo, nyama choma, braai, biltong, schnitzel ceko, swedish meatballs, wiener schnitzel, tafelspitz, asado, chimichurri steak, milanesa, pernil, smoked meat montreal, peameal bacon, kalua pork, schnitzel israel, beshbarmak, lok lak
- Ikan dan seafood (12): ikan bakar, bouillabaisse, chili crab, samaki wa kupaka, lutefisk, moules frites, bacalhau, sardinha assada, polvo a lagareiro, fish and chips aussie, barramundi, pulpo a la gallega
- Gorengan (35): pempek, tempura, takoyaki, tonkatsu, arancini, samosa, pani puri, tapas, churros con chocolate, cha gio, falafel, fish and chips, coxinha, acaraje, stinky tofu, ta'ameya, akara, kelewele, vetkoek, fiskbullar, frikadeller, bitterballen, tequenos, buñuelos, tostones, plantain goreng, ketchup chips, malasada, coconut shrimp, kubeh, kibbeh, khuushuur, scotch egg, chicken 65, croquetas
- Pangsit (17): siomay, gyoza, gnocchi, dim sum, xiaolongbao, manti, dolmades, siu mai, momo, pelmeni, varenyky, pierogi, warak enab, khinkali, dolma armenia, manti uzbek, buuz
- Roti isi / burger (18): hamburger, hot dog, philly cheesesteak, po' boy, banh mi, gua bao, hawawshi, bunny chow, smorrebrod, francesinha, bifana, pao com chourico, choripan, chivito, completo, cubano sandwich, lobster roll, sabich
- Gulungan / wrap (17): taco, burrito, quesadilla, enchilada, tacos al pastor, sopes, kimbap, doner kebab, goi cuon, gyros, shawarma, lumpia, holubtsi, golabki, roti trinidad, doubles, falafel pita
- Roti pipih / martabak gurih (27): martabak telur, okonomiyaki, naan, dosa, chole bhature, idli sambar, banh xeo, roti canai, scallion pancake, turnip cake, halwa puri, paratha, hoppers, chatamari, feteer meshaltet, injera, placki ziemniaczane, langos, raggmunk, arepa, cachapa, bannock, jachnun, malawach, knafeh jibneh, non uzbek, boxty
- Pizza / tart gurih bundar (12): pizza margherita, calzone, quiche lorraine, tlayuda, chicago deep dish, new york pizza, pide, lahmacun, tarte flambee, manakish, khachapuri, lahmajoun
- Roti dan pastry panggang (34): bruschetta, focaccia, croissant, baguette, cornbread, biscuits and gravy, simit, scones, yorkshire pudding, pretzel, apfelstrudel, pao de queijo, kaya toast, pineapple cake, egg tart, pineapple bun, mandazi, pirozhki, kanelbulle, rye bread, empanada, medialunas, empanada chilena, empanada kolombia, coconut bread, tourtiere, montreal bagel, vegemite toast, kumara chips, fairy bread, babka, gata, samsa, soda bread
- Masakan loyang / pai gurih (13): lasagna, moussaka, spanakopita, pastitsio, shepherd's pie, beef wellington, cornish pasty, bobotie, janssons frestelse, provoleta, pastel de choclo, meat pie, ghapama
- Pasta (6): spageti carbonara, fettuccine alfredo, ravioli, cacio e pepe, mac and cheese, spaetzle
- Salad (19): gado-gado, ketoprak, nachos, chilaquiles, som tam, larb, kimchi, cobb salad, greek salad, tabbouleh, kartoffelsalat, samosa chaat, olivier salad, israeli salad, fattoush, pkhali, laap laos, tam mak hoong, laphet thoke
- Saus cocol (14): pesto genovese, guacamole, pico de gallo, tzatziki, hummus, baba ganoush, pol sambol, mirza ghasemi, chakalaka, cloudberry jam, dulce de leche, hummus masabacha, labneh, ful lebanon
- Bubur / adonan lembut (12): papeda, congee, congee ikan, haleem, kiribath, ful medames, ugali, pounded yam, fufu, banku, birchermuesli, poi
- Sosis dan olahan daging (7): bratwurst, currywurst, boerewors, kielbasa, haggis, black pudding, sausage sizzle
- Panci bersama (6): shabu-shabu, sukiyaki, hot pot, fondue keju, raclette, pachamanca
- Pancake / waffle manis (14): martabak manis, taiyaki, dorayaki, crepe, hotteok, pancake, egg waffle, blini, aebleskiver, poffertjes, belgian waffle, kaiserschmarrn, maple syrup pancake, beavertails
- Kue potong / bolu (12): panettone, tres leches meksiko, apple pie, brownies, key lime pie, black forest cake, basbousa, medovik, sachertorte, tres leches, lamington, nanaimo bar
- Kue kecil / manisan (33): klepon, cannoli, macaron, churros, gulab jamun, rasmalai, zongzi, s'mores, baklava, turkish delight, baklava yunani, loukoumades, kunafa, brigadeiro, sel roti, puff puff, koeksisters, chimney cake, stroopwafel, speculoos, chocolat belge, ovos moles, alfajores, butter tart, rugelach, halva, maamoul, churchkhela, kurt, shortbread, jalebi, tangyuan, anzac biscuit
- Puding / custard (19): chawanmushi, tiramisu, panna cotta, creme brulee, mango sticky rice, sticky toffee pudding, leche flan, kheer, wattalapam, faloodeh, om ali, malva pudding, apfelstrudel austria, pastel de nata, arroz doce, pavlova, haupia, cranachan, crema catalana
- Es dan es krim (13): es campur, es teler, matcha parfait, mochi ice cream, gelato, che, acai bowl, cendol, halo-halo, mango shaved ice, falooda, bastani, shave ice
- Minuman panas (11): affogato, turkish tea, ca phe sua da, milk tea hong kong, yuenyeung, sahlab, chai masala, rooibos latte, mate, flat white, masala chai
- Minuman dingin (10): horchata, lassi, thai milk tea, milkshake, caipirinha tanpa alkohol, bubble tea, chicha morada, jallab, tan, sangria
- Sushi / sajian mentah (7): sushi, sashimi, gravlax, haring, ceviche, spam musubi, lomi salmon
- Kukusan / kue beras (10): tamale, bakpao, mooncake, bibingka, mochi, char siu bao, moin moin, knodel, hallaca, laulau
- Telur (7): menemen, tortilla espanola, shakshuka, oyster omelette, kuku sabzi, shakshuka mesir, shakshuka israel
- Tumisan lauk / kentang dan sayur (26): ratatouille, escargot, fajitas, elote, pav bhaji, aloo gobi, kung pao chicken, sweet and sour pork, twice cooked pork, patatas bravas, bangers and mash, sauerkraut, farofa, tibs, sukuma wiki, stamppot, frites mayo, rosti, lomo saltado, causa, papa a la huancaina, callaloo, poutine, hangi, colcannon, fish-fragrant eggplant

Total 35 kelompok untuk 646 menu. Gaya gambar menunggu persetujuan Alwi.

## Galeri gambar menu (27 Des 2026)
Perintah Alwi: gaya gambar v2 disetujui; semua 35 gambar dasar dibuat dan ditampilkan di folder baru `gambar-menu/` (buka gambar-menu/index.html). Belum dipasang ke game.
PNG transparan per kelompok ada di gambar-menu/aset/ (daftar.json memetakan file ke nama menu). Disetujui Alwi.

## Halaman Menu (27 Des 2026)
Perintah Alwi: daftar menu di tombol Menu; yang belum di-unlock tampil abu-abu (siluet). Sementara hanya Nasi goreng yang terbuka; cara unlock menu lain belum ditentukan.

## Buku menu sebelum pesan (27 Des 2026)
- Perintah Alwi: meja kosong punya buku menu. Pelanggan yang baru duduk menampilkan ikon buku; player mendekat lalu menekan "Buku menu".
- Pelanggan mengambil buku, membuka dan melihat-lihat 4 sampai 10 detik (dihitung sejak buku terbuka, tidak termasuk saat mengambil), baru bisa diambil pesanannya. Buku hilang setelah pesanan ditentukan.

## Desain ulang dapur (27 Des 2026)
- Perintah Alwi: semua isi dan dekorasi dapur lama dihapus; diganti penggorengan, oven, dan meja dapur (meja potong, bukan meja panjang).
- Posisi barang nantinya bisa diatur player, jadi tiap alat dibuat terpisah.
- Perintah Alwi: penggorengan dibuat lebih besar berisi dua wajan (kiri dan kanan), jadi memasak paling banyak 2 sekaligus. Meja dapur punya lemari kecil di bawahnya.
- Perintah Alwi (28 Des 2026): meja panjang dekat dapur untuk tempat kertas pesanan (rak, tumpukan kertas, penjepit, pena). Baru visual; belum ada interaksi ambil kertas.
- Perintah Alwi (28 Des 2026, menggantikan "belum ada interaksi" di atas): kaca berdiri di atas meja tiket. Pesanan yang diambil menempel di kaca. Tombol "Ambil kertas" hanya muncul dari sisi dapur. Saat animasi, karakter diam: meraih kertas, membacanya dengan kertas miring ke depan dan kepala merunduk, baru tombol masak bisa muncul di dekat kompor.
- Perintah Alwi (28 Des 2026, menggantikan alur tombol "Buku menu"): pelanggan yang sudah duduk membuka buku menunya sendiri, tanpa diberi manual. Ikon buku dan tombol "Buku menu" dihapus.
- Perintah Alwi (28 Des 2026): tempat cuci piring di sebelah meja dapur (meja potong). Baru visual; belum ada interaksi mencuci.
- Perintah Alwi (28 Des 2026, menggantikan "belum ada interaksi mencuci"): piring yang diambil dari meja tidak hilang, tetapi dibawa player ke tempat cuci piring ("Taruh piring"). Begitu ada minimal 1 piring di bak, muncul tombol "Cuci piring". Tiap piring 3 detik, dengan animasi mencuci; piring bersih pindah ke rak tiris.
- Perintah Alwi (28 Des 2026): selama mencuci piring ada tombol X untuk membatalkan kapan saja. Piring yang sudah tuntas tetap bersih, yang belum tetap di bak.
- Perintah Alwi (28 Des 2026): kaca meja tiket berlubang di tengah, penyangga hanya di kanan-kiri (jendela saji untuk makanan siap dari koki, konteks saja, tanpa animasi). Kertas pesanan menempel di kaca bagian atas.
- Perintah Alwi (28 Des 2026): meja tiket tanpa dekorasi kecil, hanya 1 bel; kaca ditinggikan; meja dimajukan ke arah ruang makan supaya dapur tidak sempit.
- Perintah Alwi (28 Des 2026): hidangan siap diletakkan di meja pesanan (bukan meja dapur), dan bel di pinggir meja.
- Perintah Alwi (28 Des 2026): meja/counter di dinding belakang dihapus; bidang kaca meja pesanan diperbesar tingginya (bukan hanya dinaikkan posisinya).
- Perintah Alwi (28 Des 2026): halaman Upgrade punya pemisah kategori di bagian atas: Lahan, Tools, Bisnis. Isi tiap kategori belum ditentukan.
- Perintah Alwi (28 Des 2026): di Upgrade > Tools ada alat untuk membawa lebih dari 1 piring, maksimal 3 (diberi nama "Nampan"). Tanpa nampan hanya bisa bawa 1 piring. Harga sementara Rp45.000 (dipilih Claude, belum ditentukan Alwi).
- Perintah Alwi (28 Des 2026): tanpa nampan, player maupun waiter (nantinya) maksimal bawa 1 piring. Dengan nampan, keduanya bisa bawa maksimal 3 piring dalam 1 nampan. Waiter belum ada di game.
- Perintah Alwi (28 Des 2026): nampan diangkat satu tangan setinggi dada, sama seperti membawa 1 piring. Selama membawa piring atau nampan wajib berjalan, tidak bisa lari.
- Perintah Alwi (28 Des 2026): tangan dan piring tidak boleh saling menembus jauh; paling banyak bersentuhan sedikit (sekitar 1%).
- Perintah Alwi (29 Des 2026): ekonomi sementara, uang tak terbatas dan tidak berkurang; pembelian (Nampan) tidak perlu menunggu uang. Ekonomi sungguhan nanti setelah semua sistem siap.
- Perintah Alwi (29 Des 2026): kalau awalnya membawa 2-3 piring dengan nampan, nampan tetap ada saat sisa 1 piring dan baru hilang setelah semua piring diberikan. Kalau dari awal hanya 1 piring, tidak pakai nampan.
- Perintah Alwi (29 Des 2026): nampan yang dibawa harus lurus (tidak miring) dan mengikuti fisika gerak player.
- Perintah Alwi (29 Des 2026): ada tombol baru "Skill" di menu profil. Isinya belum ditentukan.
- Perintah Alwi (29 Des 2026): semua tombol interaksi (termasuk tombol X batal) berada di atas tombol lompat, tidak ada yang di tengah bawah layar.
- Perintah Alwi (29 Des 2026): cegah tombol interaksi terpencet tidak sengaja saat menggeser kamera.
- Perintah Alwi (29 Des 2026): semua aksi yang bisa dilakukan (termasuk ambil pesanan dan antar hidangan) harus punya tombol interaksi supaya mudah diklik.
- Perintah Alwi (29 Des 2026): setelah pelanggan selesai, buku menu langsung ada lagi di meja dan pelanggan baru boleh duduk walau piring kotor belum diambil. Efek piring kotor menyusul.
- Perintah Alwi (29 Des 2026): piring bersih dan piring kotor harus terlihat jelas bedanya.
- Perintah Alwi (29 Des 2026): satu aksi diselesaikan dulu. Saat membawa makanan atau piring, atau saat animasi aksi berjalan, tombol/ketukan aksi lain dimatikan.
- Perintah Alwi (29 Des 2026): mulai sistem reputasi. Langkah pertama: tombol "Ulasan" di menu profil untuk melihat ulasan.
- Perintah Alwi (29 Des 2026): sistem reputasi dari ulasan. Pelanggan yang keluar restoran 30% memberi ulasan bintang 0,1 sampai 5,0 (kelipatan 0,1). Mulai 5,0 lalu dikurangi per keluhan; piring kotor di meja yang diduduki menurunkan jadi 2,0. Sementara hanya bintang, tanpa teks alasan. Faktor lain menyusul.
- Perintah Alwi (29 Des 2026): ulasan berupa teks yang bervariasi: ada yang sangat singkat, singkat (hanya 1 keluhan walau banyak), detail (beberapa keluhan plus pujian untuk hal yang tidak dikeluhkan), dan kritik plus saran. Sistem baru yang dinilai harus ikut masuk ke ulasan.
- Perintah Alwi (29 Des 2026): teks ulasan saat ini hanya sementara. Ke depan harus lebih natural, rangkaian katanya lebih baik, dan tidak terasa seperti template.

## Perluasan map dan toko upgrade (1 Jan 2027)
- Perintah user: perluas map, dan buat toko/mall untuk upgrade barang.

## Toko bisa dimasuki (1 Jan 2027)
- Perintah user: player bisa masuk toko, melihat peralatan, dan berinteraksi untuk melihat serta membeli.

## Pohon lebih realistis lagi (1 Jan 2027)
- Perintah user: pohon dibuat lebih realistis.

## Kendaraan lebih realistis (1 Jan 2027)
- Perintah user: kendaraan dibuat realistis.

## Makanan realistis dan reaksi saat makan (1 Jan 2027)
- Perintah user: makanan dibuat realistis, dan NPC punya interaksi saat makan.

## Pekerja koki (2 Jan 2027)
- Perintah user: tambahkan pekerja di bagian koki.

## Kedatangan pekerja (2 Jan 2027)
- Perintah user: pekerja yang dipanggil tidak muncul tiba-tiba, tetapi datang lewat depan restoran dan menanyakan apakah ini tempatnya.

## Gerakan memasak (2 Jan 2027)
- Perintah user: saat memasak, masakan terlihat dioseng atau diaduk sesuai tipe makanannya.

## Upgrade wajan (2 Jan 2027)
- Perintah user: tambahkan upgrade wajan seharga Rp50.000 yang membuat masakan cepat matang.

## Status fitur (bahan wiki, per 30 Des 2026)
Bagian ini adalah gambaran terbaru. Bila bertentangan dengan catatan lama di atas, yang di bawah ini yang berlaku. Diperbarui setiap ada fitur baru atau perubahan.

### Sudah jadi (disetujui Alwi)
- Mode Build: putar barang terpilih (tahan panah kiri / kanan, atau kunci 90 derajat dengan ikon game/aset/putar-90.png). Mengganti aturan lama tanpa putar. Belum dites: masak, cuci, dan kertas pada alat yang diputar.
- Mode Build: tombol 3D / 2D, tampak samping mengunci barang terpilih, putar mendatar dan zoom; tembok penghalang disembunyikan sementara.
- Mode Build: semua barang restoran (termasuk tembok) bisa digeser, tanpa putar; grid nyala menempel ke tengah kotak; barang terpilih diberi siku 3D; posisi tersimpan. Belum: tamu menghindari barang, tombol kembalikan tata letak.
- Tombol grid nyala / mati di mode Build (pojok kiri atas, kotak 0,5). Efek magnet belum ada karena barang belum bisa dipindah.
- **Upgrade wajan** (2 Jan 2027, disetujui Yufi): Rp50.000 di menu Upgrade atau Toko Perkakas. Waktu masak turun dari 5 detik ke 3 detik, dan wajan berubah menjadi tembaga dengan bibir kuningan, gagang kayu, dan dua telinga. Upgrade belum tersimpan setelah game dimuat ulang.
- **Gerakan memasak oseng dan aduk** (2 Jan 2027, disetujui Yufi): isi wajan bergerak sesuai gaya masak. Nasi goreng memakai oseng (bahan dilempar dan sudip maju-mundur), sedangkan gaya aduk siap untuk menu berkuah. Gaya per menu diatur di GAYA_MASAK.
- **Koki datang lewat depan restoran** (2 Jan 2027, disetujui Yufi): setelah direkrut, koki berjalan lewat trotoar, bertanya "Permisi, ini tempatnya?" di depan pintu, lalu masuk ke dapur setelah player menjawab "Ya, di sini". Jalur dalam restoran belum diuji, perlu dicek apakah koki menembus meja.
- **Pekerja koki** (2 Jan 2027, disetujui Yufi): direkrut di menu Pekerja seharga Rp100.000, dengan potret setengah badan. Koki berdiri di depan kompor, mengaduk saat memasak, dan otomatis memasak pesanan yang dibawa player ke dapur. Status koki belum disimpan, jadi harus direkrut lagi setelah game dimuat ulang.
- **Makanan realistis dan reaksi saat makan** (1 Jan 2027, disetujui Yufi): nasi goreng dengan butiran, telur mata sapi, dan irisan sayur. Porsi berkurang saat makan, pelanggan bicara lewat balon ucapan, dan player bisa tekan "Tanya rasa". Perlu dicek performa di HP.
- Mode Build tahap 1 (Profil > Build): kamera tampak atas dengan atap terbuka, geser (mentok di pinggir bangunan), zoom, tombol Selesai, transisi kamera cepat. Fitur membangunnya sendiri belum ada.
- Saklar status restoran Buka / Tutup di menu Restoran (tersimpan); saat Tutup tidak ada pelanggan baru.
- **Kendaraan lebih realistis** (1 Jan 2027, disetujui Yufi): bodi dengan tepi membulat, cat dan kaca mengilap, ban bulat dengan velg berpalang, dan lengkung spatbor. Perlu dicek performa di HP.
- **Pohon dengan helai daun dan kulit batang** (1 Jan 2027, disetujui Yufi): tajuk dari rumpun helai daun bertekstur, batang dan cabang bertekstur kulit kayu. Tekstur dibuat lewat kode, tanpa file gambar. Perlu dicek performa di HP karena helai daun transparan.
- **Toko bisa dimasuki** (1 Jan 2027, disetujui Yufi): lihat barang di meja pajang lewat tombol interaksi, dan beli Nampan. Wajan, panci, dan pisau masih pajangan. Atap toko hilang saat player di dalam.
- **Perluasan map ke timur dan Toko Perkakas** (1 Jan 2027, disetujui Yufi): map sampai x=104. Toko di sisi utara jalan, dibuka dengan tombol "Belanja upgrade" di depan meja layanan, membuka menu Upgrade. Bagian dalam toko belum bisa dimasuki.
- **Putaran layanan**: pelanggan datang, membaca buku menu sendiri (4–10 detik), player mengambil pesanan, kertas pesanan menempel di kaca meja tiket, kertas diambil dari sisi dapur, masak, hidangan siap ditaruh di meja pesanan (dengan bel di pinggir), diantar, pelanggan makan, membayar, pulang.
- **Meja setelah pelanggan pergi**: buku menu langsung kembali dan pelanggan baru boleh duduk walau piring kotor belum diambil.
- **Piring kotor dan cuci piring**: ambil piring, taruh di bak, cuci 3 detik per piring, bisa dibatalkan dengan tombol X. Piring bersih (putih berlis hijau) dan kotor (kusam bernoda) berbeda tampilan.
- **Nampan** (Upgrade > Tools): tanpa nampan 1 piring, dengan nampan maksimal 3. Dibawa setinggi dada, hanya bisa berjalan. Nampan tetap ada sampai semua piring diberikan.
- **Tombol interaksi**: semua aksi punya tombol di atas tombol lompat. Aman dari salah pencet (aktif saat jari dilepas, geseran menggerakkan kamera).
- **Satu aksi dulu**: saat membawa makanan atau piring kotor, atau saat animasi aksi berjalan, aksi lain mati.
- **Ulasan dan reputasi**: 30% pelanggan memberi ulasan saat keluar pintu. Menu Profil > Ulasan; rata-rata tampil di HUD.
- **Menu Profil**: Tas (30 slot), Menu (daftar menu per negara), Upgrade (tab Lahan, Tools, Bisnis), Ulasan.
- **Kursi dan lap meja**: kursi rapi masuk ke bawah meja. Pelanggan menarik kursi lalu duduk; saat pergi kursi ditinggal berantakan dan meja bernoda. Setelah semua piring diangkat, ada aksi "Bersihkan meja" (3 detik, bisa dibatalkan dengan X) yang menghapus noda dan merapikan kursi. Pelayan nanti melakukan hal yang sama.
- **Model pemain** (30 Des 2026): memakai model "Businessman" dari paket aset di `game/aset/karakter` tanpa kacamata dan kumis, ditanam langsung di `index.html`. Animasi lama tetap dipakai. Turunan aset berlisensi CC BY-SA, sumber wajib dicantumkan.
- **50 penampilan NPC** (30 Des 2026): gaya low-poly ramping mengikuti model pemain, pakaian berbeda-beda, wajah hanya mata, tanpa rok atau sarung. Tidak semua tampil sekaligus; penampilan bergantian seiring pelanggan datang. Jenis anak dan lansia hanya muncul sebagai pejalan kaki.
- Belum diputuskan: apakah meja yang belum dilap memengaruhi ulasan atau menahan pelanggan baru (sekarang tidak).
- Rawan rusak: jalur pelanggan di sekitar kursi dan posisi pemain saat mengelap bergantung pada posisi meja dan kursi.
- Rawan rusak: posisi sendi pemain dan NPC (mengubahnya berdampak ke animasi bawa nampan, ambil kertas, cuci, lap, duduk, makan). Performa di HP belum diuji.
- **Resto diperkecil**: ruangan dari 18x11 menjadi 10x8, meja dari 2 menjadi 1 (4 kursi), atap datar menggantikan atap limas. Dapur ditata ulang di dinding belakang dan meja tiket diperpendek; semua alur layanan tetap sama.
- Rawan rusak: posisi alat dapur, meja tiket, dan jalur pelanggan sekarang rapat; cek ulang bila menambah meja atau alat.
- Animasi lari player mengikuti video acuan: badan condong dan memantul, bahu memutar, kaki terlipat tinggi, siku ditekuk, kepala tetap ke depan.
- Tangan player diperpendek (bahu ke pergelangan sekitar 32% lebih pendek, telapak tetap). Belum dicek visual: nampan isi 3 piring.
- Sendi pergelangan tangan player: santai saat diam/jalan, tertinggal dari ayunan saat lari, telapak menghadap atas saat membawa piring, menghadap bawah saat mengambil/mengelap. Belum dicek visual: nampan isi 3 piring.
- Kertas pesanan hilang setelah diambil dan dibaca (tidak lagi dipegang di depan dada).
- Selama membawa pesanan, hidangan, atau piring kotor, player tidak bisa keluar lewat pintu restoran; tanpa barang bebas jalan.
- NPC tidak menenteng tas di tangan; ransel di punggung dan tas selempang tetap.
- Saat diam karakter player bernapas: dada, bahu, dan kepala naik turun, lengan membuka saat tarik napas dan menutup saat buang napas (sekitar 3,5 detik).
- Selingan saat diam (acak tiap jeda 5 detik): menoleh, peregangan, melihat jam, menggaruk kepala, merapikan dasi, meregangkan leher. Batal saat bergerak atau bekerja.
- Lahan restoran berupa rumput hijau polos (tanpa kotak-kotak dan tanpa garis kuning di tepi).
- Atap restoran hilang total saat menghalangi kamera (tanpa partikel).
- Langit realistis buatan kode (bukan foto): gradasi atmosfer, kabut cakrawala, matahari, awan bergerak (1 Jan 2027).
- **Pohon lebih realistis** (1 Jan 2027, disetujui Yufi): batang meruncing, cabang, tajuk dari gumpalan daun tak beraturan, pinus bertingkat. Perintah user: buat pohon jadi realistis.
- Menu Restoran: input nama restoran (maksimal 20 karakter), tampil di papan nama, disimpan di perangkat (bisa hilang bila peramban tidak menyimpan data). Keyboard HP belum diuji.

### Dihapus
- **Alur hari, jam, EXP/level, dan rekap akhir hari** (`game/alur.html`, dibuat 22 Des 2026): tidak pernah digabung ke game dan dihapus atas perintah Alwi (29 Des 2026). Sistem hari dan level belum ada; tulisan Hari 1 dan Lv 1 di HUD masih angka tetap.

### Sementara (pasti akan diubah)
- **Ekonomi**: uang tak terbatas dan pembelian tidak mengurangi uang. Harga (Nampan Rp45.000) asal. Diseimbangkan setelah semua sistem siap.
- **Teks ulasan**: masih berupa rangkaian kalimat siap pakai. Harus dibuat lebih natural dan tidak terasa seperti template.
- **Menu yang disajikan**: baru satu (nasi goreng).

### Masih berkembang atau belum diputuskan
- **Faktor ulasan**: baru piring kotor di meja (nilai jadi 2,0). Akan bertambah seiring sistem baru; tiap faktor baru wajib punya keluhan, saran, dan pujian. Penalti tetap berlaku walau piring segera diambil setelah pelanggan duduk (tenggang waktu belum diputuskan).
- **Efek piring kotor selain ulasan**: menyusul.
- **Tombol Build, Pekerja, Restoran, Skill**: belum ada isinya.
- **Tab Upgrade Lahan dan Bisnis**: isinya menyusul.
- **Pelayan dan koki**: belum ada; pelayan nanti mengikuti aturan kapasitas nampan yang sama.

### Rawan rusak (cek ulang bila mengubah bagian terkait)
- **Animasi karakter** (membawa nampan, mengambil kertas, mengambil piring, mencuci): pose lengan harus dihitung setelah animasi dasar karakter. Uji ulang tabrakan tangan dengan piring.
- **Aturan aksi mati** (`bolehAksi`): memakai id titik interaksi. Aksi baru harus didaftarkan di sana.
- **Posisi benda di dapur** (meja tiket, kaca, bel, bak cuci): tombol dan jarak interaksi bergantung pada posisinya.
- **Belum ada sistem simpan**: uang, nampan, dan ulasan hilang saat game dimuat ulang.
- Geometri yang digabung per bahan harus seformat (semua tanpa index, pakai `nb()`). Bila campur, seluruh kelompok warna itu tidak digambar (pernah membuat semua daun hijau hilang).

## Riwayat fitur yang belum tercatat lengkap (disusun 29 Des 2026 dari riwayat perubahan)
### 15–20 Des 2026
- Animasi lompat, tombol aksi kontekstual, pelanggan otomatis, dapur, kas, HUD, dan pesanan bertumpuk.
- Semua kode digabung ke `game/index.html`. Atap tetap terlihat dan hanya memudar bila menghalangi kamera. Interaksi lewat kartu melayang dan ketukan. Jalur panah antar hidangan.
### 22 Des 2026
- Pose lompat baru, panel tas, semua glow dihapus. Modul alur hari sempat dibuat (kemudian dihapus).
### 26–27 Des 2026
- Menu Profil bertambah: Menu, Pekerja, Restoran, Upgrade. Tiap tombol punya halaman sendiri dengan animasi geser.
- Daftar 646 menu dari 48 negara/wilayah. Halaman Menu menampilkan menu per negara; yang terkunci abu-abu.
- Galeri 35 gambar dasar menu di folder `gambar-menu/` beserta PNG transparan di `gambar-menu/aset/`. File PNG ini tidak dipakai langsung oleh game; game menggambar ikon menunya sendiri.
- Animasi makan pelanggan (sendok, mengunyah, nasi berkurang), meja makan dikosongkan, notifikasi teks dihapus.
- Buku menu dibaca pelanggan. Dapur: penggorengan dua wajan dan lemari kecil di bawah meja dapur.
### 28 Des 2026
- Kertas pesanan ditempel di kaca meja pesanan, diambil dan dibaca dengan animasi. Pelanggan membuka buku menu sendiri.
- Tempat cuci piring, bel di meja pesanan, counter belakang dihapus.
- Halaman Upgrade berkategori dan Nampan. Aturan: baris menyamping selalu bisa digeser.

### Catatan lama yang sudah tidak berlaku
- Piring tunggal dibawa di dekat kepala: sekarang setinggi dada.
- Tombol aksi dapur di tengah bawah: semua tombol sekarang di atas tombol lompat.
- Aksi hanya lewat ketukan: sekarang semua aksi punya tombol.
- Tombol tas di samping tombol lompat dan tas 12 slot: sekarang Tas ada di menu Profil dengan 30 slot.
- Pemain menekan "Buku menu": pelanggan membuka buku sendiri.
- Pesan teks singkat di layar: sudah dihapus.
- Salinan `gui.html`, `karakter.html`, `map.html`, `sistem.html`: sudah dihapus dari repo.

- Perintah Alwi (29 Des 2026): setelah piring diangkat, meja harus dilap dan kursi dirapikan (player, nanti juga pelayan). Kursi default masuk ke bawah meja; pelanggan menarik kursi dengan animasi sebelum duduk.
- Perintah Alwi (29 Des 2026): karakter Businessman (tanpa kacamata dan kumis) dijadikan karakter player; buat NPC bergaya sama, sekitar 50 penampilan dengan detail pakaian berbeda.
- Perintah Alwi (30 Des 2026): perkecil ukuran resto (dari file lama yang belum sempat di-acc), disesuaikan dengan game terbaru.
- Perintah Alwi (30 Des 2026): badan karakter player tidak condong ke depan saat lari.
- Perintah Alwi (30 Des 2026): lari karakter disesuaikan untuk badan tinggi kurus: sedikit condong, ayunan lengan dikurangi, langkah kaki disesuaikan.
- Perintah Alwi (30 Des 2026): animasi lari mengikuti video acuan (ayunan tangan, kaki, pantulan badan, putaran bahu, kepala, tekukan lutut).
- Perintah Alwi (30 Des 2026): perpendek tangan karakter player, lalu diminta lebih pendek lagi.
- Perintah Alwi (30 Des 2026): beri sendi pergelangan tangan pada karakter player, bisa menekuk sesuai posisi dan animasi.
- Perintah Alwi (30 Des 2026): kertas pesanan hilang setelah diambil di dapur (tidak melayang di dada); batas tak terlihat.
- Perintah Alwi (30 Des 2026): batasnya di bangunan restoran, bukan lahan kosong; selama membawa pesanan, makanan, atau piring milik restoran player tidak bisa keluar, selain itu bebas jalan.
- Perintah Alwi (30 Des 2026): efek partikel GPU untuk menghilangkan benda yang menghalangi kamera. Benda ber-collider tidak boleh hilang, kecuali karakter player saat kamera terhimpit; muncul lagi saat kamera bebas (dibatalkan Alwi, tidak dipakai).
- Perintah Alwi (31 Des 2026): hapus tas yang ditenteng di tangan pada semua NPC; ransel dan tas selempang tetap.
- Perintah Alwi (31 Des 2026): karakter player tidak diam 100% saat berdiri, beri efek bernapas.
- Perintah Alwi (31 Des 2026): tambah beberapa animasi idle (peregangan, menoleh, dan lainnya), dijalankan tiap jeda 5 detik.
- Perintah Alwi (31 Des 2026): seluruh area restoran (lahan) jadi rumput hijau.
- Perintah Alwi (31 Des 2026): saat zoom out dan kamera menembus atap, atap hilang total seperti uji partikel tetapi tanpa GPU particle.
- Perintah Alwi (2 Jan 2027): menu Restoran punya input nama restoran, maksimal 20 karakter (spasi, angka, semua dihitung).
- Perintah Alwi (2 Jan 2027): di menu Restoran ada saklar status restoran Buka / Tutup; saat Tutup tidak ada pelanggan baru, yang sudah di dalam tetap dilayani.
- Perintah Alwi (2 Jan 2027): fitur utama berikutnya tombol Build di profil, dikerjakan bertahap. Tahap 1: kamera tegak lurus dari atas restoran dengan atap terbuka, bisa zoom in / out dan digeser, titik tengah kamera paling jauh di pinggir bangunan restoran.
- Perintah Alwi (2 Jan 2027): perpindahan kamera third person ke tampak atas mode Build (dan sebaliknya) pakai animasi transisi cepat.
- Perintah Alwi (2 Jan 2027): di mode Build ada tombol grid nyala / mati di pojok kiri atas.
- Perintah Alwi (2 Jan 2027): aturan grid mode Build: saat grid nyala, barang menempel seperti magnet ke tengah kotak (bukan ke sudut kotak); saat grid mati, penempatan bebas (belum dikerjakan, menunggu fitur memindahkan barang).
- Perintah Alwi (2 Jan 2027): semua barang milik restoran bisa dipindah di mode Build, termasuk tembok; tidak ada fitur memutar arah barang.
- Perintah Alwi (2 Jan 2027): barang yang dipilih di mode Build diberi penanda border 3D di tiap sudutnya.
- Perintah Alwi (2 Jan 2027): di kanan tombol grid ada tombol 3D: kamera dari samping mengunci barang terpilih, geser satu jari memutar mendatar, bisa zoom in / out; tombol mati bila tidak ada yang dipilih.
- Perintah Alwi (2 Jan 2027): saat mode 3D, tulisan tombol menjadi 2D.
- Perintah Alwi (2 Jan 2027): barang terpilih bisa diputar (mengganti aturan sebelumnya yang tanpa putar): tombol ikon di kanan tengah, putar halus (tahan panah kiri / kanan) dan putar kunci 90 derajat.
- Perintah Alwi (2 Jan 2027): tombol putar utama dihapus; tombol putar kiri / kanan langsung tampil.
- Perintah Alwi (2 Jan 2027): ikon putar kunci berupa panah melingkar 360 derajat dengan tulisan 90° di pojok, dibuat sebagai PNG dan masuk aset game.
- Perintah Alwi (2 Jan 2027): tulisan 90° pada ikon putar kunci dipindah ke pojok kanan atas; gambar lama dihapus dari aset.
