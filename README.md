# Dataset Literasi dan Akses Internet Indonesia

## 📊 Deskripsi Dataset

Dataset ini berisi informasi tentang tingkat literasi membaca dan akses internet di berbagai provinsi Indonesia dari tahun 2020-2023. Data ini sangat berguna untuk menganalisis pola kebiasaan membaca dan penggunaan internet masyarakat Indonesia berdasarkan wilayah geografis.

## 📁 Informasi File

- **Nama File**: `dataset asli (1).csv`
- **Format**: CSV (Comma-Separated Values)
- **Encoding**: UTF-8
- **Delimiter**: `,` (koma)
- **Header**: Ya (baris pertama berisi nama kolom)

## 🗂️ Struktur Dataset

### Kolom-Kolom dalam Dataset

| Nama Kolom | Tipe Data | Deskripsi |
|------------|-----------|-----------|
| **Provinsi** | String | Nama provinsi di Indonesia (Aceh, Bali, Banten, dll) |
| **Year** | Integer | Tahun pencatatan data (2020-2023) |
| **Reading Frequency per week** | Float | Frekuensi membaca per minggu (skala numerik) |
| **Number of Readings per Quarter** | Float | Jumlah bacaan per kuartal (skala numerik) |
| **Daily Reading Duration (in minutes)** | Float | Durasi membaca harian dalam menit |
| **Internet Access Frequency per Week** | String/Float | Frekuensi akses internet per minggu |
| **Daily Internet Duration (in minutes)** | Float | Durasi penggunaan internet harian dalam menit |
| **Tingkat Kegemaran Membaca (Reading Interest)** | Float | Tingkat kegemaran membaca (skala numerik) |
| **Category** | String | Kategori tingkat literasi (High, Moderate, dll) |

### Contoh Data

```csv
Provinsi,Year,Reading Frequency per week,Number of Readings per Quarter,Daily Reading Duration,...
Aceh,2020,4,2,95,N/A,N/A,54.68,Moderate
Aceh,2021,5.5,4.5,103,5,83.9,64.13,High
Bali,2020,4,2.5,91,N/A,N/A,56.98,Moderate
Banten,2021,5,4.5,100.2,5.5,110,61.78,High
```

## 📈 Karakteristik Dataset

### Dimensi Data
- **Jumlah Baris**: ~100+ records
- **Jumlah Kolom**: 9 kolom
- **Periode Data**: 2020-2023
- **Cakupan Geografis**: Seluruh provinsi di Indonesia

### Provinsi yang Tercakup
- Aceh
- Bali
- Banten
- Bangka Belitung
- Bengkulu
- Central Java (Jawa Tengah)
- Central Kalimantan (Kalimantan Tengah)
- Dan provinsi lainnya...

### Kategori Literasi
- **High**: Tingkat literasi tinggi
- **Moderate**: Tingkat literasi sedang
- (Kemungkinan ada kategori Low untuk tingkat rendah)

## 🔍 Missing Values

Dataset ini mengandung beberapa nilai yang hilang (N/A), terutama pada kolom:
- **Internet Access Frequency per Week**: Beberapa data tahun 2020 bernilai N/A
- **Daily Internet Duration**: Beberapa data tahun 2020 bernilai N/A

### Penanganan Missing Values
Dalam workflow KNIME ini, missing values ditangani dengan:
- **Number (Integer)**: Menggunakan **Median** sebagai pengganti
- **String**: "Do nothing" (tidak diubah)
- **Number (Float)**: "Do nothing" atau bisa disesuaikan

## 📊 Analisis yang Dapat Dilakukan

### 1. Analisis Deskriptif
- Statistik dasar (mean, median, standar deviasi)
- Distribusi frekuensi membaca
- Distribusi durasi internet

### 2. Analisis Korelasi
- Hubungan antara frekuensi membaca dan durasi membaca
- Hubungan antara literasi dan akses internet
- Korelasi antar variabel numerik

### 3. Analisis Temporal
- Tren literasi dari tahun 2020-2023
- Perubahan pola akses internet seiring waktu
- Perbandingan year-over-year

### 4. Analisis Regional
- Perbandingan literasi antar provinsi
- Pola geografis akses internet
- Identifikasi provinsi dengan literasi tertinggi/terendah

### 5. Visualisasi
- **Box Plot**: Untuk melihat distribusi dan outlier
- **Histogram**: Untuk distribusi frekuensi
- **Scatter Plot Matrix**: Untuk hubungan antar variabel
- **Heatmap**: Untuk visualisasi korelasi antar provinsi

