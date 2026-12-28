# WargaHubP06

Aplikasi Android berbasis **Jetpack Compose** untuk pencatatan dan pemantauan laporan warga secara lokal (*offline-first*). Proyek ini dibuat sebagai pemenuhan tugas Praktikum Pemrograman Mobile (`Laporan_P06_240104040161.docx`).

## Identitas Mahasiswa & Mata Kuliah

* **Nama:** Zakiah Khairani
* **NIM:** 240104040161
* **Kelas:** TI 24 B
* **Mata Kuliah:** Praktikum Pemrograman Mobile (PTI23043 • 1 SKS)
* **Dosen Pengampu:** Muhayat, M.IT

## Informasi Proyek

* **Nama Aplikasi:** WargaHub (`WargaHubP06`)
* **Package Name:** `id.antasari.p06.wargahub`
* **Teknologi Utama:** Kotlin, Jetpack Compose, Room Database, Coroutines/Flow
* **Build Configuration:** Android Gradle Plugin `8.13.1`, Gradle `8.13`
* **Perangkat Uji:** Emulator Pixel 8 (API 36.0 / API 37.0)
* **Database Lokal:** `wargahub-p06.db` (skema tersimpan di `app/schemas/`)

## Fitur Utama

1. **Autentikasi Lokal (Akun Demo):** Mendukung masuk dan keluar akun dengan validasi sesi serta proteksi halaman terproteksi.
2. **Navigasi 4 Tab:** *Beranda*, *Laporan*, *Layanan*, dan *Akun*.
3. **CRUD Laporan Lokal:** Tambah, lihat rincian, ubah, dan hapus laporan warga dengan penyimpanan penuh di perangkat (tetap berjalan saat **Mode pesawat** aktif).
4. **Pencarian & Filter:** Pencarian berdasarkan judul/lokasi dan penyaringan status (`SEMUA`, `BARU`, `DIPROSES`, `SELESAI`).
5. **Tema & Aksesibilitas:** Mendukung *tema terang*, *tema gelap*, penyesuaian skala font/tampilan besar, serta indikator fokus navigasi.
6. **Validasi Formulir:** Validasi input (mis. judul 5–100 karakter) dan umpan balik status penyimpanan lokal.

## Akun Demo Lokal

Untuk pengujian fitur warga dan petugas, gunakan kredensial simulasi berikut:

| Peran | Email | Kata Sandi |
| :--- | :--- | :--- |
| **Warga** | `nadia@demo.local` | `Warga#062026` |
| **Petugas** | `petugas@demo.local` | *(sesuai konfigurasi seed lokal)* |

> **Catatan:** Data pada aplikasi ini bersifat simulasi lokal dan tidak terhubung ke server kelurahan daring.

## Struktur Singkat Proyek

```text
WargaHubP06/
├── app/
│   ├── schemas/                  # Skema migrasi Room Database
│   └── src/
│       ├── main/                 # Kode sumber aplikasi (UI, domain, data, security, platform)
│       ├── test/                 # Unit test lokal
│       └── androidTest/          # Instrumented UI test (NavigationUiTest.kt)
├── build.gradle.kts
└── README.md
```

## Cara Menjalankan Aplikasi

1. Buka proyek `WargaHubP06` menggunakan **Android Studio**.
2. Biarkan proses *Gradle Sync* selesai (disarankan tetap menggunakan **AGP 8.13.1** sesuai konfigurasi awal proyek).
3. Jalankan emulator **Pixel 8 (API 36.0)** atau sambungkan perangkat fisik melalui USB/ADB.
4. Pastikan emulator sudah selesai *booting* hingga masuk *home screen*, lalu klik **Run (`app`)**.

Jika terjadi kendala `Couldn't terminate previous instance of app` saat menjalankan ulang di emulator, jalankan perintah berikut di Terminal:

```powershell
adb kill-server
adb start-server
adb devices -l
adb shell am force-stop id.antasari.p06.wargahub
```

## Pengujian Otomatis (`connectedDebugAndroidTest`)

Pengujian UI otomatis mencakup `NavigationUiTest.kt` (`badLoginStaysOutsideProtectedPages`, `fourTabsAndLogout`, `createEditDeleteThroughUi`, `emptyFormShowsValidation`, dan pengujian terkait).

Jalankan melalui Terminal:

```powershell
./gradlew :app:connectedDebugAndroidTest
```

Hasil laporan HTML dapat dibuka di:

```text
app/build/reports/androidTests/connected/debug/index.html
```

### Ringkasan Perbaikan Teknis (Debugging)

* **Gejala Awal:** `connectedDebugAndroidTest` mencapai **80%** (5 test, **1 failure** pada `NavigationUiTest.emptyFormShowsValidation`).
* **Penyebab:** Kurangnya sinkronisasi penantian kemunculan teks validasi `"Judul 5-100 karakter."`, *timeout* `waitTag` (`15000` ms), dan transisi `login()` yang belum menunggu tag `email`.
* **Perbaikan di `NavigationUiTest.kt`:**
  * Menaikkan *timeout* `waitUntil`/`waitTag` dari `15000` ms menjadi `20000` ms.
  * Menambahkan `waitTag("welcome")` dan `waitTag("email")` pada helper `login()`.
  * Menghapus `rule.mainClock.advanceTimeBy(600)` dan menggunakan `rule.waitForIdle()`.
  * Menambahkan `waitUntil` untuk teks `"Judul 5-100 karakter."` sebelum `assertExists()` pada `emptyFormShowsValidation()`.
* **Hasil Uji Ulang:** **100% lulus** (5 tests, 0 failures, 0 skipped).

## Ringkasan Skenario Manual Lanjutan & Keterbatasan

* **Mode Pesawat (M27 — Lulus):** Login demo Nadia, navigasi tab *Beranda*/*Laporan*, dan CRUD hapus laporan (`P06-A-003`) tetap berjalan secara lokal tanpa koneksi internet.
* **Aksesibilitas (M28 — Lulus dengan catatan):** Tata letak tetap terbaca pada skala font/display besar di tema terang maupun gelap dengan indikator fokus aktif. **TalkBack penuh** belum diverifikasi pada emulator yang digunakan.
* **Uji Pengguna Lain / Usability (Bagian 9.2 — Belum Diuji):** Pengujian dengan pengguna lain belum dilaksanakan pada sesi praktikum ini sehingga bukti sebelum–sesudah *usability* tidak disertakan dan direncanakan sebagai tindak lanjut.

## Lisensi & Atribusi

Dibuat untuk keperluan akademik/praktikum pada proyek `WargaHubP06`.