# MBG-kesegaran-Sayuran-Dan-Buah

Notebook evaluasi klasifikasi kesegaran visual buah dan sayuran dalam konteks dukungan pemilihan bahan pangan untuk program Makan Bergizi Gratis (MBG).

## Notebook

[MBG_Final_Evaluation.ipynb](MBG_Final_Evaluation.ipynb) adalah notebook yang diunggah pemilik proyek, dengan kode, hasil eksekusi, tabel, dan grafik asli tetap dipertahankan. Nama file disederhanakan untuk repositori.

Notebook menggabungkan evaluasi dari versi eksperimen Kaggle berikut.

| Versi | Eksperimen |
|---|---|
| V5 | Lima baseline: ResNet18, MobileNetV3-Large, ShuffleNetV2-x1.0, FasterNet-T0, dan EfficientNet-B0 |
| V9 | Supervised Contrastive Learning (SupCon) dengan EfficientNet-B0 |
| V14 | SupCon dengan Exponential Moving Average (EMA) |
| V16 | SupCon, EMA, dan cosine learning-rate scheduling |

## Data dan evaluasi

Notebook sumber menjelaskan dataset 20 kelas gabungan, yaitu 10 jenis buah/sayuran dengan kondisi `fresh` dan `rotten`. Setelah audit duplikasi piksel dan konflik label, 11.766 citra dibagi menjadi 9.412 train, 1.177 validasi, dan 1.177 test.

Evaluasi mencakup perbandingan metrik klasifikasi, hasil per kelas, confusion matrix, kesegaran visual, kurva training, ROC/precision–recall, kalibrasi, dan statistik berpasangan apabila data prediksi asli tersedia dan lolos verifikasi.

Label kesegaran visual tidak mengukur keamanan pangan secara mikrobiologis.

## Menjalankan di Kaggle

1. Buat notebook Kaggle baru dan import `MBG_Final_Evaluation.ipynb`.
2. Pilih accelerator **None/CPU** karena notebook ini mengevaluasi hasil yang sudah ada.
3. Aktifkan Internet dan pastikan akun berhak membaca output notebook sumber.
4. Jalankan **Run All**. Notebook mencoba mengambil arsip dari versi yang ditentukan pada kode, bukan versi terbaru secara otomatis.

Sumber Kaggle pada notebook: [rasidmerdu/mbg-baseline-klasifikasi-kesegaran-buah-dan-sayu](https://www.kaggle.com/code/rasidmerdu/mbg-baseline-klasifikasi-kesegaran-buah-dan-sayu).

Jika arsip dipasang sebagai Input, `ARCHIVE_OVERRIDE` dapat diisi dengan jalur ZIP per versi. Jika arsip tidak tersedia, notebook menandai penggunaan metrik log sebagai fallback. Grafik yang memerlukan prediksi/probabilitas individual hanya dibuat ketika data tersebut terverifikasi.

## Menjalankan secara lokal

```bash
python -m pip install -r requirements.txt
jupyter lab
```

Buka notebook dan sesuaikan `ARCHIVE_OVERRIDE` bila memakai arsip lokal. Pengambilan arsip privat memerlukan autentikasi Kaggle yang sesuai.

## Hasil keluaran

Notebook membuat folder baru berawalan `MBG_Final_Evaluation_` untuk tabel, grafik, arsip sumber, audit provenance, dan paket ekspor. Periksa pesan pada sel ekspor untuk lokasi hasil aktual.

Dataset, kredensial, checkpoint model, dan arsip hasil berukuran besar tidak disertakan dalam repositori.
