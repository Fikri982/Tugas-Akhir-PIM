# 04 — Kerangka & Naskah Inti Presentasi Proposal TA (PIM)

Dokumen ini berisi kerangka *slide* PowerPoint/Canva beserta *speaker notes* untuk presentasi Proposal Tugas Akhir pada mata kuliah **Penulisan Ilmiah Matematika (PIM)** dengan target durasi **11–12 menit**. Seluruh isi disusun 100% selaras dengan berkas presentasi `presentasi/ppt.pptx` (**13 *slide* utama + 3 *Backup Slide* Q&A = 16 *slide***), naskah final `Inti/bab 1.tex`, `Inti/bab 2.tex`, `Inti/bab 3.tex`, dan dokumen pegangan `01`–`03`.

---

## 1. Peta Alokasi Slide & Waktu per Bagian

Total presentasi dirancang sebanyak **13 *slide* utama** (estimasi **11,5 menit**, pas dalam target **11–12 menit**) ditambah **3 *Backup Slide* Q&A (Slide 14–16 / B1–B3)** untuk menjawab pertanyaan teknis penguji secara cepat.

| Bagian | Nomor Slide | Jumlah Slide | Target Durasi | Fokus Utama |
| :--- | :---: | :---: | :---: | :--- |
| **Judul & Identitas** | Slide 1 | 1 | 0,5 menit | Judul, subjudul PIM, penyusun, pembimbing, dan kartu fokus riset |
| **Latar Belakang & *Research Gap*** | Slide 2–3 | 2 | 2,0 menit | S2: *TSP Art* $\to$ CTSP; S3: *Research Gap* & Matriks $2 \times 2$ |
| **Rumusan Masalah & Tujuan** | Slide 4 | 1 | 0,75 menit | Korespondensi 1–1 yang lega antara RM 1–2 & Tujuan 1–2 |
| **Batasan & Manfaat Penelitian** | Slide 5 | 1 | 0,75 menit | 3 batasan masalah terkunci & manfaat keilmuan/praktis |
| **Tinjauan Pustaka & Dasar Teori** | Slide 6–7 | 2 | 2,5 menit | S6: Peta 11 referensi Hierarki A[1]-B[4]-C[6]; S7: Formulasi matematis inti (9 Native Equation OMML) |
| **Metodologi Penelitian** | Slide 8–10 | 3 | 3,0 menit | S8: Pendekatan, data uji Waterloo 100K/120K, & alur 4 langkah CTSP; S9: *Flowchart* 6 tahap & matriks `S1`–`S4` + parameter terkunci; S10: Analisis, evaluasi RM 1–2, & kelayakan |
| **Rencana & Jadwal Pelaksanaan** | Slide 11–12 | 2 | 1,5 menit | S11: *Milestone* & keluaran Bulan 1–4; S12: *Gantt Chart* 4 bulan / 16 minggu ukuran penuh |
| **Penutup** | Slide 13 | 1 | 0,5 menit | Ringkasan "satu napas" (3 pilar) & terima kasih |
| **Total Slide Utama** | **1–13** | **13** | **11,5 menit** | **Pas dalam target 11–12 menit** |
| ***Backup Slides* (Q&A)** | **14–16 (B1–B3)** | **3** | *Sesuai Q&A* | B1: *Centroid* $\ell_1$ & $t_{\max}=100$ (6 OMML); B2: Evaluasi $\ell_2$ & $K$ seragam; B3: Memori 120K, *2-opt*, & *edge case* $\lvert C_j \rvert = 0,1$ |

---

## 2. Rincian Inti per Slide (Slide 1–13)

### Slide 1 — Judul & Identitas
- **Judul Slide:** Perbandingan *K-Means* dan *Fuzzy C-Means* dengan Jarak *Euclidean* dan *Manhattan* pada *Clustered TSP Art*
- **Poin Inti di Layar:**
  - **Subjudul:** Proposal Tugas Akhir — Mata Kuliah Penulisan Ilmiah Matematika (Kelas A)
  - **Penyusun:** Muhammad Fikri Hidayat (NRP 5002241119)
  - **Pembimbing:** Dr. Dwi Ratna Sulistyaningrum, S.Si., M.T.
  - **Institusi:** Departemen Matematika, FSAD — Institut Teknologi Sepuluh Nopember (ITS), 2026
  - **Kartu Fokus Riset:** Eksperimen komparatif matriks $2 \times 2$ (`S1`–`S4`) pada data *TSP Art* berskala $100\text{K}$–$120\text{K}$ titik.
- **Saran Visual/Diagram:**
  - Tata letak bersih (*minimalist academic*): latar putih/biru ITS (`#233D80` & `#157EC1`) dengan logo/identitas ITS dan kartu ringkasan fokus riset di panel kanan.
- **Catatan Pembicara (*Speaker Notes*):**
  > "Selamat pagi/siang Bapak/Ibu dosen dan rekan-rekan. Saya Muhammad Fikri Hidayat akan memaparkan proposal Tugas Akhir berjudul *Perbandingan K-Means dan Fuzzy C-Means dengan Jarak Euclidean dan Manhattan pada Clustered TSP Art*. Penelitian ini berfokus pada bagaimana pemilihan metode klasterisasi dan metrik jarak memengaruhi kualitas panjang tur sekaligus efisiensi waktu komputasi dalam merekonstruksi citra garis tunggal berskala ratusan ribu titik."

---

