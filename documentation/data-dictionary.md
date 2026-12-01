
# Kamus Data (Data Dictionary)

## 1. Deskripsi

Kamus data ini menjelaskan kolom-kolom yang terdapat dalam dataset Indonesian Retail Sales & Cost Dataset.

Dataset memiliki 19 kolom yang digunakan untuk analisis transaksi penjualan, keuntungan, biaya, produk, lokasi, dan promosi.

## 2. Daftar Kolom

| No. | Nama Kolom | Deskripsi |
|---|---|---|
| 1 | order_id | Identitas unik pesanan atau transaksi |
| 2 | tanggal_transaksi | Tanggal terjadinya transaksi |
| 3 | channel_penjualan | Saluran penjualan yang digunakan |
| 4 | kota_toko | Kota lokasi toko |
| 5 | provinsi | Provinsi lokasi toko |
| 6 | nama_produk | Nama produk yang dijual |
| 7 | kategori | Kategori produk |
| 8 | qty | Jumlah produk yang terjual |
| 9 | harga_list | Harga awal atau harga daftar produk |
| 10 | harga_jual | Harga jual produk |
| 11 | diskon_persen | Persentase diskon yang diberikan |
| 12 | total_penjualan | Total nilai penjualan |
| 13 | biaya_produksi | Biaya produksi produk |
| 14 | biaya_pengiriman | Biaya pengiriman |
| 15 | biaya_platform | Biaya platform penjualan |
| 16 | total_biaya | Total keseluruhan biaya |
| 17 | profit | Keuntungan yang diperoleh |
| 18 | metode_pembayaran | Metode pembayaran transaksi |
| 19 | event_promo | Event atau promosi yang terkait dengan transaksi |

## 3. Pengelompokan Kolom

### A. Informasi Transaksi
- order_id
- tanggal_transaksi

### B. Informasi Penjualan
- channel_penjualan
- total_penjualan
- metode_pembayaran

### C. Informasi Produk
- nama_produk
- kategori
- qty
- harga_list
- harga_jual
- diskon_persen

### D. Informasi Geografis
- kota_toko
- provinsi

### E. Informasi Biaya dan Keuntungan
- biaya_produksi
- biaya_pengiriman
- biaya_platform
- total_biaya
- profit

### F. Informasi Promosi
- event_promo

## 4. Catatan

Tipe data setiap kolom perlu disesuaikan dengan hasil pemeriksaan di Power Query.

Pemeriksaan tipe data dilakukan untuk memastikan bahwa kolom tanggal, angka, teks, dan nilai numerik telah dikenali dengan benar sebelum proses analisis dilakukan.
