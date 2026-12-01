---
date: 2026-12-01 10:30
source: claude-code
topic: landsat-processor-v215-tei-folder-shp
status: berlanjut
---

## Tujuan
TEI menerima folder shapefile; tiap scene memakai shapefile yang cocok menurut koordinat karena lokasi bisa berbeda antar tanggal.

## Keputusan dan alasannya
- Pencocokan hanya menurut koordinat (irisan raster hasil rasterisasi), bukan nama berkas, sesuai permintaan pengguna dan karena nama berkas tidak punya aturan.
- Shapefile direproyeksi lewat .prj. Kode v214 menganggap poligon satu CRS dengan citra kecuali crs_shp diisi, jadi shapefile derajat pada citra UTM selalu gagal; ini cacat yang diperbaiki.
- Beberapa shp beririsan: gabung (bawaan) atau terbaik. Tanpa irisan: lewati scene (bawaan) atau seluruh citra dengan peringatan.
- Lokasi berbeda antar tanggal diberi peringatan keras: rata-rata antar tanggal tidak lagi mengukur satu tempat, deret waktu dan tren menyesatkan.

## Yang ditolak
- Pencocokan lewat nama berkas atau tanggal di nama .shp (tidak ada jaminan penamaan).
- Diam-diam memakai seluruh citra bila tak ada irisan (menyembunyikan salah CRS).

## Hasil nyata
- core/tei_shp.py (read_prj_crs, list_shapefiles), core/tei_engine.py (match_shapefiles, shp_mask, parameter shp_match, shp_no_match, crs_shp), core/tei.py (_check_shp, peringatan wilayah berbeda), tei_report (Diagnostik dan Deret_Waktu), gui/tei_page.py (berkas atau folder, tiga opsi baru), i18n 7 kunci, README v215, APP_VERSION v215.
- tests/test_tei.py 13 uji lulus (4 baru: folder, tanpa irisan, gabung vs terbaik, tanpa .prj); suite terkait 38 lulus.

## Belum terverifikasi
- Belum diuji pada shapefile nyata (poligon besar, banyak fitur) dan di Windows; pembaca .shp murni Python bisa lambat pada berkas besar (ada cache per berkas).
- Pencocokan ambang irisan satu piksel: shapefile yang hanya menyentuh scene sedikit tetap dianggap cocok.

## Langkah berikutnya
1. Coba dengan folder shapefile nyata per lokasi dan periksa sheet Diagnostik.
2. Pertimbangkan ambang minimum irisan (persen poligon di dalam scene) bila ada shp yang hanya menyentuh tepi.
