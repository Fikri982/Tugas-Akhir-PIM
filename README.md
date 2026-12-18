# Proposal Tugas Akhir — Clustered TSP Art

> **Konteks:** Proyek ini disusun untuk memenuhi **Tugas Akhir Mata Kuliah Penulisan Ilmiah Matematika** (S1 Matematika, ITS) dalam bentuk dokumen Proposal Tugas Akhir berbasis LaTeX.

**Judul:** Perbandingan *K-Means* dan *Fuzzy C-Means* dengan Jarak *Euclidean* dan *Manhattan* pada *Clustered TSP Art*  
**Title:** *Comparison of K-Means and Fuzzy C-Means with Euclidean and Manhattan Distances in Clustered TSP Art*

- **Penulis:** Muhammad Fikri Hidayat (5002241119)
- **Mata Kuliah:** Penulisan Ilmiah Matematika (Kelas A)
- **Program Studi:** S1 Matematika — Bidang Studi Ilmu Komputer
- **Institusi:** Fakultas Sains dan Analitika Data (FSAD), Institut Teknologi Sepuluh Nopember (ITS)

---

## Ringkasan Topik
Repositori ini digunakan untuk melacak progres penyusunan Proposal Tugas Akhir (tugas mata kuliah Penulisan Ilmiah Matematika) berbasis LaTeX mengenai studi komparatif matriks $2 \times 2$ antara algoritma klasterisasi ***K-Means*** dan ***Fuzzy C-Means*** (parameter pembobot $w = 2$ dengan *defuzzification* keanggotaan maksimum) menggunakan metrik jarak ***Euclidean*** ($\ell_2$) dan ***Manhattan*** ($\ell_1$) dalam alur *Clustered Traveling Salesman Problem* (CTSP) pada *TSP Art*.

Pengujian dilakukan pada data uji standar *Mona Lisa* (100.000 titik) dan *Van Gogh* (120.000 titik) dari repositori University of Waterloo dengan tahapan pembentukan tur yang seragam (metode *Elbow*, *Nearest Neighbor*, *2-opt*, dan *Kruskal*), serta dievaluasi berdasarkan **total panjang tur** (berbasis jarak *Euclidean*) dan **efisiensi waktu komputasi**.

---

## Progres Penyusunan
- [x] Konfigurasi template & metadata (`Proposal TA.tex`, `file/TA-data.tex`)
- [x] Daftar Pustaka — 11 referensi terverifikasi dengan DOI (`file/daftarPustaka.bib`)
- [x] Bab 1 — Pendahuluan (`Inti/bab 1.tex`)
- [x] Bab 2 — Tinjauan Pustaka (`Inti/bab 2.tex`)
- [x] Bab 3 — Metodologi & Jadwal Penelitian (`Inti/bab 3.tex`)
- [x] Abstrak & Kata Kunci Bahasa Indonesia (`Inti/abstrak.tex`)
- [x] *Abstract & Keywords* Bahasa Inggris (`Inti/abstrakeng.tex`)
- [x] Daftar Simbol (`Inti/daftar simbol.tex`)
- [x] Review & revisi menyeluruh kesesuaian teori, notasi, referensi, dan metodologi
- [x] Kompilasi final `Proposal TA.pdf`
- [x] Folder pegangan `docs/` (5 berkas panduan + indeks `docs/README.md`)
- [x] Slide Presentasi (`presentasi/PPT_Muhammad Fikri Hidayat.pptx` & `.pdf`)
- [x] Data uji University of Waterloo (`source/`)

---

## Dokumentasi Pegangan (`docs/`)
Folder `docs/` berisi ringkasan konsep, peta referensi, panduan eksperimen, persiapan sidang proposal, serta kerangka dan skrip presentasi:

- [`docs/README.md`](docs/README.md) — Ringkasan topik, indeks dokumen pegangan, dan pemetaan cepat rumusan masalah (RM 1 & RM 2).
- [`docs/01-konsep-dan-matematika.md`](docs/01-konsep-dan-matematika.md) — Alur *TSP Art* & CTSP, matriks eksperimen $2 \times 2$ (`S1`–`S4`), persamaan inti ($\ell_2$/$\ell_1$, *Elbow* + *Kneedle*, *K-Means*, *FCM*, *NN*, *2-opt*, *Kruskal*), dan tabel simbol.
- [`docs/02-peta-referensi.md`](docs/02-peta-referensi.md) — Peta 11 referensi terverifikasi (Hierarki A/B/C), peran spesifik di Bab I–III, dan rambu-rambu akurasi klaim.
- [`docs/03-panduan-eksperimen-dan-sidang.md`](docs/03-panduan-eksperimen-dan-sidang.md) — Spesifikasi data uji, parameter tetap, strategi komputasi, *checklist* evaluasi, jadwal 16 minggu, dan bank pertanyaan sidang.
- [`docs/04-kerangka-presentasi.md`](docs/04-kerangka-presentasi.md) — Peta alokasi 13 *slide* utama (11–12 menit) + 3 *Backup Slide* Q&A (Slide 14–16 / B1–B3), poin layar, saran visual/diagram, dan *speaker notes*.
- [`docs/05-panduan-presentasi-per-slide.md`](docs/05-panduan-presentasi-per-slide.md) — Panduan bicara lengkap (*speaking script* per *slide*) untuk seluruh 16 *slide* aktual di `PPT_Muhammad Fikri Hidayat.pptx`, tombol pintasan Q&A, dan mini glosarium lisan.

