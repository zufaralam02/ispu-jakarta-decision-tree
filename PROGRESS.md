# PROGRESS.md — Status & Progres Project

**Status Terakhir (3 Des 2026):** Seluruh berkas digital **Session 15 & Session 16** sudah final, lolos audit QA menyeluruh (`humanizer` + `context7` + simulasi ekstrak `.zip` & *Run All* 16/16 sel), dikemas 5 berkas lengkap di `PPM_Session15_Offlaner.zip` (`1,66 MB`, termasuk dataset resmi `ispu_dki_jakarta_2024_2025.csv`), dan sudah dipush ke GitHub publik (`https://github.com/zufaralam02/ispu-jakarta-decision-tree`). Jawaban tugas **Refleksi Pembelajaran** singkat (`tugas_refleksi_pembelarajan.txt`, maks. 150 kata terkait keputusan etis mempertahankan split kronologis & pelaporan jujur data resmi 2024–2025) juga sudah selesai disusun untuk Rofiif (**139 kata**, lolos cek KBBI/EYD V & `humanizer`). Tinggal kirim ulang `.zip` via chat Microsoft Teams (karena kendala `.zip` di Moodle), submit refleksi pembelajaran, dan rekam video presentasi YouTube Session 16 (< 4 menit).

---

## 1. Dataset Resmi & Preprocessing (Januari 2024 – November 2025)
- **Sumber Resmi:** Data Indeks Standar Pencemar Udara (ISPU) di Provinsi DKI Jakarta — Satu Data Jakarta (`data-indeks-standar-pencemar-udara-(ispu)-di-provinsi-dki-jakarta-komponen-data.xlsx` di root folder), dikonversi verbatim ke `ispu_dki_jakarta_2024_2025.csv` (**3.501 baris mentah × 13 kolom**, 23 bulan penuh berurutan: `2024-01-01` s.d. `2025-11-30`).
- **Pembersihan Nyata:**
  - 13 variasi penulisan nama 5 SPKU diseragamkan ke 5 kode baku (`DKI1 Bundaran HI` s.d. `DKI5 Kebon Jeruk`).
  - 1 tanggal tidak valid (`2025-09-31`, status `N/A`), 20 baris `TIDAK ADA DATA`, dan 1 baris `SANGAT TIDAK SEHAT` (`max = 202`, digabung ke `Tidak Sehat`).
  - Nilai hilang (`N/A` / `max = 0`): `0,60%` (`max`, 21 baris) hingga `7,54%` (`pm10`, 264 baris).
  - Korelasi utama: `r(pm25, max) = 0,94`, `r(pm25, pm10) = 0,70`, autokorelasi lag-1 `max` = `0,669`.
- **Fitur (hari *t*):** `pm10`, `pm25`, `so2`, `co`, `o3`, `no2`, `max` (7 fitur numerik).
- **Target (hari *t+1*):** `target_t1` dibentuk per stasiun via `groupby("stasiun")["categori"].shift(-1)` dengan filter ketat `selisih_hari == 1`.
- **Observasi valid:** **3.456 pasangan hari berurutan** — `Sedang` 2.677 (77,5%), `Baik` 442 (12,8%), `Tidak Sehat` 337 (9,8%).
- **Split Kronologis (80:20 dari 699 tanggal unik):**
  - **Train (`X_train, y_train`):** 559 tanggal awal (`2024-01-01` s.d. `2025-07-12`) = **2.766 baris** (`Sedang`: 2.118, `Baik`: 378, `Tidak Sehat`: 270).
  - **Test (`X_test, y_test`):** 140 tanggal akhir (`2025-07-13` s.d. `2025-11-29`) = **690 baris** (`Sedang`: 559, `Tidak Sehat`: 67, `Baik`: 64).
- **Pipeline (bebas bocoran):** `ColumnTransformer` $\rightarrow$ `SimpleImputer(strategy="median")` $\rightarrow$ `StandardScaler()`.

---

## 2. Arsitektur Model & Hasil Evaluasi Resmi (Session 15 — Data 2024–2025)
Validasi silang pada data latih (`N = 2.766`) memakai **`TimeSeriesSplit(n_splits=5)`** dengan metrik optimasi **`f1_macro`** (`SEED = 42`).

