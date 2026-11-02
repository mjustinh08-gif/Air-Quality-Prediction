# Identifikasi dan Analisis Dataset Klasifikasi (Binary, Multiclass, Multilabel)

Tugas ini bertujuan untuk mengidentifikasi tiga dataset publik dari Kaggle berdasarkan tipe permasalahannya, yaitu Binary Classification, Multiclass Classification, dan Multilabel Classification, serta membedakannya dari kasus Regresi.

---

## Dasar Penentuan: Regresi vs Klasifikasi

- **Regresi:** Kasus di mana nilai target yang diprediksi berbentuk angka kontinu atau riil (contohnya pada proyek prediksi konsentrasi CO air quality kemarin, di mana targetnya berupa angka desimal mg/m3).
- **Klasifikasi:** Kasus di mana nilai target yang diprediksi berupa kategori, kelas, atau label diskrit.

Klasifikasi terbagi menjadi tiga tipe utama:
1. **Binary Classification:** Target hanya memiliki 2 pilihan kelas.
2. **Multiclass Classification:** Target memiliki lebih dari 2 pilihan kelas, tetapi satu data hanya boleh memilih tepat satu kelas.
3. **Multilabel Classification:** Target memiliki banyak label, dan satu data bisa memiliki lebih dari satu label sekaligus pada saat bersamaan.

---

## 1. Dataset Binary Classification: Heart Failure Prediction

- **Sumber Kaggle:** https://www.kaggle.com/datasets/fedesoriano/heart-failure-prediction
- **File Data:** `heart.csv` (918 baris data pasien)
- **Tipe Kasus:** **Klasifikasi (Binary)**, bukan regresi karena targetnya adalah vonis kondisi medis pasien, bukan angka taksiran kontinu.

### Variabel Input dan Output
- **Fitur Input (X):** Terdiri dari 11 atribut medis pasien, antara lain `Age`, `Sex`, `ChestPainType`, `RestingBP`, `Cholesterol`, `FastingBS`, `RestingECG`, `MaxHR`, `ExerciseAngina`, `Oldpeak`, dan `ST_Slope`.
- **Target Output (y):** Kolom `HeartDisease`.

### Nilai Kategori Output
Output pada kolom `HeartDisease` hanya bernilai dua angka:
- `0`: Pasien normal (tidak terindikasi penyakit jantung).
- `1`: Pasien terindikasi memiliki penyakit jantung.

### Alasan Identifikasi
- **Kenapa Binary Classification?** Karena ruang keputusannya hanya ada dua kelas yang berlawanan (positif atau negatif penyakit).
- **Kenapa bukan Multiclass?** Karena jumlah kelasnya tidak lebih dari dua.
- **Kenapa bukan Multilabel?** Karena seorang pasien pada satu baris data hanya punya satu status (tidak mungkin di saat yang sama dilabeli sehat dan sakit jantung).

---

## 2. Dataset Multiclass Classification: Mobile Price Classification

- **Sumber Kaggle:** https://www.kaggle.com/datasets/iabhishekofficial/mobile-price-classification
- **File Data:** `train.csv` (2.000 baris data HP)
- **Tipe Kasus:** **Klasifikasi (Multiclass)**, bukan regresi karena rentang harga sudah dikelompokkan menjadi level kategori, bukan nilai rupiah nominal uang.

### Variabel Input dan Output
- **Fitur Input (X):** Terdiri dari 20 parameter spesifikasi perangkat HP, seperti `ram`, `battery_power`, `int_memory`, `clock_speed`, `n_cores`, `px_height`, `px_width`, dan fitur konektivitas.
- **Target Output (y):** Kolom `price_range`.

### Nilai Kategori Output
Output terbagi menjadi 4 kelas kategori rentang harga:
- `0`: Low cost (kisaran murah)
- `1`: Medium cost (kisaran sedang)
- `2`: High cost (kisaran mahal)
- `3`: Very high cost (kisaran flagship/sangat mahal)

### Alasan Identifikasi
- **Kenapa bukan Binary?** Karena pilihan kelasnya ada 4 tingkatan, bukan cuma 2 pilihan.
- **Kenapa Multiclass Classification?** Karena kelasnya lebih dari dua, dan bersifat saling lepas (mutually exclusive). Artinya satu unit ponsel hanya bisa masuk ke salah satu kelas harga saja.
- **Kenapa bukan Multilabel?** Karena satu ponsel tidak bisa berstatus kelas 0 (murah) sekaligus kelas 3 (sangat mahal). Label yang dipilih per data tetap hanya satu.

---

## 3. Dataset Multilabel Classification: Movie Genres Overview

- **Sumber Kaggle:** https://www.kaggle.com/datasets/hetpatel01/movie-genres-overview
- **File Data:** `movies.csv` (Data daftar film beserta sinopsis dan genre)
- **Tipe Kasus:** **Klasifikasi (Multilabel)**, bukan regresi karena model memprediksi tag/genre film dari teks cerita, bukan angka numerik.

### Variabel Input dan Output
- **Fitur Input (X):** Teks judul dan ringkasan cerita film pada kolom `title` dan `overview`.
- **Target Output (y):** Kolom `genre`.

### Nilai Kategori Output
Berisi kumpulan genre film dalam bentuk list, seperti `Action`, `Adventure`, `Comedy`, `Drama`, `Horror`, `Romance`, `Science Fiction`, `Thriller`, dan lainnya (contoh: `['Action', 'Crime', 'Thriller']`).

### Alasan Identifikasi
- **Kenapa bukan Binary?** Karena kategori genre yang disediakan ada banyak (belasan jenis genre).
- **Kenapa bukan Multiclass?** Pada Multiclass, satu judul film dipaksa hanya boleh memiliki satu genre saja. Padahal di dunia nyata, satu film biasanya merupakan kombinasi beberapa genre.
- **Kenapa Multilabel Classification?** Karena satu baris data film bisa memiliki **lebih dari satu label genre sekaligus**. Contohnya film Star Wars di dalam dataset memiliki label `['Adventure', 'Action', 'Science Fiction']` secara bersamaan pada record yang sama.

---

## Ringkasan Perbedaan Ketiga Dataset

| Parameter | Dataset 1 (Heart Failure) | Dataset 2 (Mobile Price) | Dataset 3 (Movie Genres) |
|---|---|---|---|
| **Jenis Masalah** | Klasifikasi | Klasifikasi | Klasifikasi |
| **Tipe Klasifikasi** | Binary Classification | Multiclass Classification | Multilabel Classification |
| **Nama File CSV** | `heart.csv` | `train.csv` | `movies.csv` |
| **Kolom Target** | `HeartDisease` | `price_range` | `genre` |
| **Jumlah Pilihan Kelas** | 2 kelas (`0`, `1`) | 4 kelas (`0`, `1`, `2`, `3`) | > 10 jenis genre |
| **Label per Sampel Data** | 1 label | 1 label | Bisa banyak label sekaligus |
| **Sifat Kelas** | Mutually Exclusive (2 opsi) | Mutually Exclusive (>2 opsi) | Non-mutually Exclusive |