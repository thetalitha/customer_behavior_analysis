# Analisis Perilaku Belanja Pelanggan
 
## Ringkasan
 
Proyek analisis *end-to-end* terhadap 3.900 transaksi pelanggan menggunakan Python, PostgreSQL, dan Power BI. Tujuannya adalah memahami siapa pembelinya, apa yang mereka beli, serta bagaimana diskon dan langganan berkaitan dengan pengeluaran mereka.
 
## Dataset
 
| Item | Keterangan |
|---|---|
| File | `customer_shopping_behavior.csv` |
| Ukuran | 3.900 data |
| Kolom utama | Usia, gender, produk, kategori, nilai pembelian (USD), rating ulasan, status langganan, jenis pengiriman, diskon, jumlah pembelian sebelumnya, frekuensi pembelian |
 
## Tools
 
- **Python** (pandas, SQLAlchemy, psycopg2): EDA, pembersihan, dan pemuatan data
- **PostgreSQL**: analisis bisnis dengan SQL
- **Power BI**: dashboard interaktif
- **Laporan dan PowerPoint**: penyampaian hasil analisis
 
## Tahapan
 
1. **Memuat dan mengeksplorasi data:** Memeriksa tipe data, statistik ringkas, dan *missing values*.
2. **Membersihkan data:**
   - Mengisi rating ulasan yang kosong dengan median tiap kategori.
   - Mengubah nama kolom ke format *snake_case*.
   - Menghapus `promo_code_used` karena isinya sama dengan `discount_applied`.
3. **Membuat fitur baru:** Menambahkan `age_group` (kuartil usia) dan `purchase_frequency_days`.
4. **Memuat ke PostgreSQL:** Menyimpan data bersih ke tabel `customer`.
5. **Analisis dengan SQL:** Menjawab 10 pertanyaan bisnis tentang pendapatan, produk, diskon, pengiriman, langganan, dan segmentasi pelanggan menggunakan agregasi, *subquery*, CTE, dan *window function*.
6. **Visualisasi dan presentasi:** Membangun dashboard Power BI, lalu merangkum temuan dalam laporan dan *slide* presentasi.
 
## Dashboard
 
![Tampilan dashboard](dashboard_overview.png)
 
- **KPI:** jumlah pelanggan, rata-rata nilai pembelian, rata-rata rating ulasan
- **Grafik:** pelanggan berdasarkan status langganan; pendapatan dan jumlah pelanggan per kategori dan kelompok usia
- **Filter:** status langganan, gender, kategori, jenis pengiriman
 
## Hasil
 
| Metrik | Nilai |
|---|---|
| Total pendapatan | $233.081 |
| Rata-rata pembelian | $59,76 |
| Rata-rata rating ulasan | 3,75 |
 
**Temuan utama**
 
- **Gender:** Pelanggan laki-laki menyumbang 67,7% pendapatan karena jumlah transaksinya lebih banyak (2.652 vs. 1.248). Rata-rata belanjanya hampir sama.
- **Kategori:** Clothing berada di posisi teratas dengan $104.264 (44,7% pendapatan), diikuti Accessories sebesar $74.200.
- **Langganan:** Hanya 27% pelanggan yang berlangganan, dan rata-rata belanja mereka tidak lebih tinggi ($59,49 vs. $59,87).
- **Loyalitas:** 80% pelanggan tergolong "Loyal" (lebih dari 10 pembelian sebelumnya); hanya 83 yang tergolong "New".
- **Pembeli berulang:** 27,6% pelanggan dengan lebih dari 5 pembelian sebelumnya berlangganan, hampir sama dengan angka keseluruhan.
- **Rating:** Gloves (3,86), Sandals (3,84), dan Boots (3,82) adalah produk dengan rating tertinggi.
- **Diskon:** Hat (50%), Sneakers (49,7%), dan Coat (49,1%) memiliki persentase pembelian berdiskon tertinggi.
 
**Rekomendasi**
 
- Berikan alasan yang lebih kuat bagi pelanggan loyal untuk berlangganan, misalnya manfaat eksklusif.
- Tinjau ulang diskon pada produk yang sering didiskon untuk menjaga margin.
- Fokus pada akuisisi pelanggan baru, karena segmen ini masih sangat kecil.
 
## File Proyek
 
| File | Deskripsi |
|---|---|
| `analysis.ipynb` | EDA, pembersihan data, dan pemuatan ke PostgreSQL |
| `cust_behavior_analyst.sql` | Query SQL untuk 10 pertanyaan bisnis |
| `customer_behavior_dashboard.pbix` | Dashboard Power BI |
 
## Cara Menjalankan
 
**Prasyarat:** Python 3, Jupyter, PostgreSQL, dan Power BI Desktop (Windows).
 
1. *Clone* repository ini, lalu letakkan `customer_shopping_behavior.csv` di folder proyek.
2. Instal library yang dibutuhkan:
   ```bash
   pip install pandas sqlalchemy psycopg2-binary jupyter
   ```
3. Buat database PostgreSQL bernama `customer_behavior`.
4. Buka `analysis.ipynb`, sesuaikan username, password, dan port, lalu jalankan semua *cell*.
5. Jalankan `cust_behavior_analyst.sql` di pgAdmin.
6. Buka `customer_behavior_dashboard.pbix` di Power BI Desktop. Sesuaikan pengaturan sumber data bila perlu, lalu klik **Refresh**.
 
## Sumber Belajar
 
Proyek ini saya kerjakan sebagai latihan dengan mengikuti [tutorial YouTube dari Amlan Mohanty](https://youtu.be/5PrZvPeUw60).
 
## Penulis
 
**Nadia Talitha**
[LinkedIn](https://www.linkedin.com/in/nadia-talitha-6104nt) · [GitHub](https://github.com/thetalitha)
 
