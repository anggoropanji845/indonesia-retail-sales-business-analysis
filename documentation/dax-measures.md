# Dokumentasi Pengukuran DAX

## 1. Deskripsi

DAX (Data Analysis Expressions) digunakan untuk membuat pengukuran atau measures dalam Microsoft Power BI.

Pada proyek ini, measures digunakan untuk menghitung indikator utama yang membantu mengevaluasi performa penjualan dan profitabilitas bisnis.

Terdapat empat pengukuran utama yang digunakan dalam dashboard.

## 2. Daftar Measures

### 2.1 Total Revenue

**Tujuan:** Menghitung total pendapatan penjualan.

```dax
Total_Revenue =
SUM('retail_indonesia_55k'[total_penjualan])
```

**Penjelasan:**

Fungsi SUM digunakan untuk menjumlahkan seluruh nilai pada kolom total_penjualan.

Hasil pengukuran digunakan untuk mengetahui total pendapatan berdasarkan filter dan konteks visualisasi yang diterapkan.

### 2.2 Total Profit

**Tujuan:** Menghitung total keuntungan.

```dax
Total_Profit =
SUM('retail_indonesia_55k'[profit])
```

**Penjelasan:**

Fungsi SUM digunakan untuk menjumlahkan nilai keuntungan pada kolom profit.

Pengukuran ini digunakan untuk mengevaluasi total keuntungan bisnis.

### 2.3 Profit Margin

**Tujuan:** Menghitung persentase keuntungan terhadap total pendapatan.

```dax
Profit_Margin =
DIVIDE(
    SUM('retail_indonesia_55k'[profit]),
    SUM('retail_indonesia_55k'[total_penjualan]),
    0
)
```

**Penjelasan:**

Fungsi DIVIDE digunakan untuk membagi total keuntungan dengan total pendapatan.

Parameter ketiga bernilai 0 digunakan sebagai hasil alternatif apabila pembagi bernilai nol.

Pengukuran ini menunjukkan persentase keuntungan yang diperoleh dari total pendapatan.

Format measure diatur sebagai Percentage pada Power BI.

### 2.4 Total Orders

**Tujuan:** Menghitung jumlah pesanan unik.

```dax
Total_Orders =
DISTINCTCOUNT('retail_indonesia_55k'[order_id])
```

**Penjelasan:**

Fungsi DISTINCTCOUNT digunakan untuk menghitung jumlah nilai unik pada kolom order_id.

Pengukuran ini digunakan untuk mengetahui jumlah pesanan tanpa menghitung identitas pesanan yang sama berulang kali.

## 3. Ringkasan Measures

| Measure | Fungsi |
|---|---|
| Total_Revenue | Menghitung total pendapatan |
| Total_Profit | Menghitung total keuntungan |
| Profit_Margin | Menghitung persentase keuntungan |
| Total_Orders | Menghitung jumlah pesanan unik |

## 4. Penggunaan dalam Dashboard

Keempat measures digunakan sebagai indikator utama atau KPI Cards pada dashboard.

Measures juga dapat digunakan dalam visualisasi lain untuk mendukung analisis berdasarkan waktu, saluran penjualan, produk, wilayah, dan event promosi.