### Slide 2 — Latar Belakang (Bagian 1): Dari *TSP Art* ke Dekomposisi CTSP
- **Judul Slide:** Mengapa *TSP Art* Membutuhkan Dekomposisi CTSP?
- **Poin Inti di Layar:**
  - ***TSP Art* (*Single-Line Drawing*):** Menghubungkan $100{.}000$–$120{.}000$ titik koordinat (*stippling*) menjadi satu garis kontinu tertutup; relevan untuk grafika komputer hingga referensi awal lintasan bordir digital & pengukiran laser (Magne dkk., 2026).
  - **Kendala Skala Besar:** Penyelesaian TSP eksak memicu ledakan kombinatorik yang tidak efisien secara komputasi (Fadda dkk., 2023; Xu & Lan, 2023).
  - **Solusi CTSP (*Clustered TSP*):** Mempartisi simpul ke dalam $K$ klaster saling lepas; seluruh simpul satu klaster dikunjungi berurutan sebelum pindah klaster (Baniasadi dkk., 2020).
  - **Dampak Komputasi:** Dekomposisi berbasis klaster menekan kompleksitas ke $\mathcal{O}(n \log n)$–$\mathcal{O}(n^2)$ (Xu & Lan, 2023), dengan alur operasional *Elbow* $\to$ Klasterisasi $\to$ *NN* $\to$ *2-opt* $\to$ *Kruskal* (Sulistia dkk., 2025).
- **Saran Visual/Diagram:**
  - Intro masalah singkat di atas, diikuti **3 kolom alur horizontal**: (1) **Citra *Stippling* ($100\text{K}$–$120\text{K}$ titik)** $\to$ (2) **Partisi $K$ Klaster (CTSP)** $\to$ (3) **Tur Garis Tunggal Utuh**.
- **Catatan Pembicara (*Speaker Notes*):**
  > "Masalah utama *TSP Art* adalah jumlah titik yang mencapai ratusan ribu sehingga metode eksak tidak realistis secara waktu. Pendekatan *Clustered TSP* mengatasi hal ini dengan memecah titik ke dalam klaster-klaster lokal, membentuk subrute di tiap klaster, lalu menyambungkannya, sehingga kompleksitas turun ke $\mathcal{O}(n \log n)$ hingga $\mathcal{O}(n^2)$."

---

### Slide 3 — Latar Belakang (Bagian 2): *Research Gap* & Matriks $2 \times 2$
- **Judul Slide:** *Research Gap*: Kerapatan Heterogen, Pencilan Lokal, & Matriks $2 \times 2$
- **Poin Inti di Layar:**
  - **Celah Studi Acuan:** Xu & Lan (2023) menyarankan uji klasterisasi selain *K-Means*; Sulistia dkk. (2025) baru menguji **1 konfigurasi tunggal** (*K-Means* + *Euclidean*).
  - **Karakteristik Titik *TSP Art*:** Kerapatan spasial sangat heterogen (detail wajah rapat vs. latar renggang $\to$ potensi pencilan lokal).
  - ***K-Means* vs. *Fuzzy C-Means* (FCM):** *K-Means* (*hard clustering*) rentan pencilan (Orozco dkk., 2025), sedangkan FCM (*soft clustering* + *hardening*) lebih tahan *noise*/pencilan (Kenger dkk., 2023; Gumiwang dkk., 2023).
  - ***Euclidean* ($\ell_2$) vs. *Manhattan* ($\ell_1$):** $\ell_2$ memberi penalti kuadratik terhadap pencilan, sedangkan $\ell_1$ merespons secara linear dan lebih tahan pencilan pada kompleksitas $\mathcal{O}(1)$ yang setara (Rustam & Usman, 2025).
- **Saran Visual/Diagram:**
  - Tata letak 2 sisi: **Kiri** = ringkasan keterbatasan acuan & heterogenitas citra; **Kanan** = **Diagram Matriks $2 \times 2$** dengan Baris = {*K-Means*, *FCM*} dan Kolom = {*Euclidean* ($\ell_2$), *Manhattan* ($\ell_1$)}. Warnai **1 sel terisi (`S1`)** sebagai *baseline* Sulistia dkk. (2025) dan sorot **3 sel kosong (`S2`, `S3`, `S4`)** sebagai fokus celah riset TA ini.
- **Catatan Pembicara (*Speaker Notes*):**
  > "Di sinilah letak celah penelitiannya. Studi operasional sebelumnya baru menguji satu sel saja, yaitu *K-Means* dengan jarak *Euclidean*, padahal sebaran titik *TSP Art* sangat heterogen dan rawan pencilan lokal. Oleh karena itu, penelitian ini mengusulkan uji komparatif matriks $2 \times 2$ yang membandingkan *K-Means* vs. *Fuzzy C-Means* dan jarak *Euclidean* vs. *Manhattan* secara setara."

---

### Slide 4 — Rumusan Masalah & Tujuan Penelitian (Korespondensi 1–1)
- **Judul Slide:** Rumusan Masalah & Tujuan Penelitian
- **Poin Inti di Layar:**
  - **RM 1 $\leftrightarrow$ Tujuan 1 (Kualitas Panjang Tur):**
    - *RM 1:* Bagaimana pengaruh kombinasi metode klasterisasi (*K-Means* dan *Fuzzy C-Means*) serta metrik jarak (*Euclidean* dan *Manhattan*) terhadap **total panjang tur $L(T)$** hasil optimasi heuristik pada *Clustered TSP Art*?
    - *Tujuan 1:* Menganalisis dan membandingkan pengaruh keempat kombinasi tersebut terhadap **total panjang tur $L(T)$** berbasis jarak *Euclidean*.
  - **RM 2 $\leftrightarrow$ Tujuan 2 (Efisiensi Waktu Komputasi):**
    - *RM 2:* Bagaimana perbandingan **efisiensi waktu komputasi** dari keempat kombinasi tersebut dalam menyelesaikan tur *Clustered TSP Art*?
    - *Tujuan 2:* Mengevaluasi perbandingan **efisiensi waktu komputasi** (dipisah antara tahap klasterisasi, pembentukan/optimasi tur, dan total) pada keempat kombinasi.
- **Saran Visual/Diagram:**
  - Tata letak khusus & lapang (font besar, mudah dibaca): 2 baris kartu sejajar dengan panah langsung **RM 1 $\longrightarrow$ Tujuan 1** (atas) dan **RM 2 $\longrightarrow$ Tujuan 2** (bawah) agar korespondensi 1–1 terlihat seketika.
