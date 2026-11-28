# Skrip Video Presentasi — Session 16 (Kelompok Offlaner)

**Judul:** Prediksi Kategori Kualitas Udara Esok Hari dengan Decision Tree untuk Rekomendasi Aktivitas Luar Ruangan  
**Tim:** Davin Savero (`01085250016`) • Rofiif Zufar Allam (`01085240018`) • Yohanes Bandung Bondowoso (`01085250015`)  
**Slide yang Dipresentasikan:** Slide 1 sampai Slide 6 dari `presentasi_session_15.pptx` *(Slide 7–9 khusus cadangan tanya jawab)*  
**Target Durasi:** **~3 menit 45 detik** *(ketentuan templat: maksimal 4 menit / 240 detik)*

---

## Ringkasan Pembagian Pembicara & Waktu

| Pembicara | Slide | Target Durasi | Porsi Pembahasan |
|---|---|---|---|
| **Davin Savero** | Slide 1 & Slide 2 | ~65 detik | Pembuka, latar belakang masalah, dataset resmi 2024–2025, dan temuan EDA |
| **Rofiif Zufar Allam** | Slide 3 & Slide 4 | ~95 detik | Pipeline prapemrosesan, 4 model pembanding, validasi `TimeSeriesSplit`, dan hasil evaluasi uji |
| **Yohanes Bandung Bondowoso** | Slide 5 & Slide 6 | ~65 detik | Pembahasan, analisis kesalahan, keterbatasan, implikasi etis, kesimpulan 3 aturan `PM2,5`, dan saran |
| **Total** | **6 Slide** | **~3 menit 45 detik** | **Aman di bawah batas 4 menit** |

---

## Naskah Narasi Per Slide

### Slide 1 — Judul & Masalah (~25 detik)
**Pembicara:** Davin Savero *(~55 kata)*

> Halo Bapak/Ibu dosen dan teman-teman, kami Kelompok Offlaner dari Kelas Karyawan: saya Davin Savero, bersama Rofiif Zufar Allam dan Yohanes Bandung Bondowoso. Kami membahas **Prediksi Kategori Kualitas Udara Esok Hari dengan Decision Tree untuk Rekomendasi Aktivitas Luar Ruangan**. Laporan ISPU selama ini hanya mencatat kondisi hari ini, padahal warga butuh perkiraan besok agar bisa merencanakan aktivitas luar ruangan dengan aman.

*(Pindah ke Slide 2)*

---

### Slide 2 — Data & Temuan EDA (~40 detik)
**Pembicara:** Davin Savero *(~85 kata)*

> Kami memakai data resmi ISPU DKI Jakarta periode Januari 2024 hingga November 2025 dari Satu Data Jakarta: **3.501 baris mentah** dan **7 fitur polutan** (`pm10`, `pm25`, `so2`, `co`, `o3`, `no2`, dan `max`). Setelah menyeragamkan 13 variasi nama lima SPKU, membersihkan tanggal tidak valid, dan memasangkan hari *t* ke *t+1* per stasiun, diperoleh **3.456 pasangan valid**. Terlihat ketimpangan kelas hampir 8 banding 1: **Sedang 77,5%**, **Baik 12,8%**, dan **Tidak Sehat 9,8%** setelah menggabung satu baris Sangat Tidak Sehat. Selanjutnya, metode akan dijelaskan oleh Rofiif.

*(Pindah ke Slide 3)*

---

### Slide 3 — Metode (~45 detik)
**Pembicara:** Rofiif Zufar Allam *(~95 kata)*

> Terima kasih Davin. Untuk mencegah kebocoran data temporal, kami membagi data secara **kronologis 80 banding 20**: **2.766 baris latih** hingga Juli 2025 dan **690 baris uji** hingga November 2025. Seluruh prapemrosesan, yaitu imputasi median untuk nilai hilang 0,6% sampai 7,5% dan `StandardScaler`, dijalankan di dalam `Pipeline`. Kami membandingkan `DummyClassifier`, `Logistic Regression`, dan `Gaussian Naïve Bayes` terhadap model utama **Decision Tree CART** dengan `class_weight="balanced"`, karena aturan "jika–maka" mudah dibaca warga. Penyetelan hiperparameter memakai **5-fold `TimeSeriesSplit`** dengan metrik utama **Macro F1** agar kelas minoritas tidak tertutupi mayoritas Sedang.

*(Pindah ke Slide 4)*

---

### Slide 4 — Hasil Evaluasi (~50 detik)
**Pembicara:** Rofiif Zufar Allam *(~105 kata)*

> Pada data uji 690 hari, `DummyClassifier` memang meraih akurasi **0,810**, tetapi **Macro F1-nya hanya 0,298** dengan *recall* Tidak Sehat **0,000**. Ketiga model lain jauh melampaui *baseline* ini. **`Gaussian Naïve Bayes`** mencatat **Macro F1 tertinggi 0,633** dan akurasi **0,790**, namun *recall* Tidak Sehat-nya rendah di **0,418** (39 dari 67 hari Tidak Sehat terlewat). **`Logistic Regression`** meraih *recall* Tidak Sehat tertinggi **0,761** dengan Macro F1 **0,557**. Sementara **`Decision Tree` kedalaman 2** mencapai Macro F1 **0,522**, akurasi **0,622**, *recall* Baik **0,891**, dan menaikkan *recall* Tidak Sehat ke **0,597** dengan aturan paling transparan. Pembahasan akan dilanjutkan Yohanes.

*(Pindah ke Slide 5)*

---

### Slide 5 — Pembahasan, Keterbatasan & Etika (~40 detik)
**Pembicara:** Yohanes Bandung Bondowoso *(~85 kata)*

