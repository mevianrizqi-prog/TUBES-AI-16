# TUBES-AI-16
# Smart Energy
### Sistem Prediksi Konsumsi Energi Listrik Menggunakan Machine Learning dan Edge AI

## 1. Deskripsi Proyek

Proyek ini merupakan proyek penerapan kecerdasan buatan (Artificial Intelligence) menggunakan Machine Learning untuk memprediksi konsumsi energi listrik berdasarkan data historis penggunaan listrik.

Proyek ini berfokus pada pengembangan model prediksi konsumsi energi listrik harian dengan membandingkan lima algoritma Machine Learning. Perbandingan dilakukan untuk mengetahui algoritma yang memiliki performa terbaik berdasarkan tingkat kesalahan prediksi dan kemampuan komputasi.

Model terbaik dari hasil eksperimen selanjutnya dipersiapkan untuk diimplementasikan pada perangkat Embedded System menggunakan pendekatan Edge AI. Dengan pendekatan ini, proses prediksi dapat dijalankan secara lokal pada perangkat tanpa harus selalu bergantung pada komputasi cloud.

## 2. Latar Belakang

Pemantauan konsumsi energi listrik merupakan salah satu aspek penting dalam pengelolaan energi, khususnya pada bangunan. Data konsumsi listrik yang diperoleh dari sistem pemantauan dapat digunakan untuk mengetahui pola penggunaan energi.

Namun, pemantauan yang hanya menampilkan konsumsi listrik saat ini dan sebelumnya belum memberikan informasi mengenai perkiraan kebutuhan energi pada periode berikutnya.

Oleh karena itu, diperlukan penerapan Machine Learning untuk mempelajari pola konsumsi energi dari data historis dan menghasilkan prediksi konsumsi listrik pada hari berikutnya.

Dalam proyek ini, beberapa algoritma Machine Learning dibandingkan untuk menentukan model yang paling sesuai. Model terpilih kemudian dipersiapkan untuk dijalankan pada perangkat Edge AI agar proses prediksi dapat dilakukan secara lokal.

## 3. Rumusan Masalah

Permasalahan yang menjadi dasar pengembangan proyek ini adalah:

1. Bagaimana memanfaatkan data historis konsumsi energi listrik untuk memprediksi penggunaan energi pada hari berikutnya?
2. Bagaimana perbandingan performa lima algoritma Machine Learning dalam memprediksi konsumsi energi listrik?
3. Algoritma manakah yang memiliki performa terbaik berdasarkan hasil evaluasi?
4. Bagaimana mengimplementasikan model Machine Learning terbaik pada perangkat Embedded System menggunakan pendekatan Edge AI?

## 4. Tujuan Proyek

1. Mengembangkan sistem prediksi konsumsi energi listrik menggunakan Machine Learning.
2. Mengolah data historis konsumsi listrik menjadi dataset untuk proses pelatihan model.
3. Membandingkan lima algoritma Machine Learning menggunakan skenario pengujian yang sama.
4. Menentukan model terbaik berdasarkan hasil evaluasi performa.
5. Mengimplementasikan model terpilih pada perangkat Edge AI.
6. Menghasilkan prediksi konsumsi energi listrik untuk satu hari ke depan.

## 5. Dataset

### 5.1 Sumber Dataset

Dataset yang digunakan dalam eksperimen ini adalah **Individual Household Electric Power Consumption** yang diperoleh dari UCI Machine Learning Repository.

Sumber dataset:

https://archive.ics.uci.edu/dataset/235/individual+household+electric+power+consumption

Dataset berisi data pengukuran konsumsi listrik rumah tangga dengan interval pencatatan satu menit selama kurang lebih empat tahun.

### 5.2 Pengolahan Dataset

Data mentah memiliki beberapa variabel pengukuran listrik. Variabel Global_active_power digunakan sebagai dasar pengolahan konsumsi energi listrik.

Data pengukuran kemudian dikelompokkan berdasarkan tanggal untuk memperoleh konsumsi energi listrik harian dalam satuan kWh.

Konversi dilakukan dengan mempertimbangkan interval pengukuran satu menit.

### 5.3 Spesifikasi Prediksi

- Jenis prediksi: Prediksi konsumsi energi listrik.
- Periode prediksi: Satu hari ke depan.
- Data masukan: Riwayat konsumsi energi listrik selama 28 hari sebelumnya.
- Data keluaran: Prediksi konsumsi energi listrik pada hari berikutnya.
- Satuan keluaran: kWh.

## 6. Algoritma Machine Learning

Dalam proyek ini digunakan lima algoritma Machine Learning untuk melakukan perbandingan performa.

### 6.1 Linear Regression

Linear Regression merupakan algoritma regresi yang digunakan untuk memodelkan hubungan antara variabel masukan dan variabel keluaran berdasarkan hubungan linear.

Algoritma ini digunakan sebagai model dasar atau pembanding untuk mengetahui performa metode regresi yang lebih kompleks.

### 6.2 Random Forest Regression

Random Forest Regression merupakan algoritma ensemble learning yang menggunakan gabungan beberapa Decision Tree untuk menghasilkan prediksi.

