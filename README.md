# PA-Mobile — Evaluasi Implementasi Materi Mobile Programming (Pertemuan 9–13)

## 1. Tentang Proyek
PA-Mobile adalah aplikasi Flutter bertema katalog dan pemesanan produk BengkelKOM. Proyek mencakup autentikasi, katalog, favorit, keranjang, alamat, profil, pengaturan tampilan, serta fitur catatan. README ini mengevaluasi implementasi materi Pertemuan 9–13 berdasarkan struktur dan source code yang terdapat pada repository.

> **Catatan evaluasi:** Status “terimplementasi” berarti implementasi terlihat pada source code. Status tersebut tidak otomatis berarti semua skenario sudah diuji pada perangkat fisik atau seluruh platform.

## 2. Ringkasan Evaluasi Materi
| Materi | Status kode | Bukti utama |
|---|---|---|
| Pertemuan 9 — State dan MVVM | Terimplementasi | Provider/ChangeNotifier, provider fitur, View dan state terpisah |
| Pertemuan 10 — Async dan REST API | Terimplementasi | Future/async-await, layanan HTTP, DummyJSON dan API reverse geocoding |
| Pertemuan 11 — Penyimpanan Lokal | Terimplementasi | SQLite/sqflite untuk catatan, SharedPreferences untuk tema dan foto profil |
| Pertemuan 12 — Clean Architecture | Terimplementasi | Model, repository interface/implementasi, service, use case dan UI |
| Pertemuan 13 — Fitur Perangkat dan Izin | Terimplementasi | Image picker, izin kamera, GPS, geocoding dan reverse geocoding |

---

## 3. Pertemuan 9 — State Management dan MVVM
**Status: Terimplementasi pada source code.**

### Bagian implementasi
- `lib/main.dart`: menyediakan sejumlah provider aplikasi melalui `MultiProvider`, antara lain `CartProvider`, `AddressProvider`, `FavoriteProvider`, `ThemeProvider` dan `CatatanProvider`.
- `lib/ui/keranjang_pesanan/cart_provider.dart`: mengelola state keranjang.
- `lib/ui/katalog/favorite_provider.dart`: mengelola state favorit.
- `lib/ui/profil_alamat/address_provider.dart`: mengelola state alamat pengguna.
- `lib/ui/pengaturan/theme_provider.dart`: mengelola state tema.
- `lib/ui/catatan/catatan_provider.dart`: mengelola state dan operasi catatan.
- UI menggunakan `context.watch`, `context.read`, `context.select`, dan `Consumer` untuk membaca state atau memanggil tindakan.

### Mengapa materi dapat dikatakan diimplementasikan?
Provider dan `ChangeNotifier` memisahkan pengelolaan state dari widget tampilan. Perubahan state dapat diberitahukan melalui `notifyListeners()`, sehingga widget yang menggunakan state dapat diperbarui. Pola ini menunjukkan penerapan state management dan pendekatan MVVM-like (View dan pengelola state/ViewModel terpisah), meskipun proyek tidak mengikuti struktur MVVM textbook secara seragam pada setiap fitur.

---

## 4. Pertemuan 10 — Async dan REST API
**Status: Terimplementasi pada source code.**

### Bagian implementasi
- `lib/data/services/layanan_api.dart`: layanan HTTP menggunakan package `http`, menyediakan metode `get()` dan `post()`, memeriksa status respons dan mengubah respons JSON menjadi data Dart.
- `lib/data/repositories/repositori_catatan_impl.dart`: melakukan operasi data catatan secara asynchronous dan menangani hasil operasi.
- `lib/ui/auth/login_page.dart` dan `lib/ui/auth/register_page.dart`: proses autentikasi Firebase menggunakan operasi asynchronous.
- `lib/ui/profil_alamat/address_page.dart`: memperoleh lokasi dan menjalankan reverse geocoding; fallback menggunakan permintaan HTTP ke layanan OpenStreetMap/Nominatim.

### Mengapa materi dapat dikatakan diimplementasikan?
Kode memakai `Future`, `async`, dan `await` untuk operasi yang tidak langsung selesai, seperti permintaan jaringan, autentikasi, database dan lokasi. Layanan API memisahkan komunikasi HTTP dari UI. Implementasi ini sesuai dengan konsep pemrosesan asynchronous dan komunikasi API.

**Catatan:** `LayananApi` menggunakan endpoint dasar DummyJSON (`https://dummyjson.com`). Keberadaan kode request tidak membuktikan semua request berhasil setiap saat; hasil bergantung pada jaringan dan layanan API.

---

## 5. Pertemuan 11 — Penyimpanan Lokal
**Status: Terimplementasi pada source code.**

### A. SQLite / sqflite
- `lib/data/services/layanan_basis_data.dart`: membuka dan mengelola database SQLite, membuat tabel `catatan`, serta mengatur versi database dan upgrade.
- `lib/data/repositories/repositori_catatan_impl.dart`: query, insert, update dan delete data catatan; query menggunakan kondisi dan parameter (`whereArgs`).

### B. SharedPreferences
- `lib/main.dart`: membaca preferensi tema melalui `SharedPreferencesWithCache` sebelum aplikasi dijalankan.
- `lib/ui/pengaturan/theme_provider.dart`: menyimpan dan membaca pilihan tema.
- `lib/ui/profil_alamat/profile_page.dart`: menyimpan, membaca dan menghapus informasi foto profil dalam bentuk Base64/path pada SharedPreferences.

