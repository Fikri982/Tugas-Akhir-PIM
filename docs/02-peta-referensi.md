# 02 — Peta 11 Referensi & Rambu-Rambu Akurasi Klaim

Dokumen ini memetakan seluruh **11 referensi** yang terdaftar pada `file/daftarPustaka.bib` dan disitasi di Bab I–III ke dalam tiga hierarki peran (**A: Jurnal Acuan Utama [1]**, **B: Jurnal Pendukung Kunci [4]**, **C: Jurnal Pendukung Sekunder [6]**), lengkap dengan rambu-rambu agar tidak terjadi salah kutip atau *overclaim* saat presentasi dan sidang.

---

## Hierarki A — Jurnal Acuan Utama (1)

| Cite Key | Penulis & Tahun | Jurnal & DOI | Peran Spesifik di Bab I–III |
| :--- | :--- | :--- | :--- |
| `xu2023adaptive` | Xu & Lan (2023) | *Electronics*, 12(7), 1681<br>DOI: `10.3390/electronics12071681` | **Acuan utama dekomposisi skala besar & gap riset.** Membuktikan *clustering-based TSP* pada *Art TSPs* Waterloo (*Mona Lisa*, *Van Gogh*) menekan kompleksitas ke $\mathcal{O}(n \log n)$–$\mathcal{O}(n^2)$, dan secara eksplisit menyarankan pengujian variasi algoritma klasterisasi selain *K-Means*. |

---

## Hierarki B — Jurnal Pendukung Kunci (4)

| Cite Key | Penulis & Tahun | Jurnal & DOI | Peran Spesifik di Bab I–III |
| :--- | :--- | :--- | :--- |
| `kenger2023clustering` | Kenger, Kenger, Özceylan, & Mrugalska (2023) | *IEEE Access*, 11, 134446–134459<br>DOI: `10.1109/ACCESS.2023.3333753` | **Justifikasi komparasi FCM vs. *K-Means* & *hardening*.** Menunjukkan ketahanan FCM yang lebih baik terhadap *noise*/pencilan dibanding *K-Means*, serta menjadi rujukan konversi matriks *fuzzy* menjadi klaster tegas melalui *defuzzification* keanggotaan maksimum (*hardening*). |
| `rustam2025novel` | Rustam & Usman (2025) | *IEEE Access*, 13, 190964–190979<br>DOI: `10.1109/ACCESS.2025.3629679` | **Landasan metrik jarak *Manhattan* ($\ell_1$).** Membuktikan secara teoretis dan empiris bahwa jarak $\ell_1$ lebih tahan terhadap pencilan dibanding $\ell_2$ tanpa meningkatkan kompleksitas asimtotik komputasi; mendasari skenario `S2` dan `S4`. |
| `baniasadi2020transformation` | Baniasadi, Foumani, Smith-Miles, & Ejov (2020) | *European Journal of Operational Research*, 285(2), 444–457<br>DOI: `10.1016/j.ejor.2020.01.053` | **Formulasi matematis formal CTSP.** Merumuskan CTSP sebagai perluasan satu lapis TSP klasik dengan kendala kunjungan berurutan seluruh simpul dalam satu klaster sebelum berpindah ke klaster lain (Bab I & II). |
| `sulistia2025solving` | Sulistia, Irwansyah, & Marwan (2025) | *Int. J. Computing Science and Applied Mathematics*, 11(1), 9–13<br>DOI: `10.12962/j24775401.ijcsam.v11i1.4311` | **Acuan skema operasional *baseline* (`S1`).** Menyediakan alur CTSP (*Elbow* $\to$ *K-Means* $\ell_2$ $\to$ *NN* $\to$ *2-opt* $\to$ *Kruskal*) pada data *Mona Lisa*, *Van Gogh*, dan *Venus*; sekaligus menunjukkan celah bahwa baru 1 konfigurasi klasterisasi+metrik yang diuji. |

---

## Hierarki C — Jurnal Pendukung Sekunder (6)