## 🛠️ Penggunaan dalam KNIME

### Nodes yang Digunakan

1. **CSV Reader (#13)**
   - Membaca file CSV
   - Lokasi: `../dataset/dataset asli (1).csv`
   - Auto-detect format diaktifkan

2. **Missing Value (#2)**
   - Mengatasi nilai yang hilang
   - Number (Integer): Median
   - String: Do nothing
   - Number (Float): Do nothing

3. **Linear Correlation (#3)**
   - Menghitung korelasi antar variabel numerik
   - Output: Column pairs of compatible columns
   - P-value: two-sided
   - Possible values count: 50

4. **Box Plot (#4)**
   - Dimension columns: Year, Reading Frequency, Number of Readings, Daily Reading Duration, Tingkat Kegemaran

5. **Scatter Plot Matrix (#5)**
   - Dimensions: Provinsi, Year, Reading Frequency, Number of Readings, Daily Reading Duration, Internet Access Frequency, Daily Internet Duration

6. **Histogram (#6)**
   - Dimension: Reading Frequency per week
   - Binning Type: Equal width
   - Number of bins: 20

7. **Auto-Binner (#8 & #9)**
   - Binning Method: Fixed number of bins
   - #8: 7 bins (equal width)
   - #9: 5 bins (equal width)
   - Bin Naming: Numbered

8. **Heatmap (#10)**
   - Horizontal dimension: Provinsi
   - Vertical dimension: Internet Access Frequency per Week
   - Aggregation: Occurrence count

9. **Statistics (#11)**
   - Nominal values: Manual Selection
   - Calculate median values: Optional

10. **Statistics View (#12)**
    - Interactive view untuk eksplorasi statistik
    - Includes: Provinsi, Year, Reading Frequency, Number of Readings, Daily Reading Duration, Internet Access Frequency, Daily Internet Duration, Tingkat Kegemaran, Category

## 💡 Insight yang Dapat Diperoleh

### Pertanyaan Riset
1. Bagaimana tren literasi membaca di Indonesia dari 2020-2023?
2. Provinsi mana yang memiliki tingkat literasi tertinggi?
3. Apakah ada korelasi antara frekuensi membaca dan durasi membaca?
4. Bagaimana hubungan antara akses internet dan kebiasaan membaca?
5. Apakah ada perbedaan signifikan antar wilayah (Jawa vs luar Jawa)?

### Temuan Potensial
- Identifikasi provinsi dengan performa literasi terbaik
- Pola seasonal atau temporal dalam kebiasaan membaca
- Korelasi positif/negatif antara internet dan literasi
- Outlier dalam data yang perlu investigasi lebih lanjut

## 📋 Persyaratan Teknis

### Software
- **KNIME Analytics Platform** 4.0+
- **Java Runtime Environment** 8+

### Extensions
- KNIME Base Nodes
- KNIME Visualization Nodes
- KNIME Statistics Nodes
- KNIME Data Mining Nodes

### Hardware
- **RAM**: Minimal 4GB (8GB recommended)
- **Storage**: ~10MB untuk dataset
- **Processor**: Multi-core recommended untuk processing cepat

## 🚀 Quick Start

### Langkah 1: Persiapan
```bash
# Clone repository atau download dataset
# Pastikan file berada di folder: ../dataset/dataset asli (1).csv
```

### Langkah 2: Buka Workflow
1. Buka KNIME Analytics Platform
2. Import workflow "EDA (exploratory).knwf"
3. Pastikan path dataset sudah benar

### Langkah 3: Konfigurasi
1. Double-click CSV Reader node
2. Verify file path: `../dataset/dataset asli (1).csv`
3. Check preview data

### Langkah 4: Execute
1. Klik kanan pada canvas → "Execute All"
2. Tunggu hingga semua nodes selesai (hijau)
3. View hasil dengan klik kanan node → "View"

## 📝 Tips & Best Practices

### Data Cleaning
1. ✅ Periksa missing values di awal
2. ✅ Validasi tipe data setiap kolom
3. ✅ Handle outliers dengan hati-hati
4. ✅ Dokumentasikan keputusan preprocessing

### Visualisasi
1. 📊 Gunakan box plot untuk deteksi outlier
2. 📈 Histogram untuk memahami distribusi
3. 🔥 Heatmap untuk korelasi geografis
4. 📉 Scatter plot untuk hubungan bivariat

### Analisis
1. 🔍 Mulai dengan statistik deskriptif
2. 📊 Identifikasi pola dan tren
3. 🎯 Focus pada pertanyaan riset spesifik
4. 📝 Dokumentasikan temuan penting

