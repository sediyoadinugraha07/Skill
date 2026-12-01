---
date: 2026-12-01 20:40
source: claude-code
topic: landsat-processor-v217-region-mask-reuse
status: berlanjut
---

## Tujuan
Region Masking multi-temporal bisa memakai region mask hasil sebelumnya (tunggal atau folder temporal) langsung, tanpa membangun ulang dari shapefile.

## Keputusan dan alasannya
- Tafsir permintaan: "hasil masked" = region_mask.tif dengan sidecar .geoms.json (definisi batas), bukan hasil clip per band. Hasil clip yang sudah ada sudah dilewati lewat REGION_SIG saat proses ulang.
- Geometri dibaca dari sidecar, sehingga hasil clip identik dengan jalur shapefile (diuji). Tanpa sidecar: vektorisasi piksel mask dengan peringatan.
- Folder mask: pencocokan menurut ID scene dulu, lalu koordinat sebagai cadangan (diberi peringatan), memakai mesin pick_regions yang sama dengan folder shapefile.
- Shapefile dan mask saling eksklusif (keduanya atau tak satu pun ditolak) agar tidak ambigu.

## Yang ditolak
- Memakai mask tanpa CRS dan tanpa sidecar (galat).
- Menerapkan filter field dan CRS manual pada mask (tidak bermakna; dicatat).

## Hasil nyata
- core/region_batch.py (list_region_masks, load_mask_region, load_mask_regions, pick_regions sid, mask_path), region_batch_report.py, gui/region_batch_page.py, i18n 2 kunci, README v217, APP_VERSION v217.
- tests/test_region_batch.py 18 uji lulus (4 baru: mask tunggal identik, tanpa sidecar dan eksklusivitas, folder temporal ID lalu koordinat, GUI); suite terkait 26 lulus.

## Belum terverifikasi
- Belum diuji pada mask nyata atau di Windows.
- Mask tanpa sidecar kehilangan tepi poligon asli (tepi mengikuti piksel mask).
- ID scene diambil dari nama folder atau berkas; penamaan lain jatuh ke pencocokan koordinat.

## Langkah berikutnya
1. Coba dengan folder hasil region_mask per scene yang nyata dan periksa kolom Cara cocok di Excel.
2. Pertimbangkan hal sama untuk menu satu scene dan MODIS Region Masking.
