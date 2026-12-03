# Admiralty Pasut Excel — Analisis Harmonik Pasang Surut 15 & 29 Piantan

Dua workbook Excel siap pakai untuk menghitung **konstanta harmonik pasang surut metode Admiralty** dari data pengamatan muka air per jam, lengkap dengan QC data, datum pasut, validasi, dan prediksi.

Dibuat dan diuji oleh **Candida Aulia De Silva Nusantara, S.T., M.T.**, Laboratorium Geomarin, Departemen Teknik Geomatika ITS.
Untuk mata kuliah/praktikum Pemodelan Hidrodinamika, Oseanografi Fisik, dan Survei Hidrografi.

| File | Panjang data | Jumlah bacaan |
|---|---|---|
| `Admiralty_15_Piantan.xlsx` | 15 hari | 15 × 24 = 360 bacaan per jam |
| `Admiralty_29_Piantan.xlsx` | 29 hari | 29 × 24 = 696 bacaan per jam |

Data 29 piantan memberi hasil yang lebih teliti daripada 15 piantan.

## Fitur

**1. Input data & metadata (`1_Input`)**
- Isi lokasi, instrumen, satuan (cm/m/mm), dan zona waktu (UTC + jam).
- Tanggal awal pengamatan dipilih lewat dropdown (hari, bulan, tahun); hari tengah (epoch) dihitung otomatis.
- Tabel Skema 1: baris = hari, kolom = jam 00–23, tinggal *paste values*.

**2. QC data otomatis**
- Menghitung sel kosong, sel bukan angka, dan lonjakan (spike) antar-jam.
- Sel kosong/bukan angka ditandai merah, lonjakan ditandai oranye.
- Status berbunyi **DATA LENGKAP & SIAP DIHITUNG** setelah data bersih dan QC manual dikonfirmasi.

**3. Tabel Admiralty (`2_Tabel`)**
- Tabel 1 (bobot jam), Tabel 2 (bobot hari), dan Tabel 3 (koefisien pemisah konstituen, termasuk P dan p).

**4. Perhitungan otomatis (`3_Hitung`)**
- Skema 3: jumlah harian X0, X1, Y1, X2, Y2, X4, Y4.
- Skema 4: 17 nilai penyaring F dari bobot hari.
- Skema 5 & 6: Pr cos r dan Pr sin r tiap konstituen.
- Skema 7: Pr dan r (atan2, kuadran otomatis 0–360°).
- Skema 9: argumen astronomi hari tengah (T, s, h, p, N) → f, u, V, serta koreksi satelit w dan (1+W) untuk S2, K1, N2.
- Skema 8: g = (V+u+w+p+r) mod 360 dan A = Pr / (P·f·(1+W)).

**5. Hasil (`4_Hasil`)**
- Konstanta harmonik (amplitudo A dan fase g) untuk **S0, M2, S2, N2, K1, O1, M4, MS4**, ditambah **K2** (0,272·S2) dan **P1** (0,331·K1).
- MSL (S0) terhadap nol palem.
- Bilangan Formzahl F = (K1+O1)/(M2+S2) dan tipe pasut.
- Datum pasut menurut IHO S-32: HAT, MHWS, MHWN, MSL, MLWN, MLWS, LAT.

**6. Prediksi pasut (`5_Prediksi`)**
- Pilih waktu mulai lewat dropdown (hari, bulan, tahun, jam, menit).
- Atur durasi (maks. 3.600 hari), interval (1–1.440 menit), dan acuan tinggi (nol palem / MSL / LAT).
- Ringkasan otomatis: tinggi & waktu maksimum/minimum, rata-rata, dan RMSE terhadap pengamatan yang tumpang tindih, beserta grafik.
- f, u, V dihitung per blok 30 hari agar tetap sah untuk prediksi panjang.

**7. Validasi (`6_Validasi`)**
- Rekonstruksi muka air dari 9 konstituen dan perbandingan dengan data: residu, RMSE, simpangan baku, dan variansi yang dijelaskan.

**8. HAT & LAT (`7_HAT-LAT`)**
- Prediksi per jam selama 6.800 hari (± 18,6 tahun, satu siklus nodal), dihaluskan tiap menit di sekitar puncak, untuk menentukan HAT dan LAT.

**9. Panduan & proteksi (`Petunjuk`)**
- Penjelasan metode, langkah kerja, peran tiap skema/tabel, serta asumsi dan batasan.
- Sel kuning = isian pengguna; sel lain berisi rumus dan dikunci (kata sandi proteksi tercantum di sheet `Petunjuk`).

## Cara pakai singkat

1. Lakukan QC data pasut Anda (outlier, celah, pergeseran palem, kesalahan waktu).
2. Isi metadata dan tempel data per jam di `1_Input`.
3. Pastikan status QC berbunyi *DATA LENGKAP & SIAP DIHITUNG*.
4. Baca hasil di `4_Hasil` dan `6_Validasi`; atur prediksi di `5_Prediksi`.

## Asumsi & batasan

- Jam data dianggap waktu lokal dengan zona yang sama di seluruh data; fase g mengacu pada zona itu.
- S2–K2 dan K1–P1 tidak terpisahkan oleh data, sehingga K2 dan P1 diturunkan dengan rasio setimbang.
- Admiralty adalah metode pendekatan: M2, K1, S2, O1 biasanya akurat beberapa persen; N2, M4, MS4 lebih kasar. Untuk data lebih dari 1 bulan, pertimbangkan analisis kuadrat terkecil.
- HAT/LAT dihitung dari 9 konstituen, sehingga cenderung sedikit lebih kecil daripada nilai resmi dari analisis panjang.
- Rumus tanggal berlaku 1 Maret 1900 – 28 Februari 2100.
- Data yang terisi hanya contoh (Mangaran 15–29 Okt 2005 untuk 15 piantan; data uji 1985 untuk 29 piantan). Ganti dengan data Anda.
