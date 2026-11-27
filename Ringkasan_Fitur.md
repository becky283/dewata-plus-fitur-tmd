---
author: Radithya
title: Ringkasan Fitur DEWATA+ di Aplikasi TMD
---

# Ringkasan Fitur DEWATA+ di Aplikasi TMD

Fitur ini menempel pada aplikasi Trans Metro Dewata yang sudah ada. Warna, logo, header dengan panah kembali, kartu putih bersudut bulat, banner merah, kotak pilihan bergaris merah muda, dan navigasi bawah Beranda dan Profil diturunkan dari tangkapan layar di `referensi_desain/`. Warna tambahan hanya tiga warna status kawasan.

## Isi folder

| Path | Isi |
| --- | --- |
| `referensi_desain/` | Tangkapan layar aplikasi TMD (login, beranda, info rute) dan logo |
| `sumber/layar_dewata_tmd.html` | Sumber desain yang bisa diedit. Tanpa parameter: semua layar berjejer. `?s=1` sampai `?s=9`: satu layar statis untuk render PNG. `?app=1`: prototipe interaktif |
| `index.html` | Membuka prototipe interaktif (dipakai Vercel) |
| `sumber/aset/logo_tmd.png` | Logo TMD |
| `layar/01` sampai `09_*.png` | PNG setiap layar, 1080 x 2340 px |
| `layar/00_gabungan_layar_1_sampai_5.png` | Gambar gabungan untuk Subbab 3.2.2, 5940 x 2550 px |

Cara render ulang PNG (Edge headless, skala 3):

```
msedge --headless=new --hide-scrollbars --force-device-scale-factor=3 --window-size=360,780 --screenshot=layar\01.png "file:///.../sumber/layar_dewata_tmd.html?s=1"
```

## Alur cerita (layar 1 sampai 3)

Senin pagi pukul 08.20, warga di Ketewel mendapat peringatan bahwa Kawasan Ubung diperkirakan penuh pukul 09.10. Aplikasi menyarankan pilihan tanpa kendaraan lebih dulu, lalu P&R. Warga memilih parkir motor di PR1 Terminal Batubulan dan naik K4 Ekspres ke SMP N 10, tiba pukul 09.05 (40 menit, Tabel 8).

## Layar dan fitur

| No | Layar | Fitur brief | Isi utama |
| --- | --- | --- | --- |
| 1 | Beranda dengan kartu DEWATA+ | 4.1, 4.2 | Fitur lama tetap tampil (Semua Bus, Info Rute, Bus Terdekat, AR Shelter, dan di prototipe juga Tiket LAIT, banner Kartu Tarif Khusus, FAQ, Rute Offline). Fitur baru diberi label DEWATA+: peringatan, status Kawasan Ubung dengan prakiraan dan keyakinan, bus berikutnya, Akun Mobilitas |
| 2 | Sebelum Berangkat | 4.2 | Notifikasi prakiraan penuh, empat saran berurutan, catatan bahwa jalan permukiman dan penyangga tidak pernah disarankan |
| 3 | Rencana Perjalanan | 4.3 | Pilihan F2 (tanpa kendaraan, ditaruh pertama) dan P&R PR1, rangkaian rumah sampai tujuan dengan bus berikutnya di setiap simpul, info bus terusan K4 Ekspres ke K3 dan pindah di Ubung |
| 4 | Status Kawasan | 4.1, 4.5 | Legenda tiga warna, Kawasan Ubung (78% sekarang, prakiraan 92% pukul 09.10), Cokroaminoto 78%, Gatsu Barat 54%, sisa petak PR1 dan PR2 dengan tombol Parkir + Bus |
| 5 | Akun Mobilitas | 4.5 | Saldo, tap 90 menit aktif, riwayat hari ini dengan parkir dikembalikan otomatis, batas biaya bulanan, kredit mobilitas pegawai dengan penjelasan untuk siapa, didapat dari mana, dan dipakai untuk apa, tarif khusus, riwayat transaksi |
| 6 | Jadwal Tarif Parkir | 4.4 | Tingkat 1 berlaku, jadwal tingkat 2 dengan tanggal mulai dan tanggal pengumuman, perbandingan parkir 9 jam dengan ongkos TMD |
| 7 | Dana Parkir untuk Bus | 4.6 | Retribusi parkir bulan ini dibanding kebutuhan layanan, enam layanan yang dibiayai dengan biaya per tahun, dua indikator gerbang A, catatan retribusi dan pajak parkir swasta |
| 8 | Info Rute (fitur lama) | 4.3 | Daftar rute K1B sampai K6B seperti aplikasi asli, ditambah K4 Ekspres Terminal Batubulan ke Terminal Ubung berlabel BARU |
| 9 | Bayar Parkir Kawasan | 4.4 | Pilih lokasi resmi di Kawasan Ubung (Zona 3) dan motor atau mobil, tarif tingkat 1 dan 2, tarif berjalan yang terus naik, saran Pindah ke bus hemat RpX ke P&R atau perencana, bayar dari saldo atau QRIS |