---

## Presentasi & Sumber Data Uji

### Presentasi (`presentasi/`)
Folder `presentasi/` memuat dek presentasi Proposal Tugas Akhir dalam format PowerPoint ([`PPT_Muhammad Fikri Hidayat.pptx`](presentasi/PPT_Muhammad%20Fikri%20Hidayat.pptx)) dan PDF ([`PPT_Muhammad Fikri Hidayat.pdf`](presentasi/PPT_Muhammad%20Fikri%20Hidayat.pdf)). Dek terdiri atas **13 *slide* utama** (durasi ~11–12 menit) ditambah **3 *Backup Slide* Q&A tersembunyi** (Slide 14–16 / B1–B3) untuk antisipasi pertanyaan teknis saat sesi tanya-jawab.

### Sumber Data Uji (`source/`)
Data uji koordinat 2D pada folder `source/` berasal dari repositori publik ***Art TSPs*** milik **University of Waterloo** ([https://www.math.uwaterloo.ca/tsp/data/art/](https://www.math.uwaterloo.ca/tsp/data/art/)):
- `mona-lisa100K.tsp` — Instans *Mona Lisa* dengan $100{.}000$ titik koordinat (format TSPLIB).
- `vangogh120K.tsp` — Instans *Van Gogh* dengan $120{.}000$ titik koordinat (format TSPLIB).
- `mona-lisa100K.gif` — Pratinjau visual hasil tur *TSP Art* *Mona Lisa* (referensi visualisasi).

---

## Struktur Repositori
```text
.
├── .gitignore                                # Pengecualian file sementara LaTeX, referensi/, dan materi/
├── README.md                                 # Ringkasan repositori dan panduan kompilasi
├── Proposal TA.tex                           # File utama dokumen LaTeX
├── Proposal TA.pdf                           # Hasil kompilasi final dokumen Proposal TA
├── docs/                                     # Dokumentasi pegangan konsep, referensi, eksperimen, sidang, & presentasi
│   ├── README.md
│   ├── 01-konsep-dan-matematika.md
│   ├── 02-peta-referensi.md
│   ├── 03-panduan-eksperimen-dan-sidang.md
│   ├── 04-kerangka-presentasi.md
│   └── 05-panduan-presentasi-per-slide.md
├── presentasi/                               # Dek slide presentasi Proposal TA (13 utama + 3 Backup Q&A)
│   ├── PPT_Muhammad Fikri Hidayat.pptx
│   └── PPT_Muhammad Fikri Hidayat.pdf
├── source/                                   # Data uji publik Art TSPs (University of Waterloo)
│   ├── mona-lisa100K.tsp
│   ├── vangogh120K.tsp
│   └── mona-lisa100K.gif
├── Inti/
│   ├── abstrak.tex                           # Abstrak dan kata kunci (Bahasa Indonesia)
│   ├── abstrakeng.tex                        # Abstract dan keywords (Bahasa Inggris)
│   ├── bab 1.tex                             # Bab 1: Pendahuluan
│   ├── bab 2.tex                             # Bab 2: Tinjauan Pustaka
│   ├── bab 3.tex                             # Bab 3: Metodologi & Jadwal Penelitian
│   ├── daftar simbol.tex                     # Daftar simbol matematika
│   └── lampiran.tex                          # Lampiran (jika ada)
├── file/
│   ├── TA-ITS.cls                            # Kelas dokumen Tugas Akhir ITS
│   ├── TA-data.tex                           # Metadata judul, penulis, dan pembimbing
│   ├── daftarPustaka.bib                     # Basis data referensi BibLaTeX/Biber
│   └── picins.sty                            # Paket pendukung layout gambar
└── foto/                                     # Aset logo ITS
```

> Catatan: Folder `referensi/` dan `materi/` tidak dilacak di Git (`.gitignore`) untuk menjaga ukuran repositori dan menghormati hak cipta publikasi.

---

## Cara Kompilasi
Pastikan distribusi TeX (TeX Live / MiKTeX) dan `biber` sudah terpasang, lalu jalankan:

```bash
latexmk -pdf "Proposal TA.tex"
```

Atau secara manual:

```bash
pdflatex "Proposal TA.tex"
biber "Proposal TA"
pdflatex "Proposal TA.tex"
pdflatex "Proposal TA.tex"
```
