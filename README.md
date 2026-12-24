# RAFFZ CAR

Situs web penyewaan mobil RAFFZ CAR berbasis PHP dan MySQL. Proyek ini merupakan proyek pertama RAFFZ Tech dan sudah terhubung dengan payment gateway Midtrans.

## Fitur

- Daftar mobil dan formulir pemesanan
- Pilihan sewa dengan atau tanpa sopir
- Pembayaran melalui Midtrans Snap
- Status dan riwayat pemesanan
- Panel admin untuk mengelola mobil, sopir, dan pemesanan

## Teknologi

- PHP
- MySQL
- Midtrans (mode sandbox)
- HTML, CSS, dan JavaScript

## Struktur Proyek

| Lokasi | Isi |
|---|---|
| `Homepage, Listmobil, Kontak, Aboutpage` | Halaman publik |
| `HalamanSewa, HalamanPembayaran` | Pemesanan dan pembayaran |
| `StatusPemesananRiwayat` | Status dan riwayat |
| `Admin` | Panel admin |
| `midtrans` | Pustaka Midtrans untuk PHP |

## Cara Menjalankan

Prasyarat: PHP dan MySQL, misalnya melalui XAMPP.

1. Letakkan repositori di dalam folder `htdocs`.
2. Buat basis data `rental_mobil`, lalu impor berkas `rental_mobil (7).sql`. Koneksi diatur pada `Admin/config/config.php`.
3. Jalankan Apache dan MySQL.
4. Buka `http://localhost/raffz/` melalui peramban.

## Catatan

- Sebagian kode merujuk folder `admin`, sedangkan nama folder sebenarnya `Admin`. Perbedaan ini tidak berpengaruh di Windows, tetapi menimbulkan galat di Linux.