Belum dibuat: mode wisatawan dan persetujuan pencatatan anonim (bagian lain dari 4.6).

## Prototipe interaktif

Dibuka seperti aplikasi biasa, penuh layar di HP dan satu kolom di tengah pada desktop, tanpa bingkai HP. Notifikasi pagi muncul dari atas. Tombol bulat DEWATA+ di kanan bawah Beranda (di atas Profil, dengan balon "Baru di TMD") membuka panduan 11 langkah yang menyorot setiap fitur dan berpindah layar sendiri. Tombol bisa ditutup dengan ikon X dan muncul lagi saat halaman dimuat ulang. Jadwal Tarif Parkir dan Dana Parkir untuk Bus tampil sebagai pop-up dari bawah. Saran bisa dipilih, tab rute F2 dan P&R serta tab motor dan mobil bisa diganti, dan sisa waktu tap 90 menit menghitung mundur. Di prototipe, fitur lama yang tidak bisa dibuka (Semua Bus, Bus Terdekat, AR Shelter, Tiket LAIT, banner Kartu Tarif Khusus, FAQ, Rute Offline) diburamkan dengan label Fitur yang sudah ada, sedangkan Info Rute tetap bisa dibuka. Kartu Lainnya dari DEWATA+ di Beranda dan Akun hanya tampil di prototipe, tidak di PNG.

Tarif mobil di tab Mobil (Tabel 4): tingkat 1 Rp3.000, Rp1.000 per jam berikutnya, maks Rp20.000, 9 jam Rp11.000. Tingkat 2 Rp4.000, Rp2.000, 9 jam Rp20.000.

Rute F2 di prototipe: 08.23 berangkat, jalan 6 menit, F2 tiba 08.34, pindah di Terminal Batubulan 08.51, K4 Ekspres 08.53, tiba 09.15 (52 menit, Tabel 8, rincian ilustratif).

Fitur tambahan di prototipe: layar Bayar Parkir (dari kartu Bayar parkir kawasan di Beranda) dengan tarif berjalan dan saran pindah ke bus, tombol Parkir + Bus di PR1 dan PR2 (juga dari tombol Mulai perjalanan pada rute P&R) yang menghasilkan satu tiket QR, dan Riwayat Transaksi yang mencatat pengembalian parkir. Saldo berubah sesuai transaksi. Label Prototipe konsep DEWATA+, angka ilustratif tampil di Beranda, Bayar Parkir, tiket, dan riwayat.

## Aturan yang dijaga

- Ambang warna sama di semua layar: hijau di bawah 70%, kuning 70% sampai 85%, merah di atas 85%.
- Urutan saran: tanpa kendaraan, P&R di halte asal, blok hijau di dalam kawasan paling jauh 400 m dari halte, baru blok merah dengan tarif terjadwal.
- Tidak ada saran ke jalan permukiman atau kawasan penyangga.
- Tarif tidak berubah saat kawasan penuh. Yang berubah hanya status dan prakiraan.
- Tidak ada dasbor pemerintah, aplikasi juru parkir, platform data, atau API di layar.
- Teks layar tanpa tanda pisah panjang dan tanpa titik koma (sudah dicek otomatis pada sumber HTML).

## Sumber setiap angka

### Angka dari PDF solusi revisi dan workbook

