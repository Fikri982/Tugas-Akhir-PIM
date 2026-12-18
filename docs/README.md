# Pegangan Proposal Tugas Akhir — Clustered TSP Art

> **Judul Proposal:** Perbandingan *K-Means* dan *Fuzzy C-Means* dengan Jarak *Euclidean* dan *Manhattan* pada *Clustered TSP Art*

## Ringkasan Topik TA

*Traveling Salesman Problem Art* (*TSP Art*) merekonstruksi citra menjadi gambar garis tunggal kontinu (*single-line drawing*) dengan mencari tur terpendek yang menghubungkan ratusan ribu titik koordinat dua dimensi. Karena penyelesaian eksak pada skala tersebut memicu ledakan kombinatorik, digunakan pendekatan dekomposisi *Clustered Traveling Salesman Problem* (CTSP) yang memecah titik ke dalam klaster, membentuk serta mengoptimalkan subrute lokal (*Nearest Neighbor* dan *2-opt*), lalu menyambungkannya tanpa subsiklus (*Kruskal*). Penelitian ini mengisi celah studi terdahulu—yang umumnya baru menguji konfigurasi tunggal *K-Means* dengan jarak *Euclidean*—melalui desain eksperimen matriks $2 \times 2$ (`S1`–`S4`) yang membandingkan *K-Means* vs. *Fuzzy C-Means* ($w=2$ dengan *hardening*) dan metrik jarak *Euclidean* ($\ell_2$) vs. *Manhattan* ($\ell_1$) pada data uji standar *Mona Lisa* ($100{.}000$ titik) dan *Van Gogh* ($120{.}000$ titik) dari University of Waterloo. Fokus evaluasi adalah menjawab dua rumusan masalah secara setara: pengaruh keempat kombinasi terhadap **total panjang tur berbasis jarak *Euclidean*** (RM 1) dan **efisiensi waktu komputasi** (RM 2).

---

## Indeks Dokumen Pegangan

| No. | Berkas | Fokus Utama | Kapan Dibaca |
| :-: | :--- | :--- | :--- |
| 1 | [01-konsep-dan-matematika.md](01-konsep-dan-matematika.md) | Alur *TSP* $\to$ *TSP Art* $\to$ *CTSP*, matriks $2 \times 2$ (`S1`–`S4`), persamaan inti ($\ell_2$ vs. $\ell_1$, *Elbow* + *Kneedle*, *K-Means*, *FCM* + *hardening* + *edge case*, *NN*, *2-opt*, *Kruskal*), catatan krusial *centroid* standar pada $\ell_1$ & $t_{\max}$, serta tabel simbol. | Sebelum menulis kode, saat meninjau Bab II, atau mengulang landasan teori menjelang seminar proposal. |
| 2 | [02-peta-referensi.md](02-peta-referensi.md) | Peta lengkap 11 referensi (Hierarki A: 1 Acuan Utama, B: 4 Pendukung Kunci, C: 6 Pendukung Sekunder), lengkap dengan *cite key*, metadata/DOI, peran spesifik di Bab I–III, dan rambu-rambu akurasi klaim. | Saat menyusun *slide* tinjauan pustaka dan memastikan tidak ada salah kutip atau *overclaim* saat tanya-jawab. |
| 3 | [03-panduan-eksperimen-dan-sidang.md](03-panduan-eksperimen-dan-sidang.md) | Spesifikasi data uji, seluruh parameter tetap, strategi memori FCM & percepatan *2-opt*, *checklist* metrik evaluasi RM 1 & RM 2, jadwal 16 minggu, dan bank 6 pertanyaan tajam dosen penguji beserta jawaban akademisnya. | Saat implementasi eksperimen Python (Bab III) dan latihan simulasi sidang proposal. |
| 4 | [04-kerangka-presentasi.md](04-kerangka-presentasi.md) | Peta alokasi 13 *slide* utama (11–12 menit) + 3 *Backup Slide* Q&A (Slide 14–16 / B1–B3), poin inti layar anti-tembok-teks, saran visual/diagram (termasuk Native Equation OMML & *Gantt Chart* 16 minggu), *speaker notes*, serta tips presentasi PIM. | Saat menyusun *slide* PowerPoint/Canva dan berlatih presentasi Proposal TA pada mata kuliah PIM. |
| 5 | [05-panduan-presentasi-per-slide.md](05-panduan-presentasi-per-slide.md) | Panduan bicara lengkap (*speaking script* natural, inti konsep, tips penekanan) untuk seluruh 16 *slide* aktual di `PPT_Muhammad Fikri Hidayat.pptx` (Slide 1–13 + Backup B1–B3 di Slide 14–16), tombol pintasan Q&A, dan mini glosarium lisan. | Saat latihan presentasi dengan *timer* dan persiapan cepat menjelang tampil di kelas PIM. |

---

## Pemetaan Cepat Rumusan Masalah

- **RM 1 (Kualitas Tur):** Bagaimana pengaruh kombinasi metode klasterisasi (*K-Means* dan *Fuzzy C-Means*) serta metrik jarak (*Euclidean* dan *Manhattan*) terhadap total panjang tur $L(T)$ pada *Clustered TSP Art*?
- **RM 2 (Efisiensi Komputasi):** Bagaimana perbandingan efisiensi waktu komputasi dari keempat kombinasi tersebut (dipisah antara tahap klasterisasi, tahap pembentukan/optimasi tur, dan total) dalam menyelesaikan tur *Clustered TSP Art*?
