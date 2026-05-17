# 🎓 Proyek Data Science — Pengganti UTS
## Analisis & Prediksi Harga Rumah di King County, Washington
Menggunakan Regresi Linear Berganda | Pendekatan CRISP-DM

---

## 👥 Profil Kelompok & Kontribusi
| Nama | NIM | Peran | Kontribusi Utama |
|------|-----|-------|------------------|
| **Mochamad Azka Alfarizi** | 301240022 | Project Lead · Data Engineer · ML Engineer | Business Understanding · Load & preprocessing data · Train-test split · Pelatihan model · Evaluasi (R², MAE, RMSE) |
| **Aulia Nazwa Huriah** | 301240010 | Data Analyst · Reporter/Narasi | EDA (univariat & bivariat) · Interpretasi korelasi & insight · Seluruh narasi · Laporan PDF |
| **Adi Hadianto** | 301240006 | Reporter/Slide | Slide presentasi (storytelling) · Visualisasi untuk slide |

- **Mata Kuliah:** Data Science
- **Dosen Pengampu:** Yusuf Muharam S.Kom., M.Kom.
- **Institusi:** Program Studi Teknik Informatika, Universitas Bale Bandung
- **Tanggal Proyek:** 18 Mei 2026

---

## 🔗 Tautan Penting (Akses Proyek)
* **Dataset Asli (Kaggle):** [King County House Sales Dataset](https://www.kaggle.com/datasets/harlfoxem/housesalesprediction)
* **Notebook Kerja Daring:** [Buka Proyek di Google Colab](https://colab.research.google.com/drive/1nZICajxdxFvKiRiGuu14W4Mc_ljKu4Li?usp=sharing)

---

## 📌 1. Business Understanding
King County mencakup wilayah Seattle dan sekitarnya, yang tumbuh pesat sebagai pusat industri teknologi global. Permintaan properti yang dinamis membuat penentuan harga secara manual menjadi sangat subjektif dan rentan terhadap *mispricing*. 

Proyek ini bertujuan untuk membangun model prediksi objektif berbasis data memanfaatkan **Regresi Linear Berganda** dari 21.613 transaksi historis guna meminimalisir kesalahan penentuan harga jual bagi agen real estate maupun calon pembeli.

---

## 📦 2. Data Understanding & Preprocessing
Dataset memiliki spesifikasi sebagai berikut:
- **Ukuran:** 21.613 baris × 21 kolom
- **Fitur Utama:** `price` (Variabel Target), `bedrooms`, `bathrooms`, `sqft_living` (luas bangunan), `sqft_lot` (luas tanah), `floors`, `view`, `condition`, `grade`, `yr_built` (tahun dibangun).
- **Pembersihan Data:** Menghapus kolom yang tidak relevan (`id`, `date`), menangani data duplikat, dan menangani nilai *outlier* dominan pada data luas tanah dan harga rumah.

---

## 📈 3. Hasil Evaluasi Model
Berdasarkan pengujian performa algoritma Regresi Linear Berganda pada data uji (*Test Set*), model menghasilkan performa evaluasi sebagai berikut:

* **R-squared ($R^2$):** **0.65** (Artinya, 65% variasi harga rumah di King County dapat dijelaskan dengan baik oleh fitur-fitur di dalam model).
* **Mean Absolute Error (MAE):** **$124,310.83**
* **Root Mean Squared Error (RMSE):** **$196,446.52**

### Distribusi Residual Model:
Model menunjukkan performa prediksi yang sangat stabil dan berpusat di sekitar nilai nol (0) pada sebaran data normal, mengindikasikan bahwa varians eror terdistribusi secara baik (*homoskedastisitas terpenuhi*).

---
