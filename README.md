# Kasir Dashboard

Aplikasi pencatat penjualan dan pengeluaran untuk toko kecil. Fitur dasarnya gratis, dan tetap bisa dipakai tanpa internet. Sebelumnya bernama Dimsum Dashboard.

> **Saat ini:** Windows sudah versi 1.6.0 (Kasir Dashboard). Android masih versi lama, Dimsum Dashboard 1.5.0, yang belum punya fitur berbayar. Jangan bayar lisensi untuk HP dulu.

## Unduh

- **[Unduh untuk Windows](https://github.com/andifatwa/dimsum-dashboard-download/raw/main/Dimsum-Dashboard-Windows.exe)** (Windows 11, 64-bit)
- **[Unduh untuk Android](https://github.com/andifatwa/dimsum-dashboard-download/raw/main/Dimsum-Dashboard-Android.apk)** (dibuat untuk Android 14, HP 64-bit)

Nama filenya masih memakai nama lama. Unduh hanya dari halaman ini.

## Fitur

**Gratis:** catat penjualan dan pengeluaran, laporan laba, mode kasir, tampilan gambar QRIS, struk, backup, dan sinkronisasi antar perangkat.

**Lisensi Rp 100.000:** pelacakan stok, scan barcode, dan ekspor laporan ke Excel (CSV). Cara membayar dan memasukkan kode ada di **Backup/Settings → Fitur berbayar**.

Satu lisensi berlaku untuk satu perangkat. Lisensi untuk PC toko juga mengaktifkan HP yang tersinkron dengannya. Kalau aplikasi di HP dihapus lalu dipasang lagi, ID perangkatnya berubah: hubungi penjual untuk kode baru.

Scan lewat kamera HP (Android) atau webcam (Windows). Scanner USB atau Bluetooth, atau ketik manual, bisa di semua perangkat.

Belum ada: pemrosesan pembayaran. Cetak struk memakai dialog cetak bawaan perangkat.

## Pasang di Windows

1. Buka file yang sudah diunduh.
2. Kalau muncul "Windows protected your PC", klik **More info**, lalu **Run anyway**. Peringatan ini muncul karena aplikasi belum memakai sertifikat berbayar.
3. Ikuti langkahnya sampai selesai. Komputer perlu tersambung ke internet saat pemasangan.

## Pasang di Android

1. Buka file APK yang sudah diunduh.
2. Kalau diminta, izinkan browser memasang aplikasi, lalu kembali dan ketuk **Instal**.
3. Kalau Android menolak karena pengembangnya belum terverifikasi, ikuti petunjuk di layar. Di beberapa negara, termasuk Indonesia, Android bisa meminta langkah tambahan dan waktu tunggu 24 jam.
4. Izin kamera baru diminta saat kamu pertama kali scan barcode.

## Memperbarui

Sebelum memperbarui, simpan cadangan lewat **Backup/Settings → Simpan file backup**.

**Android:** pasang versi baru di atas versi lama. **Jangan hapus aplikasi lama**, karena datanya ikut terhapus.

**Windows, dari Dimsum Dashboard:** versi baru terpasang di samping versi lama.

1. Pasang Kasir Dashboard.
2. Hapus "Dimsum Dashboard", dan **jangan centang "delete application data"**.
3. Buka Kasir Dashboard dan pastikan penjualanmu ada.

## Data kamu

Data penjualan disimpan di perangkatmu sendiri dan tidak dikirim ke pembuat aplikasi. Buat backup secara rutin.

Sinkronisasi antara PC dan HP bersifat opsional. Fitur ini memerlukan akun [Tailscale](https://tailscale.com) milikmu sendiri dan PC yang tetap menyala. iPhone memakai versi web yang dijalankan dari PC tersebut.

## Kredit

Desain mengikuti [unslop](https://github.com/heydamir/unslop) oleh Damir Sokolovsky, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), dengan perubahan.
