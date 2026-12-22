# Metro-Interstate-Traffic-Volume

Proyek prediksi volume kendaraan pada jalan antarnegara bagian (*Metro Interstate*) menggunakan pendekatan *time-series forecasting*. Model memprediksi jumlah kendaraan untuk **1 jam berikutnya** berdasarkan volume kendaraan sebelumnya, waktu, kondisi cuaca, dan kalender. Proyek ini disusun sebagai bagian dari UAS Mata Kuliah Sistem Digital & Produk/Jasa (SDPM).

## Identitas

- **NIM:** 21S23027
- **Program Studi:** Manajemen Rekayasa, Institut Teknologi Del

## Ringkasan Dataset

- **Nama Dataset:** Metro Interstate Traffic Volume
- **Sumber:** UCI Machine Learning Repository
- **Tautan:** https://archive.ics.uci.edu/ml/machine-learning-databases/00492/Metro_Interstate_Traffic_Volume.csv.gz
- **Ukuran data awal:** 48.204 baris dan 9 kolom
- **Periode:** 2 Oktober 2012–30 September 2018
- **Target:** `traffic_volume` pada 1 jam berikutnya.
- **Karakteristik:** Data agregat volume kendaraan per jam dari satu lokasi di Minnesota, Amerika Serikat. Dataset juga memuat waktu, informasi hari libur, dan kondisi cuaca.

### Variabel Dataset

| Variabel | Keterangan |
|---|---|
| `holiday` | Informasi hari libur |
| `temp` | Suhu dalam Kelvin |
| `rain_1h` | Curah hujan dalam satu jam (mm) |
| `snow_1h` | Salju dalam satu jam (mm) |
| `clouds_all` | Persentase tutupan awan |
| `weather_main` | Kategori kondisi cuaca utama |
| `weather_description` | Deskripsi kondisi cuaca |
| `date_time` | Tanggal dan waktu pengamatan |
| `traffic_volume` | Volume kendaraan per jam |

## Metodologi

1. **Pemuatan Data:** Mengambil dataset terkompresi (`.csv.gz`) dari UCI Machine Learning Repository dan mengurutkannya berdasarkan `date_time`.
2. **Pemeriksaan Kualitas Data:** Memeriksa statistik deskriptif, nilai kosong, duplikasi, jam pengamatan ganda, celah waktu, serta nilai cuaca yang tidak valid.
3. **Pembersihan Data:**
   - Menghapus baris duplikat dan memastikan satu baris untuk setiap waktu pengamatan.
   - Mengubah nilai suhu `0 K` dan curah hujan di atas `500 mm` menjadi nilai kosong.
   - Menyusun indeks waktu per jam.
   - Mengisi nilai kosong pada `temp` dan `rain_1h` menggunakan nilai sebelumnya (*forward fill*).
   - Jam yang tidak memiliki pengamatan volume kendaraan tetap dibiarkan kosong dan tidak dibuat-buat.
4. **Exploratory Data Analysis (EDA):** Menganalisis distribusi volume kendaraan, rata-rata volume berdasarkan jam dan hari, perbandingan hari kerja dengan akhir pekan, serta korelasi fitur terhadap target.
5. **Feature Engineering:** Membentuk fitur waktu siklik (`hour_sin`, `hour_cos`, `dow_sin`, `dow_cos`), bulan, akhir pekan, hari libur, dan fitur riwayat volume (*lag* 1, 2, 3, dan 23 jam).
6. **Data Splitting:** Membagi data secara kronologis menjadi 70% data latih (*train*), 15% validasi (*validation*), dan 15% pengujian (*test*). Scaling dilakukan dengan data latih untuk menghindari *data leakage*.
7. **Pemodelan dan Eksperimen:**
   - Baseline Machine Learning: `LinearRegression` dan `RandomForestRegressor`.
   - Neural Network: MLP, LSTM, GRU, dan CNN 1D.
   - Eksperimen mencakup perubahan *learning rate*, fitur lag, kedalaman pohon, jumlah neuron, panjang sekuens, *dropout*, ukuran kernel, optimizer, dan ambang peringatan volume padat.
   - Komponen sederhana *forward propagation* dan pembaruan bobot juga dihitung secara manual menggunakan NumPy.
8. **Evaluasi Model:** Menggunakan MAE, RMSE, R², dan MAPE. Model dipilih berdasarkan MAE pada data validasi, kemudian dievaluasi pada data test. Hasil juga dibandingkan dengan baseline naif berupa volume pada jam yang sama di hari sebelumnya.
9. **Evaluasi Keputusan Operasional:** Menentukan ambang volume padat dari data latih dan mengevaluasi precision, recall, F1-score, serta confusion matrix untuk mendukung keputusan operasional lalu lintas.
10. **Keamanan dan Penyimpanan Artefak:** Melakukan validasi rentang input, menyusun *threat model*, serta menyimpan model, preprocessing, konfigurasi, dan ringkasan hasil eksperimen.

## Struktur Repositori

```text
├── 21S23027_Tesalonika_Saragih_UAS_SDPM.ipynb
├── README.md
└── requirements.txt
```

Notebook juga menghasilkan beberapa artefak ketika seluruh sel dijalankan, antara lain:
- File model deep learning berformat `.keras`.
- `preprocessing.joblib` untuk scaler dan model baseline.
- `dashboard_uas.xlsx` yang berisi hasil validasi, evaluasi test, eksperimen, keputusan operasional, dan *threat model*.
- `config.json` yang berisi metadata dataset.

## Cara Menjalankan

1. Unduh atau *clone* repositori ini.
2. Pastikan Python telah terpasang. Lingkungan Python 3.10 direkomendasikan untuk menyesuaikan versi pustaka pada `requirements.txt`.
3. Pasang seluruh pustaka yang dibutuhkan:

   ```bash
   pip install -r requirements.txt
   ```

4. Buka file `21S23027_Tesalonika_Saragih_UAS_SDPM.ipynb` melalui Google Colab atau Jupyter Notebook.
5. Jalankan seluruh sel secara berurutan (*Run All*).
6. Pastikan koneksi internet tersedia karena notebook mengambil dataset langsung dari UCI Machine Learning Repository.

## Keterbatasan

- Dataset hanya merepresentasikan satu lokasi pengamatan di Minnesota, Amerika Serikat, sehingga hasil belum tentu berlaku untuk lokasi lain.
- Periode data berakhir pada September 2018; pola lalu lintas saat ini mungkin sudah berubah.
- Terdapat celah waktu pada data. Jam tanpa pengamatan volume kendaraan tidak diisi dengan nilai perkiraan.
- Pengisian nilai cuaca menggunakan *forward fill* dapat mempertahankan nilai cuaca sebelumnya ketika pengamatan berikutnya tidak tersedia.
- Ambang kategori volume padat ditentukan berdasarkan kuartil data latih, sehingga definisi padat mengikuti karakteristik dataset.
- Prediksi model merupakan alat bantu perencanaan dan tidak menggantikan pemantauan kondisi jalan serta keputusan operator lalu lintas.

## Pengembangan Selanjutnya

- Menguji model menggunakan data lalu lintas terbaru dan dari beberapa lokasi.
- Membandingkan hasil dengan model peramalan deret waktu lainnya.
- Menambahkan fitur eksternal, seperti kecelakaan, pekerjaan jalan, dan kondisi khusus yang memengaruhi arus lalu lintas.
- Menguji kestabilan model pada periode waktu yang berbeda.
- Mengembangkan hasil prediksi menjadi dashboard pemantauan lalu lintas secara berkala.