- **Catatan Pembicara (*Speaker Notes*):**
  > "Dari celah matriks $2 \times 2$ tersebut, kami merumuskan dua masalah yang berkorespondensi satu-satu dengan tujuan penelitian. Pertama, mengevaluasi pengaruh keempat kombinasi terhadap kualitas total panjang tur $L(T)$ berbasis jarak *Euclidean*. Kedua, membandingkan efisiensi waktu komputasinya secara rinci antara tahap klasterisasi, perutean, dan total."

---

### Slide 5 — Batasan & Manfaat Penelitian
- **Judul Slide:** Batasan Masalah & Manfaat Penelitian
- **Poin Inti di Layar:**
  - **3 Batasan Masalah Terkunci:**
    1. **Klasterisasi & Metrik:** *K-Means* dan FCM ($w=2$, *hardening* keanggotaan maksimum) dengan jarak $\ell_2$ dan $\ell_1$; *centroid* tetap memakai rata-rata / rata-rata tertimbang standar (bukan *weighted median*) demi isolasi murni matriks $2 \times 2$.
    2. **Data Uji & Nilai $K$:** Dibatasi pada dua data uji Waterloo, yaitu *Mona Lisa* ($100{.}000$ titik) dan *Van Gogh* ($120{.}000$ titik), dengan $K$ optimal ditentukan secara seragam via metode *Elbow*.
    3. **Perutean & Evaluasi:** Alur pembentukan tur seragam (*Nearest Neighbor* + *2-opt* + *Kruskal*) dan evaluasi panjang tur akhir $L(T)$ seragam memakai jarak *Euclidean*.
  - **Manfaat Penelitian:**
    - **Manfaat Keilmuan:** Rujukan empiris komparasi *hard* vs. *soft clustering* serta metrik $\ell_2$ vs. $\ell_1$ pada optimasi rute berbasis klaster berskala besar dengan kerapatan heterogen.
    - **Manfaat Praktis:** Panduan pemilihan kombinasi efisien sebagai referensi awal pembangkitan lintasan vektor (*single-line drawing*, bordir digital, dan pengukiran laser) dengan penyesuaian kendala fisik perangkat pada penerapan riil.
- **Saran Visual/Diagram:**
  - Tata letak 2 kolom lapang: **Kiri** = 3 kartu bernomor/ikon gembok untuk **Batasan Masalah Terkunci**; **Kanan** = 2 kartu aksen untuk **Manfaat Keilmuan** dan **Manfaat Praktis**.
- **Catatan Pembicara (*Speaker Notes*):**
  > "Agar eksperimen tetap terkontrol dan objektif, kami mengunci tiga batasan utama: mempertahankan *centroid* standar pada matriks $2 \times 2$, menggunakan dua data uji standar dengan nilai $K$ seragam, serta menyeragamkan tahap perutean dan evaluasi jarak *Euclidean*. Hasilnya diharapkan memberi manfaat keilmuan sekaligus panduan praktis sebagai referensi awal pembangkitan lintasan vektor."

---

### Slide 6 — Tinjauan Pustaka: Peta 11 Referensi (Hierarki A[1]–B[4]–C[6])
- **Judul Slide:** Tinjauan Pustaka: Peta 11 Referensi Kunci
- **Poin Inti di Layar:**

| Hierarki | Jumlah | Referensi Utama | Peran Spesifik dalam Proposal |
| :--- | :---: | :--- | :--- |
| **A — Acuan Utama** | **1** | Xu & Lan (2023) | Dekomposisi *clustering-based TSP* menekan kompleksitas ke $\mathcal{O}(n \log n)$–$\mathcal{O}(n^2)$ pada *Art TSPs* & menyarankan uji klasterisasi selain *K-Means*. |
| **B — Pendukung Kunci** | **4** | Baniasadi dkk. (2020); Sulistia dkk. (2025); Kenger dkk. (2023); Rustam & Usman (2025) | Formulasi formal CTSP; alur operasional *baseline* `S1`; ketahanan FCM vs. *K-Means* + *hardening*; ketahanan pencilan metrik $\ell_1$ pada kompleksitas $\mathcal{O}(1)$. |
| **C — Pendukung Sekunder** | **6** | Magne dkk. (2026); Fadda dkk. (2023); Yuliza dkk. (2026); Orozco dkk. (2025); Soetrisno dkk. (2022); Gumiwang dkk. (2023) | Aplikasi *single-line drawing*/fabrikasi; ledakan kombinatorik metode eksak; efisiensi *NN*; kelemahan *K-Means*; formulasi baku FCM ($w=2$); kontras partisi *hard* vs. *soft* pada citra. |

- **Kotak Posisi Kontribusi:** Ke-11 referensi menyatu membentuk desain eksperimen **Matriks Komparatif $2 \times 2$ (`S1`–`S4`)** pada *Clustered TSP Art*.
- **Saran Visual/Diagram:**
  - Tabel ringkas 3 baris berkode warna hierarki (**A [1]**, **B [4]**, **C [6]**) sesuai `docs/02-peta-referensi.md`, diakhiri pita bawah bertuliskan **"Posisi Kontribusi TA: Studi Komparatif Matriks $2 \times 2$ pada CTSP Art"**.
- **Catatan Pembicara (*Speaker Notes*):**
  > "Tinjauan pustaka kami memetakan 11 referensi ke dalam tiga hierarki peran: satu acuan utama Xu & Lan (2023) yang memicu arah riset, empat pendukung kunci yang mendasari model CTSP, *baseline* `S1`, komparasi FCM, dan metrik *Manhattan*, serta enam pendukung sekunder terkait aplikasi, heuristik, dan formulasi matematis. Seluruhnya menyatu memposisikan kontribusi studi komparatif matriks $2 \times 2$ ini."

---

