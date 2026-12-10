# 01 — Konsep & Formulasi Matematika

Dokumen ini merangkum alur konseptual, desain eksperimen $2 \times 2$, seluruh persamaan inti pada Bab II–III, catatan metodologis penting terkait pembaruan *centroid* pada metrik $\ell_1$, serta daftar simbol utama yang konsisten dengan `Inti/bab 2.tex`, `Inti/bab 3.tex`, dan `Inti/daftar simbol.tex`.

---

## 1. Alur Konsep: TSP $\to$ TSP Art $\to$ CTSP

1. ***Traveling Salesman Problem* (TSP):**
   Dimodelkan pada graf lengkap berbobot $G = (\mathcal{V}, \mathcal{E})$ dengan $\mathcal{V} = \{1, 2, \ldots, n\}$ dan $\mathcal{E} = \{(i, j) \mid i, j \in \mathcal{V},\, i \neq j\}$. Setiap simpul $i$ berkorespondensi dengan titik $x_i = (x_{i1}, x_{i2}) \in \mathbb{R}^2$, dan setiap sisi memiliki bobot nonnegatif $d_{ij} = d_E(x_i, x_j)$. Tujuannya adalah mencari siklus Hamilton $T = (\pi_1, \pi_2, \ldots, \pi_n, \pi_1)$ yang meminimumkan total panjang tur:
   $$L(T) = \sum_{r=1}^{n-1} d_{\pi_r, \pi_{r+1}} + d_{\pi_n, \pi_1}$$
2. ***TSP Art*:**
   Titik koordinat $\{x_1, \ldots, x_n\}$ berasal dari representasi titik (*stippling*) suatu citra. Tur terpendek $T$ membentuk ilustrasi garis tunggal kontinu (*single-line drawing*) yang menyerupai citra aslinya (area gelap/detail memiliki kerapatan titik tinggi; latar belakang lebih renggang).
3. ***Clustered Traveling Salesman Problem* (CTSP):**
   Karena $n$ sangat besar ($100{.}000$–$120{.}000$ titik), penyelesaian eksak memicu ledakan kombinatorik. CTSP mempartisi $\mathcal{V}$ menjadi $K$ klaster saling lepas:
   $$\mathcal{V} = C_1 \cup C_2 \cup \cdots \cup C_K, \quad C_j \cap C_\ell = \emptyset \ (j \neq \ell), \quad C_j \neq \emptyset$$
   dengan kendala bahwa seluruh simpul dalam satu klaster $C_j$ harus dikunjungi secara berurutan sebelum berpindah ke klaster lain. Dekomposisi ini memecah masalah global menjadi subrute lokal per klaster lalu penyambungan antarklaster, sehingga kompleksitas komputasi dapat ditekan ke rentang $\mathcal{O}(n \log n)$ hingga $\mathcal{O}(n^2)$.

---

## 2. Desain Eksperimen Matriks $2 \times 2$ (`S1`–`S4`)

Tahap penentuan $K$ (*Elbow*), pembentukan subrute (*Nearest Neighbor*), optimasi lokal (*2-opt*), penyambungan antarklaster (*Kruskal*), dan evaluasi panjang tur ($d_E$) dibuat **seragam** agar perbedaan kinerja murni mencerminkan kombinasi metode klasterisasi dan metrik jarak.

| Kode | Metode Klasterisasi | Metrik Jarak | Peran dalam Eksperimen |
| :-: | :--- | :--- | :--- |
| **S1** | *K-Means* | *Euclidean* ($\ell_2$) | **Baseline** (mengikuti skema operasional Sulistia dkk., 2025). |
| **S2** | *K-Means* | *Manhattan* ($\ell_1$) | Menguji dampak jarak $\ell_1$ (Rustam & Usman, 2025) pada *hard clustering*. |
| **S3** | *Fuzzy C-Means* ($w=2$) | *Euclidean* ($\ell_2$) | Menguji dampak *soft clustering* + *hardening* pada jarak $\ell_2$. |
| **S4** | *Fuzzy C-Means* ($w=2$) | *Manhattan* ($\ell_1$) | Menguji kombinasi *soft clustering* + *hardening* + jarak $\ell_1$. |

---

## 3. Persamaan Inti & Penjelasan Intuitif

