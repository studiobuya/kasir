<img width="1366" height="648" alt="Kasir" src="https://github.com/user-attachments/assets/379d5525-7a9c-471e-86fd-1ce1add38c01" />

# ASSA Restaurant POS

Aplikasi kasir (*Point of Sale*) dan manajemen operasional restoran berbasis web yang dibuat oleh **studiobuya**. Seluruh tampilan, logika aplikasi, dan styling dikemas dalam satu file HTML mandiri (`kasir.html`) tanpa membutuhkan backend atau database eksternal. Data disimpan langsung di browser menggunakan `localStorage`.

## Fitur Utama

### Kasir & Transaksi (POS)
- **Input Pesanan Cepat:** Pencarian menu berdasarkan kode atau nama hidangan, lengkap dengan filter kategori (*Makanan*, *Minuman*, *Dessert*, *Luxe Food*) dan pengecekan stok otomatis.
- **Urutan Sajian & Catatan Dapur:** Pengaturan urutan keluar hidangan (*Course 1–5*) serta catatan khusus per item (seperti *Less Sugar*, *No Ice*, atau *Extra Pedas*).
- **Open Bills (Hold Order):** Menyimpan pesanan sementara berdasarkan nomor meja untuk dilanjutkan atau dibayar saat tamu selesai bersantap.
- **Metode Pembayaran:** Mendukung pembayaran Tunai (*Cash*), *QRIS*, *Debit/Credit Card*, dan *Split Payment* (gabungan tunai dan non-tunai).
- **Kalkulasi Otomatis:** Menghitung biaya ruang VIP (*VIP Room Fee*), diskon member, penukaran poin, promo pembelian, pajak restoran PB1 (11%), serta pemotongan uang muka (DP) dari reservasi.
- **Layar Pelanggan (*Customer Display*):** Jendela tampilan kedua yang tersinkronisasi secara langsung untuk menampilkan rincian pesanan, poin member, kembalian, dan QRIS kepada tamu.
- **Cetak Struk & Tiket Dapur:** Pratinjau dan cetak struk pembayaran (termasuk QR *feedback*) serta tiket pesanan dapur yang dikelompokkan berdasarkan *course*.

### Dapur (Kitchen Display System)
- Papan pantau pesanan dapur dengan status **Baru**, **Sedang Diproses**, dan **Siap Diantar**.
- Sistem rilis bertahap per *course* (hidangan berikutnya otomatis muncul setelah *course* sebelumnya diantar).
- Peringatan khusus untuk alergi makanan dan preferensi tamu.

### Reservasi VIP & Daftar Tunggu
- Pencatatan jadwal reservasi meja reguler hingga 7 tipe ruang VIP (*Imperial Suite* hingga *Semi-Private*).
- Pengelolaan uang muka (DP) yang otomatis memotong total tagihan saat tamu melakukan *Check-In* di kasir.
- Manajemen antrean tamu (*waitlist*) dengan pencatatan waktu tunggu.

### Denah Meja
- Pemantauan status meja secara visual (30 meja reguler, 15 *bar stool*, dan 7 ruang VIP) dengan indikator **Tersedia**, **Reserved VIP**, **Open Bill Aktif**, dan **Terisi**.

### Master Menu, Stok & Menu Engineering
- Pengelolaan kode menu, harga jual, modal (HPP), margin keuntungan, dan stok harian.
- **Menu Engineering Matrix:** Klasifikasi performa menu berdasarkan volume penjualan dan margin kontribusi (*Star*, *Plowhorse*, *Puzzle*, dan *Dog*).

### CRM & Membership
- Sistem tingkat keanggotaan otomatis berdasarkan akumulasi poin:
  - **Silver:** Diskon 5%
  - **Gold (minimal 500 poin):** Diskon 8%
  - **Platinum (minimal 1.500 poin):** Diskon 12%
- Penukaran poin menjadi potongan harga (`1 Poin = Rp 500`) dan catatan riwayat alergi/preferensi makanan tamu.

### Laporan, Keuangan & Shift
- **Dashboard & Ringkasan Harian:** Pantauan omzet hari ini, estimasi profit, menu terlaris, dan peringatan stok menipis.
- **Grafik Penjualan:** Visualisasi tren transaksi dan komposisi pendapatan per kategori menggunakan Chart.js.
- **Tutup Shift (Z-Report):** Rekap penerimaan tunai/non-tunai, pencatatan kas masuk/keluar, dan penghitungan selisih uang fisik di laci kasir.
- **Otorisasi PIN Supervisor:** Pengamanan berbasis *hash* SHA-256 untuk pembatalan transaksi (*void audit log*) serta akses jadwal dan data gaji staf.
- **Backup & Restore:** Ekspor laporan penjualan ke format CSV serta pencadangan dan pemulihan seluruh data aplikasi dalam format JSON.

## Teknologi

- **HTML5 & CSS3:** Antarmuka responsif dengan dukungan mode gelap (*dark mode*) dan mode terang (*light mode*).
- **Vanilla JavaScript:** Pengelolaan state aplikasi, perhitungan transaksi, dan sinkronisasi layar pelanggan via `BroadcastChannel`.
- **Web Storage API:** Penyimpanan data lokal menggunakan `localStorage`.
- **Chart.js:** Visualisasi grafik pada halaman analitik.

## Cara Menjalankan

Aplikasi ini tidak memerlukan proses instalasi atau *build*.

1. Unduh atau *clone* repositori ini:
   ```bash
   https://studiobuya.github.io/kasir/
   ```
2. Buka file `kasir.html` langsung menggunakan browser modern (Chrome, Edge, Firefox, atau Safari).
3. *(Opsional)* Gunakan ekstensi seperti **Live Server** di VS Code jika ingin membukanya melalui server lokal.

*Catatan: Koneksi internet diperlukan agar library Chart.js (dari CDN) dan generator kode QR dapat dimuat.*

## Struktur File

```text
├── papaninvestigasi.html    # Kode utama aplikasi (HTML, CSS, dan JavaScript)
├── LICENSE                  # Teks lisensi MIT
└── README.md                # Dokumentasi repositori
```

## Catatan Penyimpanan Data

Karena seluruh data tersimpan di `localStorage` browser, menghapus *cache* atau data situs pada browser akan menghapus riwayat transaksi dan pengaturan yang ada. Gunakan fitur **Backup** pada menu **Analytics & Shift** secara berkala untuk menyimpan salinan data dalam bentuk file `.json`.

## Lisensi

[MIT License](LICENSE)