### Slide 7 — Dasar Teori: Formulasi Matematis Inti (Native Equation OMML)
- **Judul Slide:** Dasar Teori: Formulasi Matematis Inti
- **Poin Inti di Layar (9 Persamaan *PowerPoint Native Equation* OMML, `Cambria Math`):**
  - **Metrik Jarak ($p, q \in \mathbb{R}^2$):**
    1. *Euclidean* ($\ell_2$): $d_E(p,q) = \sqrt{(p_1-q_1)^2 + (p_2-q_2)^2}$ *(penalti kuadratik)*
    2. *Manhattan* ($\ell_1$): $d_M(p,q) = \lvert p_1-q_1 \rvert + \lvert p_2-q_2 \rvert$ *(respons linear, tahan pencilan)*
  - ***K-Means* (*Hard Clustering*):**
    3. Fungsi objektif: $J_{\mathrm{KM}} = \sum_{j=1}^{K} \sum_{i \in C_j} d(x_i, v_j)^2$
    4. Penugasan: $c(x_i) = \arg\min_{1 \le j \le K} d(x_i, v_j)$
    5. Pembaruan *centroid*: $v_j = \frac{1}{\lvert C_j \rvert}\sum_{i \in C_j} x_i$
  - ***Fuzzy C-Means* (*Soft Clustering*, $w=2$) & *Hardening*:**
    6. Fungsi objektif: $J_{\mathrm{FCM}} = \sum_{i=1}^{n} \sum_{j=1}^{K} u_{ij}^w d(x_i, v_j)^2$
    7. *Centroid* tertimbang: $v_j = \frac{\sum_{i=1}^{n} u_{ij}^w x_i}{\sum_{i=1}^{n} u_{ij}^w}$
    8. Derajat keanggotaan: $u_{ij} = \left[\sum_{\ell=1}^{K}\left(\frac{d(x_i,v_j)}{d(x_i,v_\ell)}\right)^{\frac{2}{w-1}}\right]^{-1}$
    9. *Defuzzification* (*hardening*): $c(x_i) = \arg\max_{1 \le j \le K} u_{ij}$
  - **Catatan Metodologis:** *Centroid* standar dipertahankan pada $\ell_1$ sebagai heuristik (dengan batas $t_{\max}=100$) agar isolasi matriks $2 \times 2$ tetap murni.
- **Saran Visual/Diagram:**
  - Atas: 2 blok sejajar untuk metrik jarak $\ell_2$ vs. $\ell_1$. Tengah: 2 kartu tinggi berdampingan (*K-Means* di kiri vs. *FCM* + *Hardening* di kanan) dengan **9 rumus Native Equation OMML** yang lega dan tajam. Bawah: pita tipis catatan metodologis $\ell_1$ & $t_{\max}$.
- **Catatan Pembicara (*Speaker Notes*):**
  > "Secara matematis, perlakuan eksperimen berfokus pada tahap klasterisasi: kita membandingkan penugasan tegas *K-Means* dengan derajat keanggotaan bertingkat *Fuzzy C-Means* yang dikonversi menjadi klaster saling lepas melalui *hardening*. Untuk kedua algoritma, jarak *Euclidean* dan *Manhattan* diuji sambil mempertahankan rumus *centroid* standar dan batas $t_{\max}=100$ agar desain $2 \times 2$ tetap murni."

---

### Slide 8 — Metodologi (Bagian 1): Pendekatan, Data Uji, & Alur 4 Langkah CTSP
- **Judul Slide:** Metodologi: Pendekatan, Data Uji Waterloo, & Alur 4 Langkah CTSP
- **Poin Inti di Layar:**
  - **Pendekatan Penelitian:** Eksperimen komparatif komputasional berbasis Python di Departemen Matematika ITS dengan prinsip *controlled experiment* (hanya Langkah 1 yang divariasikan; Langkah 2–4 seragam).
  - **Data Uji Standar (University of Waterloo, format TSPLIB `.tsp`):**
    - `mona-lisa100K.tsp`: **$100{.}000$ titik** (*Mona Lisa*)
    - `vangogh120K.tsp`: **$120{.}000$ titik** (*Van Gogh*)
  - **Alur 4 Langkah CTSP (*Pipeline* Seragam Lintas `S1`–`S4`):**
    1. **Klasterisasi & *Hardening* (*Variabel Perlakuan*):** Partisi $n$ titik ke $K$ klaster (`S1`–`S4`); tangani *edge case* FCM ($\lvert C_j \rvert = 0$ diabaikan; $\lvert C_j \rvert = 1$ langsung ke Langkah 4).
    2. **Subrute Lokal — *Nearest Neighbor* (*Kontrol*):** Bangun lintasan terbuka tiap klaster ($\lvert C_j \rvert \ge 2$) secara *greedy*, mulai deterministik dari simpul terdekat ke $v_j$.
    3. **Optimasi Lokal — *2-opt* (*Kontrol*):** Tukar sisi bersilangan jika $d_E(x_a,x_c)+d_E(x_b,x_d) < d_E(x_a,x_b)+d_E(x_c,x_d)$.
    4. **Penyambungan Antarklaster — *Kruskal* (*Kontrol*):** Hubungkan simpul ujung terdekat antarklaster tanpa derajat $>2$ dan tanpa subsiklus prematur, lalu tutup menjadi satu tur $T$.
- **Saran Visual/Diagram:**
  - Atas: blok ringkas pendekatan + 2 kartu data uji *Mona Lisa* (100K) & *Van Gogh* (120K). Bawah: **Diagram *Pipeline* 4 Kotak Bernomor + 3 Panah Horizontal** (`[1. Klasterisasi S1–S4]` warna aksen $\to$ `[2. Nearest Neighbor]` $\to$ `[3. 2-opt]` $\to$ `[4. Kruskal]` warna kontrol netral).
