# Panduan Presentasi & Naskah Bicara Per Slide (*Speaking Script*)

> **Berkas Acuan:** Disusun 100% selaras dengan isi aktual terbaru 16 *slide* pada [PPT_Muhammad Fikri Hidayat.pptx](../presentasi/PPT_Muhammad%20Fikri%20Hidayat.pptx) (Slide 1–13 utama + Backup Slide B1–B3 tersembunyi di Slide 14–16).
>
> **Cara Pakai:** Jangan menghafal kalimat kata per kata. Pahami dulu bagian **Inti yang Perlu Dipahami**, lalu gunakan **Contoh Kalimat Presentasi** sebagai alur bicara natural saat latihan dengan *timer*.

---

## Ringkasan Peta Waktu Presentasi (Target: 10–12 Menit)

| Slide | Judul Aktual di Layar | Fokus Utama | Alokasi Waktu |
| :---: | :--- | :--- | :---: |
| **1** | Perbandingan *K-Means* dan *Fuzzy C-Means* dengan Jarak *Euclidean* dan *Manhattan* pada *Clustered TSP Art* | Pembuka, identitas, dan gambaran visual *Mona Lisa* | 0:30 |
| **2** | Mengapa *TSP Art* Membutuhkan Dekomposisi CTSP? | Latar belakang: *stippling*, ledakan kombinatorik, 3 tahap CTSP | 1:00 |
| **3** | *Research Gap*: Kerapatan Heterogen dan Matriks $2 \times 2$ | Celah penelitian & peta 4 sel (1 *baseline* + 3 belum diuji) | 1:00 |
| **4** | Rumusan Masalah dan Tujuan Penelitian | 2 RM berpasangan langsung dengan 2 Tujuan | 0:45 |
| **5** | Batasan Masalah dan Manfaat Penelitian | 3 batas pengunci keadilan eksperimen + manfaat keilmuan & praktis | 0:45 |
| **6** | Tinjauan Pustaka: 11 Referensi Kunci | Sintesis 4 klaster tema (bukan absen nama) + posisi riset | 0:45 |
| **7** | Formulasi Matematis: Metrik Jarak, *K-Means*, dan *Fuzzy C-Means* | Rumus $\ell_2$ vs. $\ell_1$, *K-Means* vs. FCM + *hardening* & *centroid* standar | 1:15 |
| **8** | Metodologi: Data Uji dan Alur 4 Langkah CTSP | *Dataset* Waterloo + 2 kartu kontrol eksperimen + 4 langkah *pipeline* | 1:00 |
| **9** | *Flowchart* 6 Tahap dan Matriks Eksperimen S1–S4 | Alur kerja 6 tahap, tabel S1–S4, 4 parameter terkunci, 40 eksekusi | 1:00 |
| **10** | Metrik Evaluasi (RM 1–2) dan Kelayakan Penelitian | Evaluasi $L(T)$ & *runtime* + kelayakan RAM $< 500$ MB & akselerasi *2-opt* | 0:55 |
| **11** | Target Kegiatan, Keluaran, dan *Milestone* | Peta target bulanan (Bulan 1–4) dan *milestone* M1–M4 | 0:45 |
| **12** | Jadwal Pelaksanaan Penelitian (4 Bulan / 16 Minggu) | *Gantt Chart* mingguan (Tabel 3.2) & porsi terbesar M5–M10 | 0:45 |
| **13** | TERIMA KASIH | Penutup ringkas proposal & membuka sesi tanya-jawab | 0:30 |
| **Total** | **13 Slide Utama** | **Pas untuk sesi presentasi kelas PIM** | **~10:55** |

### Aturan Panggil *Backup Slide* saat Sesi Q&A (Slide 14–16)
Slide 14, 15, dan 16 sudah diatur **tersembunyi (*Hidden Slide*)** di PowerPoint, sehingga saat presentasi utama mencapai Slide 13, tayangan akan langsung berhenti rapi tanpa membocorkan *backup slide*.

Saat dosen mengajukan pertanyaan kritis pada sesi Q&A, Anda **tidak perlu keluar dari mode *Slide Show***—cukup ketik angka *slide* di papan ketik lalu tekan **`Enter`**:
- Ketik **`14` + `Enter`** $\rightarrow$ Lompat ke **Backup B1** (*Centroid* standar pada $\ell_1$ & $t_{\max} = 100$).
- Ketik **`15` + `Enter`** $\rightarrow$ Lompat ke **Backup B2** (Evaluasi $L(T)$ berbasis $\ell_2$ & $K$ seragam *Elbow*+*Kneedle*).
- Ketik **`16` + `Enter`** $\rightarrow$ Lompat ke **Backup B3** (Kelayakan memori 120K, akselerasi *2-opt*, & *edge case* *hardening*).
- Ketik **`13` + `Enter`** $\rightarrow$ Kembali ke halaman **Terima Kasih** setelah selesai menjawab.

---

## Panduan Per Slide (Slide 1 s.d. Slide 13)

### Slide 1 — Judul Proposal & Ilustrasi *Mona Lisa* (0:30)

1. **Yang Tampil di Layar**
   Judul lengkap proposal, identitas penyusun (*Muhammad Fikri Hidayat | NRP 5002241119*), dosen pengampu (*Dr. Dwi Ratna Sulistyaningrum, S.Si., M.T.*), label *Proposal Tugas Akhir | Penulisan Ilmiah Matematika (Kelas A)*, serta gambar ilustrasi *TSP Art Mona Lisa (100K titik)* dari University of Waterloo di sisi kanan.
2. **Inti yang Perlu Dipahami**
   Slide ini bertugas langsung memancing perhatian audiens: tunjukkan gambar *Mona Lisa* di kanan agar dosen dan teman sekelas langsung menangkap apa itu *TSP Art*—lukisan yang digambar hanya dengan **satu garis menyambung tanpa pernah mengangkat pena**.
