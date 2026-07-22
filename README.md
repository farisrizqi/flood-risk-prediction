# Prediksi Risiko Banjir Kabupaten Kulon Progo Berdasarkan Data Cuaca dan Topografi dengan Metode LSTM

Skripsi — Program Studi S1 Informatika, Fakultas Teknologi Industri, Universitas Ahmad Dahlan.

**Penulis:** Faris Nur Rizqiawan (NIM: 2200018084)

## Deskripsi

Penelitian ini membangun model prediksi risiko banjir di Kabupaten Kulon Progo menggunakan arsitektur **Dual-Input Deep Stacked LSTM** yang dioptimasi dengan mekanisme **Enhanced Bahdanau Attention**. Model mengolah fusi data temporal (cuaca) dan spasial (topografi) selama 20 tahun (2006–2025) untuk memprediksi curah hujan pada horizon H+1 hingga H+7, yang kemudian digunakan untuk menghitung skor dan klasifikasi tingkat kerawanan banjir di 85 desa.

Sumber data:
- Data cuaca historis (curah hujan, suhu udara, kelembapan relatif, radiasi matahari) diekstraksi dari **Google Earth Engine (GEE)**.
- Data topografi (elevasi, slope, jarak terhadap sungai, tata guna lahan) dari **Badan Informasi Geospasial (BIG)**, diproses dengan **QGIS** dan **GeoPandas**.

Model dievaluasi menggunakan metrik MAE, MSE, RMSE, dan MAPE, dengan empat skenario arsitektur yang diuji secara bertahap (LSTM murni → LSTM + Attention → Stacked LSTM + Attention → Deep Stacked LSTM + Enhanced Attention).

## Hasil Utama

Model terbaik (Skenario 4 — Deep Stacked LSTM + Enhanced Bahdanau Attention) mencapai:

| Metrik | Nilai |
|---|---|
| MAE | 1.0077 mm/hari |
| MSE | 4.3332 |
| RMSE | 2.0816 mm/hari |
| MAPE | 11.73% |

Klasifikasi kerawanan banjir di 85 desa:
- **Sedang**: 62,4% (53 desa)
- **Rendah**: 15,3% (13 desa)
- **Tinggi**: 21,2% (18 desa)
- **Sangat Tinggi**: 1,2% (1 desa — Desa Demen)

## Alur Penelitian

1. **Ekstraksi data** — Data cuaca via GEE (CHIRPS, ERA5-Land) dan data topografi via BIG/QGIS/ESA WorldCover.
2. **Preprocessing** — Pembersihan missing value, penanganan tipe data, parsing tanggal, penanganan outlier/nilai negatif.
3. **Data fusion** — Penggabungan dataset cuaca dan topografi berdasarkan kunci desa.
4. **Feature engineering** — Ekstraksi waktu, cyclical encoding, transformasi log1p, fitur lag & rolling mean, normalisasi (MinMaxScaler).
5. **Pembentukan sequence** — Sliding window untuk data deret waktu, pembagian dataset secara kronologis (train/val/test).
6. **Pemodelan** — Empat skenario arsitektur LSTM diuji, dilatih dengan Huber Loss dan optimizer Adam, dengan callback EarlyStopping, ModelCheckpoint, dan ReduceLROnPlateau.
7. **Evaluasi** — Perhitungan metrik MAE/MSE/RMSE/MAPE per horizon (H+1–H+7).
8. **Scoring & klasifikasi risiko** — Skor risiko banjir per desa dihitung dari kombinasi parameter topografi dan hasil prediksi curah hujan, lalu diklasifikasikan ke dalam kategori kerawanan.

## Tech Stack

- **Bahasa pemrograman**: Python
- **Deep learning**: TensorFlow / Keras (LSTM, Bahdanau Attention custom layer)
- **Data processing**: Pandas, NumPy
- **Geospasial**: GeoPandas, Google Earth Engine API (GEE), QGIS (eksternal, tidak via pip)
- **Machine learning utilities**: Scikit-Learn (MinMaxScaler, LabelEncoder), Joblib (menyimpan scaler/encoder)
- **Visualisasi**: Matplotlib, Seaborn
- **Environment eksperimen**: Kaggle Notebook (GPU Tesla P100-PCIE-16GB) & Google Colab
- **Tools pendukung**: Visual Studio Code, Windows 11

## Instalasi

```bash
# Clone repository
git clone <repo-url>
cd <repo-name>

# (Opsional) buat virtual environment
python -m venv venv
source venv/bin/activate    # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

> Catatan: Penggunaan Google Earth Engine API (`earthengine-api`) memerlukan autentikasi akun GEE terlebih dahulu dengan menjalankan `earthengine authenticate` atau `ee.Authenticate()` pada notebook.
>
> QGIS digunakan sebagai perangkat lunak eksternal (bukan library Python) untuk sebagian pemrosesan data spasial (elevasi & slope), sehingga perlu diinstal secara terpisah dari https://qgis.org jika ingin mereproduksi tahap tersebut.

## Struktur Proyek (disarankan)

```
├── data/                  # Dataset cuaca & topografi (mentah dan hasil preprocessing)
├── notebooks/             # Notebook Jupyter/Colab/Kaggle untuk tiap tahapan
├── models/                # Model tersimpan (.h5) beserta scaler/encoder (.pkl)
├── src/                   # Skrip Python (preprocessing, model, evaluasi)
├── requirements.txt
└── README.md
```

Sesuaikan struktur di atas dengan struktur folder aktual pada repository.

## Spesifikasi Perangkat

**Hardware:**
- Processor 2.6 GHz
- RAM 8 GB
- SSD 512 GB
- GPU cloud: Tesla P100-PCIE-16GB (Kaggle)

**Software:**
- Windows 11
- Visual Studio Code
- Kaggle Notebook & Google Colab
- Python
- GEE Code Editor
- QGIS

## Kata Kunci

Prediksi Risiko Banjir; Fusi Data; Kulon Progo; LSTM Attention; Topografi

## Lisensi

Dokumen ini merupakan hasil skripsi untuk keperluan akademik di Universitas Ahmad Dahlan. Sesuaikan bagian lisensi ini sesuai kebutuhan publikasi repository (misalnya MIT, atau catatan bahwa kode/tulisan hanya untuk keperluan akademik).
