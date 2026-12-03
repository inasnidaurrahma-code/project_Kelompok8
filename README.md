# Klasifikasi Status Batu Empedu Menggunakan Logistic Regression dan Random Forest

Repository ini berisi dokumentasi dan berkas proyek UAS mata kuliah **Pengantar Sains Data** oleh **Kelompok I – Statistika B 2026**. Proyek menerapkan alur kerja sains data untuk membangun dan membandingkan dua model klasifikasi biner dalam memprediksi status batu empedu (*gallstone status*) berdasarkan data demografi, komposisi tubuh, dan pemeriksaan laboratorium.

## Deskripsi Proyek

Batu empedu merupakan kondisi terbentuknya batu atau endapan padat di dalam kandung empedu. Proyek ini menggunakan pendekatan klasifikasi untuk mempelajari pola pada data klinis dan memprediksi apakah suatu observasi termasuk kategori memiliki atau tidak memiliki batu empedu.

Dataset yang digunakan adalah **Gallstone Dataset** dari [UCI Machine Learning Repository (Dataset ID 1150)](https://archive.ics.uci.edu/dataset/1150/gallstone1). Dataset terdiri atas **319 observasi**, **38 variabel prediktor**, dan **1 variabel target** (`Gallstone Status`).

Tujuan proyek adalah melakukan eksplorasi dan prapemrosesan data, membangun dua model klasifikasi, mengevaluasi hasil prediksi, serta membandingkan kinerja kedua algoritma. Algoritma yang digunakan adalah:

1. **Logistic Regression** : model klasifikasi yang memperkirakan probabilitas suatu observasi termasuk ke dalam kelas tertentu.
2. **Random Forest** : metode *ensemble learning* yang menggabungkan beberapa pohon keputusan untuk menghasilkan prediksi.

Hasil evaluasi pada data uji menunjukkan bahwa kedua model memperoleh *accuracy* sebesar **76,56%**. Logistic Regression menghasilkan *precision* 75,76%, *recall* 78,12%, dan *F1-score* 76,92%. Random Forest menghasilkan *precision* 77,42%, *recall* 75,00%, dan *F1-score* 76,19%. Logistic Regression dipilih sebagai model yang lebih sesuai pada proyek ini karena memiliki *recall* dan *F1-score* lebih tinggi serta selisih kinerja data latih–uji yang lebih kecil.

> **Catatan interpretasi:** Hasil model merupakan hasil klasifikasi berdasarkan dataset yang digunakan dan bukan merupakan pengganti pemeriksaan atau diagnosis medis.

## Anggota Kelompok

| No. | Nama | NIM |
|---:|---|---|
| 1 | Athar Fikri Kamaluddin | K1D025050 |
| 2 | Arrohmansyah Al Hakim | K1D025073 |
| 3 | Inas Nidaurrahma | K1D025080 |
| 4 | Rifqi Rifa Ghafiqi | K1D025083 |

## Dataset dan Definisi Target

- **Nama dataset:** Gallstone Dataset
- **Sumber:** [UCI Machine Learning Repository – Gallstone](https://archive.ics.uci.edu/dataset/1150/gallstone1)
- **Jumlah observasi:** 319
- **Jumlah fitur prediktor awal:** 38
- **Variabel target:** `Gallstone Status`
- **Format data:** CSV

Pengkodean target pada dataset sumber dan pada tahap pemodelan berbeda karena dilakukan pemetaan ulang agar kelas positif adalah individu yang memiliki batu empedu.

| Tahap | Kode 0 | Kode 1 |
|---|---|---|
| Dataset asli UCI | Ada batu empedu | Tidak ada batu empedu |
| Label untuk pemodelan | Tidak ada batu empedu (kelas negatif) | Ada batu empedu (kelas positif) |

Dengan demikian, metrik *precision*, *recall*, dan *F1-score* pada evaluasi model dihitung dengan **kelas positif = 1 (ada batu empedu)**.

## Tahapan Analisis

Proyek dilakukan melalui tahapan berikut:

1. **Pengumpulan data** — memperoleh Gallstone Dataset dari UCI Machine Learning Repository.
2. **Penelaahan data (*Data Understanding*)** — memeriksa lima observasi pertama, dimensi, tipe dan karakteristik variabel, statistik deskriptif, distribusi target, serta visualisasi eksplorasi.
3. **Validasi data (*Data Validation*)** — memeriksa *missing value*, duplikasi, tipe data, konsistensi kategori, dan nilai yang tidak wajar.
4. **Pembersihan data (*Data Cleaning*)** — menangani dua nilai anomali yang diidentifikasi pada `Obesity (%)` dan `High Density Lipoprotein (HDL)`, kemudian melakukan imputasi median berdasarkan data latih. Baris duplikat tidak ditemukan.
5. **Seleksi fitur (*Feature Selection*)** — mengeluarkan 12 fitur dan mempertahankan 26 fitur untuk pemodelan berdasarkan pertimbangan kelompok informasi dan redundansi fitur.
6. **Transformasi data** — menerapkan imputasi dan standardisasi fitur numerik dengan parameter yang dipelajari dari data latih.
7. **Pembagian data** — membagi data menjadi 80% data latih (255 observasi) dan 20% data uji (64 observasi), menggunakan `random_state=42` dan `stratify`.
8. **Penentuan label** — menetapkan kelas 1 sebagai kelas positif, yaitu ada batu empedu.
9. **Pemodelan dan evaluasi** — melatih Logistic Regression dan Random Forest, kemudian mengevaluasi keduanya menggunakan *accuracy*, *precision*, *recall*, *F1-score*, dan *confusion matrix* pada data latih dan data uji.

## Struktur Repository

```text
project_Kelompok8/
├── Dataset/          # Dataset Gallstone dalam format CSV
├── Laporan/          # Laporan akhir proyek dalam format PDF
├── Notebook/         # Notebook Python (.ipynb) untuk analisis dan pemodelan
├── Presentation/     # Slide presentasi proyek (PDF/PPTX)
└── README.md         # Dokumentasi proyek dan petunjuk penggunaan
```

## Persyaratan dan Library

Notebook dapat dijalankan menggunakan **Google Colab** atau lingkungan Python yang mendukung Jupyter Notebook.

Library utama yang digunakan:

- `pandas` — membaca dan mengolah data berbentuk tabel.
- `numpy` — operasi numerik.
- `matplotlib` — membuat visualisasi.
- `seaborn` — membuat visualisasi statistik.
- `scikit-learn` — pembagian data, imputasi, standardisasi, pemodelan, dan evaluasi klasifikasi.

Pada Google Colab, library tersebut umumnya sudah tersedia. Jika menjalankan notebook pada lingkungan Python lokal, instal library dengan perintah:

```bash
python -m pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

## Petunjuk Menjalankan Notebook

### Menggunakan Google Colab

1. Buka repository GitHub ini.
2. Masuk ke folder `Notebook/` dan pilih notebook proyek (`.ipynb`).
3. Buka notebook menggunakan Google Colab. Jika diperlukan, unduh notebook terlebih dahulu, lalu buka melalui menu **File → Upload notebook** di Google Colab.
4. Pastikan koneksi internet aktif karena notebook membaca dataset dari URL Raw GitHub.
5. Periksa sel **Import Dataset** pada bagian awal notebook. Pastikan URL CSV sesuai dengan lokasi file `dataset-gallstone.csv` di repository.
6. Jalankan seluruh sel secara berurutan menggunakan menu **Runtime → Run all**.
7. Periksa output setiap tahapan, mulai dari eksplorasi data hingga evaluasi kedua model.

### Menggunakan Jupyter Notebook secara Lokal

1. Pastikan Python dan Git telah terpasang.
2. Clone repository dan masuk ke folder proyek:

   ```bash
   git clone https://github.com/inasnidaurrahma-code/project_Kelompok8.git
   cd project_Kelompok8
   ```

3. Instal library yang dibutuhkan:

   ```bash
   python -m pip install pandas numpy matplotlib seaborn scikit-learn jupyter
   ```

4. Buka notebook di folder `Notebook/` menggunakan Jupyter Notebook atau JupyterLab.
5. Pastikan URL dataset pada sel **Import Dataset** sesuai dengan lokasi CSV di GitHub dan koneksi internet tersedia.
6. Jalankan seluruh sel secara berurutan dari bagian paling atas.

> **Catatan lokasi dataset:** Kode notebook saat ini membaca CSV melalui URL Raw GitHub. Jika file `dataset-gallstone.csv` disimpan di dalam folder `Dataset/`, URL pada sel **Import Dataset** harus menunjuk ke `Dataset/dataset-gallstone.csv`. Jika file disimpan di root repository, gunakan URL yang menunjuk langsung ke `dataset-gallstone.csv` di root. Pastikan URL tersebut sesuai dengan lokasi file sebenarnya agar proses pembacaan data berhasil.

## Hasil Evaluasi pada Data Uji

| Model | Accuracy | Precision | Recall | F1-Score |
|---|---:|---:|---:|---:|
| Logistic Regression | 76,56% | 75,76% | 78,12% | 76,92% |
| Random Forest | 76,56% | 77,42% | 75,00% | 76,19% |

Kedua model menghasilkan 49 prediksi benar dari 64 observasi data uji. Logistic Regression memiliki *recall* dan *F1-score* lebih tinggi, sedangkan Random Forest memiliki *precision* lebih tinggi. Random Forest juga menunjukkan indikasi *overfitting* karena memperoleh metrik 100% pada data latih, tetapi *accuracy* 76,56% pada data uji.

## Lisensi dan Sumber Data

Dataset diperoleh dari [UCI Machine Learning Repository – Gallstone Dataset](https://archive.ics.uci.edu/dataset/1150/gallstone1). Penggunaan dataset dan interpretasi hasil perlu mengikuti ketentuan lisensi serta informasi yang disertakan oleh sumber dataset.

---

**Mata Kuliah:** Pengantar Sains Data  
**Kelompok:** I  
**Program/Kelas:** Statistika B – 2026
