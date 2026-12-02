---
date: 2026-12-02 19:00
source: claude-code
topic: landsat-processor-v218-rantai-kering-cadangan
status: berlanjut
---

## Tujuan
Menelusuri mengapa satu scene (LC09 117066 20230420) dilewati pada ET Bandara multi-temporal Level 1 dengan galat "U*_dry tidak positif pada iterasi Gambar 19", lalu memperbaikinya.

## Keputusan dan alasannya
- Galat direproduksi dari berkas pengguna. Penyebab terukur: kemiringan albedo-T0 pada piksel kering -0,0112/K dengan R2 0,010 membuat -K d_alb (+9,40) hampir meniadakan dL* (-6,72) dan dG (5,63); dH/dT0 = -2,95, rah_kering 380 s/m, dT kering tersirat 138 K, iterasi psi menyimpang. Angin dan z0m bukan penyebab (tidak dipakai di rantai ini).
- Cadangan: bila rantai gagal, ulangi dengan d_alb = 0 (dH = -12,35, rah 90,8). Hanya berjalan setelah kegagalan, sehingga scene yang berhasil tidak berubah.
- Peringatan panjang berisi angka-angka penyebab dan label PENYESUAIAN APLIKASI; Excel rantai kering menandai d_alb diabaikan.

## Yang ditolak
- Lantai psi (seperti BR_MIN_FRAC pada tingkat piksel): akan meloloskan rah_kering 380 s/m dan dT 138 K sehingga ET menyesatkan.
- Memakai pencocokan ambang R2 untuk selalu mengabaikan kemiringan albedo: mengubah hasil scene yang sudah berjalan tanpa dasar yang bisa diverifikasi.
- Tombol GUI untuk cadangan (belum diminta); saklar modul DRY_ALBEDO_FALLBACK saja.

## Hasil nyata
- core/et_h_rah.py (DryChainError, zero_albedo_trend, DRY_ALBEDO_FALLBACK, fallback di compute_rah_bandara), core/et_h_excel.py, tests/test_dry_chain_fallback.py (3 uji), README v218, APP_VERSION v218.
- Scene LC09 selesai: ET24 4,82 mm/hari, dT panas 5,34 K, konvergen; 45 uji ET terkait lulus.

## Belum terverifikasi
- ET scene yang memakai cadangan bergantung pada asumsi d_alb = 0; belum dibandingkan dengan data lapangan.
- rah_kering antar tanggal tidak stabil (228, 38, 91 s/m): metode kemiringan albedo-T0 berderau.
- h_st = 25 m menaikkan u200 menjadi 6,98 m/s (vs 2,9 m/s untuk 0,12 m); maksud pengguna perlu dipastikan (mungkin hv).
- Diuji hanya satu scene nyata (ini), kontainer, bukan Windows.

## Langkah berikutnya
1. Pastikan arti isian 25 m (hv atau tinggi vegetasi stasiun).
2. Pertimbangkan tombol GUI atau kolom Ringkasan_ET yang menandai scene dengan cadangan.
3. Pertimbangkan cara rah_kering yang lebih stabil (mis. batas fisis dT kering).
