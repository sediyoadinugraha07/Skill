---
date: 2026-11-30 23:50
source: claude-code
topic: landsat-processor-v214-tei-baru
status: berlanjut
---

## Tujuan
Mengganti modul TEI lama dengan alur TEI baru dari paket pengguna (TEI_pipeline_py): selubung kering dan basah dari regresi kuantil, mode satu scene dan multi-temporal, Excel analisis untuk jurnal, raster TEI.

## Keputusan dan alasannya
- Modul lama (tei_pack, tei_multitemporal_report, tes lama) dibuang karena rumus, normalisasi, dan ambang 0,449/0,832 tidak berlaku pada TEI baru.
- Kalibrasi gabungan jadi bawaan multi-temporal karena hanya satu set selubung membuat nilai antar tanggal sebanding; per scene tetap tersedia dengan peringatan.
- Solver bawaan linprog HiGHS eksak karena IRLS tidak persis ekuivariat terhadap gamma (selisih rata-rata TEI sekitar 0,01 pada uji sintetis).
- ET = 0 dibuang secara bawaan (aturan paket), dengan opsi "pakai" dan diagnostik elevasi, karena di aplikasi ini ET nol bisa nyata (H > Rn - G).
- Excel berumus hidup (Sampel_Rumus) plus Cek_Rumus; diverifikasi LibreOffice, selisih di bawah 1e-7.
- Tidak ada kutipan literatur dalam Excel karena tidak bisa diverifikasi.

## Yang ditolak atau gagal
- Validasi lapangan paket lama (CSV kelas lapangan) ditolak dibawa karena kelas lama tidak berlaku; belum ada pengganti.
- Kelas absolut kekeringan ditolak; kelas tersil hanya relatif.
- Cacat paket asli diperbaiki, bukan disalin: persen menempel dibagi seluruh grid, bound_action mask tidak membuang, sampling dengan pengembalian, gamma pooled tidak konsisten. README paket menulis arah NT terbalik.

## Hasil nyata
- core/tei_engine.py, core/tei.py (fasad), core/tei_report.py, core/tei_shp.py, gui/tei_page.py (tab Satu scene dan Multi-temporal), pipeline_l1 dan et_bandara_batch kompatibel.
- tests/test_tei.py 9 uji lulus; test_et_bandara_batch, test_pipeline_l1, test_lst_batch, test_et_l1_batch disesuaikan. i18n 68 kunci (en, zh). APP_VERSION v214.
- Data contoh paket: TEI 0,424 +- 0,237; gamma 0 vs 0,00645 selisih 3,6e-12 (linprog).

## Belum terverifikasi
- Belum diuji pada data nyata dan di Windows.
- Waktu linprog 15.000 titik sekitar 16 detik di kontainer; di mesin pengguna perlu dicek.
- Ambang kelas tersil tidak punya dasar lapangan.

## Langkah berikutnya
1. Uji dengan LST, ET24, DEM nyata (multi-temporal, kalibrasi gabungan) dan periksa sheet Diagnostik.
2. Pertimbangkan validasi kontinu terhadap data lapangan (pengganti validasi lama).
3. Tinjau tata letak Excel di Excel asli (bukan hanya LibreOffice).
