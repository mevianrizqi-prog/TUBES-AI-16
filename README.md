# TUBES-AI-16
# SMART ENERGY
# Electricity Consumption Forecasting Using Machine Learning and Edge AI

## 1. Deskripsi Proyek

Proyek ini merupakan proyek berbasis Machine Learning yang dirancang untuk memprediksi konsumsi energi listrik harian berdasarkan data historis penggunaan listrik.

Proyek ini menerapkan dan membandingkan lima algoritma Machine Learning untuk menentukan model yang paling sesuai dalam melakukan prediksi konsumsi energi listrik. Model terbaik selanjutnya dipersiapkan untuk diimplementasikan pada Raspberry Pi 4B sebagai sistem Edge AI sehingga proses prediksi dapat dilakukan secara lokal pada perangkat.

## 2. Tujuan Proyek

- Mengembangkan model Machine Learning untuk memprediksi konsumsi energi listrik.
- Membandingkan performa lima algoritma Machine Learning.
- Menentukan algoritma terbaik berdasarkan hasil evaluasi.
- Mengimplementasikan model terpilih pada Raspberry Pi 4B.
- Melakukan prediksi konsumsi energi listrik secara lokal menggunakan Edge AI.

## 3. Dataset

**Nama Dataset:** Individual Household Electric Power Consumption

**Sumber:** UCI Machine Learning Repository

**Tautan Dataset:**  
https://archive.ics.uci.edu/dataset/235/individual+household+electric+power+consumption

Dataset ini berisi pengukuran konsumsi listrik rumah tangga dengan interval pencatatan satu menit selama kurang lebih empat tahun.

Data pengukuran kemudian melalui proses preprocessing dan agregasi untuk memperoleh konsumsi energi listrik harian dalam satuan kWh.

**Spesifikasi Prediksi:**
- Target prediksi: Konsumsi energi listrik harian.
- Periode prediksi: 1 hari ke depan.
- Data masukan: Riwayat konsumsi energi selama 28 hari sebelumnya.

## 4. Algoritma Machine Learning

Lima algoritma Machine Learning yang digunakan dalam penelitian ini adalah:

1. Linear Regression
2. Random Forest Regression
3. Support Vector Regression (SVR)
4. XGBoost Regression
5. Long Short-Term Memory (LSTM)

Seluruh algoritma dibandingkan menggunakan dataset, fitur masukan, dan periode pengujian yang sama agar evaluasi dapat dilakukan secara adil.

## 5. Metodologi Penelitian

Tahapan pengerjaan proyek meliputi:

1. Pengumpulan Dataset
2. Eksplorasi Data
3. Preprocessing Data
4. Feature Engineering
5. Pembagian Data Training dan Testing
6. Pelatihan Model Machine Learning
7. Evaluasi dan Perbandingan Algoritma
8. Pemilihan Model Terbaik
9. Implementasi Edge AI

## 6. Evaluasi Model

Evaluasi performa algoritma dilakukan menggunakan beberapa metrik berikut:

| Metrik | Keterangan |
|---|---|
| MAE | Rata-rata kesalahan absolut prediksi |
| RMSE | Akar rata-rata kuadrat kesalahan prediksi |
| MAPE | Persentase rata-rata kesalahan absolut |
| R² Score | Tingkat kemampuan model menjelaskan variasi data |
| Training Time | Waktu yang dibutuhkan untuk melatih model |
| Inference Time | Waktu yang dibutuhkan model untuk menghasilkan prediksi |

## 7. Hasil Eksperimen

Lima algoritma Machine Learning akan dibandingkan berdasarkan hasil evaluasi untuk menentukan model dengan performa terbaik.

Berdasarkan eksperimen awal, Random Forest Regression memperoleh hasil terbaik dibandingkan algoritma lainnya.

Model terpilih selanjutnya akan melalui tahap pengujian dan persiapan untuk implementasi pada perangkat Edge AI.

*Catatan: Nilai evaluasi akhir akan dilengkapi berdasarkan hasil eksperimen aktual.*

## 8. Implementasi Edge AI

Model Machine Learning terbaik direncanakan untuk diimplementasikan pada Raspberry Pi 4B.

Raspberry Pi akan menjalankan proses prediksi secara lokal menggunakan data historis konsumsi energi listrik. Hasil prediksi digunakan untuk memperkirakan konsumsi energi pada hari berikutnya.

Implementasi ini bertujuan untuk memungkinkan proses inferensi dilakukan langsung pada perangkat tanpa bergantung pada layanan komputasi cloud.

## 9. Perangkat Keras dan Perangkat Lunak

**Perangkat Keras:**
- Raspberry Pi 4B
- ESP32
- PZEM-004T Energy Meter

**Perangkat Lunak:**
- Python
- Google Colab
- Jupyter Notebook
- Scikit-learn
- TensorFlow / Keras
- XGBoost
- Pandas
- NumPy
- GitHub

## 10. Struktur Repository

```text
TUBES-AI-16/
│
├── README.md
├── requirements.txt
│
├── dataset/
│   └── README.md
│
├── notebooks/
│   └── algorithm_comparison.ipynb
│
├── models/
│
├── results/
│
├── src/
│
├── edge_deployment/
│
└── references/
```

## 11. Instalasi

Clone repository berikut:

```bash
git clone https://github.com/USERNAME/POWERPREDICT-AI.git
```

Masuk ke direktori proyek:

```bash
cd POWERPREDICT-AI
```

Instal seluruh library yang dibutuhkan:

```bash
pip install -r requirements.txt
```

## 12. Cara Penggunaan

1. Buka notebook menggunakan Google Colab atau Jupyter Notebook.
2. Unduh dan persiapkan dataset konsumsi energi listrik.
3. Jalankan tahapan preprocessing data.
4. Lakukan pelatihan terhadap lima algoritma Machine Learning.
5. Bandingkan performa setiap algoritma menggunakan metrik evaluasi.
6. Tentukan model dengan performa terbaik.
7. Persiapkan dan implementasikan model terpilih pada Raspberry Pi 4B.

## 13. Referensi

1. Hebrail, G., & Berard, A. (2006). Individual Household Electric Power Consumption. UCI Machine Learning Repository. https://doi.org/10.24432/C58K54

2. Electricity Consumption Forecasting: An Approach Using Cooperative Ensemble Learning with SHapley Additive exPlanations (2024). Forecasting, 6(3), 839–863. https://doi.org/10.3390/forecast6030042

3. Energy Forecasting in a Public Building: A Benchmarking Analysis on LSTM, SVR, and XGBoost Networks (2022). Applied Sciences, 12(19), 9788. https://doi.org/10.3390/app12199788

4. Stacking Machine Learning Models to Forecast Hourly and Daily Electricity Consumption of Household Using Internet of Things (2021). Journal of Scientific & Industrial Research, 80, 894–904.

5. Analysing and Forecasting the Energy Consumption (2024). Operations Research and Decisions, 34(3). https://doi.org/10.37190/ord240309

6. Improving Forecasting Accuracy of Daily Enterprise Electricity Consumption Using a Random Forest Based on Ensemble Empirical Mode Decomposition (2018). Energy, 165, 1220–1227. https://doi.org/10.1016/j.energy.2018.10.113

---

**Nama Proyek:** Smart Energy    
**Teknologi:** Machine Learning dan Edge AI
