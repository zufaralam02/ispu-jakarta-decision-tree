# Panduan Q&A Individu — Session 16 (Kelompok Offlaner)

Catatan: Komponen individu (tanya jawab + refleksi) menyumbang **10% nilai akhir** mata kuliah. Setiap jawaban di bawah disusun padat (2–4 kalimat) dan 100% sinkron dengan `naskah_session_15.docx` serta `PPM_Week15_Offlaner.ipynb`.

---

## A. Pertanyaan Inti (Wajib Dikuasai Ketiga Anggota)

1. **Mengapa akurasi `DummyClassifier` bisa `0,810` (lebih tinggi dari Decision Tree `0,622`), padahal tetap dianggap gagal?**  
   Karena 77,5% dataset (dan 559/690 hari uji) berkategori `Sedang`, sehingga menebak `Sedang` terus-menerus otomatis memberi akurasi 81%. Namun *recall* kelas `Tidak Sehat` dan `Baik` keduanya `0,000` dengan **Macro F1 hanya `0,298`**, sehingga tidak berguna sama sekali untuk peringatan dini kesehatan.

2. **Mengapa target awal `Macro F1 >= 0,75` tidak tercapai?**  
   Dataset resmi Satu Data Jakarta 2024–2025 hanya memuat 7 polutan harian tanpa data meteorologi (curah hujan, kecepatan angin, kelembapan). Sementara itu terjadi pergeseran musim hujan–kemarau ekstrem antar-lipatan `TimeSeriesSplit` (Fold 4 memiliki 178 hari `Baik` dan hanya 1 `Tidak Sehat`, sedangkan Fold 1–2 memiliki 60–68 `Tidak Sehat` dan hanya 3–5 `Baik`).

3. **Kenapa masih menonjolkan Decision Tree (`Macro F1 = 0,522`) padahal `Gaussian Naïve Bayes` lebih tinggi (`Macro F1 = 0,633`)?**  
   Ada *trade-off* jelas: `GaussianNB` memang unggul di Macro F1 dan akurasi (`0,790`), tetapi *recall* kelas `Tidak Sehat`-nya rendah (`0,418`, melewatkan 39 dari 67 hari berbahaya). `Decision Tree (max_depth=2)` menaikkan *recall* `Tidak Sehat` menjadi `0,597` (hanya melewatkan 27 hari), meraih *recall* `Baik` `0,891`, dan menghasilkan 3 aturan tunggal `PM2,5` yang langsung bisa dibaca masyarakat.

4. **Bagaimana 3 aturan rekomendasi aktivitas luar ruangan yang dihasilkan model?**  
   Berdasarkan `pm25` hari ini pada skala asli (`max_depth=2`):
   - `pm25 <= 63,5` → prediksi besok **Baik** (aktivitas luar ruangan bebas).
   - `63,5 < pm25 <= 90,5` → prediksi besok **Sedang** (kelompok sensitif kurangi intensitas durasi berat).
   - `pm25 > 90,5` → prediksi besok **Tidak Sehat** (pindah aktivitas ke dalam ruangan, gunakan masker N95 bila terpaksa keluar).

---

## B. Pertanyaan Khusus per Anggota (Sesuai Kontribusi di Notebook)

### 1. Davin Savero (Data, Pembanding Dasar, Log Perbaikan)
- **Dari mana sumber datanya dan seberapa bersih data mentahnya?**  
  Berkas resmi Excel Satu Data Jakarta (DLH DKI Jakarta, Open Data) periode 1 Januari 2024 sampai 30 November 2025: **3.501 baris mentah × 13 kolom** di 5 SPKU (`DKI1 Bundaran HI` s.d. `DKI5 Kebon Jeruk`). Data mentah tidak bersih: ada 13 variasi nama stasiun, 1 tanggal tidak valid (`2025-09-31`), 20 baris `TIDAK ADA DATA`, 1 baris `SANGAT TIDAK SEHAT` (`max = 202`, digabung ke `Tidak Sehat`), dan nilai hilang `0,60%` (`max`) hingga `7,54%` (`pm10`).
- **Mengapa menambahkan `DATA_URL` di notebook Minggu 15?**  
  Supaya penguji di Google Colab bisa menjalankan notebook secara reproduksibel cukup dengan mengisi tautan raw CSV publik atau mengunggah berkas CSV/XLSX lokal tanpa mengubah kode di bawahnya.
- **Mengapa pakai 4 model pembanding, termasuk `LogisticRegression` dan `GaussianNB`?**  
  `DummyClassifier` menjadi batas bawah (tebak mayoritas), `LogisticRegression` (`C=10, class_weight='balanced'`) menguji pemisah linier dengan pembobotan kelas (*recall* Tidak Sehat tertinggi `0,761`), dan `GaussianNB` (`var_smoothing=1e-9`) menguji pendekatan probabilistik yang ternyata memberi Macro F1 tertinggi `0,633`.