| Cite Key | Penulis & Tahun | Jurnal & DOI | Peran Spesifik di Bab I–III |
| :--- | :--- | :--- | :--- |
| `magne2026single` | Magne, Binninger, Wiersma, & Sorkine-Hornung (2026) | *Computer Graphics Forum*, 45, e70502<br>DOI: `10.1111/cgf.70502` | **Relevansi aplikatif *TSP Art*.** Menunjukkan pemanfaatan *single-line drawing* berbasis TSP dalam grafika komputer dan fabrikasi fisik seperti mesin bordir digital (*digital embroidery*) dan pengukiran laser (*laser engraving*) (Bab I & II). |
| `fadda2023heterogeneous` | Fadda, Mancini, Serra, & Fancello (2023) | *Computers & Operations Research*, 149, 106024<br>DOI: `10.1016/j.cor.2022.106024` | **Justifikasi ledakan kombinatorik metode eksak.** Memperkuat argumen bahwa pada masalah perutean graf berskala besar (kasus armada heterogen), metode eksak tidak efisien secara waktu komputasi (Bab I & II). |
| `orozco2025glcm` | Orozco del Castillo, Abreu-Torres, Hernández-Gómez, & Ortiz-Alemán (2025) | *Geofísica Internacional*, 64(4), 1803–1814<br>DOI: `10.22201/igeof.2954436xe.2025.64.4.1833` | **Mekanisme & kelemahan *K-Means*.** Menguraikan klasterisasi *K-Means* berbasis *centroid* rata-rata aritmetika sekaligus menegaskan kerentanannya terhadap pencilan, inisialisasi pusat awal, dan penentuan jumlah klaster (Bab I & II). |
| `soetrisno2022texture` | Soetrisno, Sulistyaningrum, & Bifawa'idati (2022) | *Int. J. Computing Science and Applied Mathematics*, 8(1), 1–4<br>DOI: `10.12962/j24775401.v8i1.9588` | **Acuan formulasi matematis FCM.** Menjadi rujukan rumus matriks derajat keanggotaan $U$, parameter pembobot baku $w = 2$, pembaruan *centroid* tertimbang, serta kriteria konvergensi iteratif FCM di Bab II–III. |
| `gumiwang2023perbandingan` | Gumiwang, Zahhar, & Maulana (2023) | *Jurnal Manajemen Informatika Jayakarta*, 3(1), 21–26<br>DOI: `10.52362/jmijayakarta.v3i1.992` | **Kontras partisi *hard* vs. *soft* pada citra.** Menunjukkan bahwa *K-Means* (*hard clustering*) dan *Fuzzy C-Means* (*soft clustering*) menghasilkan karakteristik batas partisi yang berbeda secara signifikan dalam memisahkan objek dan latar belakang citra (Bab I & II). |
| `yuliza2026heterogeneous` | Yuliza, Dewi, Octarina, & Indrawati (2026) | *Limits: Journal of Mathematics and Its Applications*, 23(2), 311–323<br>DOI: `10.12962/limits.v23i2.8956` | **Justifikasi heuristik *Nearest Neighbor*.** Membuktikan bahwa *Nearest Neighbor* efektif dan efisien dalam menekan total jarak tempuh pada perutean nyata berskala besar sehingga waktu komputasi tetap realistis (Bab I, II, & III). |

---

## Rambu-Rambu Akurasi Klaim (Anti Salah Kutip saat Sidang)

1. **`rustam2025novel` (Rustam & Usman, 2025):**
   - **Yang benar:** Rustam & Usman menggabungkan jarak *Manhattan* ($\ell_1$) dengan estimator ***weighted median*** pada kerangka modifikasi FCM, dan membuktikan ketahanan $\ell_1$ terhadap *outlier* tanpa menaikkan kompleksitas asimtotik.
   - **Jangan sampai salah:** Proposal kita **tidak** mengimplementasikan *weighted median*. Kita sengaja mempertahankan *centroid* standar (rata-rata / rata-rata tertimbang) dan hanya mengganti fungsi jarak $d(x_i, v_j)$ agar isolasi desain $2 \times 2$ tetap murni.
2. **`gumiwang2023perbandingan` (Gumiwang dkk., 2023):**
   - **Yang benar:** Membahas segmentasi citra (memisahkan objek dan latar belakang) dan menunjukkan perbedaan karakteristik partisi antara *K-Means* dan *FCM*.
   - **Jangan sampai salah:** Gumiwang dkk. tidak membahas TSP/CTSP dan tidak mengklaim FCM selalu menghasilkan tur lebih pendek atau waktu lebih cepat.
3. **`sulistia2025solving` (Sulistia dkk., 2025):**
   - **Yang benar:** Menggunakan 3 data uji (*Mona Lisa*, *Van Gogh*, *Venus*) dengan konfigurasi tunggal (*Elbow* + *K-Means* $\ell_2$ + *NN* + *2-opt* + *Kruskal*).
   - **Jangan sampai salah:** Proposal kita membatasi pada 2 data uji (*Mona Lisa* dan *Van Gogh*), bukan 3, demi efisiensi waktu komputasi dan fokus komparasi 4 skenario $\times$ 5 *seed*.
4. **`magne2026single` (Magne dkk., 2026):**
   - **Yang benar:** Menggunakan TSP sebagai inisialisasi lintasan kurva vektor untuk *single-line drawing* dengan penerapan fabrikasi (*digital embroidery*, *laser engraving*).
   - **Jangan sampai salah:** Di manfaat penelitian kita, hasil tur adalah **referensi awal lintasan vektor**; penerapan langsung ke mesin fisik tetap memerlukan penyesuaian kendala fisik perangkat (mis. batas kelengkungan, kecepatan jarum/laser, *overlapping* benang).
5. **`fadda2023heterogeneous` & `yuliza2026heterogeneous`:**
   - **Yang benar:** Keduanya berasal dari domain *Heterogeneous Fleet Vehicle Routing Problem* (HFVRP / logistik). Keduanya dikutip secara spesifik untuk justifikasi umum: (a) ketidakefisienan metode eksak pada graf besar (`fadda2023heterogeneous`) dan (b) efisiensi heuristik *Nearest Neighbor* (`yuliza2026heterogeneous`).
6. **`xu2023adaptive` (Xu & Lan, 2023):**
   - **Yang benar:** Mengembangkan *adaptive layered clustering* dengan *Improved Genetic Algorithm*, menunjukkan rentang kompleksitas $\mathcal{O}(n \log n)$–$\mathcal{O}(n^2)$ pada *Art TSPs*, dan menyarankan pengujian algoritma klasterisasi selain *K-Means*.
   - **Jangan sampai salah:** Kita tidak memakai *Genetic Algorithm* milik Xu & Lan, melainkan alur heuristik *NN* + *2-opt* + *Kruskal* milik Sulistia dkk. (2025).
