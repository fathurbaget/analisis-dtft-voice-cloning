# analisis-dtft-voice-cloning
# Analisis Spektrum Magnitudo berbasis DTFT untuk Deteksi Audio Voice Cloning guna Pencegahan Penipuan Daring

Proyek Pengolahan Sinyal Digital (PSD) yang membandingkan karakteristik rekaman suara asli dan suara hasil *voice cloning*, terutama rasio energi pada frekuensi di atas 4 kHz. DTFT dihitung secara numerik menggunakan FFT.

# Link Dataset PSD
https://www.kaggle.com/datasets/kambingbersayaphitam/speech-dataset-of-human-and-ai-generated-voices

Disini kita hanya menggunakan  10 sampel data fake dan real untuk pengujian analisis voice cloning.

## Tahapan Analisis

1. **Pra-pemrosesan**: audio dimuat sebagai mono 16 kHz, dinormalisasi ke rentang [-1, 1], lalu setiap pasangan dipotong mengikuti durasi terpendek.
2. **Dekomposisi genap-ganjil**: diuji pada segmen 100 sampel dari sinyal asli.
3. **Simulasi kuantisasi ADC**: membandingkan SQNR 6-bit dan 16-bit pada sinyal asli.
4. **Downsampling**: sinyal *clone* diturunkan ke 8 kHz (belum dipakai dalam perhitungan metrik).
5. **Analisis spektrum**: FFT, verifikasi teorema Parseval, dan rasio energi di atas 4 kHz.
6. **Visualisasi**: bentuk gelombang, spektrum magnitudo (dB), diagram batang, dan *boxplot*.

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

1. Siapkan folder `dataset/` sesuai struktur di atas. Jika dataset berbentuk `dataset.zip`, letakkan di folder yang sama dengan notebook.
2. Buka notebook:
   ```bash
   jupyter notebook Notebook_Project_PSD.ipynb
   ```
3. Jalankan semua sel secara berurutan.

Jika folder `dataset/` sudah diekstrak, sel `unzip` boleh dilewati.

## Keluaran

- Tabel rekapitulasi metrik per sampel
- `rekap_analisis_psd.csv`
- Grafik perbandingan suara asli dan *clone*

## Hasil

Pengujian dilakukan pada 10 pasangan rekaman (durasi sekitar 5–8 menit per rekaman).

| Metrik | Nilai rata-rata |
|---|---|
| SQNR 6-bit (suara asli) | 19,35 dB |
| SQNR 16-bit (suara asli) | 79,98 dB |
| Rasio energi > 4 kHz, suara asli | 1,272% (± 0,196%) |
| Rasio energi > 4 kHz, suara *clone* | 1,226% (± 0,112%) |

Energi domain waktu dan domain frekuensi suara asli hampir identik, sesuai teorema Parseval.

## Kesimpulan

Selisih rata-rata rasio energi di atas 4 kHz hanya sekitar 0,046 poin persentase, jauh lebih kecil daripada variasi antarsampel. Rasio suara asli lebih tinggi pada 5 pasangan dan lebih rendah pada 5 pasangan lainnya. Dengan demikian, **pada dataset ini, metrik tersebut belum cukup untuk membedakan suara asli dari suara *clone***.

## Keterbatasan dan Pengembangan

- Belum ada model atau ambang batas klasifikasi, sehingga proyek ini masih berupa analisis eksploratif, belum sistem deteksi.
- Jumlah sampel masih sedikit (10 pasangan).
- Spektrum dihitung atas seluruh rekaman. Analisis per *frame* (STFT) dapat dicoba.
- Fitur lain seperti MFCC, LFCC, atau *spectral flatness* dapat dikombinasikan dengan pengklasifikasi.

## Penulis

- Muhammad Fathur Rossi (25031554026)
- Hilman Fauzi Ifriyanto (25031554136)
- Muhammad Naufal 'Azmii Prasetyo (25031554229)