| Angka di layar | Layar | Sumber |
| --- | --- | --- |
| Ambang 70% dan 85% | 1, 2, 4 | PDF 3.2.2 prinsip 2 |
| Prakiraan 30 sampai 60 menit, tampil keyakinan | 1, 2, 4 | PDF 3.2.2 prinsip 3, Tabel 15 |
| Kawasan Ubung penuh pukul 09.10 | 1, 2, 4 | PDF Gambar 13, brief 4.2 |
| Gatsu Barat 54%, kredit pegawai Rp84.000, 12 hari tanpa parkir | 4, 5 | PDF Gambar 13 (angka ilustratif di sumbernya) |
| Ketewel ke SMP N 10 lewat F2 52 menit, lewat PR1 40 menit | 2, 3 | PDF Tabel 8 |
| Tap sekali Rp4.400 berlaku 90 menit untuk feeder, K4 Ekspres, K3, K1, K2, sirkulator, termasuk QRIS Scan | 1, 3, 5 | PDF 3.1.3 Satu tarif per perjalanan |
| Tarif khusus Rp2.000 pelajar, lansia, disabilitas, juga di feeder dan transfer | 5 | PDF 3.1.3, Tabel 14 |
| Parkir P&R Rp2.000 dikembalikan sebagai potongan hari itu | 2, 3, 4, 5 | PDF 3.1.3 P&R motor |
| K4 Ekspres sekitar tiap 4 menit di jam puncak (14 bus per jam) | 1, 2, 3 | PDF Tabel 5, brief 4.3 |
| Pindah di Ubung paling lama 3 menit, bus terusan K4 Ekspres ke K3 | 3 | PDF 3.1.3 Jadwal berdenyut, Tabel 5 |
| Prioritas sinyal pada K4 Ekspres | 3 | PDF 3.1.3 Prioritas bus |
| PR1 380 petak, PR2 210 petak (ukuran awal), layanan PR1 K4 Ekspres F1 F2, PR2 K3 F3 | 4 | PDF Tabel 7, sheet `PR` |
| Motor tingkat 1: Rp2.000 jam pertama, Rp500 per jam berikutnya, maks Rp10.000, 9 jam Rp6.000 | 2, 6 | PDF Tabel 4, sheet `Tarif_Progresif` |
| Motor tingkat 2: Rp1.000 per jam berikutnya, 9 jam Rp10.000 | 6 | PDF Tabel 4, sheet `Tarif_Progresif` |
| Tarif lama Rp2.000 per hari | 6 | PDF Tabel 4 (Putri, 2024) |
| Ongkos TMD pergi pulang Rp8.800 | 6 | PDF Gambar 4 |
| Tingkat 2 hanya setelah gerbang B, diumumkan paling lambat satu minggu sebelumnya, ditinjau tiap tiga bulan | 6 | PDF 3.2.2 prinsip 1, Tabel 16 |
| Disabilitas dan kunjungan di bawah satu jam memakai tarif dasar | 6 | PDF Tabel 4 catatan |
| Biaya per tahun: K4 Ekspres Rp5,6 M, sirkulator Zona 3 Rp4,2 M, F3 Rp3,9 M, F2 Rp3,2 M, K3 rapat Rp2,2 M, F1 Rp1,3 M, total Rp20,3 M | 7 | Sheet `Layanan_Lain` dan `Feeder`, PDF Tabel 6 dan 12 |
| Kebutuhan bulanan Rp1,69 miliar (Rp20,3 miliar dibagi 12) | 7 | Turunan PDF Tabel 12 dan 13 |
| Dana untuk prioritas sinyal, transit berjadwal di Ubung, jam operasi sampai 21.00, lewat Perwali alokasi dan kerja sama TMD | 7 | PDF 3.1.3 Alokasi dana (A2) |
| Target gerbang A: tunggu K4 di Batubulan paling lama 5 menit, keterisian PR1 paling sedikit 60% | 7 | PDF Tabel 16 |
| Hanya retribusi yang dihitung, parkir gedung swasta dikenai pajak | 7 | PDF 3.2.3 Sumber dana per tahap |
| Status Gambar 13: Ubung 92% penuh sekitar 09.10, Cokroaminoto 78%, Gatsu Barat 54%, P&R Batubulan 41% | 1, 2, 4, 9 | PDF Gambar 13 |
| Tarif bayar parkir: T1 motor Rp2.000 + Rp500 per jam maks Rp10.000, mobil Rp3.000 + Rp1.000 maks Rp20.000. T2 motor Rp2.000 + Rp1.000, mobil Rp4.000 + Rp2.000 | 9 | PDF Tabel 4 |
| Tiket Parkir + Bus: parkir Rp2.000, bus Rp4.400 berlaku 90 menit, Rp2.000 dikembalikan otomatis saat tap pertama, pulang pergi Rp8.800 | 4, 5 | PDF 3.1.3 P&R motor dan Satu tarif per perjalanan, Gambar 4 |
| Kredit pegawai untuk pegawai kantor pemerintah yang datang tanpa kendaraan, dipakai untuk TMD | 5 | PDF 3.1.2 W1 (parking cash-out) |
| Nama halte: Terminal Batubulan, Terminal Ubung, Gatsu 1, Gatsu Barat 1, SMP N 10 | semua | `Halte_TMD_2026.csv`, PDF Tabel 7 dan 8 |

