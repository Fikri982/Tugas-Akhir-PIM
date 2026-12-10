# 03 — Panduan Eksekusi Eksperimen Python & Bank Q&A Sidang

Dokumen ini menjadi pegangan praktis saat mengimplementasikan eksperimen Python (Bab III) sekaligus panduan latihan menjawab pertanyaan tajam dosen penguji secara jujur, terukur, dan akademis.

---

## 1. Spesifikasi Data Uji & Praproses

- **Sumber:** Repositori publik *Art TSPs* University of Waterloo (`https://www.math.uwaterloo.ca/tsp/data/art/`), format standar TSPLIB (`.tsp`).
- **Dua data uji standar:**
  1. `mona-lisa100K.tsp` — $n = 100{.}000$ titik koordinat 2D (*Mona Lisa*).
  2. `vangogh120K.tsp` — $n = 120{.}000$ titik koordinat 2D (*Van Gogh*).
- **Langkah praproses wajib:**
  - Pisahkan *header* TSPLIB (`NAME`, `DIMENSION`, `NODE_COORD_SECTION`, `EOF`) dari baris koordinat.
  - Verifikasi jumlah simpul tepat $100{.}000$ dan $120{.}000$.
  - Pastikan tidak ada nilai kosong (`NaN`/null) atau baris duplikat.
  - Simpan sebagai matriks NumPy 2D berukuran $n \times 2$ (`float64`).

---

## 2. Parameter Tetap & Strategi Implementasi Python

### 2.1 Parameter Eksperimen (Seragam & Terkunci)

