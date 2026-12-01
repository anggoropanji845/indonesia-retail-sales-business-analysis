
# Persiapan dan Pengolahan Data

## 1. Sumber Data

Data yang digunakan dalam proyek ini berasal dari Indonesian Retail Sales & Cost Dataset yang diperoleh melalui Kaggle.

Dataset berisi informasi transaksi penjualan ritel dan komponen biaya yang digunakan dalam proses analisis bisnis.

## 2. Tujuan Persiapan Data

Persiapan data dilakukan untuk memastikan data memiliki struktur yang sesuai, tipe data yang tepat, serta dapat digunakan dalam proses analisis dan visualisasi menggunakan Microsoft Power BI.

## 3. Tahapan Pengolahan Data

### 3.1 Import Data

Dataset diimpor ke Microsoft Power BI untuk dilakukan pemeriksaan dan pengolahan menggunakan Power Query.

### 3.2 Pemeriksaan Struktur Data

Pemeriksaan awal dilakukan terhadap:

- Nama dan jumlah kolom.
- Struktur tabel.
- Tipe data setiap kolom.
- Kesesuaian informasi pada setiap kolom.

### 3.3 Pemeriksaan Kualitas Data

Pemeriksaan kualitas data dilakukan untuk mengidentifikasi potensi permasalahan, seperti:

- Nilai kosong (missing values).
- Data duplikat.
- Tipe data yang tidak sesuai.
- Nilai numerik yang tidak valid.

### 3.4 Penyesuaian Tipe Data

Tipe data disesuaikan dengan karakteristik masing-masing kolom, seperti:

- Tanggal transaksi menggunakan tipe Date.
- Informasi kategori dan lokasi menggunakan tipe Text.
- Kuantitas dan nilai finansial menggunakan tipe numerik.

### 3.5 Transformasi Data

Transformasi dilakukan menggunakan Power Query sesuai kebutuhan analisis dan visualisasi dashboard.

Salah satu transformasi yang digunakan dalam analisis struktur biaya adalah Unpivot pada kolom komponen biaya, yaitu:

- biaya_produksi
- biaya_pengiriman
- biaya_platform

Transformasi tersebut menghasilkan informasi kategori biaya dan nominal biaya untuk mendukung visualisasi komposisi biaya.

### 3.6 Validasi Data

Validasi dilakukan untuk memastikan hasil pengolahan data tetap sesuai dengan struktur dan nilai data yang digunakan dalam analisis.

Perhatian khusus diberikan pada konsistensi jumlah transaksi dan agregasi nilai penjualan, biaya, serta keuntungan.

## 4. Hasil Pengolahan Data

Data yang telah melalui proses pemeriksaan dan transformasi digunakan sebagai sumber analisis dalam pembuatan dashboard Power BI.

Hasil pengolahan selanjutnya digunakan untuk membangun pengukuran DAX dan visualisasi berdasarkan kebutuhan analisis bisnis.

## 5. Catatan

Proses transformasi Unpivot komponen biaya perlu menggunakan tabel terpisah atau salinan tabel transaksi agar agregasi pendapatan dan keuntungan pada tabel utama tidak mengalami penggandaan baris.

Dokumentasi ini menjelaskan tahapan pengolahan data secara umum. Detail langkah aktual perlu disesuaikan dengan Applied Steps pada Power Query.