### Mengapa materi dapat dikatakan diimplementasikan?
SQLite digunakan untuk menyimpan data terstruktur berupa catatan, sedangkan SharedPreferences digunakan untuk data preferensi dan data sederhana yang terkait profil. Source code juga memperlihatkan pengelolaan versi database dan indeks.

---

## 6. Pertemuan 12 — Clean Architecture
**Status: Terimplementasi pada struktur dan alur fitur Catatan.**

### Bagian implementasi
- **Domain Model:** `lib/domain/models/catatan.dart` dan model lain di `lib/domain/models/` mendefinisikan bentuk data.
- **Repository Contract:** `lib/domain/repositories/repositori_catatan.dart` mendefinisikan operasi yang dibutuhkan untuk data catatan.
- **Use Case:** `lib/domain/usecases/catatan_usecases.dart` mengatur aturan dan proses operasi catatan.
- **Data/Repository Implementation:** `lib/data/repositories/repositori_catatan_impl.dart` mengimplementasikan akses data dan menghubungkan API serta penyimpanan lokal.
- **Services:** `lib/data/services/layanan_api.dart` dan `lib/data/services/layanan_basis_data.dart` menangani kebutuhan akses sumber data.
- **UI dan state:** `lib/ui/catatan/` berisi halaman/form dan pengelola state catatan.

### Mengapa materi dapat dikatakan diimplementasikan?
Fitur Catatan memiliki pemisahan model/domain, kontrak repository, use case, implementasi repository, service dan UI. UI tidak perlu mengimplementasikan query database secara langsung pada alur repository/use case tersebut. Struktur ini mencerminkan prinsip pemisahan tanggung jawab Clean Architecture.

**Catatan:** Implementasi Clean Architecture paling jelas terlihat pada fitur Catatan. Tidak semua fitur aplikasi harus dianggap telah mengikuti struktur ini secara penuh.

---

## 7. Pertemuan 13 — Fitur Perangkat dan Izin
**Status: Terimplementasi pada source code.**

### A. Foto Profil
- `lib/ui/profil_alamat/profile_page.dart` menggunakan `image_picker` untuk memilih gambar.
- Izin kamera diperiksa dan diminta menggunakan `permission_handler`.
- Data gambar profil disimpan menggunakan SharedPreferences, termasuk penyimpanan Base64 dan path, serta dapat dihapus.

### B. GPS dan alamat otomatis
- `lib/ui/profil_alamat/address_page.dart` menggunakan `geolocator` untuk memeriksa layanan lokasi, memeriksa/meminta izin dan mengambil koordinat.
- Reverse geocoding dilakukan dengan package `geocoding` pada platform yang didukung.
- Kode menyediakan fallback reverse geocoding menggunakan OpenStreetMap/Nominatim.

### C. Kode pengujian/helper fitur perangkat
- `lib/ui/testing/uji_fitur_perangkat.dart` memuat pemeriksaan logika inisial, konversi byte gambar/Base64, penyimpanan SharedPreferences, penyusunan alamat, format koordinat dan percobaan integrasi reverse geocoding.

### Mengapa materi dapat dikatakan diimplementasikan?
Aplikasi mengakses fitur perangkat (gambar dan lokasi), mengelola izin akses, dan menyediakan fallback ketika proses pengambilan alamat spesifik tidak berhasil atau platform menggunakan jalur alternatif. Hal ini sesuai dengan pokok materi fitur perangkat dan permission.

**Catatan:** Izin dan hasil GPS perlu diuji pada perangkat/platform aktual. Ketersediaan fitur dapat berbeda antara Android dan Web.

---

## 8. Struktur Folder yang Relevan
```text
lib/
├── data/
│   ├── repositories/
│   └── services/
├── domain/
│   ├── models/
│   ├── repositories/
│   └── usecases/
├── ui/
│   ├── auth/
│   ├── catatan/
│   ├── core/
│   ├── katalog/
│   ├── keranjang_pesanan/
│   ├── pengaturan/
│   ├── profil_alamat/
│   └── testing/
├── firebase_options.dart
└── main.dart
```

## 9. Kesimpulan
Berdasarkan pemeriksaan source code, materi Pertemuan 9 sampai Pertemuan 13 terlihat diimplementasikan dalam PA-Mobile. Implementasi tersebut meliputi state management dengan Provider, operasi asynchronous dan HTTP/API, penyimpanan lokal menggunakan SQLite dan SharedPreferences, pemisahan layer pada fitur Catatan, serta akses fitur perangkat berupa foto profil dan lokasi beserta pengelolaan izin.

Untuk memastikan implementasi benar-benar berfungsi saat aplikasi digunakan, disarankan melakukan demonstrasi dan pengujian langsung: perubahan state (keranjang/favorit), request API, persistensi catatan setelah aplikasi dimulai ulang, perubahan tema setelah restart, serta pemilihan foto dan pengambilan lokasi dengan izin yang sesuai.

## 10. Menjalankan Proyek
1. Pastikan Flutter SDK dan Android Studio/VS Code telah terpasang.
2. Buka folder repository PA-Mobile di IDE.
3. Jalankan `flutter pub get`.
4. Pastikan konfigurasi Firebase sesuai dengan perangkat/platform yang digunakan.
5. Jalankan aplikasi dengan `flutter run` atau pilih device melalui IDE.

---
*Dokumen ini dibuat berdasarkan pemeriksaan source code PA-Mobile dan materi Pertemuan 9–13 yang disediakan.*