### 3.1 Metrik Jarak: *Euclidean* ($\ell_2$) vs. *Manhattan* ($\ell_1$)

Untuk dua titik $p = (p_1, p_2) \in \mathbb{R}^2$ dan $q = (q_1, q_2) \in \mathbb{R}^2$:

- **Jarak *Euclidean* ($\ell_2$):**
  $$d_E(p, q) = \sqrt{(p_1 - q_1)^2 + (p_2 - q_2)^2}$$
  Mengukur jarak garis lurus terpendek. Komponen kuadrat memberi **penalti kuadratik** terhadap selisih koordinat besar, sehingga lebih sensitif terhadap pencilan lokal.
- **Jarak *Manhattan* ($\ell_1$):**
  $$d_M(p, q) = \lvert p_1 - q_1 \rvert + \lvert p_2 - q_2 \rvert$$
  Menjumlahkan selisih mutlak tiap sumbu. Respons **linear** terhadap simpangan koordinat membuatnya lebih tahan terhadap pencilan spasial, dengan kompleksitas tetap $\mathcal{O}(1)$ per pasangan titik di $\mathbb{R}^2$ (setara $\ell_2$).

> **Prinsip Kesetaraan Evaluasi:** Meskipun tahap klasterisasi menguji $d_E$ dan $d_M$, bobot sisi $d_{ij} = d_E(x_i, x_j)$ dan evaluasi total panjang tur akhir $L(T)$ **tetap memakai jarak *Euclidean*** agar panjang fisik lintasan garis tunggal pada bidang citra 2D sebanding antarskenario.

### 3.2 Penentuan Jumlah Klaster: Metode *Elbow* + *Kneedle*

Menentukan jumlah klaster optimal $K$ secara seragam untuk `S1`–`S4` per data uji berbasis *K-Means* ($\ell_2$):
$$\mathrm{SSE}(K) = \sum_{j=1}^{K} \sum_{i \in C_j} \bigl(d_E(x_i, v_j)\bigr)^2$$

- **Intuisi:** Semakin besar $K$, nilai $\mathrm{SSE}(K)$ selalu turun. Titik siku (*elbow*) adalah nilai $K$ ketika laju penurunan SSE mulai melandai signifikan.
- **Penentuan Objektif (*Kneedle*):** Pada rentang kandidat $K \in \{50, 100, 150, \ldots, 500\}$, titik siku dipilih sebagai titik dengan **jarak tegak lurus maksimum** terhadap garis lurus yang menghubungkan kedua ujung kurva SSE.

### 3.3 Algoritma *K-Means* (*Hard Clustering*)

Memetakan setiap simpul $x_i$ secara tegas ke tepat satu klaster $C_j$:

- **Fungsi objektif baku:**
  $$J_{\mathrm{KM}} = \sum_{j=1}^{K} \sum_{i \in C_j} \bigl(d(x_i, v_j)\bigr)^2$$
- **Langkah 1 — Penugasan klaster (*assignment*):**
  $$c(x_i) = \arg\min_{1 \le j \le K} d(x_i, v_j)$$
- **Langkah 2 — Pembaruan pusat klaster (*centroid*):**
  $$v_j = \frac{1}{\lvert C_j \rvert} \sum_{i \in C_j} x_i$$
- **Kriteria berhenti:** Keanggotaan klaster tidak lagi berubah atau tercapai batas iterasi maksimum $t_{\max} = 100$.

### 3.4 Algoritma *Fuzzy C-Means* (FCM — *Soft Clustering*) & *Hardening*

Setiap titik $x_i$ memiliki derajat keanggotaan $u_{ij} \in [0, 1]$ terhadap tiap klaster $j$ dengan kendala $\sum_{j=1}^{K} u_{ij} = 1$. Parameter pembobot (*fuzzifier*) ditetapkan $w = 2$.

- **Fungsi objektif:**
  $$J_{\mathrm{FCM}} = \sum_{i=1}^{n} \sum_{j=1}^{K} u_{ij}^{w} \bigl(d(x_i, v_j)\bigr)^2$$
- **Pembaruan pusat klaster tertimbang:**
  $$v_j = \frac{\sum_{i=1}^{n} u_{ij}^{w} x_i}{\sum_{i=1}^{n} u_{ij}^{w}}$$