### 2. Rofiif Zufar Allam (Target `t+1`, Anti-Leakage, Pipeline, GridSearchCV, Permutation Importance)
- **Bagaimana cara membentuk target besok (`target_t1`) tanpa bocor antar-stasiun atau melompati hari bolong?**  
  Data diurutkan per `stasiun` dan `tanggal`, lalu dipakai `groupby("stasiun")["categori"].shift(-1)` disertai filter ketat `selisih_hari == 1`. Dari 3.501 baris mentah, terbentuk tepat **3.456 pasangan hari berurutan yang valid**.
- **Kenapa pakai split kronologis 80:20 dan `TimeSeriesSplit(n_splits=5)`, bukan `train_test_split` acak dan `StratifiedKFold`?**  
  Karena data kualitas udara punya autokorelasi temporal kuat (autokorelasi lag-1 `max` = `0,669`). Split acak akan membuat data hari *t+1* masuk latih sementara hari *t* masuk uji (*temporal leakage*), sehingga metrik menjadi artifisial terlalu tinggi. Split kronologis memisahkan 559 tanggal awal (`2.766` baris latih) dari 140 tanggal akhir (`690` baris uji).
- **Kenapa `SimpleImputer` dan `StandardScaler` wajib di dalam `Pipeline`?**  
  Agar median imputasi dan mean/standar deviasi skala selalu di-*fit* hanya pada data latih (atau lipatan latih saat CV), tidak pernah mengintip distribusi data uji.
- **Apa hasil `permutation_importance` pada data uji (30 ulangan)?**  
  Pada Decision Tree, `pm25` menyumbang penurunan Macro F1 sebesar **`0,2218 ± 0,0165`** (fitur lain `0,0000` karena pohon kedalaman 2 hanya memakai `pm25`). Pada `GaussianNB`, fitur terpenting adalah `max` (`0,1020 ± 0,0225`) dan `pm25` (`0,0879 ± 0,0250`), disusul `no2` (`0,0192`) dan `pm10` (`0,0178`). Ini konsisten dengan korelasi kuat `r(pm25, max) = 0,94`.

### 3. Yohanes Bandung Bondowoso (EDA, Aturan Pohon, Analisis Kesalahan, Etika, Infografis)
- **Bagaimana pola kesalahan Decision Tree di data uji (`N = 690`)?**  
  Model benar di **429 hari (62,2%)** dan salah di **261 hari (37,8%)**. Namun **259 dari 261 kesalahan** bergeser ke kelas tetangga (`114` Sedang→Tidak Sehat, `113` Sedang→Baik, `26` Tidak Sehat→Sedang, `6` Baik→Sedang). Hanya **2 kasus (0,3%)** yang meleset ekstrem (`1` Baik→Tidak Sehat dan `1` Tidak Sehat→Baik).
- **Kenapa `max_depth=2` yang terpilih, bukan kedalaman 4, 5, atau 6?**  
  Karena pada `TimeSeriesSplit` 5 lipatan, pohon yang lebih dalam cenderung menghafal pola musim di lipatan latih (*overfitting* musiman) sehingga rata-rata CV Macro F1-nya turun. `max_depth=2` memberi generalisasi CV terbaik (`0,428 ± 0,119`) sekaligus hanya menghasilkan 3 aturan ringkas.
- **Apa risiko etis paling penting dan bagaimana mitigasinya?**  
  Risiko utamanya adalah *false negative* pada hari Tidak Sehat (27 kasus di Decision Tree, 39 kasus di GaussianNB) yang dapat membahayakan kelompok rentan (lansia, anak, penderita asma/ISPA). Mitigasinya: menampilkan angka `PM2,5` aktual di samping label kategori, menyertakan penafian non-medis yang jelas, dan merekomendasikan integrasi data cuaca BMKG serta *threshold tuning* pada pengembangan lanjutan.

---

## C. Slide Cadangan yang Siap Dibuka Saat Tanya Jawab
- **Slide 7 (`presentasi_session_15.pptx`):** Tabel CV 5-fold `TimeSeriesSplit` & rincian 3 aturan skala asli `PM2,5`.
- **Slide 8:** Detail pembersihan 13 variasi SPKU, filter `selisih_hari == 1`, dan anti-leakage `Pipeline`.
- **Slide 9:** Grafik `permutation_importance` dan pergeseran musiman antar-fold (`Fold 4` vs `Fold 1–2`).
