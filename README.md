# Prediksi Kategori Kualitas Udara Esok Hari (ISPU DKI Jakarta 2024–2025)

Studi klasifikasi kualitas udara hari esok (*t+1*) di Provinsi DKI Jakarta menggunakan **Decision Tree (CART)** serta pembanding **DummyClassifier**, **Logistic Regression**, dan **Gaussian Naïve Bayes** untuk menyusun rekomendasi aktivitas luar ruangan.

Dikerjakan oleh **Kelompok Offlaner (Kelas Karyawan)** pada mata kuliah **Pengantar Pemelajaran Mesin (Semester 1261)**, Program Studi S1 Informatika, Universitas Pelita Harapan:
- Davin Savero (`01085250016`)
- Rofiif Zufar Allam (`01085240018`)
- Yohanes Bandung Bondowoso (`01085250015`)

Google Colab (Viewer): https://colab.research.google.com/drive/1qmEJ7_BqTplp43wl6pzicOsOwsgxLOuH#scrollTo=9wuKfPyrc0Yb

## Ringkasan Dataset

- **Sumber:** Dinas Lingkungan Hidup Provinsi DKI Jakarta melalui portal [Satu Data Jakarta](https://satudata.jakarta.go.id/open-data/detail/data-indeks-standar-pencemar-udara-ispu-di-provinsi-dki-jakarta) (Open Data)
- **Periode:** 1 Januari 2024 sampai 30 November 2025 (23 bulan penuh, 5 SPKU: DKI1 Bundaran HI sampai DKI5 Kebon Jeruk)
- **Ukuran:** 3.501 baris mentah × 13 kolom, menghasilkan **3.456 pasangan hari berurutan (*t* → *t+1*) valid** setelah penyeragaman 13 variasi nama stasiun, pembersihan tanggal tidak valid (`2025-09-31`), dan filter ketat `selisih_hari == 1`
- **Distribusi Target (`target_t1`):** Sedang `77,5%` (2.677), Baik `12,8%` (442), Tidak Sehat `9,8%` (337, termasuk 1 hari Sangat Tidak Sehat yang digabungkan)
- **Pembagian Kronologis (80:20):** 2.766 baris latih (`2024-01-01` s.d. `2025-07-12`) dan 690 baris uji (`2025-07-13` s.d. `2025-11-29`)

## Hasil Evaluasi pada Data Uji Kronologis (`N = 690`)

Penyetelan parameter memakai 5-fold `TimeSeriesSplit` dengan metrik `f1_macro` (`SEED = 42`) dan `Pipeline` (`SimpleImputer(strategy="median")` + `StandardScaler()`).

| Model | Parameter Terbaik | CV Macro F1 | Akurasi (Uji) | Macro F1 (Uji) | Recall Tidak Sehat (Uji) |
|---|---|---:|---:|---:|---:|
| `DummyClassifier` | `strategy='most_frequent'` | 0,287 ± 0,020 | 0,810 | 0,298 | 0,000 |
| `LogisticRegression` | `C=10.0, class_weight='balanced'` | 0,405 ± 0,068 | 0,619 | 0,557 | 0,761 |
| `GaussianNB` | `var_smoothing=1e-9` | 0,485 ± 0,063 | 0,790 | 0,633 | 0,418 |
| `DecisionTreeClassifier` | `max_depth=2, min_samples_split=2, class_weight='balanced'` | 0,428 ± 0,119 | 0,622 | 0,522 | 0,597 |

## Tiga Aturan Rekomendasi Aktivitas (Decision Tree, `max_depth = 2`)

| Aturan (`pm25` hari *t*) | Prediksi Besok (*t+1*) | Saran Aktivitas Luar Ruangan |
|---|---|---|
| `pm25 <= 63,5` | Baik | Aktivitas fisik dan olahraga luar ruangan dapat dilakukan secara normal. |
| `63,5 < pm25 <= 90,5` | Sedang | Warga umum beraktivitas normal; lansia, anak, dan penderita asma sebaiknya mengurangi intensitas berat. |
| `pm25 > 90,5` | Tidak Sehat | Tunda olahraga berat di ruang terbuka, pindahkan aktivitas ke dalam ruangan, dan gunakan masker N95/KN95 bila terpaksa keluar. |

Catatan: Rekomendasi ini merupakan prakiraan awal di sekitar lima SPKU DKI Jakarta dan bukan rujukan medis.

## Berkas Utama di Repositori

- `PPM_Week15_Offlaner.ipynb`: notebook final dengan seluruh output eksekusi lengkap, evaluasi `permutation_importance`, dan analisis kesalahan (`salah.head(10)`).
- `ispu_dki_jakarta_2024_2025.csv` & `data-indeks-standar-pencemar-udara-(ispu)-di-provinsi-dki-jakarta-komponen-data.xlsx`: dataset resmi ISPU DKI Jakarta 2024–2025.
- `naskah_session_15.docx`: artikel ilmiah final (Bab I–V, 5 tabel, 1 gambar, 12 referensi IEEE).
- `presentasi_session_15.pptx`: slide presentasi final (6 slide isi + 3 slide cadangan Q&A).
- `infografis_session_15.pdf`: infografis A3 lanskap.
- `PPM_Session15_Offlaner.zip`: paket arsip pengumpulan Session 15.
- `skrip_presentasi_session_16.md` & `panduan_qa_individu_session_16.md`: skrip presentasi (< 4 menit) dan bank Q&A individu.
- `refleksi_individu_*.docx`: refleksi individu masing-masing anggota.
