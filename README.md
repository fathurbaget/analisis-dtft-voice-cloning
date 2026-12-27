# Analisis Spektrum Magnitudo berbasis DTFT untuk Deteksi Audio Voice Cloning guna Pencegahan Penipuan Daring

Proyek mata kuliah Pengolahan Sinyal Digital yang menguji apakah suara asli dan suara hasil *AI voice cloning* dapat dibedakan dari spektrum frekuensinya. Analisis dimulai dari spektrum magnitudo DTFT (dihitung dengan FFT), lalu diperdalam dengan PSD Welch, uji statistik berpasangan, dan spektrogram.

**Temuan utama:** perbedaan paling konsisten ada di ujung pita frekuensi (7,6–8 kHz), bukan pada rasio energi di atas 4 kHz.

# Link Dataset

https://www.kaggle.com/datasets/kambingbersayaphitam/speech-dataset-of-human-and-ai-generated-voices

Disini kami menggunakan 10 sampel data fake dan real untuk analisis dtft voice cloning.

## Isi Notebook

`Notebook_Final_Project_PSD_Kelompok_8.ipynb` disusun dengan urutan berikut.

| No | Bagian | Isi |
|----|--------|-----|
| 1 | Fungsi pendukung | Memuat dan menormalisasi audio, kuantisasi ADC, analisis FFT |
| 2 | Memuat dataset | Memasangkan file *Real* dan *Fake* yang namanya sama |
| 3 | Pemrosesan sampel | Dekomposisi genap–ganjil, SQNR 6-bit dan 16-bit, Parseval, rasio energi > 4 kHz |
| 4 | Spektrum DTFT | Domain waktu dan spektrum magnitudo sampel perwakilan |
| 5 | PSD Welch | Jendela Hann 4096 sampel, dinormalisasi terhadap daya total |
| 6 | Fitur spektral | 9 fitur: *centroid*, *rolloff* 95%, *flatness*, energi 4 pita, *drop* tepi, *cutoff* -20 dB |
| 7 | Uji statistik | Wilcoxon *signed-rank*, *paired t-test*, Cohen's dz |
| 8 | Spektrogram STFT | Segmen 8 detik dari sampel pertama |
| 9 | Rasio energi | Diagram batang dan *boxplot* |

Audio dimuat sebagai mono 16 kHz, dinormalisasi ke [-1, 1], lalu tiap pasangan dipotong mengikuti durasi terpendek. Sinyal *clone* juga diturunkan ke 8 kHz sebagai simulasi kanal telepon, tetapi hasilnya belum dipakai dalam perhitungan metrik.

## Cara Menjalankan (Google Colab)

1. Buka notebook di Google Colab.
2. Unggah dataset sehingga tersusun seperti berikut. Pasangan file harus bernama sama, misalnya `Recording (1).wav`.
   ```
   /content/
   ├── Real/    # suara asli (.wav)
   └── Fake/    # suara voice cloning (.wav)
   ```
   Jika dataset berupa `dataset.zip`, unggah ke `/content`. Sel `unzip` akan mengekstraknya, dan isi zip harus langsung berupa folder `Real/` dan `Fake/`.
3. Pilih **Runtime > Run all**.

Untuk menjalankan di komputer sendiri, pasang pustaka berikut, ubah `folder_real` dan `folder_fake` sesuai lokasi dataset, dan lewati sel `unzip` jika memakai Windows.

```bash
pip install numpy pandas matplotlib scipy librosa jupyter
```

## Hasil

Pengujian dilakukan pada 10 pasang rekaman berdurasi sekitar 5–8 menit.

### Validasi Sinyal

- Galat rekonstruksi genap–ganjil sangat kecil (orde 10⁻¹⁰ hingga 10⁻⁹).
- Rata-rata SQNR naik dari 19,35 dB (6-bit) menjadi 79,98 dB (16-bit).
- Energi domain waktu dan frekuensi suara asli hampir identik, sesuai Teorema Parseval.

### Perbandingan Asli dan *Clone*

| Metrik | Asli | Clone | p Wilcoxon | Cohen's dz |
|---|---|---|---|---|
| Rasio energi > 4 kHz | 1,272% | 1,226% | tidak diuji | tidak dihitung |
| *Drop* tepi 7,6–8 kHz | -12,54 dB | -15,00 dB | 0,0020 | -2,93 |
| *Cutoff* -20 dB | 7758,2 Hz | 7750,4 Hz | 0,0117 | -1,22 |

Tujuh fitur spektral lainnya tidak berbeda signifikan (p > 0,05).

## Kesimpulan

- Rasio energi > 4 kHz **belum cukup** sebagai pembeda, karena selisihnya kecil dan arahnya tidak konsisten antarsampel.
- ***Drop* tepi 7,6–8 kHz** adalah indikator terkuat: pada seluruh 10 pasangan, suara *clone* turun lebih dalam.
- *Cutoff* -20 dB signifikan pada p < 0,05, tetapi selisihnya hanya sekitar 8 Hz dan tidak lolos koreksi Bonferroni (p < 0,0056).
- Temuan ini bergantung pada pita di dekat 8 kHz, sehingga tidak dapat diterapkan pada kanal telepon 8 kHz.

## Keterbatasan dan Pengembangan

- Belum ada model atau ambang batas klasifikasi, sehingga ini masih analisis eksploratif, bukan sistem deteksi.
- Sampel hanya 10 pasang, dan alat *voice cloning* pada dataset tidak diketahui.
- Temuan belum diuji pada pembicara, alat sintesis, atau format kompresi lain.
- Pengembangan berikutnya: fitur per *frame*, MFCC atau LFCC, dan model klasifikasi seperti SVM atau Random Forest.

## Penulis

- Muhammad Fathur Rossi (25031554026)
- Hilman Fauzi Ifriyanto (25031554136)
- Muhammad Naufal 'Azmii Prasetyo (25031554229)