Hasil prediksi diperoleh melalui penggabungan hasil dari sejumlah pohon keputusan. Algoritma ini dapat mempelajari hubungan nonlinier pada data konsumsi listrik.

### 6.3 Support Vector Regression (SVR)

Support Vector Regression merupakan pengembangan Support Vector Machine untuk permasalahan regresi.

Algoritma ini berusaha menghasilkan fungsi prediksi dengan kesalahan yang berada dalam batas toleransi tertentu. SVR dapat menggunakan kernel untuk memodelkan hubungan nonlinier.

### 6.4 XGBoost Regression

XGBoost merupakan algoritma ensemble berbasis Gradient Boosting yang membangun model secara bertahap.

Setiap model berikutnya berusaha memperbaiki kesalahan prediksi model sebelumnya sehingga dapat menghasilkan performa prediksi yang baik.

### 6.5 Long Short-Term Memory (LSTM)

Long Short-Term Memory merupakan jenis Recurrent Neural Network (RNN) yang dirancang untuk mempelajari ketergantungan data berurutan.

LSTM digunakan untuk mempelajari pola temporal pada data konsumsi energi listrik sehingga dapat dimanfaatkan untuk melakukan prediksi berdasarkan riwayat penggunaan energi.

## 7. Metodologi Penelitian

Tahapan pengembangan proyek dilakukan sebagai berikut.

### 7.1 Pengumpulan Data

Mengunduh dataset konsumsi listrik dari UCI Machine Learning Repository sebagai sumber data eksperimen.

### 7.2 Eksplorasi Data

Melakukan pemeriksaan awal terhadap dataset, meliputi jumlah data, tipe data, distribusi konsumsi listrik, dan nilai yang hilang.

### 7.3 Preprocessing Data

Melakukan pembersihan data, penanganan missing values, konversi tipe data, dan pengolahan data mentah menjadi konsumsi energi listrik harian.

### 7.4 Feature Engineering

Membentuk fitur berdasarkan riwayat konsumsi energi listrik selama 28 hari sebelumnya untuk memprediksi konsumsi pada hari berikutnya.

### 7.5 Pembagian Data

Membagi data menjadi data pelatihan dan data pengujian dengan mempertahankan urutan waktu agar sesuai dengan karakteristik data time series.

### 7.6 Pelatihan Model

Melatih lima algoritma Machine Learning menggunakan data dan skenario pengujian yang sama.

### 7.7 Evaluasi Model

Melakukan evaluasi terhadap setiap algoritma berdasarkan nilai kesalahan prediksi dan kemampuan model dalam menjelaskan variasi data.

### 7.8 Pemilihan Model Terbaik

Menentukan algoritma terbaik berdasarkan hasil perbandingan performa dan pertimbangan efisiensi komputasi.

### 7.9 Implementasi Edge AI

Mempersiapkan model terbaik untuk dijalankan secara lokal pada perangkat Embedded System.

## 8. Evaluasi dan Perbandingan Algoritma

Performa setiap algoritma dievaluasi menggunakan beberapa metrik berikut.

| Metrik | Keterangan |
|---|---|
| MAE | Rata-rata nilai kesalahan absolut prediksi |
| RMSE | Akar rata-rata kuadrat kesalahan prediksi |
| MAPE | Persentase rata-rata kesalahan absolut |
| R² Score | Kemampuan model menjelaskan variasi data |
| Training Time | Waktu yang dibutuhkan untuk pelatihan |
| Inference Time | Waktu yang dibutuhkan untuk menghasilkan prediksi |

Semakin kecil nilai MAE, RMSE, dan MAPE, semakin kecil kesalahan prediksi model. Sementara itu, nilai R² yang semakin tinggi menunjukkan kemampuan model yang semakin baik dalam menjelaskan variasi data.

## 9. Hasil Eksperimen

Berdasarkan eksperimen awal yang telah dilakukan, Random Forest Regression memperoleh performa terbaik dibandingkan empat algoritma lainnya.

Hasil tersebut menjadi dasar pemilihan Random Forest sebagai kandidat model untuk implementasi Edge AI.

Tabel perbandingan akhir akan diisi berdasarkan hasil eksperimen Google Colab.

| Algoritma | MAE | RMSE | MAPE | R² |
|---|---|---|---|---|
| Linear Regression | TBD | TBD | TBD | TBD |
| Random Forest | TBD | TBD | TBD | TBD |
| SVR | TBD | TBD | TBD | TBD |
| XGBoost | TBD | TBD | TBD | TBD |
| LSTM | TBD | TBD | TBD | TBD |

**Catatan:** Nilai TBD harus diganti dengan hasil pengujian aktual sebelum proyek dikumpulkan.

## 10. Implementasi Edge AI

Implementasi Edge AI dilakukan dengan menjalankan model Machine Learning terbaik secara lokal pada perangkat Embedded System.

Model Random Forest yang telah dilatih akan disimpan dan dipindahkan ke perangkat tujuan untuk digunakan dalam proses inferensi.

Tahapan implementasi meliputi:

