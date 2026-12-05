---
date: 2026-12-05 09:30
source: claude-code
topic: landsat-processor-v219-tei-et-nol-kering
status: berlanjut
---

## Tujuan
Pengguna melihat hasil TEI multi-temporal (bawaan et_zero = buang) kehilangan hampir seluruh wilayah kering. Diminta: ET = 0 dihitung sebagai nilai kering, tidak dibuang.

## Keputusan dan alasannya
- Menambah mode et_zero = kering: piksel ET <= 0 tidak ikut memasang selubung tetapi tetap dihitung dengan NE = 0 dan TEI = 0. Alasan: mode pakai yang sudah ada memasukkan tumpukan nol ke regresi kuantil dan menggeser selubung seluruh scene (uji sintetis: kemiringan Td terhadap ET -2,41 menjadi -2,95; Ed 2,33 menjadi -0,06).
- NE dipaksa 0 untuk ET <= 0 (bukan dibiarkan dari selubung), karena Ed hasil ekstrapolasi bisa negatif sehingga NE > 0 untuk ET nol.
- Rumus hidup Excel diberi IF(ET<=0,0,...) hanya pada mode ini agar Cek_Rumus tetap lulus.
- Kalibrasi dan lapse citra memakai himpunan ET positif (prep["cal"]).

## Yang ditolak atau gagal
- Menjadikan mode pakai sebagai jawaban: ditolak karena mengubah selubung.
- Mengubah bawaan menjadi kering: ditolak, karena ET = 0 bisa isian kosong, klip, atau masker; pengguna harus memilih sadar.

## Hasil nyata
- /home/claude/landsat_processor_v219.zip; commit di repo ini. tests/test_tei.py 14 lulus, test_pipeline_l1 lulus. Cek_Rumus LULUS lewat LibreOffice (selisih maks 2,8e-8).
- Data uji sintetis, rata-rata TEI zona kering: buang 0,482 (sisa piksel positif saja, bias basah), pakai 0,101, kering 0,050.

## Belum terverifikasi
- Belum dijalankan pada ET/LST nyata pengguna (raster ET tidak dilampirkan; hanya keluaran TEI scene LC08_118065_20230910).
- Belum dipastikan ET = 0 pengguna berasal dari klip H > Rn - G atau isian kosong; itu menentukan layak tidaknya dibaca sebagai kering.
- Belum diuji di Windows.

## Langkah berikutnya
1. Pengguna menjalankan ulang TEI dengan "Nilai KERING" dan membandingkan peta.
2. Bila ET = 0 ternyata isian kosong atau masker, pertimbangkan membedakan nol sah dan nol isian lewat masker NoData.