3. **Contoh Kalimat Presentasi (*Script* Bicara Natural)**
   > "Selamat pagi/siang Ibu Dwi Ratna dan rekan-rekan sekalian. Perkenalkan, saya Muhammad Fikri Hidayat dengan NRP 5002241119. Hari ini saya akan memaparkan proposal Tugas Akhir saya berjudul *Perbandingan K-Means dan Fuzzy C-Means dengan Jarak Euclidean dan Manhattan pada Clustered TSP Art*. Jika Bapak/Ibu dan teman-teman melihat gambar *Mona Lisa* di sebelah kanan, seluruh lukisan tersebut dibentuk hanya dari satu garis kontinu yang menghubungkan 100.000 titik. Pertanyaannya, bagaimana cara menyusun garis sebanyak itu agar cepat dihitung sekaligus tetap pendek? Mari kita lihat latar belakang masalahnya di slide berikutnya."
4. **Poin Penekanan / Tips Penting**
   - **Rujuk gambar *Mona Lisa* di kanan** sambil menunjuk singkat agar istilah *TSP Art* langsung terasa konkret sejak detik pertama.
   - Jangan membaca nama departemen, fakultas, dan tahun secara kaku; cukup sebut nama, NRP, dan judul dengan tempo tenang.

---

### Slide 2 — Mengapa *TSP Art* Membutuhkan Dekomposisi CTSP? (1:00)

1. **Yang Tampil di Layar**
   Dua ringkasan masalah di atas (*TSP Art* 100.000–120.000 titik; skala besar memicu ledakan kombinatorik) dan tiga kartu alur proses di bawah: **1. *Stippling* Citra**, **2. Partisi $K$ Klaster**, dan **3. Tur Garis Tunggal**.
2. **Inti yang Perlu Dipahami**
   Untuk menggambar 100.000 titik menjadi satu garis terpendek secara langsung, jumlah kemungkinan rutenya meledak luar biasa (komputer tidak akan sanggup menyelesaikannya secara eksak). Solusinya adalah **dekomposisi** (*divide and conquer*): titik-titik dipecah dulu ke dalam $K$ kelompok kecil (klaster), tiap kelompok dibuatkan rute lokalnya, lalu seluruh rute kecil itu disambung menjadi satu garis utuh.
3. **Contoh Kalimat Presentasi (*Script* Bicara Natural)**
   > "Untuk membuat *TSP Art*, sebuah gambar terlebih dahulu diubah menjadi 100.000 hingga 120.000 titik koordinat 2D melalui proses *stippling*—di mana area detail seperti wajah punya titik sangat rapat, sedangkan latar belakang renggang sehingga memunculkan titik-titik terpencil atau *outlier*. Jika kita langsung mencari rute TSP optimal untuk ratusan ribu titik sekaligus, akan terjadi ledakan kombinatorik yang tidak mungkin diselesaikan secara eksak. Oleh karena itu, digunakan pendekatan dekomposisi *Clustered TSP* atau CTSP: titik-titik dipartisi dulu menjadi $K$ klaster saling lepas sehingga kompleksitasnya turun ke $\mathcal{O}(n \log n)$ sampai $\mathcal{O}(n^2)$. Setelah itu, tiap klaster dibuatkan subrute lokal dengan *Nearest Neighbor* dan diperbaiki dengan *2-opt*, lalu seluruh subrute disambungkan memakai algoritma *Kruskal* menjadi satu garis tunggal utuh. Namun, dari alur ini muncul satu celah penting pada tahap klasterisasinya."
4. **Poin Penekanan / Tips Penting**
   - Jelaskan tiga istilah kunci secara singkat dan membumi: ***stippling*** (mengubah citra jadi sebaran titik gelap-terang), **ledakan kombinatorik** (jumlah kemungkinan rute melonjak eksponensial), dan **dekomposisi** (memecah masalah raksasa jadi potongan klaster kecil).
   - Arahkan pandangan audiens dari kiri ke kanan mengikuti kartu **1 $\rightarrow$ 2 $\rightarrow$ 3**.

---

### Slide 3 — *Research Gap*: Kerapatan Heterogen dan Matriks $2 \times 2$ (1:00)

1. **Yang Tampil di Layar**
   Di sisi kiri ada 3 poin argumen (**1. Celah Acuan**, **2. *K-Means* vs. FCM**, **3. *Euclidean* ($\ell_2$) vs. *Manhattan* ($\ell_1$)**). Di sisi kanan ada diagram **Peta Celah Penelitian** berbentuk matriks $2 \times 2$: *K-Means* + $\ell_2$ berlabel **BASELINE (Sulistia dkk., 2025)**, sementara 3 sel lainnya berlabel **BELUM DIUJI pada TSP Art**.
2. **Inti yang Perlu Dipahami**
   Penelitian sebelumnya baru menguji satu kombinasi saja (*K-Means* + jarak *Euclidean*). Padahal, titik-titik *TSP Art* kerapatannya tidak merata (banyak *outlier* di latar). *K-Means* dan jarak $\ell_2$ sama-sama sensitif terhadap *outlier*, sedangkan FCM (*soft clustering* + *hardening*) dan jarak $\ell_1$ lebih tahan terhadap *outlier*—dengan catatan biaya hitung satu pasangan jarak $\ell_1$ dan $\ell_2$ **sama-sama $\mathcal{O}(1)$**.
