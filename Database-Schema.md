# 📊 Skema Database

Sistem ini menggunakan database relasional untuk memastikan integritas data aset. Berikut adalah tabel-tabel utamanya:

### 1. Tabel `assets`
Menyimpan informasi inti BMN.
* `code`: Kode unik barang.
* `nup`: Nomor Urut Pendaftaran.
* `name`: Nama aset.
* `price`: Harga perolehan.
* `condition`: Status (Baik, Rusak Ringan, Rusak Berat).

### 2. Tabel `rooms`
Daftar lokasi penyimpanan.
* `name`: Nama ruangan/gedung.

### 3. Tabel `mutations`
Mencatat sejarah perpindahan aset.
* `asset_id`: Relasi ke tabel aset.
* `from_room_id` & `to_room_id`: Riwayat lokasi.

### 4. Tabel `loans`
Manajemen peminjaman pegawai.
* `borrower_name`: Nama peminjam.
* `due_date`: Tanggal jatuh tempo pengembalian.
* `status`: (Dipinjam/Dikembalikan).