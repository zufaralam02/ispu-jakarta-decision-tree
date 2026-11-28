# Panduan Praktis Submit — Session 15 & Session 16 (Kelompok Offlaner)

Dokumen ini berisi langkah singkat dan teks siap *copy-paste* untuk menyelesaikan pengumpulan Moodle Session 15, sinkronisasi Google Colab, dan unggah video YouTube Session 16.

---

## 1. Checklist Sinkronisasi Google Colab (Lakukan Sebelum Submit Session 15)

Link Colab aktif kelompok (sudah tercantum di `naskah_session_15.docx`):  
`https://colab.research.google.com/drive/1qmEJ7_BqTplp43wl6pzicOsOwsgxLOuH#scrollTo=9wuKfPyrc0Yb`

1. Buka link Colab di atas.
2. Pilih **File → Upload notebook** (atau salin seluruh sel dari `PPM_Week15_Offlaner.ipynb` terbaru agar URL link tetap sama persis dengan yang tertulis di naskah!).
   > **Penting:** Jika pakai *Upload notebook*, Google Drive akan membuat file baru dengan URL berbeda. Supaya URL di `naskah_session_15.docx` tetap sama persis, cukup buka file Colab lama di Drive → **Manage versions / Upload new version** di Google Drive (klik kanan file `.ipynb` di Google Drive → **File information → Manage versions → Upload new version** → pilih `PPM_Week15_Offlaner.ipynb`). URL tidak akan berubah!
3. Pastikan izin berbagi Google Colab adalah **Anyone with the link → Viewer**.
4. *(Opsional agar dosen bisa Run All sekali klik tanpa upload manual)*:
   - Unggah `ispu_dki_jakarta_2024_2025.csv` ke Google Drive (set **Anyone with the link → Viewer**), ambil `FILE_ID`-nya, lalu isi di sel 5 Colab:
     ```python
     DATA_URL = "https://drive.google.com/uc?export=download&id=GANTI_FILE_ID_DI_SINI"
     ```
   - Atau cukup unggah `ispu_dki_jakarta_2024_2025.csv` di panel Files Colab saat perlu eksekusi ulang (seluruh 34 sel di `PPM_Week15_Offlaner.ipynb` sudah berisi output lengkap).

---

## 2. Pengumpulan Moodle — Session 15

- **File yang diunggah:** `PPM_Session15_Offlaner.zip` (`~1,7 MB`)
- **Isi file `.zip` (5 berkas final):**
  1. `PPM_Week15_Offlaner.ipynb`
  2. `naskah_session_15.docx`
  3. `presentasi_session_15.pptx`
  4. `infografis_session_15.pdf` *(opsional, disertakan dalam format HD A3 lanskap)*
  5. `ispu_dki_jakarta_2024_2025.csv` *(dataset resmi Satu Data Jakarta Jan 2024 – Nov 2025, 3.501 × 13)*

### Teks Catatan Submit Moodle Session 15 (Siap Copy-Paste)
```text
Kelompok Offlaner (Kelas Karyawan)
Anggota:
- Davin Savero (01085250016)
- Rofiif Zufar Allam (01085240018)
- Yohanes Bandung Bondowoso (01085250015)

Judul: Prediksi Kategori Kualitas Udara Esok Hari dengan Decision Tree untuk Rekomendasi Aktivitas Luar Ruangan

Isi berkas PPM_Session15_Offlaner.zip:
1. PPM_Week15_Offlaner.ipynb (Notebook final dieksekusi penuh dengan data resmi Satu Data Jakarta Jan 2024 - Nov 2025)
2. naskah_session_15.docx (Artikel ilmiah final)
3. presentasi_session_15.pptx (Slide presentasi final)
4. infografis_session_15.pdf (Infografis HD A3 lanskap menggunakan template header resmi pilihan 1)
5. ispu_dki_jakarta_2024_2025.csv (Dataset resmi ISPU DKI Jakarta Jan 2024 - Nov 2025, 3.501 baris x 13 kolom)

Tautan Google Colab (Viewer):
https://colab.research.google.com/drive/1qmEJ7_BqTplp43wl6pzicOsOwsgxLOuH#scrollTo=9wuKfPyrc0Yb
```

