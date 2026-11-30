# 🎬 Hybrid Content-Based & Collaborative Filtering untuk Rekomendasi Bulan Rilis Film

Implementasi sistem pendukung keputusan untuk merekomendasikan **bulan rilis film yang optimal** dengan menggabungkan *Content-Based Filtering* (CBF) dan *Collaborative Filtering* (CF) berbasis SVD, menggunakan data dari The Movie Database (TMDB).

> Repositori ini adalah kode pendukung artikel:
> **"A Hybrid Content-Based and Collaborative Filtering Approach for Recommending Optimal Movie Release Months"**
> *Journal of Applied Informatics and Computing (JAIC)*, Vol. 10, No. 2, April 2026, hlm. 1606–1613.
> e-ISSN: 2548-6861 · http://jurnal.polibatam.ac.id/index.php/JAIC
>

---

## 📌 Latar Belakang

Jumlah produksi film global terus meningkat (±9.511 film pada 2024), sehingga persaingan merebut penonton makin ketat. Penentuan bulan rilis sering kali masih bergantung pada intuisi produser, bukan analisis data. Penelitian ini mengubah sudut pandang sistem rekomendasi: **bukan merekomendasikan film kepada penonton, tetapi merekomendasikan waktu rilis kepada produser/distributor**.

Dalam formulasi ini:

| Sistem rekomendasi umum | Penelitian ini |
|---|---|
| Pengguna | Film |
| Item | Bulan rilis (1–12) |
| Rating | Skor profit (profit margin) |

## ⚙️ Metodologi

```
Data TMDB ─► Preprocessing ─► Split Data (80% latih / 20% uji)
                                   │
              ┌────────────────────┴────────────────────┐
              ▼                                         ▼
   Content-Based Filtering (CBF)            Collaborative Filtering (CF)
   • One-hot encoding genre                 • Matriks Film × Bulan (nilai = profit)
   • Normalisasi fitur numerik              • Faktorisasi matriks SVD
   • Cosine Similarity                      • Prediksi profit per bulan (1–12)
              │                                         │
              └──────────────► Hybrid Score ◄───────────┘
                          α × Similarity + (1 − α) × CF
                                   │
                                   ▼
                    Ranking & rekomendasi bulan rilis
```

**Skor hybrid (weighted sum):**

```
Hybrid Score = α × Similarity Score + (1 − α) × CF Score
```

- **CBF** – mengukur kemiripan antarfilm berdasarkan **genre** menggunakan *Cosine Similarity*.
- **CF** – item-based CF dengan **SVD** untuk mengisi nilai kosong pada matriks Film × Bulan dan memprediksi profit jika film dirilis pada bulan tertentu.
- **Hybrid** – penggabungan linear dengan bobot statis `α` (nilai: `TODO: isi nilai α yang dipakai`).

## 📊 Dataset

- **Sumber:** TMDB (via Kaggle) — `https://www.kaggle.com/datasets/asaniczka/tmdb-movies-dataset-2023-930k-movies`
- **Ukuran awal:** 35.311 baris × 24 kolom
- **Rentang waktu dipakai:** film rilis **2014–2023**
- **Atribut utama yang digunakan:** `genres`, `release_date`, `budget`, `revenue` (untuk menghitung profit)

## 🏆 Hasil

Evaluasi menggunakan data uji 20%:

| Model | RMSE ↓ | MAE ↓ |
|---|:---:|:---:|
| Content-Based Filtering (CBF) | 2,31 | 1,94 |
| Collaborative Filtering (CF, SVD) | 1,82 | 1,21 |
| **Hybrid CBF–CF (diusulkan)** | **1,60** | **1,03** |

**Temuan utama**

- Model hybrid memiliki galat terendah dibandingkan CBF maupun CF tunggal.
- Genre **Action, Adventure, dan Science-Fiction** menunjukkan hybrid score yang relatif tinggi dan stabil pada berbagai peringkat rekomendasi, sedangkan genre dengan sampel sedikit (mis. *Documentary*) lebih fluktuatif.

## ⚠️ Keterbatasan

- Penggabungan hybrid bersifat **linear** (weighted sum) dengan `α` statis, sehingga belum menangkap hubungan non-linear.
- CBF hanya memakai fitur **genre**; pemeran, sutradara, sinopsis, anggaran, dan status franchise belum dimanfaatkan secara eksplisit.
- Faktor waktu hanya direpresentasikan oleh **bulan rilis** (statis), tanpa tren musiman lintas tahun.
- CF berbasis SVD rentan terhadap *data sparsity* pada kombinasi film–bulan yang jarang.
- Dataset TMDB didominasi pasar Hollywood/Amerika Utara; penerapan di pasar lain (mis. Indonesia) memerlukan **retraining** dengan data lokal.
- Sistem mempelajari pola historis dan tidak dirancang untuk film yang sepenuhnya baru tanpa data pendukung.

## 🔭 Pengembangan Lanjutan

- Neural Collaborative Filtering untuk menangkap hubungan non-linear
- Penambahan fitur konten (sinopsis/keywords dengan TF-IDF, pemeran, sutradara, anggaran)
- Pemodelan temporal yang lebih kaya (tren musiman, hari libur)
- Integrasi data *real-time* dan antarmuka web interaktif
  
## 👥 Penulis

Institut Teknologi Sumatera, Lampung Selatan, Indonesia

| Nama | Program Studi | Kontak |
|---|---|---|
| Ukasyah Muntaha | Sains Data | ukasyah.122450028@student.itera.ac.id |
| Johannes Krisjon Silitonga | Sains Data | johannes.122450043@student.itera.ac.id |
| Elisabeth Claudia Simanjuntak | Sains Data | elisabeth.122450123@student.itera.ac.id |
| M. Syamsuddin Wisnubroto | Sains Data | syamsuddin.wisnubroto@sd.itera.ac.id |
| Fajri Farid | Sains Data | fajri.farid@sd.itera.ac.id |
| Meida Cahyo Untoro | Teknik Informatika | cahyo.untoro@if.itera.ac.id |

