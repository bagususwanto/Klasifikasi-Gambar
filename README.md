# Image Classification Project: GTSRB

Repositori ini berisi implementasi *Image Classification* menggunakan dataset **German Traffic Sign Recognition Benchmark (GTSRB)**. Proyek ini dibangun untuk memenuhi kriteria kelulusan dan saran pengembangan menuju target **Rating 5**.

## Fitur Utama
1. **Dataset Otomatis**: Mengunduh dataset GTSRB secara otomatis melalui URL publik, sehingga sangat praktis tanpa memerlukan akun eksternal (`kaggle.json`).
2. **Arsitektur Model Optimal**: Menggunakan arsitektur `Sequential` dengan layer `Conv2D`, `MaxPooling2D`, dan `Dropout` untuk mencegah *overfitting*.
3. **Training Callbacks**: Menerapkan `EarlyStopping` dan `ReduceLROnPlateau` agar pelatihan berhenti di titik optimal dengan akurasi **> 95%**.
4. **Visualisasi**: Tersedia visualisasi otomatis berupa grafik *Training/Validation Accuracy* dan *Loss*.
5. **Ekspor Multi-Format**: Model diekspor ke dalam bentuk `SavedModel`, `TFLite` (`model.tflite` & `label.txt`), serta `TFJS`.
6. **Inference Langsung**: Tersedia demonstrasi kode untuk memuat ulang model `TFLite` dan memprediksi salah satu gambar eksklusif.

## Cara Penggunaan

1. **Persiapan Dependensi**
   Pastikan Anda menginstal semua *library* yang dibutuhkan. Jalankan perintah berikut:
   ```bash
   pip install -r requirements.txt
   ```

2. **Menjalankan Notebook**
   Buka dan jalankan semua *cell* di dalam `notebook.ipynb`:
   - Dataset akan diunduh dan dikonversi (PPM ke PNG) secara otomatis.
   - Model akan dilatih selama maksimal 15 epoch (bisa berhenti lebih cepat berkat `EarlyStopping`).
   - Direktori `saved_model/`, `tflite/`, dan `tfjs_model/` akan dibuat secara otomatis di akhir pelatihan.

## Struktur Direktori (Setelah dieksekusi)
```text
.
├── notebook.ipynb
├── README.md
├── requirements.txt
├── saved_model/
├── tflite/
│   ├── model.tflite
│   └── label.txt
└── tfjs_model/
    ├── model.json
    └── group1-shard1of1.bin
```
