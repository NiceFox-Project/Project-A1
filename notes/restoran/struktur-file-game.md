# Struktur File Game (rencana)

Aturan: file source game dipisah per bagian, supaya tiap bagian bisa dikerjakan dan diubah sendiri-sendiri.

## Rencana file
- `gui` : HUD, panel menu/stok/karyawan/upgrade, popup rekap dan kalah
- `map` : layout ruang makan, dapur, area masuk, gudang, dan logika perluasan area
- `karakter` : pemain, pelanggan (tipe dan kesabaran), karyawan (koki, pelayan)
- `sistem` : menu dan resep, kedatangan pelanggan, bahan baku, keuangan
- `alur` : state permainan (awal, loop harian, progres level, kalah)

## Catatan
- Nama file dan format (misal `.js`, `.ts`, atau modul lain) belum ditentukan.
- Struktur ini masih rencana; belum ada kode game di repo.