3. **Contoh Kalimat Presentasi (*Script* Bicara Natural)**
   > "Inilah letak *research gap* penelitian kami. Studi acuan sebelumnya, yaitu Sulistia dkk. (2025), baru menguji satu konfigurasi saja yaitu *K-Means* dengan jarak *Euclidean*, padahal Xu & Lan (2023) secara eksplisit menyarankan pengujian algoritma klasterisasi selain *K-Means* pada *TSP Art*. Karena kerapatan titik *TSP Art* sangat heterogen, pusat klaster *K-Means* rentan tertarik oleh *outlier*, sementara *Fuzzy C-Means* dengan *hardening* lebih tahan terhadap *noise* dan *outlier*. Di sisi metrik jarak, *Euclidean* menguadratkan selisih koordinat sehingga makin sensitif terhadap *outlier*, sedangkan *Manhattan* menghitungnya secara linear sehingga lebih tahan *outlier* dengan kompleksitas komputasi yang tetap setara, yaitu sama-sama $\mathcal{O}(1)$ per pasangan titik. Melihat peta matriks $2 \times 2$ di kanan, tiga dari empat kombinasi belum pernah diuji secara sistematis pada *TSP Art*, sehingga di situlah kami merumuskan masalah penelitian."
4. **Poin Penekanan / Tips Penting**
   - **Tegaskan bahwa $\ell_1$ dan $\ell_2$ sama-sama $\mathcal{O}(1)$** untuk menghitung jarak satu pasang titik 2D—jadi keunggulan $\ell_1$ bukan sekadar "lebih cepat", melainkan sifat linearnya yang lebih tahan *outlier* pada kompleksitas yang setara.
   - Tunjuk tiga kotak **BELUM DIUJI** di sebelah kanan saat menjelaskan kontribusi proposal.

---

### Slide 4 — Rumusan Masalah dan Tujuan Penelitian (0:45)

1. **Yang Tampil di Layar**
   Dua kolom berpasangan: kiri **Rumusan Masalah (RM 1 & RM 2)** dan kanan **Tujuan Penelitian (Tujuan 1 & Tujuan 2)**. RM 1 & Tujuan 1 fokus pada **total panjang tur $L(T)$** (evaluasi seragam $\ell_2$ pada *Mona Lisa* 100K & *Van Gogh* 120K); RM 2 & Tujuan 2 fokus pada **efisiensi waktu komputasi** (per tahap & total) serta analisis *trade-off*.
2. **Inti yang Perlu Dipahami**
   Proposal ini berdiri di atas dua pilar yang seimbang: bukan hanya mencari garis terpendek (**kualitas tur**), tapi juga mengukur seberapa cepat masing-masing kombinasi bekerja (**waktu komputasi**) dan menimbang *trade-off*-nya.
3. **Contoh Kalimat Presentasi (*Script* Bicara Natural)**
   > "Dari celah penelitian tadi, kami merumuskan dua masalah utama yang berpasangan satu-satu dengan tujuan penelitian. Rumusan masalah pertama menanyakan pengaruh keempat kombinasi *K-Means*/FCM dan jarak $\ell_2$/$\ell_1$ terhadap total panjang tur $L(T)$, dengan tujuan membandingkan $L(T)$ secara seragam berbasis $\ell_2$ untuk skenario S1 sampai S4 pada citra *Mona Lisa* dan *Van Gogh*. Rumusan masalah kedua menanyakan perbandingan efisiensi waktu komputasi, yang kami pecah menjadi waktu klasterisasi, waktu pembentukan tur, dan waktu total, sekaligus menganalisis *trade-off* antara kualitas panjang tur dan biaya komputasinya. Agar pengujian keempat skenario ini benar-benar adil, kami menetapkan tiga batasan masalah pada slide selanjutnya."
4. **Poin Penekanan / Tips Penting**
   - Bacakan secara **berpasangan horizontal** (RM 1 $\rightarrow$ Tujuan 1, lalu RM 2 $\rightarrow$ Tujuan 2) agar terlihat rapi dan sinkron.
   - Tekankan kata **per tahap dan total** pada RM 2—ini menunjukkan analisis kita tidak dangkal.

---

### Slide 5 — Batasan Masalah dan Manfaat Penelitian (0:45)

1. **Yang Tampil di Layar**
   Sisi kiri berisi **3 Batasan Masalah** bernomor 1–3 (*Matriks $2 \times 2$ dan Hardening*, *Data Uji dan $K$ Seragam*, *Perutean dan Evaluasi $\ell_2$*). Sisi kanan berisi **Manfaat Keilmuan** dan **Manfaat Praktis**.
2. **Inti yang Perlu Dipahami**
   Batasan masalah bukan tanda kelemahan, melainkan "pagar pengaman" agar eksperimen adil (*apple-to-apple*): hanya metode klasterisasi dan metrik jarak yang berubah, sisanya dikunci seragam. Di manfaat praktis, sebutkan dengan rendah hati bahwa lintasan vektor ini adalah **referensi awal** untuk mesin bordir digital dan ukiran laser (tetap perlu penyesuaian kendala fisik mesin).
3. **Contoh Kalimat Presentasi (*Script* Bicara Natural)**
   > "Kami mengunci tiga batasan masalah agar perbandingan matriks $2 \times 2$ tetap murni dan adil. Pertama, kami membandingkan *K-Means* dan FCM dengan $w=2$ serta *hardening* keanggotaan maksimum pada jarak $\ell_2$ dan $\ell_1$, sambil mempertahankan rumus *centroid* standar agar hanya efek metode dan metrik jarak yang berubah. Kedua, data uji dibatasi pada *Mona Lisa* 100.000 titik dan *Van Gogh* 120.000 titik dengan jumlah klaster $K$ seragam dari metode *Elbow*. Ketiga, tahap perutean (*Nearest Neighbor*, *2-opt*, *Kruskal*) dan evaluasi panjang tur $L(T)$ semuanya diseragamkan berbasis $\ell_2$. Secara keilmuan, hasil ini memperkaya bukti empiris CTSP pada data berkerapatan heterogen, dan secara praktis dapat menjadi panduan pembangkitan lintasan *single-line drawing* serta referensi awal bagi mesin bordir digital maupun pengukiran laser setelah penyesuaian kendala fisik. Landasan dari desain ini kami rangkum dari 11 referensi kunci berikut."