1. Menyimpan model Machine Learning hasil pelatihan.
2. Mempersiapkan lingkungan Python pada perangkat Edge.
3. Memindahkan model dan program inferensi ke perangkat.
4. Membaca data historis konsumsi energi listrik.
5. Menjalankan prediksi konsumsi energi listrik untuk hari berikutnya.
6. Mengirimkan atau menampilkan hasil prediksi pada sistem pemantauan.

Implementasi ini diharapkan dapat mengurangi ketergantungan terhadap komputasi cloud karena proses prediksi dilakukan langsung pada perangkat.

## 11. Perangkat Keras dan Perangkat Lunak

### Perangkat Keras

- Raspberry Pi sebagai perangkat pemrosesan Edge AI.
- ESP32 sebagai perangkat mikrokontroler untuk komunikasi dan pengiriman data.
- Sensor PZEM-004T atau modul pengukuran energi listrik yang digunakan dalam sistem pemantauan.

### Perangkat Lunak

- Python
- Google Colab
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- XGBoost
- TensorFlow / Keras
- Joblib
- GitHub

## 12. Struktur Repository

```text
TUBES-AI-16/
│
├── README.md
├── requirements.txt
├── .gitignore
│
├── dataset/
│   └── README.md
│
├── notebooks/
│   └── algorithm_comparison.ipynb
│
├── models/
│   └── README.md
│
├── results/
│   └── README.md
│
├── src/
│   └── README.md
│
├── edge_deployment/
│   └── README.md
│
└── references/
    └── README.md
```

## 13. Instalasi dan Persiapan

### 13.1 Persiapan Perangkat Lunak

Pastikan perangkat telah memiliki Python dan Git.

Unduh Python melalui:

https://www.python.org/downloads/

Unduh Git melalui:

https://git-scm.com/downloads

### 13.2 Mengunduh Repository

Jalankan perintah berikut pada terminal:

```bash
git clone https://github.com/USERNAME/TUBES-AI-16.git
```

Masuk ke folder proyek:

```bash
cd TUBES-AI-16
```

### 13.3 Membuat Virtual Environment

```bash
python -m venv venv
```

Aktifkan virtual environment pada Windows:

```bash
venv\Scripts\activate
```

### 13.4 Menginstal Library

```bash
pip install -r requirements.txt
```

## 14. Cara Menjalankan Program

1. Buka Google Colab atau Jupyter Notebook.
2. Buka file `algorithm_comparison.ipynb`.
3. Siapkan dataset konsumsi energi listrik.
4. Jalankan seluruh tahapan preprocessing.
5. Jalankan pelatihan lima algoritma Machine Learning.
6. Lakukan evaluasi dan perbandingan hasil.
7. Tentukan model dengan performa terbaik.
8. Simpan model hasil pelatihan ke folder `models/`.
9. Gunakan model tersebut untuk tahap implementasi Edge AI.

## 15. Referensi

### Referensi Jurnal Ilmiah

1. Alba, E. L., Oliveira, G. A., Ribeiro, M. H. D. M., & Rodrigues, É. O. (2024). Electricity Consumption Forecasting: An Approach Using Cooperative Ensemble Learning with SHapley Additive exPlanations. *Forecasting*, 6(3), 839–863. https://doi.org/10.3390/forecast6030042

2. Huang, J., Algahtani, M., & Kaewunruen, S. (2022). Energy Forecasting in a Public Building: A Benchmarking Analysis on Long Short-Term Memory (LSTM), Support Vector Regression (SVR), and Extreme Gradient Boosting (XGBoost) Networks. *Applied Sciences*, 12(19), 9788. https://doi.org/10.3390/app12199788

3. Banga, A., Ahuja, R., & Sharma, S. C. (2021). Stacking Machine Learning Models to Forecast Hourly and Daily Electricity Consumption of Household Using Internet of Things. *Journal of Scientific & Industrial Research*, 80, 894–904. https://nopr.niscpr.res.in/bitstream/123456789/58228/1/JSIR%2080%2810%29%20894-904.pdf

4. Koç, A., & Seçkiner, S. U. (2024). Analysing and Forecasting the Energy Consumption of Healthcare Facilities in the Short and Medium Term: A Case Study. *Operations Research and Decisions*, 34(3), 165–192. https://doi.org/10.37190/ord240309

5. Li, C., Tao, Y., Ao, W., Yang, S., & Bai, Y. (2018). Improving Forecasting Accuracy of Daily Enterprise Electricity Consumption Using a Random Forest Based on Ensemble Empirical Mode Decomposition. *Energy*, 165, 1220–1227. https://doi.org/10.1016/j.energy.2018.10.113

### Referensi Dataset

6. Hebrail, G., & Berard, A. (2006). Individual Household Electric Power Consumption. UCI Machine Learning Repository. https://doi.org/10.24432/C58K54

---

**Nama Proyek:** TUBES-AI16 
**Bidang:** Smart Energy  
**Metode:** Machine Learning  
**Implementasi:** Edge AI  
**Target Prediksi:** Konsumsi Energi Listrik Harian (1 Hari ke Depan)
