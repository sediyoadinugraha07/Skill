---
date: 2026-12-01 18:00
source: claude-code
topic: landsat-processor-v216-region-masking-folder-shp
status: berlanjut
---

## Tujuan
Region Masking Landsat multi-temporal menerima folder shapefile; tiap scene memakai shapefile yang beririsan dengan posisi citranya, karena wilayah kajian bisa berbeda antar tanggal.

## Keputusan dan alasannya
- Pencocokan menurut koordinat: footprint band pertama scene lawan geometri shapefile yang direproyeksi ke CRS citra (shapely). Bukan menurut nama berkas, sebab tidak ada jaminan penamaan.
- Banyak shapefile beririsan: gabung (bawaan) atau terbaik (irisan terluas).
- Tanpa irisan: scene dilewati (tidak ada opsi seluruh citra, karena itu bukan pemotongan).
- Shapefile bermasalah di folder dicatat sebagai peringatan, bukan membatalkan batch; mode satu berkas tetap galat apa adanya (perilaku lama dijaga).
- CRS manual di mode folder hanya untuk shapefile tanpa .prj, agar CRS campuran tidak rusak.
- region_mask.tif per scene di mode folder; citra referensi diabaikan.

## Yang ditolak
- Pencocokan lewat nama atau tanggal pada nama shapefile.
- Memakai seluruh citra bila tak ada irisan.
- Mengubah menu satu scene dan MODIS Region Masking (di luar permintaan; belum dikerjakan).

## Hasil nyata
- core/region_batch.py (list_region_shapefiles, load_regions, pick_regions, shp_match), region_batch_report.py, gui/region_batch_page.py (berkas atau folder, mode irisan, inspeksi folder), i18n 6 kunci, README v216, APP_VERSION v216.
- tests/test_region_batch.py 14 uji lulus (4 baru: per scene dengan CRS campuran, tanpa irisan, gabung vs terbaik dan shapefile bermasalah, Excel dan GUI); hasil clip identik dengan mode satu shapefile.
- shapely dan fiona dipasang di kontainer (sebelumnya hilang; banyak tes lain yang gagal sebelumnya mungkin hanya karena ini).

## Belum terverifikasi
- Belum diuji pada shapefile administrasi nyata dan scene nyata; belum di Windows.
- Ambang irisan minimum belum ada: shapefile yang hanya menyentuh tepi bounding box tetap dianggap cocok.
- Footprint dari bounding box band pertama (kerah nodata ikut terhitung).

## Langkah berikutnya
1. Coba dengan folder shapefile nyata dan scene nyata; periksa kolom Shapefile dipakai di Excel.
2. Pertimbangkan ambang irisan minimum dan footprint dari piksel valid.
3. Bila perlu, terapkan hal sama pada MODIS Region Masking multi-temporal.