4. **Poin Penekanan / Tips Penting**
   - Jangan *overclaim* di manfaat praktis: selalu sertakan frasa **"referensi awal ... setelah penyesuaian kendala fisik"** agar dosen melihat kita realistis secara ilmiah.

---

### Slide 6 — Tinjauan Pustaka: 11 Referensi Kunci (0:45)

1. **Yang Tampil di Layar**
   Tabel sintesis 11 jurnal yang dikelompokkan ke dalam 4 klaster tema: **Aplikasi Skala Besar**, **CTSP dan *Baseline***, ***Hard* vs. *Soft***, dan **Metrik Jarak $\ell_1$**, ditambah kotak bawah **Posisi Penelitian**.
2. **Inti yang Perlu Dipahami**
   Slide tinjauan pustaka bertujuan menunjukkan bahwa kita **paham peta riset** dan tahu persis di mana posisi penelitian kita berada—bukan sekadar daftar pustaka berjalan.
3. **Contoh Kalimat Presentasi (*Script* Bicara Natural)**
   > "Tinjauan pustaka kami menyintesiskan 11 jurnal acuan yang kami petakan ke dalam empat tema utama. Tema pertama membahas aplikasi *TSP Art* skala besar, ledakan kombinatorik, dan efisiensi heuristik *Nearest Neighbor*. Tema kedua menjadi fondasi CTSP dan *baseline* operasional kami, yaitu Sulistia dkk. (2025) serta saran riset lanjutan dari Xu & Lan (2023). Tema ketiga membandingkan karakteristik *hard clustering* *K-Means* dengan *soft clustering* FCM beserta proses *hardening*-nya. Terakhir, tema keempat dari Rustam & Usman (2025) mendasari keunggulan ketahanan *outlier* jarak *Manhattan* pada kompleksitas $\mathcal{O}(1)$. Keempat pilar inilah yang kami satukan menjadi formulasi matematis pada slide berikutnya."
4. **Poin Penekanan / Tips Penting**
   - **Baca per tema (4 klaster), JANGAN mengabsen 11 nama penulis satu per satu!** Cukup sebut 2–3 nama paling kunci (Sulistia dkk. 2025, Xu & Lan 2023, Rustam & Usman 2025).
   - Akhiri dengan mengaitkan langsung ke kotak **Posisi Penelitian** di bagian bawah.

---

### Slide 7 — Formulasi Matematis: Metrik Jarak, *K-Means*, dan *Fuzzy C-Means* (1:15)

1. **Yang Tampil di Layar**
   Atas: rumus metrik **Euclidean ($\ell_2$)** dan **Manhattan ($\ell_1$)** pada $\mathbb{R}^2$. Tengah kiri: 3 rumus ***K-Means* (*Hard Clustering*)** ($J_{\text{KM}}$, penentuan klaster $\arg\min$, pembaruan *centroid*). Tengah kanan: 3 rumus ***Fuzzy C-Means* ($w=2$) & *Hardening*** ($J_{\text{FCM}}$, pembaruan *centroid* & $u_{ij}$, serta *defuzzification/hardening* $\arg\max u_{ij}$). Bawah: catatan *centroid* standar dipertahankan pada $\ell_1$ sebagai heuristik dengan batas $t_{\max} = 100$.
2. **Inti yang Perlu Dipahami**
   Inti perbedaan matematis hanya ada dua:
   - **Cara ukur jarak:** $\ell_2$ memakai akar kuadrat selisih (garis lurus), $\ell_1$ memakai jumlah nilai mutlak (siku-siku/linear).
   - **Cara masuk klaster:** *K-Means* tegas (1 titik langsung milik 1 klaster terdekat), sedangkan FCM lentur dulu (tiap titik punya derajat keanggotaan $u_{ij}$ ke semua klaster), lalu di akhir dipaksa tegas lewat ***hardening*** (ambil klaster dengan $u_{ij}$ tertinggi) karena CTSP mensyaratkan partisi yang saling lepas.
3. **Contoh Kalimat Presentasi (*Script* Bicara Natural)**
   > "Secara matematis, perlakuan eksperimen kami berada pada dua aspek: metrik jarak dan metode klasterisasi. Di bagian atas, jarak *Euclidean* $\ell_2$ menghitung panjang garis lurus dengan kuadrat selisih koordinat, sedangkan *Manhattan* $\ell_1$ menjumlahkan nilai mutlak selisihnya secara linear. Di kiri bawah, *K-Means* meminimalkan $J_{\text{KM}}$ dengan menugaskan tiap titik secara tegas ke satu klaster terdekat. Di kanan bawah, *Fuzzy C-Means* dengan $w=2$ menghitung derajat keanggotaan bertingkat $u_{ij}$ terlebih dahulu; karena CTSP membutuhkan klaster yang saling lepas, hasil FCM kemudian dikonversi menjadi partisi tegas melalui tahap *hardening* atau *defuzzification*, yakni memilih klaster dengan nilai $u_{ij}$ terbesar. Perlu kami tekankan di catatan bawah bahwa pada metrik $\ell_1$, kami sengaja mempertahankan rumus *centroid* standar sebagai heuristik—bukan *weighted median*—agar efek metrik jarak terisolasi murni, dengan jaminan berhenti di $t_{\max} = 100$. Selanjutnya, mari kita lihat bagaimana formulasi ini masuk ke dalam alur metodologi."