- **Catatan Pembicara (*Speaker Notes*):**
  > "Metodologi kami menggunakan pendekatan eksperimen komputasional terkontrol pada dua data uji standar University of Waterloo: *Mona Lisa* $100{.}000$ titik dan *Van Gogh* $120{.}000$ titik. Pada alur empat langkah CTSP ini, hanya Langkah 1 yang divariasikan ke dalam empat skenario, sedangkan *Nearest Neighbor*, *2-opt*, dan *Kruskal* dijaga seragam agar efek klasterisasi terlihat objektif."

---

### Slide 9 — Metodologi (Bagian 2): *Flowchart* 6 Tahap & Matriks `S1`–`S4`
- **Judul Slide:** *Flowchart* 6 Tahap, Matriks `S1`–`S4`, & Parameter Terkunci
- **Poin Inti di Layar:**
  - ***Flowchart* 6 Tahap Penelitian (Keluaran Bernama):**
    1. Studi literatur & desain $\to$ *Skema $2 \times 2$ & parameter*
    2. Akuisisi & praproses data $\to$ *Matriks koordinat 2D ($n \times 2$)*
    3. Penentuan $K$ optimal (*Elbow* + *Kneedle*) $\to$ *Nilai $K$ seragam*
    4. Eksekusi CTSP `S1`–`S4` $\to$ *Tur $T$, $L(T)$, & runtime*
    5. Evaluasi, analisis, & visualisasi $\to$ *Tabel komparasi & citra tur*
    6. Kesimpulan & laporan TA $\to$ *Naskah lengkap TA*
  - **Matriks Eksperimen `S1`–`S4`:**

| Kode | Metode Klasterisasi | Metrik Jarak | Peran Eksperimen |
| :-: | :--- | :--- | :--- |
| **S1** | *K-Means* | *Euclidean* ($\ell_2$) | ***Baseline*** (Sulistia dkk., 2025) |
| **S2** | *K-Means* | *Manhattan* ($\ell_1$) | Uji dampak $\ell_1$ pada *hard clustering* |
| **S3** | *Fuzzy C-Means* ($w=2$) | *Euclidean* ($\ell_2$) | Uji dampak *soft clustering* + *hardening* |
| **S4** | *Fuzzy C-Means* ($w=2$) | *Manhattan* ($\ell_1$) | Uji kombinasi *soft clustering* + $\ell_1$ |

  - **Parameter Terkunci:** *Elbow* $K \in \{50, 100, \ldots, 500\}$ (*K-Means* $\ell_2$ + *Kneedle*); FCM $w = 2$, $\varepsilon = 10^{-4}$; $t_{\max} = 100$; **5 *random seed* identik** $\implies 4 \times 2 \times 5 = \mathbf{40 \text{ eksekusi penuh}}$.
- **Saran Visual/Diagram:**
  - Atas/Kiri: *Flowchart* 6 tahap berurutan dengan panah penghubung dan label keluaran tiap tahap. Bawah/Kanan: Tabel Matriks `S1`–`S4` (*highlight* baris `S1` sebagai *baseline*) berdampingan dengan kartu **Parameter Terkunci (40 Eksekusi)**.
- **Catatan Pembicara (*Speaker Notes*):**
  > "Seluruh penelitian dijalankan melalui enam tahap berurutan dengan keluaran terukur di tiap tahap. Inti eksperimennya adalah empat skenario `S1` sampai `S4` dengan `S1` sebagai *baseline*. Setiap skenario direplikasi pada lima *random seed* yang identik sehingga total terdapat 40 kali eksekusi penuh dengan $K$, $w=2$, $\varepsilon=10^{-4}$, dan $t_{\max}=100$ yang terkunci."

---

### Slide 10 — Metodologi (Bagian 3): Teknik Analisis, Evaluasi RM 1–2, & Kelayakan
- **Judul Slide:** Teknik Analisis Data, Evaluasi RM 1–2, & Kelayakan Komputasi
- **Poin Inti di Layar:**
  - **Evaluasi RM 1 — Kualitas Panjang Tur ($L(T)$):**
    - Total panjang tur seragam berbasis **jarak *Euclidean*** ($d_E$) untuk seluruh skenario `S1`–`S4`.
    - Statistik lintas 5 *seed* (**min, rata-rata, simpangan baku**) + persentase selisih relatif terhadap *baseline* `S1`.
  - **Evaluasi RM 2 — Efisiensi Waktu Komputasi:**
    - Timer presisi tinggi Python (`time.perf_counter()`, detik) dipisah menjadi: **waktu klasterisasi**, **waktu perutean (*NN*+*2-opt*+*Kruskal*)**, dan **waktu total**.
    - Dilengkapi analisis ***trade-off*** panjang tur vs. waktu komputasi serta **evaluasi visual** rekonstruksi garis tunggal.
  - **Kelayakan Komputasi (*Feasibility*):**
    - Perangkat lunak sumber terbuka (**Python: NumPy, SciPy, Matplotlib**) pada komputer pribadi (*multi-core*, **RAM $\ge 8\text{ GB}$**).
    - Matriks keanggotaan FCM $U$ ($n=120\text{K}, K\le 500$, `float64`) $\approx 480\text{ MB}$ (**$< 500\text{ MB}$**); *2-opt* dipercepat dengan vektorisasi NumPy + *candidate list*.
- **Saran Visual/Diagram:**
  - Bagian atas: 2 kartu besar berdampingan untuk **Evaluasi RM 1** dan **Evaluasi RM 2**. Bagian bawah: pita/blok **Kelayakan Komputasi** dengan lencana hijau *"Feasible: Memori $U < 500\text{ MB}$ di RAM $\ge 8\text{ GB}$"*.
- **Catatan Pembicara (*Speaker Notes*):**
  > "Untuk menjawab RM 1 dan RM 2 secara objektif, panjang tur seluruh skenario dievaluasi seragam dengan jarak *Euclidean* disertai statistik lima *seed* dan selisih relatif terhadap `S1`, sedangkan waktu komputasi dipisahkan antara tahap klasterisasi dan perutean. Dari sisi kelayakan, memori matriks FCM tetap di bawah 500 MB pada RAM 8 GB dan *2-opt* dipercepat dengan vektorisasi serta *candidate list*."