### Angka ilustratif (beri label di keterangan gambar)

| Angka | Layar | Keterangan |
| --- | --- | --- |
| Okupansi Kawasan Ubung sekarang 78% dan 85% pukul 08.50, Cokroaminoto +30 dan +60 menit (81%, 83%), Gatsu Barat +30 dan +60 menit (59%, 63%) | 1, 2, 4, 9 | Disusun agar sesuai pola Gambar 12. Angka 92%, 78%, 54%, dan 41% mengikuti Gambar 13 |
| Tingkat keyakinan tinggi dan sedang | 1, 2, 4 | Ilustrasi tampilan |
| Terisi PR1 41% (sisa 224 petak), PR2 74% (sisa 55 petak) | 2, 3, 4 | 41% mengikuti Gambar 13, sisa dihitung dari petak awal Tabel 7 |
| Halte F2 Ketewel 350 m dari rumah, F2 tiba 4 menit lalu 14 menit, K4 Ekspres 2 menit lalu 6 menit | 1, 2 | Nama halte feeder belum ada di data |
| Rincian 40 menit: motor 13, jalan 3, tunggu 2, K4 Ekspres 20, jalan 2. Jam 08.25 sampai 09.05 | 3 | Total sama dengan Tabel 8, pembagiannya ilustratif |
| Saran blok hijau Gatsu Barat, jalan kaki 350 m ke tujuan | 2, 9 | Mengikuti Gambar 13 |
| Saldo Rp86.400, batas bulanan Rp120.000 dengan pemakaian Rp74.800 | 1, 5 | Besaran batas bulanan belum ditetapkan di PDF |
| Tanggal tingkat 2 mulai Senin 5 Juli, diumumkan 21 Juni | 6 | Tanggal belum ditetapkan, linimasa memakai bulan ke-24 |
| Retribusi Juni Rp1,62 miliar (96% kebutuhan), tunggu K4 4 menit, keterisian PR1 63% | 7 | Ilustrasi capaian, petak retribusi aktual perlu divalidasi (Lampiran B) |
| Kredit Rp7.000 per hari | 5 | Ilustrasi, dari Rp84.000 untuk 12 hari di Gambar 13 |
| Lokasi Blok Cokroaminoto dan Blok SMP N 10, simulasi tarif berjalan dipercepat, kode tiket DWT-PR1-2806-0845 | 4, 9 | Ilustrasi |

## Usulan keterangan gambar

Gambar X. Rancangan fitur DEWATA+ di aplikasi Trans Metro Dewata: peringatan sebelum berangkat, saran berurutan, perencana perjalanan, status kawasan, dan akun mobilitas.
Sumber: rancangan tim berdasarkan tampilan aplikasi TMD (Trans Metro Dewata, 2026), angka ilustratif.

## Catatan

- Font di render memakai Segoe UI karena font asli aplikasi tidak terpasang di komputer ini. Bila font aslinya diketahui, ganti di baris `font-family` pada sumber HTML lalu render ulang.
- Gambar 13 PDF menampilkan jadwal tarif per jam dalam sehari. Layar 6 mengikuti Tabel 4 (tarif per tingkat) sesuai brief. Gambar 13 sebaiknya diganti dengan gambar gabungan ini agar tidak bertentangan.
