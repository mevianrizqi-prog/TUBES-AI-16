# Hasil Eksperimen

Folder ini digunakan untuk menyimpan hasil pengujian dan evaluasi performa lima algoritma Machine Learning.

## Algoritma yang Dibandingkan

1. Linear Regression
2. Random Forest Regression
3. Support Vector Regression (SVR)
4. XGBoost Regression
5. Long Short-Term Memory (LSTM)

| Algorithm | MAE | RMSE | MAPE | R² |
|---|---|---|---|---|
| Linear Regression | 4.3423 | 5.8420 | 19.97% | 0.4944 |
| Random Forest | 4.2230 | 5.5797 | 19.18% | 0.5388 |
| SVR | 4.2275 | 5.7167 | 18.93% | 0.5158 |
| XGBoost | 4.3466 | 5.8906 | 18.94% | 0.4859 |
| LSTM | 4.4480 | 5.8548 | 21.03% | 0.4922 |

## Metrik Evaluasi

| Metrik | Keterangan |
|---|---|
| MAE | Rata-rata kesalahan absolut |
| RMSE | Akar rata-rata kuadrat kesalahan |
| MAPE | Persentase rata-rata kesalahan absolut |
| R² Score | Kemampuan model menjelaskan variasi data |
| Training Time | Waktu pelatihan model |
| Inference Time | Waktu proses prediksi |

## Hasil Perbandingan

Random Forest Regression memperoleh hasil terbaik berdasarkan eksperimen awal yang dilakukan.

Nilai evaluasi akhir akan disajikan berdasarkan hasil pengujian aktual.

## File Hasil

- `comparison.csv`: Tabel hasil evaluasi algoritma.
- `algorithm_comparison.png`: Grafik perbandingan performa.
- `prediction_comparison.png`: Grafik perbandingan hasil prediksi dan data aktual.
