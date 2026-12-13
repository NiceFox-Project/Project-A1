# Arah Game: Manajemen Restoran

Status: draft, belum final (perlu dikonfirmasi)

## Ide inti
- Game manajemen restoran (bahasa Indonesia).
- Platform dan teknologi: belum ditentukan.

## Alur game (draft)

### 1. Awal permainan
- Pemain mulai dengan restoran kecil: satu meja, satu dapur sederhana, dana terbatas.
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

### 4. Kondisi kalah
- Kas minus berhari-hari atau tidak mampu bayar sewa.
- Setelah kalah: rekap dan opsi ulang atau lanjut dari checkpoint.

## Sistem
- Menu dan resep: tiap menu punya resep (bahan dan waktu masak); menu baru dibuka lewat level.
- Pelanggan dan antrian: kedatangan mengikuti jam ramai dan sepi; antrian punya batas kesabaran.
- Dapur dan bahan baku: bahan habis membuat menu tidak bisa dibuat.
- Keuangan: pemasukan dari penjualan; pengeluaran berupa bahan, gaji, sewa, dan perawatan.

## Karakter
- Pemain: pemilik restoran, mengatur menu, keuangan, dan upgrade.
- Pelanggan: tipe (cepat, pemilih, sensitif harga), kesabaran menunggu, rating setelah makan.
- Karyawan: koki (memasak sesuai resep, kecepatan tergantung skill) dan pelayan (mengantar dan menerima pembayaran); gaji harian.

## Map
- Ruang makan: meja dan kursi, jumlah meja naik saat upgrade.
- Dapur: kompor, meja persiapan, tempat penyimpanan bahan.
- Area masuk pelanggan dan antrian.
- Gudang bahan (opsional, dibuka di level tertentu).
- Setiap meja harus terhubung ke jalur pelayan; perluasan area lewat upgrade.

## GUI
- HUD: kas, hari ke-, level, rating.
- Panel: menu dan resep, stok bahan, karyawan, upgrade (meja, dapur, peralatan).
- Popup: rekap akhir hari, notifikasi tantangan dan level baru, layar kalah.

## Struktur file game (rencana)
Aturan: file source game dipisah per bagian.
- `gui`: HUD, panel, popup
- `map`: layout ruang dan logika perluasan area
- `karakter`: pemain, pelanggan, karyawan
- `sistem`: menu dan resep, kedatangan pelanggan, bahan baku, keuangan
- `alur`: state permainan (awal, loop harian, progres level, kalah)
- Nama dan format file belum ditentukan. Belum ada kode game di repo.

## Pertanyaan terbuka
- Gaya visual: 2D atau 3D?
- Mode: idle/simulasi atau aktif (pemain ikut melayani)?
- Target durasi per sesi?
- Apakah ada kondisi menang, atau game berjalan tanpa akhir?
- Apakah pemain bisa ikut memasak atau melayani langsung?
- Map tetap satu ruangan atau bisa lebih dari satu lokasi?
- Apakah GUI tetap tampil saat mode aktif?

## Catatan
- Dibuat: 2026-12-13
- Alur dan sistem di atas adalah draft, akan direvisi bersama.