| Parameter | Nilai / Aturan | Keterangan |
| :--- | :--- | :--- |
| Rentang kandidat *Elbow* | $K \in \{50, 100, 150, \ldots, 500\}$ | Evaluasi $\mathrm{SSE}(K)$ berbasis *K-Means* $\ell_2$; titik siku via jarak tegak lurus maksimum (*Kneedle*). Nilai $K$ optimal per dataset dipakai seragam di `S1`–`S4`. |
| *Fuzzifier* FCM ($w$) | $w = 2$ | Mengikuti formulasi baku Soetrisno dkk. (2022). |
| Ambang konvergensi FCM ($\varepsilon$) | $\varepsilon = 10^{-4}$ | Kondisi berhenti: $\max_{i,j} \lvert u_{ij}^{(t)} - u_{ij}^{(t-1)} \rvert < \varepsilon$. |
| Batas iterasi maksimum ($t_{\max}$) | $t_{\max} = 100$ | Berlaku untuk *K-Means* dan FCM (wajib terutama untuk $\ell_1$). |
| Replikasi stokastik | 5 *random seed* tetap | Identik di `S1`–`S4` untuk inisialisasi pusat klaster awal $\{v_1^{(0)}, \ldots, v_K^{(0)}\}$. |
| *Hardening* & *edge case* FCM | $c(x_i) = \arg\max_j u_{ij}$ | Jika $\lvert C_j \rvert = 0$: klaster diabaikan. Jika $\lvert C_j \rvert = 1$: lewati *NN*/*2-opt*, langsung ke *Kruskal*. |
| Simpul awal *Nearest Neighbor* | Deterministik | Simpul dalam $C_j$ yang paling dekat (jarak $d_E$) terhadap pusat klaster $v_j$. |
| Evaluasi panjang tur akhir $L(T)$ | Jarak *Euclidean* ($d_E$) | Seragam untuk seluruh skenario `S1`–`S4`. |

### 2.2 Perangkat, Pustaka, Memori FCM, & Percepatan *2-opt*

- **Lingkungan:** Komputer pribadi (prosesor *multi-core*, RAM minimal 8 GB, sistem operasi yang sama selama seluruh pengujian). Pustaka: **NumPy**, **SciPy**, **Matplotlib**.
- **Manajemen Memori FCM:**
  - Matriks partisi $U$ berukuran $n \times K$ bertipe `float64`: pada kasus terberat ($n = 120{.}000$, $K = 500$), ukurannya adalah $120{.}000 \times 500 \times 8\text{ byte} \approx 480\text{ MB}$ ($< 500\text{ MB}$), sehingga aman di RAM 8 GB.
  - *Tips implementasi:* hitung matriks jarak $D_{n \times K}$ dan pembaruan $U$ secara tervektorisasi (atau *chunked* per blok baris bila ingin menekan *peak memory*), serta tangani langsung kondisi $d(x_i, v_j) = 0$ sebelum pembagian untuk mencegah `ZeroDivisionError`/`NaN`.
- **Strategi Percepatan *2-opt*:**
  - Gunakan vektorisasi NumPy, pembatasan pencarian pada **daftar kandidat tetangga terdekat (*candidate list*)**, dan **batas iterasi lokal** pada tiap klaster agar eksekusi pada $100{.}000$–$120{.}000$ titik tetap realistis.
- **Ringkasan Jadwal 16 Minggu (4 Bulan):**
  1. M1–M3: Studi literatur & perancangan eksperimen.
  2. M3–M4: Akuisisi & praproses data *TSP Art*.
  3. M4–M5: Penentuan $K$ optimal (*Elbow*).
  4. M5–M10: Implementasi & eksekusi CTSP matriks $2 \times 2$.
  5. M10–M13: Evaluasi, analisis komparatif, & visualisasi.
  6. M13–M16: Penarikan kesimpulan & penyusunan laporan TA.

---

## 3. *Checklist* Metrik Evaluasi (RM 1 & RM 2)

Pastikan setiap skenario (`S1`–`S4`) $\times$ 2 data uji $\times$ 5 *random seed* (= 40 kali eksekusi total) mencatat seluruh item berikut:

- **RM 1 — Total Panjang Tur ($L(T)$):**
  - [ ] Nilai absolut $L(T)$ berbasis jarak *Euclidean* ($d_E$) pada setiap *seed*.
  - [ ] Agregasi lintas 5 *seed*: **minimum**, **rata-rata**, dan **simpangan baku**.
  - [ ] Persentase selisih relatif terhadap *baseline* `S1`: $\frac{L(T)_{S_k} - L(T)_{S_1}}{L(T)_{S_1}} \times 100\%$.
  - [ ] Verifikasi integritas tur: tepat $n$ simpul unik, tanpa subsiklus, kembali ke simpul awal.
- **RM 2 — Efisiensi Waktu Komputasi (detik, timer presisi tinggi mis. `time.perf_counter()`):**
  - [ ] Waktu tahap klasterisasi (termasuk *hardening* pada `S3` & `S4`).
  - [ ] Waktu tahap pembentukan & optimasi tur (*NN* + *2-opt* + *Kruskal*).
  - [ ] Waktu komputasi total.
  - [ ] Agregasi lintas 5 *seed*: **minimum**, **rata-rata**, dan **simpangan baku**.
- **Analisis Pelengkap:**
  - [ ] Analisis *trade-off* kualitas panjang tur $L(T)$ vs. waktu komputasi.
  - [ ] Catatan diagnostik klaster (jumlah klaster tak kosong, ukuran klaster min/maks, jumlah iterasi hingga konvergen/$t_{\max}$).
  - [ ] Visualisasi kurva *Elbow* dan gambar rekonstruksi garis tunggal *Mona Lisa* & *Van Gogh*.

---

## 4. Bank 6 Pertanyaan Tajam Dosen Penguji & Poin Jawaban

### Q1. Mengapa pembaruan *centroid* pada skenario jarak *Manhattan* (`S2`, `S4`) tetap memakai rata-rata / rata-rata tertimbang, bukan *median* atau *weighted median* seperti Rustam & Usman (2025)? Bagaimana jaminan konvergensinya?
- **Jawaban jujur & akademis:**
  - Akui secara lugas bahwa secara analitik rata-rata / rata-rata tertimbang hanya merupakan peminimum eksak untuk kuadrat jarak *Euclidean* ($\ell_2^2$), sedangkan pada jarak *Manhattan* ($\ell_1$) ia bersifat **heuristik pembaruan pusat klaster standar**.
  - **Alasan desain:** Jika kita sekaligus mengganti estimator *centroid* menjadi *weighted median*, maka variabel perlakuan menjadi tercampur (*confounded*) antara efek metrik jarak dan efek estimator pusat klaster. Mempertahankan *centroid* standar menjaga kemurnian isolasi matriks $2 \times 2$ (*K-Means*/FCM standar $\times$ $\ell_2$/$\ell_1$).
  - **Jaminan berhenti:** Karena penurunan monoton fungsi objektif tidak dijamin secara analitik pada $\ell_1$, proposal menetapkan batas iterasi maksimum $t_{\max} = 100$ pada kedua algoritma agar iterasi pasti berhenti. Penggunaan *weighted median* dicatat sebagai potensi pengembangan lanjutan yang baik.

### Q2. Mengapa evaluasi total panjang tur akhir $L(T)$ untuk `S2` dan `S4` tetap dihitung dengan jarak *Euclidean*, bukan *Manhattan*? Bukankah itu merugikan metrik $\ell_1$?
- **Jawaban jujur & akademis:**
  - Tujuan akhir *TSP Art* adalah menggambar lintasan garis lurus kontinu pada bidang citra 2D (atau lintasan kepala bordir/laser pada bidang fisik), sehingga panjang fisik garis yang sebenarnya diukur dengan jarak *Euclidean*.
  - Apabila `S1`/`S3` dievaluasi dengan $\ell_2$ dan `S2`/`S4` dievaluasi dengan $\ell_1$, nilainya tidak bisa dibandingkan secara adil karena untuk pasangan titik yang sama selalu berlaku $d_M(p, q) \ge d_E(p, q)$.
  - Peran jarak *Manhattan* di sini adalah **membentuk partisi klaster** yang lebih tahan terhadap pencilan spasial; lalu kita menguji secara empiris apakah partisi hasil $\ell_1$ tersebut menghasilkan tur *Euclidean* yang lebih baik atau tidak.