> Terima kasih Rofiif. Target awal Macro F1 **0,75** memang belum tercapai tanpa data cuaca, karena pergeseran musim hujan dan kemarau antar-lipatan validasi cukup tajam, meski autokorelasi `max` lag-1 mencapai **0,669**. Namun pada analisis kesalahan Decision Tree, dari **261 prediksi salah**, **259 bergeser ke kelas tetangga** dan hanya **2 kasus (0,3%)** yang meleset ekstrem. Keterbatasan kami belum menyertakan data cuaca BMKG, fitur lag *t−1/t−2*, atau indikator bulan. Secara etis, *false negative* berisiko bagi lansia, anak, dan penderita asma, sehingga aplikasi wajib menampilkan nilai `PM2,5` pemicu dan penafian non-medis.

*(Pindah ke Slide 6)*

---

### Slide 6 — Kesimpulan & Saran (~25 detik)
**Pembicara:** Yohanes Bandung Bondowoso *(~55 kata)*

> Kesimpulannya, terdapat *trade-off* jelas: `Gaussian Naïve Bayes` unggul pada Macro F1, sedangkan **`Decision Tree`** menawarkan keseimbangan kepekaan dan tiga aturan praktis berbasis **`PM2,5`** hari ini: **≤ 63,5** diprediksi **Baik** untuk aktivitas bebas, **63,5 hingga 90,5** **Sedang** bagi kelompok sensitif agar mengurangi intensitas, dan **> 90,5** **Tidak Sehat** untuk beraktivitas di dalam ruang serta memakai masker N95. Ke depan, integrasi data cuaca BMKG, fitur lag, dan *threshold tuning* sangat disarankan. Sekian dari Kelompok Offlaner, terima kasih.

---

## Checklist Teknis Rekam & Upload YouTube (Session 16)

1. **Tampilan wajah wajib 3 orang:**
   - Paling mudah pakai **Zoom** atau **Microsoft Teams**: satu orang *share screen* `presentasi_session_15.pptx` (mode *Slide Show*, Slide 1–6 saja), aktifkan kamera ketiga anggota, lalu atur layout rekaman ke **Side-by-side: Gallery** agar ketiga wajah selalu tampak di samping slide sepanjang video.
   - Pastikan posisi kamera sejajar mata, pencahayaan cukup, dan suara jernih (tes rekam 15 detik dulu).
2. **Kontrol durasi ketat (< 4 menit):**
   - Latihan 1 kali pakai *stopwatch* sebelum rekam final. Targetkan selesai di **3:35 – 3:55** supaya tidak melewati batas 4 menit.
   - Jangan buka Slide 7–9 saat merekam video (Slide 7–9 khusus cadangan kalau ada sesi Q&A langsung).
3. **Upload YouTube:**
   - Judul video contoh: `Presentasi PPM Kelompok Offlaner - Prediksi Kualitas Udara DKI Jakarta dengan Decision Tree`
   - Visibilitas: **Unlisted (Tidak Publik)** atau **Public (Publik)**, jangan **Private**, agar dosen bisa langsung membuka tautan tanpa permintaan akses.
   - Tes buka tautan YouTube di jendela *Incognito* sebelum disubmit ke Moodle Session 16.

---

## Ringkasan Cepat Q&A Individu (Jika Ada Sesi Tanya Jawab)

- **Kenapa Macro F1 belum mencapai target awal 0,75?**  
  Karena dataset resmi 2024–2025 murni berisi polutan harian tanpa variabel meteorologi (hujan, kecepatan angin, kelembapan), sementara pola musiman bergeser drastis antar-lipatan `TimeSeriesSplit` (misalnya Fold 4 musim hujan punya 178 hari Baik dan hanya 1 Tidak Sehat, sedangkan Fold 1–2 musim kemarau punya 60–68 hari Tidak Sehat).
- **Kenapa tetap menonjolkan Decision Tree padahal Gaussian NB Macro F1-nya lebih tinggi (0,633 vs 0,522)?**  
  Karena pada aplikasi rekomendasi kesehatan, melewatkan hari Tidak Sehat (*false negative*) lebih berisiko daripada peringatan terlalu hati-hati. Gaussian NB melewatkan 39/67 hari Tidak Sehat (*recall* 0,418), sedangkan Decision Tree menurunkan miss menjadi 27/67 (*recall* 0,597) sekaligus menghasilkan 3 ambang `PM2,5` yang transparan dan mudah dipahami masyarakat.
- **Kenapa cuma `pm25` yang muncul di pohon keputusan?**  
  Saat `max_depth=2` dipilih oleh `GridSearchCV` (untuk mencegah *overfitting* musiman), `pm25` berkorelasi `r = 0,94` dengan indeks `max` harian sehingga jadi pemisah paling informatif. Ini terkonfirmasi oleh `permutation_importance`: di Decision Tree, mengacak `pm25` menurunkan Macro F1 sebesar `0,2218 ± 0,0165`.
- **Bagaimana memastikan tidak ada kebocoran data (*data leakage*)?**  
  Tiga lapis: (1) target `target_t1` dibentuk per stasiun dengan `shift(-1)` dan syarat ketat `selisih_hari == 1`; (2) split kronologis 80:20 berdasarkan tanggal unik (`2024-01-01` s.d. `2025-07-12` untuk latih, `2025-07-13` s.d. `2025-11-29` untuk uji); (3) imputasi median dan `StandardScaler` dimasukkan ke dalam `Pipeline` sehingga hanya di-*fit* pada data latih/lipatan latih.