- **Pembaruan derajat keanggotaan:**
  $$u_{ij} = \left[ \sum_{\ell=1}^{K} \left( \frac{d(x_i, v_j)}{d(x_i, v_\ell)} \right)^{\frac{2}{w-1}} \right]^{-1}, \quad d(x_i, v_\ell) > 0$$
  *Kasus khusus:* jika $d(x_i, v_j) = 0$, tetapkan $u_{ij} = 1$ dan $u_{i\ell} = 0$ untuk $\ell \neq j$. (Untuk $w=2$, eksponen $\frac{2}{w-1} = 2$.)
- **Kriteria berhenti:** $\max_{i,j} \lvert u_{ij}^{(t)} - u_{ij}^{(t-1)} \rvert < \varepsilon$ (dengan $\varepsilon = 10^{-4}$) atau mencapai $t_{\max} = 100$.
- ***Defuzzification* / *Hardening*:** Karena CTSP mensyaratkan klaster saling lepas, matriks $U$ dikonversi menjadi klaster tegas melalui aturan keanggotaan maksimum:
  $$c(x_i) = \arg\max_{1 \le j \le K} u_{ij}$$
- **Penanganan *Edge Case* pasca-*Hardening*:**
  - **Klaster kosong ($\lvert C_j \rvert = 0$):** diabaikan; tahap perutean hanya memproses klaster tak kosong.
  - **Klaster tunggal ($\lvert C_j \rvert = 1$):** tidak memerlukan penyusunan subrute lokal (*NN*/*2-opt*), melainkan langsung menjadi simpul penghubung pada tahap *Kruskal*.

### 3.5 Tahap Pembentukan & Optimasi Tur (Seragam `S1`–`S4`)

1. ***Nearest Neighbor* (NN):**
   Pada setiap klaster tak kosong dengan $\lvert C_j \rvert \ge 2$, mulai secara deterministik dari **simpul terdekat terhadap pusat klaster $v_j$**, lalu secara *greedy* kunjungi simpul terdekat (jarak $d_E$) yang belum dikunjungi hingga membentuk lintasan terbuka. Cepat, tetapi rawan persilangan segmen di akhir klaster.
2. ***2-opt* (Pencarian Lokal):**
   Memilih dua sisi tak bersebelahan $(a, b)$ dan $(c, d)$ dalam subrute, lalu menukarnya menjadi $(a, c)$ dan $(b, d)$ (serta membalik urutan segmen di antaranya) apabila:
   $$d_E(x_a, x_c) + d_E(x_b, x_d) < d_E(x_a, x_b) + d_E(x_c, x_d)$$
   Diulang hingga tidak ada perbaikan lagi (atau batas iterasi lokal tercapai). Efektif menghilangkan persilangan garis.
3. ***Kruskal* (Penyambungan Antarklaster):**
   Klaster dengan $\lvert C_j \rvert \ge 2$ menyumbang 2 simpul ujung (awal dan akhir subrute); klaster tunggal ($\lvert C_j \rvert = 1$) menyumbang 1 simpul penghubung. Semua kandidat sisi penghubung antarklaster diurutkan dari jarak $d_E$ terpendek ke terpanjang, lalu ditambahkan satu per satu selama:
   - derajat setiap simpul ujung tidak melebihi $2$, dan
   - tidak membentuk siklus prematur sebelum seluruh klaster tergabung.
   Setelah semua subrute menyatu menjadi satu lintasan utuh, dua simpul ujung tersisa dihubungkan untuk menutup tur $T$.

---

## 4. Catatan Krusial: Mengapa *Centroid* Standar pada $\ell_1$ Bersifat Heuristik & Membutuhkan $t_{\max}$?

Ini adalah poin matematis paling tajam di Bab II yang wajib dipahami tuntas:

1. **Sifat Analitik pada $\ell_2$ vs. $\ell_1$:**
   - Pada kuadrat jarak *Euclidean* ($\ell_2^2$), turunan fungsi objektif $J_{\mathrm{KM}}$ dan $J_{\mathrm{FCM}}$ terhadap $v_j$ bernilai nol tepat di **rata-rata aritmetika** (*K-Means*) dan **rata-rata tertimbang** (FCM). Artinya, rumus pembaruan *centroid* standar adalah **solusi minimum analitik eksak**, sehingga nilai fungsi objektif dijamin turun monoton di setiap iterasi.
   - Pada jarak *Manhattan* ($\ell_1$), rumus rata-rata / rata-rata tertimbang **bukan** peminimum eksak dari fungsi objektif berbasis $\ell_1$ (peminimum eksaknya berkaitan dengan *median* / *weighted median*). Oleh karena itu, ketika dipasangkan dengan $d_M$, pembaruan *centroid* standar berperan sebagai **heuristik pembaruan pusat klaster standar**.
2. **Konsekuensi Konvergensi $\implies$ Wajib $t_{\max}$:**
   Karena penurunan monoton fungsi objektif tidak dijamin secara analitik pada $\ell_1$, algoritma berpotensi berosilasi kecil di sekitar solusi. Penetapan batas iterasi maksimum $t_{\max} = 100$ (pada *K-Means* dan FCM) **menjamin algoritma selalu berhenti dalam waktu terhingga**.
3. **Alasan Metodologis (Isolasi Desain $2 \times 2$):**
   Meskipun Rustam & Usman (2025) menggabungkan jarak *Manhattan* dengan *weighted median* pada modifikasi FCM, penelitian ini sengaja mempertahankan pembaruan *centroid* standar dan hanya mengganti fungsi jarak $d(x_i, v_j)$ ($d_E$ vs. $d_M$). Tujuannya agar desain $2 \times 2$ **mengisolasi secara setara** pengaruh metode klasterisasi standar (*K-Means* vs. FCM) dan metrik jarak tanpa mencampurkan variabel perubahan estimator *centroid*.

---

## 5. Tabel Ringkas Simbol Utama

| Simbol | Arti / Definisi |
| :---: | :--- |
| $\mathbb{R},\, \mathbb{R}^2$ | Himpunan bilangan real; ruang koordinat dua dimensi |
| $G = (\mathcal{V}, \mathcal{E})$ | Graf lengkap berbobot dengan himpunan simpul $\mathcal{V}$ dan himpunan sisi $\mathcal{E}$ |
| $n$ | Jumlah titik/simpul pada data uji *TSP Art* ($100{.}000$ atau $120{.}000$) |
| $x_i$ | Vektor koordinat 2D titik ke-$i$, yaitu $(x_{i1}, x_{i2}) \in \mathbb{R}^2$ |
| $d_{ij}$ | Bobot jarak *Euclidean* pada sisi $(i, j) \in \mathcal{E}$, yaitu $d_E(x_i, x_j)$ |
| $T,\, \pi_r,\, L(T)$ | Tur tertutup (siklus Hamilton); simpul urutan ke-$r$ dalam $T$; total panjang tur berbasis $d_E$ |
| $\ell_1,\, \ell_2$ | Norma Minkowski orde satu (*Manhattan*) dan orde dua (*Euclidean*) pada $\mathbb{R}^2$ |
| $d_E(p,q),\, d_M(p,q),\, d(p,q)$ | Jarak *Euclidean*, jarak *Manhattan*, dan fungsi metrik jarak umum ($d_E$ atau $d_M$) |
| $K,\, C_j,\, \lvert C_j \rvert$ | Jumlah klaster; himpunan indeks simpul klaster ke-$j$; banyaknya titik dalam $C_j$ |
| $v_j,\, c(x_i)$ | Vektor pusat klaster (*centroid*) ke-$j$; indeks klaster tegas bagi titik $x_i$ |
| $\mathrm{SSE}(K)$ | *Sum of Squared Errors* untuk $K$ klaster pada metode *Elbow* |
| $J_{\mathrm{KM}},\, J_{\mathrm{FCM}}$ | Fungsi objektif algoritma *K-Means* dan *Fuzzy C-Means* |
| $U,\, u_{ij}$ | Matriks partisi *fuzzy* ($n \times K$); derajat keanggotaan titik $x_i$ ke klaster $j$ |
| $w$ | Parameter pembobot (*fuzzifier*) pada FCM ($w = 2$) |
| $t,\, t_{\max},\, \varepsilon$ | Indeks iterasi; batas iterasi maksimum ($100$); toleransi konvergensi FCM ($10^{-4}$) |
| $\mathcal{O}(\cdot)$ | Notasi kompleksitas waktu komputasi asimtotik |