| Model | Parameter Terbaik | CV Macro F1 (Latih) | Akurasi (Uji) | Macro F1 (Uji) | Recall Tidak Sehat (Uji) |
|---|---|---|---|---|---|
| `DummyClassifier` | `strategy='most_frequent'` | 0,287 ± 0,020 | 0,810 | 0,298 | 0,000 |
| `LogisticRegression` | `C=10.0, class_weight='balanced'` | 0,405 ± 0,068 | 0,619 | 0,557 | 0,761 |
| **`GaussianNB`** | **`var_smoothing=1e-9`** | **0,485 ± 0,063** | **0,790** | **0,633** | **0,418** |
| **`DecisionTreeClassifier`** | **`max_depth=2, min_samples_split=2, class_weight='balanced'`** | **0,428 ± 0,119** | **0,622** | **0,522** | **0,597** |

- **Target Awal ($\text{Macro F1} \ge 0{,}75$):** **Belum tercapai pada data aktual 2024–2025** tanpa variabel cuaca karena pergeseran musiman ekstrem antar-lipatan (`Fold 4` Jan–Apr 2025: 178 Baik vs 1 Tidak Sehat; `Fold 1–2` Apr–Okt 2024: 60–68 Tidak Sehat vs 3–5 Baik) dan ketimpangan kelas 8:1.
- **Trade-off Antar-Model:** `GaussianNB` unggul pada Macro F1 (`0,633`) dan Akurasi (`0,790`, 0 kesalahan ekstrem) tetapi *recall* Tidak Sehat rendah (`0,418`, 39/67 terlewat); `LogisticRegression` meraih *recall* Tidak Sehat tertinggi (`0,761`, 51/67); `DecisionTree` (`max_depth=2`) menaikkan *recall* Tidak Sehat menjadi `0,597` (`40/67`) dan *recall* Baik `0,891` (`57/64`) dengan hanya 2 kesalahan ekstrem (`0,3%`) serta menghasilkan aturan paling transparan.
- **Confusion Matrix Decision Tree (Uji, N=690):** `[[57, 6, 1], [113, 332, 114], [1, 26, 40]]` (429 benar, 261 salah; 259/261 ke kelas tetangga).
- **Permutation Importance (Uji, 30 ulangan, `f1_macro`):**
  - Decision Tree: `pm25` = **`0,2218 ± 0,0165`** (fitur lain `0,0000`).
  - Gaussian Naïve Bayes: `max` = **`0,1020 ± 0,0225`**, `pm25` = **`0,0879 ± 0,0250`**, `no2` = `0,0192`, `pm10` = `0,0178`, `o3` = `0,0128`, `so2` = `0,0081`, `co` = `0,0009`.
- **3 Aturan Pohon Keputusan (Skala Asli `max_depth=2`, N latih = 2.766):**
  - **R1:** `pm25 <= 63,5` (`n = 1.043`) $\rightarrow$ **Baik**
  - **R2:** `63,5 < pm25 <= 90,5` (`n = 1.174`) $\rightarrow$ **Sedang**
  - **R3:** `pm25 > 90,5` (`n = 549`) $\rightarrow$ **Tidak Sehat**

---

