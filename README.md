# Peta IPM dan Kemiskinan: DIY Yogyakarta dan Solo Raya

Analisis dan visualisasi hubungan Indeks Pembangunan Manusia (IPM) dan persentase penduduk miskin di 12 kabupaten/kota DIY dan Surakarta Raya, memakai data BPS.

## Pertanyaan
Wilayah mana yang paling tertinggal, dan apakah IPM tinggi selalu berarti kemiskinan rendah?

## Data
- IPM 2026 (metode baru, UHH Long Form SP2020), BPS
- Persentase penduduk miskin 2025, BPS (Maret 2025 untuk Jawa Tengah)
- Wilayah: 5 kab/kota DIY dan 7 kab/kota Solo Raya (Kota Surakarta, Sukoharjo, Karanganyar, Sragen, Boyolali, Klaten, Wonogiri)

## Temuan Utama
1. Semakin tinggi IPM, kemiskinan cenderung lebih rendah (korelasi sekitar -0,64).
2. Kulon Progo dan Gunung Kidul adalah wilayah prioritas di DIY: IPM terendah, kemiskinan di atas 14%.
3. Sukoharjo memiliki IPM tinggi dan kemiskinan rendah (6,83%). Sebaliknya, Sragen dan Klaten memiliki kemiskinan sekitar 11% pada IPM 77-79, lebih tinggi dari wilayah Solo Raya lain dengan IPM serupa.
4. Bantul memiliki IPM tinggi (84,02) tetapi kemiskinan 11,54%, menunjukkan kemungkinan ketimpangan di dalam wilayah.

![Peta IPM dan kemiskinan](outputs/figures/peta_ipm_miskin.png)

## Struktur
- `notebooks/01_data_prep.ipynb`: pembacaan dan penggabungan data BPS
- `notebooks/02_eda_visualisasi.ipynb`: scatter plot dan grafik peringkat
- `notebooks/03_peta.ipynb`: peta choropleth

## Keterbatasan
Hanya 12 wilayah, jadi korelasi bukan bukti sebab-akibat. Tahun data berbeda (IPM 2026, kemiskinan 2025).

## Sumber
- Badan Pusat Statistik (bps.go.id)
- Batas wilayah: GADM v4.0 (gadm.org), tidak disertakan di repo