### Q3. Mengapa nilai $K$ optimal ditentukan hanya lewat metode *Elbow* berbasis *K-Means* *Euclidean*, lalu dipakai seragam untuk FCM dan *Manhattan*? Mengapa tidak tiap skenario dicari $K$ optimalnya sendiri?
- **Jawaban jujur & akademis:**
  - Nilai $K$ secara langsung mengontrol ukuran rata-rata klaster ($\approx n/K$), yang sangat memengaruhi baik panjang subrute lokal maupun waktu komputasi *NN*/*2-opt*/*Kruskal*.
  - Jika setiap skenario memakai $K$ berbeda, kita tidak bisa menyimpulkan apakah perbedaan $L(T)$ dan waktu berasal dari algoritma klasterisasi/metrik jarak atau semata-mata karena jumlah klasternya berbeda.
  - Pemilihan *Elbow* berbasis *K-Means* $\ell_2$ mengikuti prosedur *baseline* Sulistia dkk. (2025) dan dibuat objektif dengan prinsip *Kneedle* (jarak tegak lurus maksimum), sehingga keempat skenario diuji pada kondisi $K$ yang setara (*controlled experiment*).

### Q4. Bagaimana jika *hardening* pada FCM menghasilkan klaster kosong atau klaster berisi 1 titik? Dan apakah FCM pada $120{.}000$ titik benar-benar layak dijalankan di laptop biasa?
- **Jawaban jujur & akademis:**
  - **Penanganan *edge case* sudah eksplisit di Bab II & III:** Klaster kosong ($\lvert C_j \rvert = 0$) diabaikan dari tahap perutean; klaster tunggal ($\lvert C_j \rvert = 1$) tidak melewati *NN*/*2-opt*, melainkan langsung masuk sebagai simpul penghubung di tahap *Kruskal*.
  - **Kelayakan memori & waktu:** Pada $n = 120{.}000$ dan kandidat maksimum $K = 500$ bertipe `float64`, matriks partisi $U$ hanya membutuhkan $\approx 480\text{ MB}$ ($< 500\text{ MB}$), jauh di bawah spesifikasi minimum RAM 8 GB. Selain itu, iterasi dibatasi $t_{\max} = 100$ dan *2-opt* dipercepat dengan vektorisasi NumPy serta *candidate list*, sehingga layak selesai di komputer pribadi.

### Q5. Mengapa penelitian ini hanya menggunakan 2 data uji (*Mona Lisa* & *Van Gogh*) dan 1 nilai *fuzzifier* ($w=2$) tanpa variasi $w$ atau data uji ketiga (*Venus*)?
- **Jawaban jujur & akademis:**
  - **Pemilihan 2 data uji:** *Mona Lisa* ($100{.}000$ titik) dan *Van Gogh* ($120{.}000$ titik) adalah *benchmark* standar yang sama-sama digunakan oleh Xu & Lan (2023) dan Sulistia dkk. (2025), serta sudah merepresentasikan variasi kerapatan spasial citra. Dengan 4 skenario $\times$ 5 *random seed* $\times$ 2 data uji = 40 eksperimen penuh (belum termasuk pencarian *Elbow*), pembatasan 2 data uji menjaga durasi pengerjaan tetap realistis dalam 4 bulan.
  - **Penetapan $w=2$:** Nilai $w=2$ adalah standar baku pada literatur FCM (Soetrisno dkk., 2022) dan fokus penelitian ini adalah matriks $2 \times 2$ (metode klasterisasi $\times$ metrik jarak), bukan *hyperparameter tuning* FCM.

### Q6. Di Bab I disebutkan manfaat untuk mesin bordir digital dan pengukiran laser. Apakah tur *TSP Art* ini langsung siap dikirim ke mesin? Dan mengapa tidak membandingkannya dengan *solver* TSP canggih seperti *Lin-Kernighan* atau *Concorde*?
- **Jawaban jujur & akademis:**
  - **Terkait aplikasi industri:** Tidak langsung siap pakai tanpa penyesuaian. Di Bab I (Manfaat Penelitian) telah ditulis secara hati-hati bahwa hasil penelitian ini berperan sebagai **referensi awal pembangkitan lintasan vektor**, yang untuk implementasi mesin fisik tetap memerlukan penyesuaian kendala perangkat (misalnya panjang jahitan minimum/maksimum, kecepatan kepala laser, atau toleransi kurva).
  - **Terkait *solver* TSP:** Fokus penelitian adalah **mengisolasi pengaruh tahap klasterisasi** (4 kombinasi `S1`–`S4`) di dalam kerangka CTSP yang seragam mengikuti Sulistia dkk. (2025). Menggunakan tahapan perutean yang tetap (*NN* + *2-opt* + *Kruskal*) membuat efek perubahan klasterisasi dan metrik jarak dapat diamati secara bersih dan terukur; pembandingan dengan *solver* metaheuristik/eksak berada di luar ruang lingkup Batasan Masalah.
