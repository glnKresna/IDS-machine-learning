# Implementasi Ulang Model IDS — Understanding Intrusion Detection (NSL-KDD)
 
Implementasi ulang notebook Kaggle [Understanding Intrusion Detection](https://www.kaggle.com/nidhirastogi/intrusion-detection) untuk klasifikasi serangan jaringan pada dataset **NSL-KDD**. Model yang dibandingkan adalah AdaBoost, Random Forest, Extra Trees, Gradient Boosting, dan MLP, ditambah seleksi fitur bertahap.
 
Kode asli sudah disesuaikan agar berjalan di **scikit-learn ≥ 1.4** dan **pandas ≥ 2.0**, serta diperbaiki di beberapa bagian (lihat [Perbaikan](#perbaikan-terhadap-kode-asli)).
 
**Disusun oleh:** Muhammad Galan Kresna Prabandika (103112430044)
 
---
 
## Dataset
 
NSL-KDD, terdiri atas dua berkas:
 
| Berkas | Jumlah baris | Keterangan |
|---|---|---|
| `Train_data.csv` | 125.973 | Data latih |
| `test_data.csv` | 10.000 | Data uji (berisi kolom indeks `Unnamed: 0` yang otomatis dibuang) |
 
Setiap baris mewakili satu koneksi jaringan dengan 41 fitur dan label `xAttack` dari lima kelas:
 
| Kelas | Keterangan | Jumlah (latih) | Jumlah (uji) |
|---|---|---:|---:|
| `normal` | Lalu lintas normal | 67.343 | 4.329 |
| `dos` | Denial of Service | 45.927 | 3.332 |
| `probe` | Pemindaian jaringan | 11.656 | 1.053 |
| `r2l` | Remote to Local | 995 | 1.199 |
| `u2r` | User to Root | 52 | 87 |
 
Datasetnya bisa diunduh dari halaman Kaggle di atas.
 
## Alur Kerja
 
1. **Praproses.** `protocol_type` di-encode dengan `OrdinalEncoder`, dan label di-encode dengan `LabelEncoder`. Kedua encoder hanya di-*fit* pada data latih.
2. **Seleksi fitur tahap 1 (standar deviasi).** `num_outbound_cmds` dibuang (std = 0). Skenario *std-drop* membuang 9 fitur lain dengan std terkecil.
3. **Baseline.** Linear Regression, dilaporkan sebagai R².
4. **Seleksi fitur tahap 2 (ensemble).** 12 fitur dengan *feature importance* tertinggi dari tiap model ensemble digabung menjadi 19 fitur.
5. **Seleksi fitur tahap 3 (korelasi).** Fitur yang berkorelasi tinggi dibuang, sehingga tersisa 17 fitur.
6. **Pemodelan dan evaluasi.** Model diuji pada tiga skenario (semua fitur, std-drop, final). Metriknya adalah accuracy, F1-macro, waktu pelatihan, serta classification report dan confusion matrix untuk model terbaik.
 
## Cara Menjalankan
 
### Google Colab (disarankan)
1. Buka [Google Colab](https://colab.research.google.com/) dan buat notebook baru. Runtime **CPU** saja sudah cukup, karena scikit-learn tidak memakai GPU/TPU.
2. Upload `Train_data.csv` dan `test_data.csv` ke panel **Files** (`/content`).
3. Salin seluruh isi `intrusion_detection_reimplementasi.py` ke **satu cell**, lalu jalankan.
 
Seluruh proses memakan waktu sekitar 10–15 menit. Bagian paling lama adalah AdaBoost, Gradient Boosting, dan MLP.
 
### Lokal
```bash
pip install numpy pandas scikit-learn matplotlib seaborn
python intrusion_detection_reimplementasi.py
```
Letakkan kedua berkas CSV di folder yang sama dengan script, atau ubah `TRAIN_PATH` dan `TEST_PATH` di bagian atas kode.
 
## Hasil
 
Akurasi pada data uji (10.000 sampel):
 
| Model | Semua fitur (40) | Std-drop (31) | Final (17) | F1-macro (final) | Waktu final |
|---|---:|---:|---:|---:|---:|
| AdaBoost | 74,31% | 74,73% | **77,65%** | 0,4959 | 83,0 s |
| Random Forest | 77,06% | 75,87% | 76,50% | 0,4859 | 1,5 s |
| Extra Trees | 76,10% | 75,66% | 76,24% | 0,4898 | 1,1 s |
| Gradient Boosting | 77,44% | 76,55% | 76,76% | 0,4934 | 70,3 s |
| MLP | – | – | 76,15% | 0,4812 | 428,7 s |
 
Recall per kelas untuk model final terbaik (AdaBoost):
 
| dos | normal | probe | r2l | u2r |
|---:|---:|---:|---:|---:|
| 88,48% | 96,63% | 59,45% | 0,42% | 3,45% |
 
**Temuan utama:**
- Seleksi fitur mengurangi jumlah fitur dari 40 menjadi 17 dengan akurasi yang tetap di kisaran 76–78%.
- Extra Trees dan Random Forest memberikan akurasi setara dengan waktu latih sekitar 1 detik.
- Akurasi saja menyesatkan. Serangan `r2l` dan `u2r` hampir tidak terdeteksi, dan sebagian besar serangan yang terlewat diprediksi sebagai `normal`. Ini terjadi karena data sangat tidak seimbang dan distribusi data uji berbeda dari data latih.
 
> Hasil bisa sedikit berbeda antar mesin, terutama AdaBoost, karena base estimator-nya pohon keputusan tanpa batas kedalaman.
 
## Perbaikan terhadap Kode Asli
 
| Masalah pada notebook asli | Perbaikan |
|---|---|
| `LabelEncoder` di-*fit* ulang pada data uji | Encoder di-*fit* hanya pada data latih |
| Skor dicetak `0.760 %` padahal artinya 76% | Akurasi ditampilkan dalam persen yang benar |
| Skor Linear Regression (R²) ditafsirkan sebagai akurasi | Dilabeli sebagai R² |
| Tidak ada `random_state`, hasil berubah tiap dijalankan | `random_state=42` di semua model |
| MLP dilatih tanpa normalisasi | MLP memakai `StandardScaler`, ditambah `early_stopping` |
| Hanya accuracy pada data tidak seimbang | Ditambah F1-macro, classification report, dan confusion matrix |
| Parameter usang (`base_estimator`, `max_features='auto'`, `loss='deviance'`, `sort_columns`) | Diganti dengan API terbaru |
 
## Struktur Repositori
 
```
.
├── intrusion_detection_reimplementasi.py   # kode implementasi ulang (satu cell)
├── README.md
└── Laporan_Tugas_Implementasi_Ulang_Model_IDS_103112430044.pdf   # laporan (opsional)
```
 
## Referensi
 
- Notebook asli: [Understanding Intrusion Detection — Kaggle](https://www.kaggle.com/nidhirastogi/intrusion-detection)
 
