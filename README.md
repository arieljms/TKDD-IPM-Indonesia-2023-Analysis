# Realisasi TKDD 2023 dan IPM Provinsi: Seberapa Tepat Penyalurannya, dan Apakah Berkaitan dengan Pembangunan Manusia?

Analisis realisasi Transfer ke Daerah dan Dana Desa (TKDD) 2023 di 38 provinsi untuk menjawab: **seberapa dekat penyaluran dengan pagunya, provinsi mana yang paling menyimpang, faktor apa yang menyertai penyimpangan itu, dan apakah realisasi berkaitan dengan Indeks Pembangunan Manusia (IPM)**.

## Business Problem

Pemerintah pusat perlu tahu seberapa efektif penyaluran TKDD per provinsi pada 2023 dan apakah efektivitas itu berkaitan dengan kualitas pembangunan manusia. Hasilnya dipakai untuk mengevaluasi kebijakan transfer ke daerah berikutnya.

Project ini awalnya submission Lomba Data Analytics TECHFEST 2025, lalu diaudit dan dirombak: metodologinya diperbaiki, angka diuji ulang, dan klaim yang tidak didukung data dihapus (lihat [Perbaikan dari Versi Lomba](#perbaikan-dari-versi-lomba)).

**Catatan penting:** kategori efektivitas (di bawah 90%, 90–100%, dan di atas 100%) adalah **definisi dari brief lomba**, bukan ambang yang divalidasi dengan data. Kategori ini dipakai apa adanya. Karena tidak ada provinsi di bawah 90%, analisis utama memakai besar penyimpangan dari pagu.

## Dataset & Tools

- **Data:** [`data/tkdd_ipm_provinsi_2023.csv`](data/tkdd_ipm_provinsi_2023.csv), 38 baris × 10 kolom (1 baris = 1 provinsi, tahun 2023): IPM, pagu dan realisasi TKDD, jumlah penduduk, anggaran APBN per kapita, persentase penduduk miskin, PDRB atas dasar harga berlaku (ADHB), PDRB per kapita, dan laju pertumbuhan PDRB. Isinya data agregat publik tanpa data pribadi, jadi ikut di-commit.
- **Sumber:**
  - **IPM:** BPS, publikasi *Indeks Pembangunan Manusia 2023* (rilis 15 November 2023, No. Katalog 4102002). Angka di dataset cocok dengan publikasi resmi, misalnya DKI Jakarta 83,55 dan Papua 63,01.
  - **Pagu dan realisasi TKDD:** DJPK Kemenkeu, portal [djpk.kemenkeu.go.id](https://djpk.kemenkeu.go.id), *Daftar Alokasi TKDD 2023* per provinsi.
  - **Kemiskinan dan PDRB:** data BPS tingkat provinsi tahun 2023. Angkanya belum dicocokkan satu per satu dengan publikasi resminya.
  - Data dikompilasi menjadi satu tabel untuk Lomba Data Analytics TECHFEST 2025. Tabel asli tidak mencantumkan sitasi, jadi sumber di atas diverifikasi silang secara manual.
- **Tools:** Python (pandas, numpy, scipy, scikit-learn, matplotlib)

## Metodologi

| Tahap | Isi | Hasil |
|---|---|---|
| 1. Cleaning & EDA | Konversi format angka Indonesia, audit nilai kosong dan konsistensi jumlah penduduk, variabel turunan, serta realisasi vs pagu per provinsi dan per wilayah | [`notebooks/01_cleaning_eda.ipynb`](notebooks/01_cleaning_eda.ipynb) |
| 2. Analisis faktor | Korelasi faktor dengan realisasi, hubungan realisasi–IPM (termasuk uji pengaruh tiap provinsi), model IPM dengan LOOCV, tipologi provinsi (KMeans), dan rekomendasi | [`notebooks/02_factor_analysis.ipynb`](notebooks/02_factor_analysis.ipynb) |

**Definisi.** *TKDD* = Transfer ke Daerah dan Dana Desa, dana APBN untuk pemerintah daerah. *Pagu* = alokasi yang direncanakan, *realisasi* = dana yang benar-benar disalurkan, dan *persentase realisasi* = realisasi ÷ pagu × 100. *DOB* = 4 provinsi hasil pemekaran Papua tahun 2022. *R² in-sample* = kecocokan model pada data latihnya. *R² LOOCV* (*leave-one-out cross-validation*) = kemampuan menebak provinsi yang tidak ikut melatih model. Sebuah hubungan disebut *kokoh* bila korelasi Pearson dan Spearman sama-sama signifikan setelah koreksi Bonferroni.

**Keputusan data dan metode.**
- **Tanpa imputasi.** Nilai kosong terkumpul di 4 DOB Papua (IPM dan kemiskinan) dan Sulawesi Utara (pagu dan realisasi TKDD). Isian versi lama bias ke atas: IPM keempat DOB diisi median 73,91, padahal provinsi induknya 63,01 (Papua) dan 67,47 (Papua Barat). Kemiskinan DOB ditebak 6,15–14,22%, padahal Papua 26,03%. Setiap analisis kini memakai provinsi berdata lengkap: 37 untuk realisasi, 34 untuk IPM, dan 33 bila keduanya dipakai.
- **Jumlah penduduk dihitung ulang** sebagai PDRB ADHB ÷ PDRB per kapita. Angka yang dilaporkan meleset 2–10 kali di 6 provinsi: salah ketik satu digit di Kalimantan Barat, Kalimantan Selatan, dan Papua Barat Daya; angka sebelum pemekaran di Papua dan Papua Barat; serta Lampung (0,48 kali). Di 30 provinsi lain, rasio angka yang dilaporkan terhadap hasil hitung ulang bermedian 0,987.
- **Model divalidasi dengan LOOCV**, karena 33 provinsi terlalu sedikit untuk dibagi menjadi data latih dan data uji.
- **Korelasi selalu ditulis dengan n-nya** dan dikoreksi Bonferroni. Korelasi wilayah yang hanya berisi 2 provinsi tidak dihitung.
- **Jumlah cluster dipilih dari silhouette** (k = 2–7, setiap cluster minimal 3 provinsi). Nama tipe hanya menggambarkan ciri pembentuknya.

## Perbaikan dari Versi Lomba

| Versi lomba | Versi ini |
|---|---|
| "Akurasi prediksi 63%" dari R² in-sample, pada 38 provinsi termasuk 4 IPM isian | Model yang sama di 33 provinsi: R² in-sample 0,652, tetapi R² LOOCV 0,425 |
| IPM DOB diisi median; kemiskinan DOB ditebak Random Forest yang dipilih dari R² data latih | Tanpa imputasi, dan n ditulis untuk tiap analisis |
| Jumlah penduduk dipakai apa adanya | Dihitung ulang setelah ditemukan meleset 2–10 kali di 6 provinsi |
| Korelasi per wilayah tanpa n dan tanpa uji signifikansi (misalnya Maluku r = 0,000 dari 2 provinsi) | n ditulis, wilayah dengan n = 2 tidak dihitung, koreksi Bonferroni |
| KMeans k = 4 tanpa justifikasi, dengan nama evaluatif ("High Performers") | k = 3 dari silhouette, nama deskriptif, dibaca sebagai eksploratif |
| PCA dihitung tetapi tidak dipakai | Dihapus |
| Bahasa kausal ("otomatis", "deterministik") | Bahasa asosiatif |

Versi lomba tetap tersedia di riwayat git (commit `30dc80b`).

## Key Findings

1. **Penyaluran sangat dekat dengan pagu, jadi ambang 90% tidak membedakan provinsi.** Realisasi agregat 101,56% (Rp 880,86 T dari pagu Rp 867,30 T), dengan median per provinsi 100,02%. Sebanyak 20 dari 37 provinsi berada di 99–101%, dan tidak ada provinsi di bawah 90%.
2. **Penyimpangan terkumpul di dua kelompok.** Kelebihan realisasi Rp 17,02 T, 4,9 kali kekurangannya (Rp 3,45 T), dan 84,1% kelebihan itu berasal dari 7 provinsi dengan realisasi ≥ 104%. Kalimantan Timur dan Kalimantan Selatan saja menyumbang 53,0%. Sebaliknya, hanya Papua, Papua Selatan, dan Papua Pegunungan yang berada di bawah 98% (94,32–94,67%), dan ketiganya menanggung 53,6% kekurangan.
3. **PDRB per kapita adalah satu-satunya faktor yang kokoh berkaitan dengan realisasi** (r 0,509, ρ 0,617, n = 37). Sembilan dari 10 provinsi di kuartil teratas PDRB per kapita berada di atas pagu. Tipologi KMeans juga memisahkan 9 provinsi ber-PDRB dan TKDD per kapita tinggi yang semuanya di atas pagu dan menyumbang 78,9% kelebihan realisasi. Pola ini cocok dengan dugaan Dana Bagi Hasil (DBH) sumber daya alam, tetapi belum bisa diuji tanpa rincian komponen TKDD.
4. **Realisasi tidak berkaitan kokoh dengan IPM.** Korelasinya r 0,353 (p 0,044), tetapi turun ke 0,211 (p 0,246) tanpa Papua, provinsi dengan IPM dan realisasi terendah. Spearman-nya hanya 0,133. Median IPM provinsi di atas pagu (73,73) hampir sama dengan provinsi di 90–100% (74,09).
5. **"Akurasi 63%" di versi lama adalah kecocokan in-sample.** Diuji dengan LOOCV, model 5 variabel yang sama hanya mencapai R² 0,425. Model 3 variabel (PDRB per kapita, kemiskinan, dan TKDD per kapita) lebih baik, dengan R² LOOCV 0,502 dan galat 2,65 poin IPM, dibanding 3,87 poin bila hanya menebak rata-rata. Kemiskinan adalah korelat IPM terkuat (r −0,694). TKDD per kapita berasosiasi negatif dengan IPM (−1,43 poin per Rp 5,01 juta), yang konsisten dengan transfer yang diarahkan ke daerah berkebutuhan besar, bukan bukti bahwa TKDD menurunkan IPM.

## Grafik Utama

![Realisasi TKDD 2023 per provinsi](outputs/01_realisasi_per_provinsi.png)

![Faktor yang berkaitan dengan persentase realisasi](outputs/02_faktor_realisasi.png)

![Hubungan IPM dan realisasi, dengan dan tanpa Papua](outputs/02_ipm_vs_realisasi.png)

![Model IPM: R² in-sample vs LOOCV](outputs/02_model_ipm_loocv.png)

Grafik lain ada di [`outputs/`](outputs/): cek jumlah penduduk ([`01_cek_penduduk.png`](outputs/01_cek_penduduk.png)) dan tipologi provinsi ([`02_tipologi_provinsi.png`](outputs/02_tipologi_provinsi.png)).

## Business Recommendation

1. **Ganti indikator "realisasi ≥ 90%" dengan besar penyimpangan dua arah** dari pagu, dalam persen dan rupiah. Pada 2023 semua 37 provinsi lolos ambang 90%, jadi indikator itu tidak memberi informasi.
2. **Telaah perencanaan pagu di provinsi ber-PDRB per kapita tinggi, dimulai dari komponen DBH.** Sembilan provinsi bertipe PDRB dan TKDD per kapita tinggi menyumbang 78,9% kelebihan realisasi.
3. **Telusuri kendala penyaluran di Papua, Papua Selatan, dan Papua Pegunungan**, satu-satunya provinsi dengan realisasi di bawah 98%.
4. **Jangan memakai persentase realisasi sebagai ukuran dampak pembangunan.** Hubungannya dengan IPM tidak kokoh dan hilang bila Papua dikeluarkan.
5. **Untuk menilai dampak TKDD terhadap IPM, siapkan data beberapa tahun dengan rincian komponen TKDD** (DAU, DAK, DBH, Dana Desa, dan Dana Otonomi Khusus). Data lintas provinsi satu tahun hanya menjelaskan sekitar separuh variasi IPM provinsi baru (R² LOOCV 0,502) dan tidak bisa memisahkan arah sebab-akibat.

## Limitations

- **n kecil:** 38 provinsi, dan 33–37 per analisis, dalam satu tahun. Walaupun model divalidasi dengan LOOCV, ketidakpastiannya tetap lebar. Hasil dibaca sebagai deskriptif-eksploratif, bukan model peramalan yang siap pakai.
- **Data lintas provinsi satu tahun (2023)** tanpa variabel kontrol seperti pendidikan, kesehatan, infrastruktur, atau geografi. Hubungan yang ditemukan adalah asosiasi pada satu titik waktu, bukan sebab-akibat, dan bisa ikut dijelaskan oleh faktor ketiga yang tidak terukur.
- **Ambang kategori 90% dan 100%** berasal dari brief Lomba Data Analytics TECHFEST 2025 dan dipakai apa adanya.
- **Korelasi per wilayah** berasal dari 2–10 provinsi per wilayah. Hasilnya hanya dilaporkan bersama n-nya dan tidak dijadikan temuan.
- **Nilai kosong tidak diisi.** 4 DOB Papua tidak punya data IPM dan kemiskinan, dan Sulawesi Utara tidak punya data TKDD. Akibatnya, wilayah Papua hanya terwakili Papua dan Papua Barat di analisis IPM.
- **Jumlah penduduk adalah hasil hitung ulang** dari PDRB ÷ PDRB per kapita, jadi TKDD per kapita mewarisi ketelitian kedua angka BPS tersebut. Kolom *Anggaran APBN per kapita* tidak dipakai karena diturunkan dari jumlah penduduk yang salah.
- **TKDD tidak dirinci per komponen**, jadi dugaan DBH di provinsi ber-PDRB per kapita tinggi belum bisa diuji.

## Resume Bullet Point

> Mengaudit dan merombak analisis realisasi TKDD 2023 vs IPM untuk 38 provinsi dengan Python (pandas, scipy, scikit-learn): menemukan jumlah penduduk yang meleset 2–10 kali di 6 provinsi dan imputasi yang bias, mengganti klaim "akurasi 63%" in-sample dengan validasi LOOCV (R² 0,425 untuk model lama, 0,502 untuk model 3 variabel), serta menunjukkan bahwa 84,1% kelebihan realisasi senilai Rp 17,02 T terkumpul di 7 provinsi, dengan PDRB per kapita sebagai satu-satunya faktor yang kokoh (ρ 0,617).

## Cara Menjalankan Ulang

1. Siapkan Python 3.14:
   ```bash
   python -m venv .venv
   .venv\Scripts\activate          # macOS/Linux: source .venv/bin/activate
   pip install -r requirements.txt
   ```
2. Jalankan notebook berurutan:
   ```bash
   jupyter nbconvert --to notebook --execute --inplace notebooks/01_cleaning_eda.ipynb
   jupyter nbconvert --to notebook --execute --inplace notebooks/02_factor_analysis.ipynb
   ```
   Notebook 01 membaca `data/tkdd_ipm_provinsi_2023.csv` dan menulis data olahan ke `data/processed/` (tidak di-commit). Notebook 02 membaca data olahan itu. Keduanya menyimpan grafik utama ke `outputs/`.
