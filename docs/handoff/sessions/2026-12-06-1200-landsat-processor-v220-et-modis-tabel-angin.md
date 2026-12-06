---
date: 2026-12-06 12:00
source: claude-code
topic: landsat-processor-v220-et-modis-tabel-angin
status: berlanjut
---

## Tujuan
Menu ET MODIS multi-temporal (Bandara) tidak mengisi tabel kecepatan angin. Cari penyebab dan perbaiki.

## Keputusan dan alasannya
- Tabel diisi dari semua tanggal yang ditemukan, bukan hanya granul siap, karena kode lama membiarkan tabel kosong saat semua granul dilewati dan alasannya hanya ada di log.
- Pesan alasan LST ganda menyebut metode yang ada, karena dugaan utama penyebab adalah banyak metode LST dalam satu folder dengan filter kosong.
- Peringatan dialog bila 0 granul siap.

## Yang ditolak atau gagal
- Memastikan penyebab pada data pengguna: tidak mungkin, folder tidak dilampirkan. Diagnosis berasal dari kode dan reproduksi sintetis.
- Uji GUI lama (test_gui_batch) tidak bisa dijalankan di kontainer karena pyhdf tidak ada; uji baru memakai folder sintetis tanpa HDF.

## Hasil nyata
- /home/claude/landsat_processor_v220.zip; tests/test_et_modis_wind_table.py lulus; pemindaian dengan nama ideal sudah berfungsi sebelum perbaikan (tabel 2 baris).

## Belum terverifikasi
- Penyebab sebenarnya pada folder pengguna (metode LST ganda, metadata hilang, atau hal lain seperti nama berkas diubah).
- Belum diuji di Windows dan belum pada granul MODIS nyata.

## Langkah berikutnya
1. Pengguna menekan "Cek folder" di v220 dan membaca alasan per granul di log; kirim log bila masih bermasalah.
