# Instruksi Proyek: Klasifikasi Gambar (Image Classification)

Dokumen ini berisi panduan, kriteria minimal, dan saran pengembangan untuk menyelesaikan proyek akhir klasifikasi gambar menggunakan TensorFlow.

## 📋 Kriteria Utama (Wajib)

Untuk lulus dari proyek ini, model dan berkas submission Anda harus memenuhi kriteria berikut:

1.  **Dataset Minimal 1000 Gambar**: Bebas memilih topik (hewan, tanaman, objek, dll) asalkan total gambar minimal 1000.
2.  **Dataset Baru**: Dilarang menggunakan dataset yang sudah pernah dipakai di latihan kelas (contoh: _Rock, Paper, Scissors_ atau _X-Ray_).
3.  **Pembagian Dataset**: Dataset wajib dibagi menjadi **Train set**, **Test set**, dan **Validation set**.
4.  **Arsitektur Model**: Wajib menggunakan model **Sequential** dengan layer **Conv2D** dan **Pooling Layer**.
5.  **Akurasi Minimal 85%**: Akurasi pada _training set_ dan _testing set_ minimal mencapai 85%.
6.  **Visualisasi Performa**: Wajib menampilkan plot grafik **Akurasi** dan **Loss** (Training & Validation).
7.  **Ekspor Model**: Model wajib disimpan dalam 3 format:
    - `SavedModel` (TensorFlow Standard)
    - `TF-Lite` (Mobile/Embedded)
    - `TFJS` (Browser/JavaScript)

## 🌟 Saran Pengembangan (Untuk Rating Tinggi)

Terapkan poin-poin berikut untuk mendapatkan **Rating 5**:

- Mengimplementasikan **Callback** (misalnya `EarlyStopping`).
- Menggunakan dataset dengan resolusi gambar yang beragam (tanpa preprocessing awal manual).
- Menggunakan dataset besar (minimal **10.000 gambar**).
- Akurasi _training_ dan _testing_ minimal **95%**.
- Klasifikasi memiliki **3 kelas atau lebih**.
- Melakukan **Inference/Prediksi** menggunakan salah satu format model yang sudah diekspor dan menyertakan buktinya di notebook.

## 📁 Struktur Direktori Submission

Kirimkan pekerjaan dalam satu folder yang di-zip dengan struktur berikut:

```text
submission/
├── tfjs_model/
│   ├── group1-shard1of1.bin
│   └── model.json
├── tflite/
│   ├── model.tflite
│   └── label.txt
├── saved_model/
│   ├── saved_model.pb
│   └── variables/
├── notebook.ipynb      # File utama (harus sudah dijalankan/ada output)
├── README.md
└── requirements.txt    # Daftar library (gunakan pip freeze atau pipreqs)
```