---

### Slide 11 — Rencana Pelaksanaan: Target & *Milestone* Bulan 1–4
- **Judul Slide:** Rencana Pelaksanaan: Target & *Milestone* (Bulan 1–4)
- **Poin Inti di Layar:**
  - **Bulan 1 (M1–M4) — Fondasi & Praproses:**
    - *Fokus:* Studi literatur, finalisasi desain eksperimen $2 \times 2$, akuisisi & praproses data Waterloo, mulai uji *Elbow*.
    - *Milestone:* Matriks koordinat 2D bersih (`100K` & `120K`) siap pakai & skrip praproses terverifikasi.
  - **Bulan 2 (M5–M8) — Penentuan $K$ & Eksekusi Inti:**
    - *Fokus:* Finalisasi nilai $K$ optimal (*Elbow* + *Kneedle*), implementasi modul *K-Means*/FCM ($\ell_2$/$\ell_1$) + *NN*/*2-opt*/*Kruskal*, mulai eksekusi `S1`–`S4`.
    - *Milestone:* Nilai $K$ terkunci untuk kedua data uji & eksekusi awal `S1`–`S4` berjalan stabil.
  - **Bulan 3 (M9–M12) — Kompilasi 40 Eksekusi & Analisis:**
    - *Fokus:* Penyelesaian seluruh 40 eksekusi (4 skenario $\times$ 2 data $\times$ 5 *seed*), kompilasi metrik RM 1–2, analisis *trade-off*, & visualisasi tur.
    - *Milestone:* Tabel komparasi lengkap & citra rekonstruksi *TSP Art* *Mona Lisa* dan *Van Gogh* tuntas.
  - **Bulan 4 (M13–M16) — Finalisasi & Laporan TA:**
    - *Fokus:* Verifikasi hasil, penarikan kesimpulan terhadap RM 1–2, penyusunan & revisi naskah akhir TA.
    - *Milestone:* Naskah Tugas Akhir final siap sidang.
- **Saran Visual/Diagram:**
  - **4 Kartu Kolom Berurutan (Bulan 1 $\to$ Bulan 2 $\to$ Bulan 3 $\to$ Bulan 4)** dengan *header* warna biru ITS bertingkat, daftar fokus kegiatan, dan kotak *badge* **Milestone / Keluaran** di bagian bawah tiap kartu.
- **Catatan Pembicara (*Speaker Notes*):**
  > "Rencana pelaksanaan kami dibagi menjadi empat bulan dengan *milestone* yang terukur. Bulan pertama fokus pada fondasi desain dan praproses data, bulan kedua mengunci nilai $K$ dan memulai eksekusi empat skenario, bulan ketiga menuntaskan seluruh 40 eksekusi beserta analisis serta visualisasi, dan bulan keempat difokuskan pada penarikan kesimpulan dan penyelesaian naskah Tugas Akhir."

---

### Slide 12 — Jadwal Pelaksanaan (*Gantt Chart* 4 Bulan / 16 Minggu)
- **Judul Slide:** Jadwal Pelaksanaan Penelitian (4 Bulan / 16 Minggu)
- **Poin Inti di Layar (Selaras dengan `Tabel 3.2` pada `Inti/bab 3.tex`):**

| No. | Tahap Kegiatan | B1 (M1–M4) | B2 (M5–M8) | B3 (M9–M12) | B4 (M13–M16) | Rentang |
| :-: | :--- | :---: | :---: | :---: | :---: | :---: |
| 1 | Studi literatur & perancangan eksperimen | M1–M3 | — | — | — | M1–M3 |
| 2 | Akuisisi & praproses data *TSP Art* | M3–M4 | — | — | — | M3–M4 |
| 3 | Penentuan $K$ optimal (*Elbow* + *Kneedle*) | M4 | M5 | — | — | M4–M5 |
| 4 | Implementasi & eksekusi CTSP matriks $2 \times 2$ | — | M5–M8 | M9–M10 | — | M5–M10 |
| 5 | Evaluasi, analisis komparatif, & visualisasi | — | — | M10–M12 | M13 | M10–M13 |
| 6 | Penarikan kesimpulan & penyusunan laporan TA | — | — | — | M13–M16 | M13–M16 |

- **Catatan Durasi:** Total **16 minggu (4 bulan)** dengan tumpang tindih (*overlap*) terukur pada minggu transisi (M3, M4, M5, M10, M13) untuk menjaga kesinambungan eksekusi komputasi dan penulisan.
- **Saran Visual/Diagram:**
  - ***Gantt Chart* Ukuran Penuh & Lega** (6 baris kegiatan $\times$ 16 kolom minggu B1–B4) menggunakan blok warna biru ITS (`#233D80` / `#157EC1`) yang bersih dan mudah dibaca dari jarak jauh, disertai legenda singkat di bawah tabel.
- **Catatan Pembicara (*Speaker Notes*):**
  > "Secara rinci, *Gantt chart* 16 minggu ini memetakan keenam tahap penelitian dengan porsi waktu terbesar—enam minggu pada M5 hingga M10—dialokasikan untuk implementasi dan eksekusi penuh matriks $2 \times 2$ agar seluruh 40 percobaan dan evaluasi berjalan tuntas tepat waktu."

---

