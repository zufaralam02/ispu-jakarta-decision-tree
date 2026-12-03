# GEMINI.md — Konteks & Aturan Tetap Project

Dokumen ini berisi konteks inti dan aturan kerja yang wajib dipatuhi saat membantu project mata kuliah **Pengantar Pemelajaran Mesin (Semester 1261)**.

## 1. Identitas Project & Kelompok
- **Judul:** Prediksi Kategori Kualitas Udara Esok Hari dengan Decision Tree untuk Rekomendasi Aktivitas Luar Ruangan
- **Kelompok:** Offlaner (Kelas Karyawan)
- **Anggota:**
  - Davin Savero (`01085250016`)
  - Rofiif Zufar Allam (`01085240018`)
  - Yohanes Bandung Bondowoso (`01085250015`)
- **Link Google Colab:** `https://colab.research.google.com/drive/1qmEJ7_BqTplp43wl6pzicOsOwsgxLOuH#scrollTo=9wuKfPyrc0Yb` (tersimpan di `link_colab.txt`)
- **Repositori GitHub (Public):** `https://github.com/zufaralam02/ispu-jakarta-decision-tree` (`main`)
- **Raw Dataset URL (`DATA_URL` Colab):** `https://raw.githubusercontent.com/zufaralam02/ispu-jakarta-decision-tree/main/ispu_dki_jakarta_2024_2025.csv`

## 2. Aturan Wajib (User Preferences)
1. **Jangan edit atau hapus `proposal.docx`:** File tersebut adalah versi asli Session 12 hasil diskusi kelompok. Buat/update versi terpisah per session (`proposal_session_13.docx`, `proposal_session_14.docx`, dst.).
2. **Jangan gunakan frasa `"Proyek Akhir"`** pada judul maupun nama file baru (baik `.ipynb` maupun `.docx` baru).
3. **Hapus bagian `"Petunjuk penggunaan"` dan komentar `#`** di dalam sel kode Python pada file `.ipynb`.
4. **Anti-Turnitin & Anti-AI Detector:** Gunakan bahasa Indonesia akademik yang lugas dan natural, hindari kalimat instruksi bawaan templat dosen, serta hindari pola penulisan klise AI.
5. **Kejujuran & Validitas Data/Referensi:** Jangan mengarang angka atau referensi. Semua angka evaluasi di naskah harus sinkron 100% dengan output notebook, dan seluruh referensi/DOI harus valid.
6. **Kompatibilitas macOS/Multi-Viewer untuk `.docx`:** Hindari tag `<m:oMath>` karena tidak ter-render di macOS QuickLook/Preview/Pages; gunakan `<w:r><w:t>` dengan `subscript`/`superscript` standar.
7. **Dataset Resmi Aktif (Januari 2024 – November 2025):** Gunakan berkas resmi Satu Data Jakarta di root folder (`data-indeks-standar-pencemar-udara-(ispu)-di-provinsi-dki-jakarta-komponen-data.xlsx`) dan konversi CSV-nya (`ispu_dki_jakarta_2024_2025.csv`). Jangan pakai file sampel lama `ispu_dki_jakarta_2021_2024.csv`.
8. **Template Header Infografis & Paket `.zip`:** Infografis HD (`.pdf`) wajib memakai template header Canva pilihan 1 (`template/template header infografis/1.png`, A3 lanskap). Pastikan `naskah_session_15.docx` menjadi basis utama sebelum memperbarui berkas lain, dan baru buat `.zip` pengumpulan setelah seluruh berkas disetujui.
9. **Skill & MCP Aktif di Project Ini:** Gunakan skill global **`humanizer`** setiap kali menulis atau merevisi prose (naskah ilmiah, refleksi individu, skrip presentasi) agar tetap natural, serta gunakan MCP **`context7`** bila perlu mengecek dokumentasi library Python (`scikit-learn`, `pandas`, `matplotlib`, `python-docx`). Jangan aktifkan `caveman` untuk penulisan dokumen akademik, dan tidak perlu memakai MCP `playwright` di folder ini.

## 3. Peta File Utama
- `instruksi/` — Screenshot KRS, Panduan Final Project, dan detail Moodle Session 12–16.
- `template/` — Templat resmi dosen (`.docx`, `.ipynb`, `.pptx`) serta folder `template header infografis/` (pilihan aktif: `1.png`).
- `data-indeks-standar-pencemar-udara-(ispu)-di-provinsi-dki-jakarta-komponen-data.xlsx` & `ispu_dki_jakarta_2024_2025.csv` — Dataset resmi asli ISPU DKI Jakarta Januari 2024 – November 2025 dari Satu Data Jakarta di root folder (3.501 baris × 13 kolom, 5 SPKU).
- `proposal.docx` — Proposal asli Session 12 *(jangan diubah)*.
- `proposal_session_13.docx` — Naskah progres Session 13.
- `proposal_session_14.docx` — Draf artikel ilmiah Session 14.
- `naskah_session_15.docx` — Artikel ilmiah final Session 15 (Bab I–V, Tabel I–V, Gambar 1, 12 referensi IEEE terverifikasi DOI, data resmi 2024–2025).
- `PPM_Week13_Offlaner.ipynb` — Notebook Colab tahap M13.
- `PPM_Week14_Offlaner.ipynb` — Notebook Colab tahap M14.
- `PPM_Week15_Offlaner.ipynb` — Notebook Colab final M15 (eksekusi lengkap data resmi 2024–2025 + `permutation_importance` & `salah.head(10)`).
- `presentasi_session_15.pptx` — Slide presentasi final M15 (9 slide + 5 grafik HD + *speaker notes* bersih).
- `infografis_session_15.pdf` — Infografis HD final M15 (A3 lanskap, template header Canva `1.png`).
- `PPM_Session15_Offlaner.zip` — Paket final pengumpulan Session 15 (`1,66 MB`, lolos uji *end-to-end* 5/5; berisi `.ipynb`, `.docx`, `.pptx`, `.pdf`, dan dataset resmi `ispu_dki_jakarta_2024_2025.csv`, untuk Moodle / kirim ulang chat Microsoft Teams).
- `README.md` & `.gitignore` — Dokumentasi repositori GitHub publik & aturan pengecualian berkas sensitif/sampah (`.DS_Store`, `instruksi/krs*.jpeg`, `ispu_dki_jakarta_2021_2024.csv`).
- `skrip_presentasi_session_16.md` — Skrip video presentasi Session 16 (< 4 menit, Slide 1–6, 3 pembicara).
- `panduan_qa_individu_session_16.md` — Bank soal & jawaban Q&A individu Session 16.
- `panduan_submit_session_15_16.md` — Checklist sinkron Colab, catatan submit Moodle, dan metadata YouTube siap salin.
- `refleksi_individu_rofiif.docx`, `refleksi_individu_davin.docx`, `refleksi_individu_yohanes.docx` — Refleksi individu Minggu 16 per anggota.
- `tugas_refleksi_pembelarajan.txt` — Soal tugas Refleksi Pembelajaran singkat (maks. 150 kata, topik pertimbangan etis proyek; jawaban final Rofiif 139 kata sudah disusun & lolos audit `humanizer` + EYD V).
- `link_colab.txt` — Tautan Google Colab aktif kelompok.
- `PROGRESS.md` — Log progres terbaru, hasil metrik, dan *next steps*.
