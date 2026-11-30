---
date: 2026-11-30 13:50
source: claude-code
topic: landsat-processor-v213-modis-lst-multitemporal
status: berlanjut
---

## Tujuan
Menu MODIS LST belum punya mode multi-temporal, padahal menu MODIS lain (Cloud, Region, Indeks, Uap Air, Emisivitas, Metadata, ET) sudah punya. Dibuat tab folder multi-temporal mengikuti pola yang ada.

## Keputusan dan alasannya
- Pola `_Host` dipakai (tab "Satu berkas" lama tidak diubah, tab baru "Multi-temporal"), karena itu konvensi menu MODIS lain dan tidak mengubah perilaku lama.
- Fungsi hitung `core.modis_lst.compute_*` dipakai ulang tanpa salinan rumus, sehingga angka batch identik dengan satu berkas (diuji bit demi bit untuk SCM, Sobrino, Qin, Wan-Dozier).
- Pemasangan granul menurut (platform, tanggal, waktu) dari nama berkas, sama dengan modul batch lain. W dicari lewat `<AYYYYDDD_HHMM>_WV_W.tif` karena nama itu tidak memuat awalan produk dan tidak terbaca `group_granules`.
- Masukan kurang berarti dilewati dan dilaporkan per granul dan per metode, tanpa nilai pengganti diam-diam. Satu-satunya jatuh-balik: SCM tanpa emisivitas per band memakai Mean lalu Valor-Caselles, dan itu dicatat di Excel.
- Qin memakai benih tetap 42 agar batch dapat diulang; menu satu berkas tetap tanpa benih.
- Nama luaran `<nama BT>_LST_<METODE>.tif` tidak diubah supaya ET MODIS multi-temporal (filter `_LST_`, mis. MCM_QIN) langsung membacanya.

## Yang ditolak atau gagal
- Satu nilai W otomatis (rerata semua granul) ditolak sebagai jatuh-balik diam-diam bila W granul hilang; pengguna harus memilih folder W atau satu nilai secara eksplisit.
- Menggabungkan BT mentah dan BT terolah ditolak; tahap yang paling terolah (akhiran terpanjang) dipilih dan jumlah tahap dilaporkan.

## Hasil nyata
- landsat_processor_v213.zip. `core/modis_lst_batch.py`, `gui/modis_lst_batch_page.py`, `MODISLSTHostPage`, `tests/test_modis_lst_batch.py` (4 uji lulus), i18n 21 kunci baru (en, zh), README v213, APP_VERSION v213.
- Tes lulus: 46 (MODIS LST batch, WV/emisivitas batch, lima MCM, bootstrap) dan 35 (sst_validation, tei_pack, et_modis_batch, lst batch; 1 dilewati) setelah netCDF4 dan pyproj dipasang.

## Belum terverifikasi
- Belum diuji pada granul MODIS nyata dan belum di Windows.
- tests/test_modis_post_batch.py tidak bisa jalan di kontainer ini (pyhdf tidak ada, fixture FileExistsError); file itu tidak diubah.
- tools/audit_i18n_gui.py tidak jalan (fiona versi kontainer tidak lengkap); kelengkapan terjemahan tab baru diperiksa dengan skrip sendiri (nol teks hilang).
- Hasil LST belum dibandingkan dengan MOD11/MYD11 atau stasiun di dalam menu.

## Langkah berikutnya
1. Pengguna menjalankan satu deret nyata (BT, emisivitas, W dari menu yang sudah ada) dan mengirim Excel ringkasan bila ada granul dilewati.
2. Pertimbangkan tab validasi LST MODIS terhadap MOD11A1/MYD11A1 bila diminta.