### Slide 13 — Penutup
- **Judul Slide:** Ringkasan & Penutup
- **Poin Inti di Layar:**
  - **Ringkasan "Satu Napas" (3 Pilar):**
    1. **Celah & Fokus:** Mengisi celah komparasi matriks $2 \times 2$ (*K-Means*/FCM $\times$ $\ell_2$/$\ell_1$) pada *Clustered TSP Art*.
    2. **Rancangan Terkontrol:** 2 data uji Waterloo ($100\text{K}$ & $120\text{K}$ titik), $K$ seragam (*Elbow* + *Kneedle*), 5 *random seed* (40 eksekusi), dan alur *NN* + *2-opt* + *Kruskal* seragam.
    3. **Target Luaran & Kelayakan:** Evaluasi objektif panjang tur $L(T)$ ($\ell_2$), waktu komputasi per tahap, *trade-off*, serta visualisasi garis tunggal yang layak diselesaikan dalam 16 minggu.
  - **TERIMA KASIH — Siap Menerima Masukan & Pertanyaan.**
  - **Identitas:** Muhammad Fikri Hidayat (NRP 5002241119) — Departemen Matematika, FSAD ITS.
- **Saran Visual/Diagram:**
  - Tata letak bersih dengan 3 *pillar cards* ringkasan di bagian tengah, teks **TERIMA KASIH** yang tegas, dan identitas penyusun di bagian bawah.
- **Catatan Pembicara (*Speaker Notes*):**
  > "Sebagai penutup, proposal ini menawarkan eksperimen terkontrol matriks $2 \times 2$ yang terukur, layak secara memori maupun waktu, dan realistis diselesaikan dalam empat bulan untuk menjawab pengaruh metode klasterisasi dan metrik jarak pada *Clustered TSP Art*. Terima kasih atas perhatian Bapak/Ibu dosen dan rekan-rekan; saya siap menerima masukan dan pertanyaan."

---

## 3. Rincian *Backup Slides* Q&A (Slide 14–16 / B1–B3)

Simpan ketiga *slide* ini **setelah Slide 13** (jangan ditampilkan saat presentasi utama; lompat langsung ke nomor *slide*-nya saat penguji menanyakan topik terkait).

### Slide 14 / Backup Slide B1 — *Centroid* Standar pada $\ell_1$ & Jaminan Berhenti ($t_{\max}=100$)
- **Judul Slide:** [Backup B1] Mengapa *Centroid* Standar pada $\ell_1$ & Peran $t_{\max} = 100$?
- **Poin Inti di Layar (6 Persamaan *PowerPoint Native Equation* OMML, `Cambria Math`):**
  - **Sifat Analitik:** Pada $\ell_2^2$, kondisi stasioner $\frac{\partial J}{\partial v_j} = 0 \Rightarrow v_j = \frac{\sum u_{ij}^w x_i}{\sum u_{ij}^w}$ adalah peminimum analitik eksak; sedangkan pada $\ell_1$, peminimum eksaknya adalah *weighted median* $v_j^* = \arg\min_v \sum_{i=1}^n u_{ij}^w \lvert x_i - v \rvert$, sehingga *centroid* standar berperan sebagai **heuristik pembaruan pusat klaster**.
  - **Alasan Isolasi Desain $2 \times 2$:** Mengganti *centroid* ke *weighted median* (seperti Rustam & Usman, 2025) mencampurkan efek metrik jarak dan efek estimator *centroid*. Mempertahankan *centroid* standar menjaga isolasi perlakuan tetap murni.
  - **Jaminan Terminasi:** Karena penurunan monoton tidak dijamin secara analitik pada $\ell_1$, ditetapkan kriteria berhenti $\max_{i,j} \lvert u_{ij}^{(t)} - u_{ij}^{(t-1)} \rvert < \varepsilon \; (\varepsilon = 10^{-4})$ dan batas tegas $t = t_{\max} = 100$ pada kedua algoritma; *weighted median* dicatat sebagai pengembangan lanjutan.
- **Saran Visual/Diagram:**
  - Atas: 3 kartu ringkas (Sifat Analitik, Isolasi $2 \times 2$, Jaminan Terminasi) dengan persamaan OMML. Bawah: tabel mini 2 kolom membandingkan $\ell_2$ (*Solusi analitik eksak, monoton*) vs. $\ell_1$ (*Heuristik standar, dijamin berhenti via $t_{\max}=100$*).
- **Catatan Pembicara (*Speaker Notes*):**
  > "Kami menyadari secara analitik bahwa rata-rata bukan peminimum eksak untuk jarak *Manhattan*. Keputusan mempertahankan *centroid* standar sengaja diambil agar desain $2 \times 2$ murni mengisolasi efek metrik jarak tanpa tercampur perubahan estimator, dan kami mengunci $t_{\max}=100$ agar algoritma pasti berhenti."

---

