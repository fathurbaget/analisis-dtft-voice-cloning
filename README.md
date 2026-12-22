# Analisis Spektrum Magnitudo berbasis DTFT untuk Deteksi Audio Voice Cloning guna Pencegahan Penipuan Daring

Proyek Pengolahan Sinyal Digital (PSD) yang membandingkan karakteristik rekaman suara asli dan suara hasil *voice cloning*, dari sisi spektrum frekuensinya. DTFT dihitung secara numerik menggunakan FFT.

# Link Dataset

https://www.kaggle.com/datasets/kambingbersayaphitam/speech-dataset-of-human-and-ai-generated-voices

Disini kami menggunakan 10 sampel data fake dan real untuk analisis dtft voice cloning.
## Tahapan Analisis

1. **Pra-pemrosesan**: audio dimuat sebagai mono 16 kHz, dinormalisasi ke rentang [-1, 1], lalu setiap pasangan dipotong mengikuti durasi terpendek.
2. **Dekomposisi genap-ganjil**: diuji pada segmen 100 sampel dari sinyal asli.
3. **Simulasi kuantisasi ADC**: membandingkan SQNR 6-bit dan 16-bit pada sinyal asli.
4. **Downsampling**: sinyal *clone* diturunkan ke 8 kHz (belum dipakai dalam perhitungan metrik).
5. **Analisis spektrum**: FFT, verifikasi teorema Parseval, dan rasio energi di atas 4 kHz.
6. **PSD metode Welch**: jendela Hann 4096 sampel, dinormalisasi terhadap daya total agar yang dibandingkan adalah bentuk spektrum.
7. **Ekstraksi fitur spektral**: *centroid*, *rolloff* 95%, *flatness*, energi per pita, *drop* tepi 7,6–8 kHz, dan frekuensi *cutoff* -20 dB.
8. **Uji statistik**: Wilcoxon *signed-rank*, *paired t-test*, dan Cohen's dz.
9. **Visualisasi**: PSD, spektrogram, bentuk gelombang, spektrum magnitudo (dB), diagram batang, dan *boxplot*.

## Struktur Folder

```
.
├── Notebook_Project_PSD.ipynb
├── README.md
└── dataset/
    ├── Real/    # rekaman suara asli (.wav)
    └── Fake/    # suara hasil voice cloning (.wav)
```

File asli dan *clone* yang berpasangan harus memiliki **nama yang sama**, misalnya `Real/Recording (1).wav` dan `Fake/Recording (1).wav`.

## Kebutuhan

- Python 3
- Jupyter Notebook atau Google Colab

```bash
pip install numpy pandas matplotlib scipy librosa jupyter
```

## Cara Menjalankan

1. Siapkan folder `dataset/` sesuai struktur di atas.
2. Buka notebook:
   ```bash
   jupyter notebook Notebook_Project_PSD.ipynb
   ```
3. Ubah lokasi dataset pada sel pemuatan file, karena notebook masih memakai *path* lokal komputer penulis:
   ```python
   folder_real = "dataset/Real"
   folder_fake = "dataset/Fake"
   ```
4. Jalankan semua sel secara berurutan. Sel `unzip` dapat dilewati jika dataset sudah diekstrak (perintah tersebut tidak dikenali di Windows).

## Keluaran

- Tabel rekapitulasi metrik per sampel
- `rekap_analisis_psd.csv`
- Selisih fitur spektral per sampel dan tabel hasil uji statistik
- Grafik PSD, spektrogram, dan perbandingan suara asli dan *clone*

## Hasil

Pengujian dilakukan pada 10 pasangan rekaman (durasi sekitar 5–8 menit per rekaman).

| Metrik | Nilai rata-rata |
|---|---|
| SQNR 6-bit (suara asli) | 19,35 dB |
| SQNR 16-bit (suara asli) | 79,98 dB |
| Rasio energi > 4 kHz, suara asli | 1,272% (± 0,196%) |
| Rasio energi > 4 kHz, suara *clone* | 1,226% (± 0,112%) |

Energi domain waktu dan domain frekuensi suara asli hampir identik, sesuai teorema Parseval.

### Uji Statistik Fitur Spektral

| Fitur | Asli | Clone | p Wilcoxon | Cohen's dz |
|---|---|---|---|---|
| *Drop* tepi 7,6–8 kHz (dB) | -12,54 | -15,00 | 0,0020 | -2,93 |
| *Cutoff* -20 dB (Hz) | 7758,2 | 7750,4 | 0,0117 | -1,22 |

Tujuh fitur lainnya (*centroid*, *rolloff* 95%, *flatness*, dan energi pada empat pita frekuensi) tidak berbeda signifikan (p > 0,05).

## Kesimpulan

- Rasio energi di atas 4 kHz **tidak cukup** untuk membedakan suara asli dan *clone*: selisih rata-ratanya hanya sekitar 0,046 poin persentase, dengan arah yang tidak konsisten antarsampel.
- Indikator terkuat adalah ***drop* tepi 7,6–8 kHz**. Pada seluruh 10 pasangan, suara *clone* mengalami penurunan energi yang lebih dalam di dekat batas Nyquist, rata-rata sekitar 2,45 dB.
- *Cutoff* -20 dB juga signifikan pada p < 0,05, tetapi selisihnya sangat kecil (sekitar 8 Hz) dan tidak lolos koreksi Bonferroni untuk 9 pengujian (p < 0,0056).

## Keterbatasan dan Pengembangan

- Belum ada model atau ambang batas klasifikasi, sehingga proyek ini masih berupa analisis eksploratif, belum sistem deteksi.
- Jumlah sampel masih sedikit (10 pasangan).
- Temuan *drop* tepi belum diuji pada pembicara, alat *voice cloning*, atau format kompresi lain.
- Spektrogram baru dipakai untuk visualisasi. Fitur per *frame* (STFT) dapat dicoba.
- Fitur lain seperti MFCC atau LFCC dapat dikombinasikan dengan pengklasifikasi.

## Penulis

- Muhammad Fathur Rossi (25031554026)
- Hilman Fauzi Ifriyanto (25031554136)
- Muhammad Naufal 'Azmii Prasetyo (25031554229)