---

## 3. Pengumpulan Moodle — Session 16 (Video Presentasi YouTube)

### Pengaturan Rekam & Upload YouTube
- **Slide yang ditampilkan:** Slide 1 sampai Slide 6 dari `presentasi_session_15.pptx` *(Slide 7–9 tidak ditampilkan di video)*.
- **Skrip narasi:** `skrip_presentasi_session_16.md` (~3 menit 45 detik, batas ketentuan maksimal 4 menit).
- **Wajah wajib terlihat:** Rekam via Zoom/Teams mode **Side-by-side: Gallery** sehingga wajah Davin, Rofiif, dan Yohanes selalu terlihat bersamaan di samping slide.
- **Visibilitas YouTube:** **Unlisted (Tidak Publik)** atau **Public (Publik)** — jangan *Private*. Tes buka link di tab *Incognito* sebelum submit.

### Judul YouTube (Siap Copy-Paste)
```text
Presentasi Pengantar Pemelajaran Mesin | Kelompok Offlaner - Prediksi Kualitas Udara Esok Hari DKI Jakarta (Decision Tree)
```

### Deskripsi YouTube (Siap Copy-Paste)
```text
Video presentasi mata kuliah Pengantar Pemelajaran Mesin (Semester 1261) — Kelompok Offlaner (Kelas Karyawan).

Judul:
Prediksi Kategori Kualitas Udara Esok Hari dengan Decision Tree untuk Rekomendasi Aktivitas Luar Ruangan

Anggota Kelompok Offlaner:
- Davin Savero (01085250016)
- Rofiif Zufar Allam (01085240018)
- Yohanes Bandung Bondowoso (01085250015)

Pembagian Presentasi:
00:00 Pembukaan & Latar Belakang Masalah (Davin Savero)
00:25 Data Resmi ISPU DKI Jakarta 2024-2025 & EDA (Davin Savero)
01:05 Metode, Pipeline Anti-Leakage & TimeSeriesSplit (Rofiif Zufar Allam)
01:50 Hasil Evaluasi 4 Model pada Data Uji (Rofiif Zufar Allam)
02:40 Pembahasan, Analisis Kesalahan & Implikasi Etis (Yohanes Bandung Bondowoso)
03:20 Kesimpulan 3 Aturan PM2,5 & Saran (Yohanes Bandung Bondowoso)

Sumber Data:
Data Indeks Standar Pencemar Udara (ISPU) Provinsi DKI Jakarta (Januari 2024 - November 2025), Dinas Lingkungan Hidup Provinsi DKI Jakarta melalui portal Satu Data Jakarta.

Notebook Google Colab:
https://colab.research.google.com/drive/1qmEJ7_BqTplp43wl6pzicOsOwsgxLOuH#scrollTo=9wuKfPyrc0Yb
```

### Teks Submit Moodle Session 16 (Siap Copy-Paste)
```text
Kelompok Offlaner (Kelas Karyawan)
Anggota: Davin Savero (01085250016), Rofiif Zufar Allam (01085240018), Yohanes Bandung Bondowoso (01085250015)

Tautan Video Presentasi YouTube:
[TEMPEL LINK YOUTUBE DI SINI]
```

---

## 4. Pengumpulan Refleksi Individu (Jika Ada Slot Moodle Minggu 16)

Masing-masing anggota sudah memiliki berkas refleksi terpisah dengan isi dan gaya bahasa berbeda sesuai kontribusi masing-masing:
- **Rofiif Zufar Allam:** `refleksi_individu_rofiif.docx`
- **Davin Savero:** `refleksi_individu_davin.docx`
- **Yohanes Bandung Bondowoso:** `refleksi_individu_yohanes.docx`