4. **Poin Penekanan / Tips Penting**
   - **Jangan mengeja simbol rumus satu per satu** (hindari membaca "sigma $i$ sama dengan 1 sampai $n$..."). Jelaskan **makna fungsionalnya** saja.
   - **Wajib jelaskan singkat *hardening*** (mengubah keanggotaan *fuzzy* jadi klaster tegas untuk CTSP) dan ***centroid* standar pada $\ell_1$** (sengaja dijaga seragam + kunci $t_{\max} = 100$); ini sekaligus memagari pertanyaan tajam dosen—dan jika ditanya lebih dalam, Anda sudah punya Backup B1!

---

### Slide 8 — Metodologi: Data Uji dan Alur 4 Langkah CTSP (1:00)

1. **Yang Tampil di Layar**
   Kiri atas: **Pendekatan & Data Uji** (komparatif komputasional Python; *Mona Lisa* 100.000 titik & *Van Gogh* 120.000 titik, format TSPLIB University of Waterloo). Kanan atas: **2 kartu kontrol eksperimen** — **Variabel Perlakuan (Langkah 1)** dan **Variabel Kontrol (Langkah 2–4)**. Bawah: **Alur 4 Langkah CTSP** (1. Klasterisasi/Hardening $\rightarrow$ 2. Subrute *Nearest Neighbor* $\rightarrow$ 3. Optimasi Lokal *2-opt* $\rightarrow$ 4. Penyambungan *Kruskal*).
2. **Inti yang Perlu Dipahami**
   Slide ini menunjukkan disiplin eksperimen kita: dari 4 langkah *pipeline* CTSP, **hanya Langkah 1 yang diganti-ganti** (4 kombinasi skenario), sedangkan **Langkah 2, 3, dan 4 dibuat 100% identik** memakai jarak $\ell_2$. Jadi, kalau hasil panjang tur berbeda, kita yakin 100% penyebabnya adalah Langkah 1.
3. **Contoh Kalimat Presentasi (*Script* Bicara Natural)**
   > "Memasuki Bab III Metodologi, penelitian ini merupakan studi komparatif komputasional berbasis Python menggunakan dua data uji standar TSPLIB dari University of Waterloo, yakni *Mona Lisa* 100.000 titik dan *Van Gogh* 120.000 titik. Prinsip kontrol eksperimennya dapat dilihat dari hubungan dua kartu di kanan atas dengan empat kotak alur CTSP di bawah. Hanya **Langkah 1**—yaitu tahap klasterisasi dan *hardening*—yang menjadi variabel perlakuan untuk menguji *K-Means* dan FCM pada jarak $\ell_2$ serta $\ell_1$. Sementara itu, **Langkah 2 sampai Langkah 4**—mulai dari pembentukan subrute lokal dengan *Nearest Neighbor*, perbaikan persilangan sisi dengan *2-opt*, hingga penyambungan antarklaster tanpa subsiklus memakai *Kruskal*—dijaga sepenuhnya identik sebagai variabel kontrol berbasis jarak $\ell_2$. Detail tahapan kerja dan skenario eksperimennya kami rinci pada slide berikutnya."
4. **Poin Penekanan / Tips Penting**
   - **Hubungkan secara visual 2 kartu kanan atas dengan 4 kotak *pipeline* di bawah**: tunjuk kartu "Variabel Perlakuan (Langkah 1)" $\rightarrow$ kotak 1, lalu tunjuk kartu "Variabel Kontrol (Langkah 2–4)" $\rightarrow$ kotak 2–4.

---

### Slide 9 — *Flowchart* 6 Tahap dan Matriks Eksperimen S1–S4 (1:00)

1. **Yang Tampil di Layar**
   Atas: *flowchart* horizontal **Tahap 1 s.d. Tahap 6** (*Desain 2×2* $\rightarrow$ *Praproses Data* $\rightarrow$ *Penentuan $K$ Optimal* $\rightarrow$ *Eksekusi CTSP* $\rightarrow$ *Evaluasi Visual* $\rightarrow$ *Kesimpulan*). Kiri bawah: tabel matriks **S1–S4** (S1 *Baseline* Sulistia dkk. 2025, S2 *K-Means* $\ell_1$, S3 FCM $\ell_2$, S4 FCM $\ell_1$) + keterangan **`Total Pengujian: 4 Skenario × 2 Citra × 5 Seed = 40 Eksekusi`**. Kanan bawah: 4 **Parameter Terkunci** ($K$ Optimal *Elbow*+*Kneedle* $K \in \{50,\dots,500\}$, $w=2$ & $\varepsilon=10^{-4}$, $t_{\max}=100$, 5 *Random Seed* tetap).
2. **Inti yang Perlu Dipahami**
   Bedakan dengan jelas: **4 Skenario (S1–S4)** adalah 4 kombinasi algoritma yang dibandingkan, sedangkan **5 *Random Seed*** adalah pengulangan 5 kali dengan titik awal pusat klaster yang sama untuk meredam unsur kebetulan/acak. Dikalikan 2 citra, totalnya tepat **40 kali eksekusi penuh**.
