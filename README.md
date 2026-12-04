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
Repositori ini digunakan untuk melacak progres penyusunan Proposal Tugas Akhir (tugas mata kuliah Penulisan Ilmiah Matematika) berbasis LaTeX mengenai studi komparatif matriks $2 \times 2$ antara algoritma klasterisasi ***K-Means*** dan ***Fuzzy C-Means*** (parameter pembobot $w = 2$ dengan defuzzifikasi keanggotaan maksimum) menggunakan metrik jarak ***Euclidean*** ($L_2$) dan ***Manhattan*** ($L_1$) dalam alur *Clustered Traveling Salesman Problem* (CTSP) pada *TSP Art*.

Pengujian dilakukan pada instans standar *Mona Lisa* dan *Van Gogh* dari repositori University of Waterloo dengan tahapan pembentukan tur yang seragam (metode *Elbow*, *Nearest Neighbor*, *2-opt*, dan *Kruskal*), serta dievaluasi berdasarkan **panjang tur minimum** (berbasis jarak *Euclidean*) dan **efisiensi waktu komputasi**.

---

## Progres Penyusunan
- [x] Konfigurasi template & metadata (`Proposal TA.tex`, `file/TA-data.tex`)
- [x] Daftar Pustaka — 11 referensi terverifikasi dengan DOI (`file/daftarPustaka.bib`)
- [x] Bab 1 — Pendahuluan (`Inti/bab 1.tex`)
- [x] Bab 2 — Tinjauan Pustaka (`Inti/bab 2.tex`)
- [ ] Bab 3 — Metodologi & Jadwal Penelitian (`Inti/bab 3.tex`)
- [ ] Abstrak & Kata Kunci (`Inti/abstrak.tex`)
- [ ] Daftar Simbol (`Inti/daftar simbol.tex`)
- [ ] Aktivasi seluruh bab & kompilasi final `Proposal TA.pdf`

---

## Struktur Repositori
```text
.
├── Proposal TA.tex        # File utama dokumen LaTeX
├── Proposal TA.pdf        # Hasil kompilasi terbaru
├── Inti/
│   ├── abstrak.tex        # Abstrak dan kata kunci
│   ├── bab 1.tex          # Bab 1: Pendahuluan
│   ├── bab 2.tex          # Bab 2: Tinjauan Pustaka
│   ├── bab 3.tex          # Bab 3: Metodologi & Jadwal Penelitian
│   ├── daftar simbol.tex  # Daftar simbol matematika
│   └── lampiran.tex       # Lampiran (jika ada)
├── file/
│   ├── TA-ITS.cls         # Kelas dokumen Tugas Akhir ITS
│   ├── TA-data.tex        # Metadata judul, penulis, dan pembimbing
│   ├── daftarPustaka.bib  # Basis data referensi BibLaTeX/Biber
│   └── picins.sty         # Paket pendukung layout gambar
└── foto/                  # Aset logo ITS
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