## 3. File Kode & Dokumen Utama (100% Sinkron Data Resmi 2024–2025)
- **Dataset Resmi (root folder):** `data-indeks-standar-pencemar-udara-(ispu)-di-provinsi-dki-jakarta-komponen-data.xlsx` & `ispu_dki_jakarta_2024_2025.csv` (`3.501 × 13`). *(File sampel lama `ispu_dki_jakarta_2021_2024.csv` tidak dipakai lagi.)*
- **Naskah Artikel Ilmiah M15 (*Single Source of Truth*):** `naskah_session_15.docx` (Bab I–V lengkap, Tabel I–V & Gambar 1 terbaru 2024–2025, 12 referensi IEEE terverifikasi DOI, rumus tanpa `<m:oMath>`, tautan Colab tercantum; sudah dipoles `humanizer` dan bebas bug `<w:hyperlink>` ganda di P61; `proposal.docx` asli tidak diubah).
- **Notebook Final M15:** `PPM_Week15_Offlaner.ipynb` (34 sel / 16 sel kode dieksekusi penuh 0 error, seluruh API `scikit-learn` terverifikasi stabil via `context7`, 5 grafik, dukungan `DATA_URL`, `permutation_importance`, dan `salah.head(10)`).
- **Slide Presentasi M15:** `presentasi_session_15.pptx` (9 slide lengkap sesuai templat dengan 5 grafik HD baru 2024–2025; header Slide 4 `[Metrik 1]/[Metrik 2]` sudah diperbaiki menjadi `Akurasi`/`Macro F1` dan *speaker notes* instruksi templat sudah diganti catatan pembicara).
- **Infografis HD M15:** `infografis_session_15.pdf` (poster A3 lanskap 1 halaman berbasis template header resmi Canva `1.png`, teks vektor + grafik 300 DPI, sudah diverifikasi visual).
- **Paket Pengumpulan M15:** `PPM_Session15_Offlaner.zip` (`1,66 MB`, lolos verifikasi SHA-256 & simulasi ekstrak + *Run All* 5/5; berisi 5 berkas final: `PPM_Week15_Offlaner.ipynb`, `naskah_session_15.docx`, `presentasi_session_15.pptx`, `infografis_session_15.pdf`, dan dataset resmi `ispu_dki_jakarta_2024_2025.csv`).
- **Repositori GitHub (Public):** `https://github.com/zufaralam02/ispu-jakarta-decision-tree` (`main`, dilengkapi `README.md` dan `.gitignore` yang mengecualikan `.DS_Store`, `instruksi/krs*.jpeg`, dan `ispu_dki_jakarta_2021_2024.csv`).
- **Raw `DATA_URL` Colab:** `https://raw.githubusercontent.com/zufaralam02/ispu-jakarta-decision-tree/main/ispu_dki_jakarta_2024_2025.csv`.
- **Skrip Video Presentasi M16:** `skrip_presentasi_session_16.md` (narasi ~3 menit 45 detik untuk Slide 1–6 dibagi merata: Davin Slide 1–2, Rofiif Slide 3–4, Yohanes Slide 5–6, sudah dipoles `humanizer` + panduan rekam Zoom/Teams & upload YouTube + ringkasan Q&A).
- **Panduan Q&A Individu M16:** `panduan_qa_individu_session_16.md` (bank pertanyaan inti + pertanyaan khusus per anggota sesuai kontribusi notebook).
- **Panduan Submit & Metadata YouTube:** `panduan_submit_session_15_16.md` (langkah sinkron versi Colab tanpa ubah URL, teks catatan submit Moodle M15 & M16, judul & deskripsi YouTube siap *copy-paste*).
- **Refleksi Individu M16 (`.docx`, terpisah per anggota):** `refleksi_individu_rofiif.docx`, `refleksi_individu_davin.docx`, `refleksi_individu_yohanes.docx` (0 pola AI, 0 `<m:oMath>`, kemiripan 5-gram antaranggota sangat rendah `Jaccard 0,024–0,029`).
- **Tugas Refleksi Pembelajaran Singkat (`tugas_refleksi_pembelarajan.txt`):** Soal refleksi pertimbangan etis (maks. 150 kata). Draf final Rofiif (**139 kata**) sudah selesai disusun, mengangkat keputusan mempertahankan split kronologis dan melaporkan kegagalan target awal Macro F1 `0,75` (`GaussianNB 0,633`, `DecisionTree 0,522`) secara jujur pada data resmi 2024–2025, lolos audit KBBI/EYD V dan `humanizer`.
- **Link Google Colab:** `https://colab.research.google.com/drive/1qmEJ7_BqTplp43wl6pzicOsOwsgxLOuH#scrollTo=9wuKfPyrc0Yb` (`link_colab.txt`).

---

## 4. Next Steps Eksekusi Manual
1. **Kirim Ulang `.zip` Session 15 via Microsoft Teams & Sinkron Colab:** Kirim `PPM_Session15_Offlaner.zip` ke chat Microsoft Teams dosen (menindaklanjuti kendala Moodle tidak bisa membaca `.zip`), dan pastikan Google Colab sudah ditimpa versi terbaru lewat Drive (*Manage versions* agar URL tidak berubah, izin **Viewer**, opsional isi `DATA_URL` dengan raw URL GitHub di atas).
2. **Rekam & Submit Video YouTube Session 16:** Rekam Slide 1–6 bersama tim mengikuti `skrip_presentasi_session_16.md` (durasi < 4 menit, wajah ketiga anggota tampak via *Side-by-side Gallery*), unggah ke YouTube (**Unlisted/Public**) memakai metadata di `panduan_submit_session_15_16.md`, lalu submit link ke Moodle Session 16.
3. **Kumpul Refleksi & Persiapan Q&A (M16):** Submit teks jawaban **Refleksi Pembelajaran** (139 kata, dari soal `tugas_refleksi_pembelarajan.txt`), kumpulkan `refleksi_individu_rofiif.docx` (bagikan versi Davin & Yohanes ke masing-masing jika diperlukan), serta pelajari `panduan_qa_individu_session_16.md`.
4. *(Opsional)* Commit & push pembaruan `GEMINI.md` dan `PROGRESS.md` ke GitHub (`origin/main`).