3. **Contoh Kalimat Presentasi (*Script* Bicara Natural)**
   > "Secara operasional, penelitian dijalankan melalui enam tahap berurutan di bagian atas, mulai dari perancangan desain $2 \times 2$, praproses koordinat, penentuan $K$ optimal, eksekusi CTSP, evaluasi serta visualisasi, hingga penyusunan laporan. Inti eksperimennya terangkum pada tabel kiri bawah, yaitu empat skenario S1 sampai S4 dengan S1 (*K-Means* $\ell_2$) sebagai *baseline*. Agar hasil tidak bias oleh inisialisasi acak, setiap skenario pada masing-masing citra dijalankan ulang dengan lima *random seed* tetap yang identik antarskenario, sehingga total ada 4 skenario dikali 2 citra dikali 5 *seed*, yaitu 40 eksekusi terkontrol. Di sebelah kanan, seluruh parameter lain seperti $K$ optimal dari *Elbow* dan *Kneedle* pada rentang 50 sampai 500, $w=2$, $\varepsilon = 10^{-4}$, dan $t_{\max}=100$ juga dikunci seragam. Bagaimana hasil dari 40 eksekusi ini dievaluasi dan apakah layak dijalankan dalam 4 bulan? Kita lihat di slide ke-10."
4. **Poin Penekanan / Tips Penting**
   - **Bedakan tegas 4 skenario vs. 5 *seed* = 40 eksekusi**—sering kali audiens bingung mengapa jumlahnya 40; penyebutan rumus "4 skenario × 2 citra × 5 *seed*" langsung menjawabnya.
   - Jangan membaca isi kotak Tahap 1–6 terlalu lama (cukup 1 kalimat ringkas), fokuskan waktu pada tabel S1–S4 dan 4 parameter terkunci.

---

### Slide 10 — Metrik Evaluasi (RM 1–2) dan Kelayakan Penelitian (0:55)

1. **Yang Tampil di Layar**
   Atas 2 kartu: **Evaluasi RM 1: Panjang Tur $L(T)$** (evaluasi $\ell_2$ seragam, selisih % vs. S1, statistik 5 *seed*: min/rata-rata/simpangan baku) dan **Evaluasi RM 2: Waktu Komputasi** (timer Python, 3 komponen *runtime*, *trade-off* & visual). Bawah 3 kartu **Kelayakan Penelitian — Target 4 Bulan**: **Perangkat Lunak** (Python NumPy/SciPy/Matplotlib + Waterloo TSPLIB), **Perangkat Keras** (RAM $\ge 8$ GB, matriks FCM $U$ float64 $< 500$ MB), dan **Akselerasi Komputasi** (CTSP $\mathcal{O}(n \log n)$–$\mathcal{O}(n^2)$, *2-opt* vektorisasi NumPy + *candidate list*).
2. **Inti yang Perlu Dipahami**
   Bagian atas menjawab "bagaimana mengukur keberhasilan RM 1 & RM 2 secara objektif", sementara bagian bawah menjawab kekhawatiran dosen: "memangnya laptop mahasiswa kuat menjalankan FCM untuk 120.000 titik?" Jawabannya: **kuat**, karena matriks keanggotaan terberat hanya $< 500$ MB (jauh di bawah RAM 8 GB), dan *2-opt* dipercepat dengan vektorisasi NumPy + *candidate list*.
3. **Contoh Kalimat Presentasi (*Script* Bicara Natural)**
   > "Untuk menjawab RM 1 secara objektif, panjang tur $L(T)$ seluruh skenario diukur seragam berbasis jarak *Euclidean*, dihitung persentase selisihnya terhadap *baseline* S1, lalu direkap nilai minimum, rata-rata, dan simpangan bakunya dari 5 *seed*. Untuk RM 2, waktu komputasi dicatat dengan timer Python pada perangkat yang sama dan dipecah menjadi waktu klasterisasi, waktu pembentukan tur, dan waktu total, dilengkapi analisis *trade-off* serta inspeksi visual hasil gambarnya. Dari sisi kelayakan dalam target empat bulan, seluruh pustaka Python bersifat sumber terbuka, memori matriks keanggotaan FCM terbesar pada 120.000 titik berada di bawah 500 MB sehingga aman pada RAM 8 GB, dan optimasi *2-opt* kami percepat dengan vektorisasi NumPy serta *candidate list*. Selanjutnya, rencana pelaksanaannya kami susun dalam peta kerja 16 minggu berikut."
4. **Poin Penekanan / Tips Penting**
   - Sorot angka **$< 500$ MB pada RAM $\ge 8$ GB** dengan nada yakin—ini bukti bahwa kita sudah menghitung kelayakan teknis sebelum terjun ke implementasi.

---

### Slide 11 — Target Kegiatan, Keluaran, dan *Milestone* (0:45)

1. **Yang Tampil di Layar**
   Empat kartu bulanan (**Bulan 1** Minggu 1–4 s.d. **Bulan 4** Minggu 13–16), masing-masing memuat **Kegiatan**, **Keluaran**, dan **Milestone M1–M4** (*M1: Praproses siap*; *M2: Prototipe S1–S4 stabil*; *M3: Hasil RM 1–2 lengkap*; *M4: Laporan siap sidang*).
2. **Inti yang Perlu Dipahami**
   Slide 11 adalah **gambaran besar target bulanan** (apa output nyata yang harus beres di akhir tiap bulan), sedangkan Slide 12 nanti adalah rincian durasi mingguannya.
3. **Contoh Kalimat Presentasi (*Script* Bicara Natural)**
   > "Secara garis besar, target capaian bulanan kami bagi menjadi empat *milestone* utama. Pada Bulan 1, fokus kami pada studi literatur, penguncian parameter $2 \times 2$, dan praproses data 100K/120K hingga mencapai *Milestone* 1. Bulan 2 menyelesaikan penentuan $K$ optimal dan implementasi penuh *pipeline* S1 sampai S4 yang stabil di 5 *seed* (*Milestone* 2). Bulan 3 menuntaskan seluruh 40 eksekusi eksperimen, rekap statistik RM 1 dan RM 2, serta visualisasi citra garis (*Milestone* 3). Terakhir, Bulan 4 difokuskan pada finalisasi evaluasi dan penyusunan naskah lengkap Laporan TA hingga siap sidang (*Milestone* 4). Rincian pembagian durasi mingguannya dapat dilihat pada *Gantt chart* di slide berikutnya."
