---
date: 2026-12-06 15:00
source: claude-code
topic: landsat-processor-v221-tei-modis-multitemporal
status: berlanjut
---

## Tujuan
Menambah metode TEI untuk citra MODIS di Advanced Analysis, multi-temporal, dengan masukan LST, ET24 dan DEM MODIS.

## Keputusan dan alasannya
- Mesin TEI Landsat dipakai ulang tanpa mengubah rumus; hanya pembacaan masukan (pemasangan lewat ID granul MOD/MYD, tanggal, jam) dan tab GUI baru. Alasan: risiko regresi kecil, hasil Excel jurnal sama.
- Beberapa metode LST dalam satu folder membuat proses berhenti dengan daftar metode (bukan melewati granul), belajar dari kasus tabel angin ET MODIS v220.
- DEM diratakan ke grid 1 km dengan rata-rata blok, dibaca per blok dari berkas (tidak memuat DEM 30 m penuh) dan di-cache; interpolasi bilinear dari 30 m ke 1 km hanya mengambil titik.
- min_cal 300 (bawaan Landsat 1000) karena wilayah kajian MODIS hanya ribuan piksel.
- et_zero bawaan "kering" pada tab MODIS (permintaan sebelumnya soal ET nol); bisa diganti.
- Terra dan Aqua dalam satu kalibrasi diberi peringatan, plus filter platform. Uji sintetis (Aqua +2 K): TEI rata-rata 0,20 lawan 0,47 sampai 0,51.

## Yang ditolak atau gagal
- Menggabungkan TEI MODIS dengan tab Landsat: ditolak, pemasangan kunci dan perilaku berbeda.
- Memilih metode LST otomatis: ditolak, menyembunyikan tren palsu akibat beda metode.
- Tes uji GUI MODIS lama butuh pyhdf (tidak ada di kontainer); tes baru memakai raster sintetis.

## Hasil nyata
- /home/claude/landsat_processor_v221.zip. tests: tei 14, tei_modis 6, pipeline_l1, region_batch, et_modis_wind_table, total 48 lulus. Cek_Rumus Excel LULUS (selisih maks 3,0e-8).

## Belum terverifikasi
- Belum pada data MODIS nyata (nama berkas keluaran menu MODIS LST dan ET MODIS asli, grid hasil region masking, shapefile).
- ET MODIS belum divalidasi lapangan; TEI MODIS tidak sebanding dengan TEI Landsat.
- Belum di Windows. Tab satu scene belum diberi prasetel MODIS (min_cal, average); satu granul sementara lewat tab satu scene dengan ambang 1000 piksel.

## Langkah berikutnya
1. Pengguna menjalankan pada folder nyata, memakai "Cek folder", dan mengirim log bila pasangan tidak terbentuk.
2. Bila perlu, prasetel MODIS untuk tab satu scene.
