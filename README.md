# Ujian Praktikum Flutter POS SQLite

**Nama Mahasiswa : LILIS THALISA**
**NIM : 362458302020**
**Kelompok : 6**

## Deskripsi Fitur yang Ditambahkan
**Menambahkan fitur file transaksi berdasarkan user logi, sehingga tiap user hanya dapat melihat transaksi miliknya**
**Dan menggunakan SharedPreferences untuk memfilter data transaksi di tabel transaksi**
**Menambahkan fitur “Ingat Saya” pada halaman login menggunakan SharedPreferences, sehingga ketika pengguna mencentang opsi ini, aplikasi akan menyimpan username dan langsung menuju ke halaman utama tanpa login ulang saat aplikasi dibuka kembali.**

## File yang Dimodifikasi 
**lib/screens/transaction_history_screen.dart untuk menambahkan _getTransactionsByUser() yang digunakan untuk melakukan transaksi berdasarkan username login**
**lib/screens/login_screen.dart — untuk menambahkan checkbox “Ingat Saya”, menyimpan username menggunakan SharedPreferences saat login sukses, serta memeriksa status login saat aplikasi dijalankan kembali.**
**lib/repository.dart — untuk menambahkan fungsi penyimpanan dan pengambilan username menggunakan SharedPreferences.**

## Cara Menjalankan Aplikasi
**flutter pub add shared_preferences**
**flutter pub get**
**flutter run**

## Screenshot
**tidak bisa dijalankan ke device karena penyimpanan laptopnya kurang dan file nya terlalu besar**

## Catatan Tambahan 
**pada penulisan shared_references salah**
**lalu tadi harus flutter pub get shared_preferences dan menambahkan shared preferences di pubspec.yaml**
**Fitur ingat saya menggunakan SharedPreferences untuk menyimpan username lokal secara aman. Jika ingin logout, data SharedPreferences dapat dihapus agar pengguna harus login kembali.**