4. **Poin Penekanan / Tips Penting**
   - **Bedakan peran Slide 11 vs. Slide 12**: di Slide 11 fokuslah pada **target bulanan & *milestone* M1–M4** (jangan bertele-tele menyebut rincian minggu satu per satu agar Slide 12 tidak terasa mengulang).

---

### Slide 12 — Jadwal Pelaksanaan Penelitian (4 Bulan / 16 Minggu) (0:45)

1. **Yang Tampil di Layar**
   *Gantt Chart* resmi yang selaras dengan **Tabel 3.2 Proposal** (6 kegiatan $\times$ 16 minggu). Warna biru muda menandai *Tahap Persiapan, Elbow, & Analisis* (Kegiatan 1 di M1–M3, Kegiatan 2 di M3–M4, Kegiatan 3 di M4–M5, Kegiatan 5 di M10–M13), sedangkan warna biru tua menandai *Eksekusi Inti CTSP $2 \times 2$ & Laporan Final* (Kegiatan 4 di **M5–M10** selama 6 minggu, Kegiatan 6 di M13–M16).
2. **Inti yang Perlu Dipahami**
   Slide 12 menunjukkan **manajemen waktu mingguan**: pekerjaan paling berat (implementasi & 40 eksekusi CTSP $2 \times 2$) mendapat porsi waktu terbesar yaitu **6 minggu (Minggu 5–10)**, dan ada *overlap* (tumpang tindih) terencana antartahap agar jadwal 16 minggu tetap realistis.
3. **Contoh Kalimat Presentasi (*Script* Bicara Natural)**
   > "Jika Slide 11 tadi menunjukkan target tiap bulan, *Gantt chart* pada Slide 12 ini merinci durasi mingguannya sesuai Tabel 3.2 di proposal. Dapat dilihat bahwa porsi waktu terbesar—yakni enam minggu penuh dari Minggu ke-5 sampai Minggu ke-10 yang ditandai biru tua—kami alokasikan khusus untuk implementasi dan eksekusi 40 kali uji CTSP matriks $2 \times 2$ karena merupakan tahap paling intensif secara komputasi. Selain itu, kami merancang tumpang tindih terencana di Minggu ke-3, 4, 5, 10, dan 13 agar transisi dari persiapan, eksperimen, evaluasi visual, hingga penulisan laporan akhir di Minggu ke-13 sampai ke-16 berjalan lancar tanpa penumpukan waktu."
4. **Poin Penekanan / Tips Penting**
   - **Bedakan dari Slide 11**: di sini soroti **durasi mingguan**, **porsi terbesar 6 minggu (M5–M10)**, dan **tumpang tindih terencana**.

---

### Slide 13 — Penutup / TERIMA KASIH (0:30)

1. **Yang Tampil di Layar**
   Teks besar **TERIMA KASIH**, nama penyusun (*Muhammad Fikri Hidayat | NRP 5002241119*), dan afiliasi (*Departemen Matematika, Fakultas Sains dan Analitika Data — ITS*).
2. **Inti yang Perlu Dipahami**
   Ini adalah presentasi **Proposal TA** (penelitian baru akan dijalankan, belum ada hasil eksperimen). Karena itu, tutup dengan menegaskan kembali nilai rancangan proposal secara singkat dan membuka sesi tanya-jawab—**jangan pernah mengucapkan kata "kesimpulan"**.
3. **Contoh Kalimat Presentasi (*Script* Bicara Natural)**
   > "Sebagai penutup, proposal Tugas Akhir ini menawarkan rancangan eksperimen terkontrol matriks $2 \times 2$ yang terukur, adil, dan layak dijalankan dalam empat bulan untuk menjawab pengaruh metode klasterisasi serta metrik jarak pada *Clustered TSP Art*. Demikian pemaparan proposal saya. Terima kasih atas perhatian Ibu Dwi Ratna dan rekan-rekan sekalian; saya siap menerima masukan, saran, dan pertanyaan."
4. **Poin Penekanan / Tips Penting**
   - **JANGAN menyebut kata "kesimpulan"** (sebab hasil eksperimen belum ada; gunakan frasa *"Sebagai penutup..."*).
   - Tetap tenang di posisi *Slide Show* (jangan tekan `Esc`) agar siap memanggil Backup Slide `14`/`15`/`16` + `Enter` bila dibutuhkan saat Q&A.

---

## Panduan Sesi Q&A — *Backup Slide* B1, B2, B3 (Slide 14–16)

Gunakan tabel dan skrip 30 detik di bawah ini bila dosen menanyakan hal teknis yang mendalam.

### Backup B1 (Slide 14) — *Centroid* Standar pada $\ell_1$ & Peran $t_{\max} = 100$

- **Pemicu Pertanyaan Dosen:**
  *"Secara matematis, rumus rata-rata (*centroid* standar) kan hanya meminimumkan kuadrat jarak Euclidean ($\ell_2$). Untuk Manhattan ($\ell_1$), peminimum eksaknya seharusnya median tertimbang (*weighted median*). Kenapa tetap pakai *centroid* standar? Apa nanti bisa konvergen?"*