### Slide 15 / Backup Slide B2 — Kesetaraan Evaluasi $\ell_2$ & Nilai $K$ Seragam (*Elbow* + *Kneedle*)
- **Judul Slide:** [Backup B2] Kesetaraan Evaluasi $L(T)$ Berbasis $\ell_2$ & Penentuan $K$ Seragam
- **Poin Inti di Layar:**
  - **Mengapa $L(T)$ Selalu Memakai $\ell_2$?**
    - Garis tunggal *TSP Art* digambar sebagai segmen lurus pada bidang 2D; panjang fisiknya adalah jarak *Euclidean*.
    - Untuk titik yang sama selalu berlaku $d_M(p,q) \ge d_E(p,q)$, sehingga membandingkan panjang $\ell_1$ vs. $\ell_2$ tidak adil. Peran $\ell_1$ adalah membentuk partisi klaster, lalu kualitas tur fisiknya diukur seragam dengan $\ell_2$.
  - **Mengapa $K$ Seragam (via *Elbow* *K-Means* $\ell_2$ + *Kneedle*)?**
    - Ukuran rata-rata klaster ($\approx n/K$) sangat memengaruhi panjang subrute dan waktu *NN*/*2-opt*.
    - Nilai $K$ yang seragam mencegah faktor jumlah klaster mengganggu (*confounding*) perbandingan antar-`S1`–`S4`.
- **Saran Visual/Diagram:**
  - Tata letak 2 kolom simetris: **Kiri** = argumen kesetaraan evaluasi $\ell_2$ + ilustrasi ketaksamaan $d_M = \Delta x + \Delta y \ge d_E$; **Kanan** = argumen nilai $K$ seragam + sketsa prinsip *Kneedle* (jarak tegak lurus maksimum kurva SSE).
- **Catatan Pembicara (*Speaker Notes*):**
  > "Evaluasi akhir menggunakan jarak *Euclidean* karena tur fisik pada bidang gambar berupa garis lurus dan agar tidak ada bias skala dari ketaksamaan $d_M \ge d_E$. Begitu pula penetapan $K$ seragam lewat *Elbow* dan *Kneedle* memastikan perbandingan `S1` sampai `S4` berjalan pada ukuran klaster rata-rata yang setara."

---

### Slide 16 / Backup Slide B3 — Kelayakan Memori 120K, Percepatan *2-opt*, & *Edge Case* $\lvert C_j \rvert = 0, 1$
- **Judul Slide:** [Backup B3] Kelayakan Memori 120K, Akselerasi *2-opt*, & *Edge Case* *Hardening*
- **Poin Inti di Layar:**
  - **Memori FCM ($n=120{.}000, K\le 500$):** Matriks $U$ (`float64`) $= 120{.}000 \times 500 \times 8\text{ byte} \approx \mathbf{480\text{ MB}}$ ($< 500\text{ MB}$), aman pada RAM $\ge 8\text{ GB}$; perhitungan jarak & $U$ tervektorisasi (atau *chunked*).
  - **Akselerasi *2-opt*:** Vektorisasi NumPy + *candidate list* tetangga terdekat + batas iterasi lokal agar eksekusi tetap realistis.
  - **Penanganan *Edge Case* pasca-*Hardening*:**
    - $\lvert C_j \rvert = 0$ (klaster kosong) $\to$ diabaikan dari tahap perutean.
    - $\lvert C_j \rvert = 1$ (klaster tunggal) $\to$ lewati *NN*/*2-opt*, langsung menjadi simpul hubung di tahap *Kruskal*.
  - **Ruang Lingkup Terukur:** 2 data uji standar $\times$ 4 skenario $\times$ 5 *seed* $= 40$ eksekusi penuh + $w=2$ baku (Soetrisno dkk., 2022) agar tuntas dalam 4 bulan.
- **Saran Visual/Diagram:**
  - Blok kalkulasi memori singkat ($480\text{ MB} \ll 8\text{ GB}$) + kartu akselerasi *2-opt* + diagram cabang kecil untuk penanganan $\lvert C_j \rvert = 0$ dan $\lvert C_j \rvert = 1$.
- **Catatan Pembicara (*Speaker Notes*):**
  > "Secara komputasional, matriks keanggotaan FCM pada kasus terberat membutuhkan sekitar 480 MB sehingga masih sangat aman pada RAM 8 GB, sementara *2-opt* kami percepat dengan vektorisasi dan *candidate list*. Kasus tepi seperti klaster kosong ($\lvert C_j \rvert = 0$) atau klaster tunggal ($\lvert C_j \rvert = 1$) pasca-*hardening* juga sudah ditangani eksplisit dalam alur CTSP."

---

## 4. Tips Singkat Presentasi PIM (11–12 Menit)

1. **Manajemen Waktu (*Pacing* Ketat):**
   - Pasang *checkpoint* mental: **Menit ke-2,5** sudah selesai Slide 3 (*Gap*), **Menit ke-4** selesai Slide 5 (Batasan & Manfaat), **Menit ke-6,5** selesai Slide 7 (Formulasi Matematis), **Menit ke-9,5** selesai Slide 10 (Metodologi & Evaluasi), dan **Menit ke-11,5** menutup di Slide 13.
   - Jangan membaca rumus per simbol di Slide 7—cukup jelaskan **intuisi perbedaannya** (*hard* vs. *soft*, penalti kuadratik $\ell_2$ vs. linear $\ell_1$, dan perlunya *hardening*).
2. **Transisi "Satu Napas" Antarbagian:**
   - **Slide 2 $\to$ 3:** *"CTSP memang menyelesaikan masalah skala besar, **tetapi** studi sebelumnya baru menguji satu konfigurasi..."*
   - **Slide 3 $\to$ 4–5:** *"Dari celah matriks $2 \times 2$ tersebut, **maka** kami merumuskan dua masalah yang berkorespondensi satu-satu dengan tujuan, beserta tiga batasan terkunci..."*
   - **Slide 6–7 $\to$ 8–10:** *"Setelah peta literatur dan formulasi matematisnya jelas, **bagaimana** kita mengeksekusinya secara terkontrol pada data Waterloo?"*
   - **Slide 10 $\to$ 11–12:** *"Dengan kelayakan memori di bawah 500 MB tersebut, berikut rencana *milestone* dan *Gantt chart* 16 minggu pengerjaannya."*
3. **Kapan Melompat ke *Backup Slide* saat Sesi Q&A:**
   - Di PowerPoint, cukup tekan **nomor *slide* + `Enter`** saat pertanyaan muncul:
     - `14` + `Enter` (**Backup B1**): ditanya soal *weighted median*, *centroid* $\ell_1$, atau konvergensi/$t_{\max}=100$.
     - `15` + `Enter` (**Backup B2**): ditanya soal kenapa panjang tur tetap $\ell_2$ atau kenapa $K$ seragam (*Elbow* + *Kneedle*).
     - `16` + `Enter` (**Backup B3**): ditanya soal RAM/waktu FCM $120\text{K}$ titik, percepatan *2-opt*, *edge case* $\lvert C_j \rvert = 0, 1$, atau alasan hanya 2 data uji & $w=2$.
   - Untuk pendalaman jawaban lisan Q1–Q6, rujuk [03-panduan-eksperimen-dan-sidang.md](03-panduan-eksperimen-dan-sidang.md); untuk memastikan tidak salah kutip nama/klaim referensi, rujuk [02-peta-referensi.md](02-peta-referensi.md).