- **Tombol Pintasan:** Ketik **`14` + `Enter`**
- **Contoh Jawaban 30 Detik:**
  > "Terima kasih atas pertanyaannya, Bu. Kami sangat menyadari secara analitik bahwa rata-rata hanya peminimum eksak untuk kuadrat $\ell_2$, sedangkan untuk $\ell_1$ peminimum eksaknya adalah *weighted median*. Namun, jika kami mengganti estimator pusat klaster menjadi *weighted median* pada $\ell_1$, efek metrik jarak akan tercampur dengan efek perubahan estimator pusat klaster. Oleh karena itu, agar desain matriks $2 \times 2$ murni mengisolasi pengaruh metrik jarak, kami sengaja mempertahankan *centroid* standar sebagai heuristik—dan karena penurunan monoton tidak dijamin pada $\ell_1$, kami mengunci batas tegas $t_{\max} = 100$ agar algoritma dijamin berhenti. Penggunaan *weighted median* kami catat sebagai saran pengembangan lanjutan."

---

### Backup B2 (Slide 15) — Evaluasi $L(T)$ Berbasis $\ell_2$ & $K$ Seragam

- **Pemicu Pertanyaan Dosen:**
  *"Kenapa skenario S2 dan S4 yang pakai jarak Manhattan ($\ell_1$) tetap dievaluasi panjang turnya memakai jarak Euclidean ($\ell_2$)? Dan kenapa jumlah klaster $K$ harus disamakan untuk semua skenario?"*
- **Tombol Pintasan:** Ketik **`15` + `Enter`**
- **Contoh Jawaban 30 Detik:**
  > "Ada dua alasan utama, Bu. Pertama, pada *TSP Art* di bidang gambar 2D, garis yang digambar adalah segmen lurus antartitik sehingga panjang fisiknya adalah jarak *Euclidean*; selain itu, secara ketaksamaan $d_M(p,q) \ge d_E(p,q)$, membandingkan panjang tur mentah $\ell_1$ dengan $\ell_2$ akan memicu bias skala. Jadi $\ell_1$ berperan membentuk partisi klaster yang tahan *outlier*, lalu kualitas tur fisiknya diukur dengan penggaris yang sama yaitu $\ell_2$. Kedua, jumlah klaster $K$ kami seragamkan lewat *Elbow* dan metode *Kneedle* yang objektif agar ukuran rata-rata klaster ($\approx n/K$) setara bagi S1 sampai S4, sehingga tidak ada faktor pengganggu (*confounding*) pada tahap *Nearest Neighbor* dan *2-opt*."

---

### Backup B3 (Slide 16) — Kelayakan Memori 120K, Akselerasi *2-opt*, & *Edge Case*

- **Pemicu Pertanyaan Dosen:**
  *"Data *Van Gogh* ada 120.000 titik dan *K* sampai 500—apakah matriks FCM tidak kehabisan RAM, apakah *2-opt* tidak terlalu lama untuk 40 kali run, dan bagaimana kalau setelah *hardening* FCM ada klaster yang kosong atau cuma berisi 1 titik?"*
- **Tombol Pintasan:** Ketik **`16` + `Enter`**
- **Contoh Jawaban 30 Detik:**
  > "Sudah kami hitung dan antisipasi, Bu. Pada kasus terberat 120.000 titik dengan $K = 500$ bertipe `float64`, ukuran matriks keanggotaan $U$ sekitar 480 MB—masih di bawah 500 MB sehingga sangat aman pada RAM 8 GB, apalagi dengan vektorisasi NumPy atau pemrosesan per blok (*chunked*). Untuk *2-opt*, kami mempercepatnya dengan vektorisasi NumPy, *candidate list* tetangga terdekat, dan batas iterasi lokal sehingga 40 eksekusi realistis selesai dalam 16 minggu. Terakhir, untuk *edge case* pasca-*hardening* FCM, klaster kosong ($|C_j| = 0$) otomatis diabaikan, klaster tunggal ($|C_j| = 1$) langsung melewati *Nearest Neighbor* dan *2-opt* menuju penyambungan *Kruskal*, dan klaster normal ($|C_j| \ge 2$) diproses penuh."

---

## Daftar Istilah Cepat (Mini Glosarium Lisan)

Gunakan penjelasan 1 kalimat super sederhana ini apabila tiba-tiba ditanya arti istilah tertentu saat presentasi atau tanya-jawab:

| Istilah | Penjelasan Lisan 1 Kalimat (Super Sederhana) |
| :--- | :--- |
| ***Stippling*** | Teknik mengubah sebuah gambar menjadi kumpulan titik-titik 2D yang rapat di area gelap/detail dan renggang di area terang/latar. |
| **Dekomposisi** | Strategi memecah satu masalah raksasa menjadi banyak potongan kecil agar jauh lebih cepat diselesaikan, lalu hasilnya digabungkan kembali. |
| **Ledakan Kombinatorik** | Lonjakan jumlah kemungkinan rute secara eksponensial ketika jumlah titik membesar, sehingga tidak mungkin lagi dicoba satu per satu secara eksak. |
| ***Outlier*** | Titik-titik terpencil yang letaknya jauh menyendiri di area latar renggang sehingga rawan menarik posisi pusat klaster. |
| ***Hardening / Defuzzification*** | Langkah mengubah hasil *Fuzzy C-Means* yang masih berupa persentase keanggotaan menjadi keputusan tegas: tiap titik masuk ke satu klaster dengan nilai keanggotaan tertinggi. |
| ***Random Seed*** | Angka kunci pengatur urutan bilangan acak agar titik awal pusat klaster yang dibangkitkan komputer persis sama dan bisa diulang secara adil untuk semua skenario. |
| ***Kneedle*** | Metode matematis untuk menemukan titik siku (*elbow*) secara objektif dengan mencari titik pada kurva yang jarak tegak lurusnya paling jauh dari garis ujung-ke-ujung. |
| ***Candidate List*** | Daftar terbatas berisi beberapa titik tetangga terdekat saja yang diperiksa oleh algoritma *2-opt*, sehingga tidak perlu membuang waktu mengecek titik-titik yang jauh. |
