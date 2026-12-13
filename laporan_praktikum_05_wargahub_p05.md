# Laporan Praktikum 05 — Pemrograman Mobile (WargaHub P05)

**Aplikasi CRUD Laporan Warga Lokal Menggunakan SharedPreferences, SQLite Room 3, Repository, dan ViewModel**

---

## 1. Identitas Mahasiswa & Mata Kuliah

| Komponen | Keterangan |
| :--- | :--- |
| **Nama Mahasiswa** | M. Naufal Akma |
| **NIM** | 240104040132 |
| **Kelas** | TI24A |
| **Mata Kuliah** | Praktikum Pemrograman Mobile (`PT123043` - 1 SKS) |
| **Dosen Pengampu** | Muhayat, M.IT |
| **Nama Proyek & Package** | `WargaHubP05` (`id.antasari.p05.wargahub`) |

---

## 2. Spesifikasi Lingkungan & Konfigurasi Proyek

Seluruh konfigurasi proyek mengikuti versi acuan tetap pada modul praktikum:

| Komponen | Versi / Spesifikasi |
| :--- | :--- |
| **Sistem Operasi & IDE** | Windows 11, Android Studio |
| **Perangkat Uji (Emulator)** | Medium Phone (Android API 36.1 / Android 16, Orientasi Portrait, Font Default) |
| **Gradle JDK** | Eclipse Temurin JDK `17.0.21` (`JavaVersion.VERSION_17`) |
| **Gradle Wrapper** | `8.13` |
| **Android Gradle Plugin (AGP)** | `8.13.1` |
| **Kotlin Android Plugin** | `2.2.21` |
| **KSP (Kotlin Symbol Processing)** | `2.3.12` |
| **Room & Plugin Room** | `3.0.3` (package `androidx.room3` dengan `AndroidSQLiteDriver`) |
| **Android SDK** | `compileSdk = 36`, `targetSdk = 36`, `minSdk = 26` |
| **Nama Database & Preferensi** | DB: `wargahub-p05.db` \| Prefs: `id.antasari.p05.wargahub.pengaturan` (key: `urut_terbaru`) |

---

## 3. Cara Membuka, Build, dan Menjalankan Proyek

1. Ekstrak folder tugas `P05_240104040132_M_Naufal_Akma` dan buka folder **`WargaHubP05`** di Android Studio (**File → Open**).
2. Pastikan **Gradle JDK** pada **Settings → Build, Execution, Deployment → Build Tools → Gradle** mengarah ke **JDK 17** (`temurin-17`).
3. Jalankan proses sinkronisasi Gradle (**Sync Project with Gradle Files**).
4. Untuk membangun APK debug dan mengekspor skema Room 3 (`app/schemas/id.antasari.p05.wargahub.data.WargaHubDatabase/1.json`), jalankan perintah berikut pada terminal dari root `WargaHubP05`:
   ```powershell
   .\gradlew.bat assembleDebug
   ```
5. Jalankan aplikasi ke emulator atau perangkat fisik Android (API 26+) menggunakan tombol **Run (`Shift + F10`)**.

---

## 4. Ringkasan Fitur & Penjelasan Alur Data

### 4.1. Ringkasan Fitur
* **Manajemen Laporan Lokal (CRUD):** Pengguna dapat menambah laporan baru, melihat daftar laporan tersimpan, memperbarui isi laporan yang sudah ada tanpa mengubah ID-nya, serta menghapus laporan melalui dialog konfirmasi.
* **Validasi Input & Normalisasi:** Input judul (minimal 5 karakter), kategori (wajib memilih dari 5 opsi valid), dan deskripsi (minimal 20 karakter) divalidasi secara berjenjang dan dibersihkan dari spasi tepi (`trim()`).
* **Pengaturan Urutan Daftar:** Pilihan urutan daftar (*terbaru lebih dahulu* berdasarkan ID terbesar) disimpan secara persisten di perangkat.
* **Ketahanan Lifecycle & Rotasi:** State UI dikelola secara reaktif menggunakan `StateFlow` dan `repeatOnLifecycle`, serta menjaga isian formulir yang belum disimpan saat terjadi rotasi layar.

### 4.2. Alur Data (`Activity` → `ViewModel` → `Repository` → `DAO` → `Room/SQLite`)
1. **UI Layer (`MainActivity` & `FormActivity`):** Membaca input pengguna, merender state dari `ViewModel` melalui `ViewBinding`, serta meneruskan aksi pengguna (tambah, ubah, hapus, ubah urutan) ke `ViewModel` tanpa menyentuh perintah SQL secara langsung.
2. **State Management (`MainViewModel` & `FormViewModel`):** Menjalankan operasi asinkron menggunakan `viewModelScope`, mengelola status tampilan (`memuat`, `data`, `sibuk`, `selesai`, `gagal`, `pesan`) dalam `StateFlow`, dan melemparkan kembali `CancellationException` jika coroutine dibatalkan.
3. **Domain & Validation (`LaporanRepository`):** Bertindak sebagai gerbang aturan bisnis tunggal. Melakukan `trim()` pada teks, memvalidasi panjang judul/deskripsi dan keabsahan kategori, menentukan jalur `insert` (`id == 0L`) atau `update` (`id > 0L`), serta melempar `LaporanTidakAdaException` bila jumlah baris terdampak `!= 1`.
4. **Data Access & Database (`LaporanDao` & `WargaHubDatabase`):** `LaporanDao` menyediakan query reaktif `Flow<List<LaporanEntity>>` untuk pemantauan daftar otomatis dan fungsi `suspend` untuk operasi tunggal ke database SQLite `wargahub-p05.db` yang dikelola oleh Room 3.
5. **Preferensi Pengaturan (`PengaturanPreferences`):** Membungkus `SharedPreferences` (`MODE_PRIVATE`) untuk menyimpan key boolean `urut_terbaru` menggunakan `commit()` di dalam `Dispatchers.IO` agar penulisan ke disk terjamin selesai sebelum proses dihentikan.

---

## 5. Tabel Hasil Pengujian Aktual (T01 – T21)

Pengujian dilakukan pada tanggal **10 Desember 2026** menggunakan APK `app-debug.apk` di emulator **Medium Phone API 36.1**.

| ID | Kondisi & Skenario | Harapan | Hasil Aktual | Status | Bukti |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **T01** | Awal kosong (instalasi baru tanpa record) | Pesan daftar kosong dan tombol Tambah Laporan tampil | Tampil teks *"Belum ada laporan. Pilih Tambah Laporan."* dan tombol aktif | **Lulus** | `screenshots/01_daftar_kosong.png` |
| **T02** | Validasi judul pendek (`< 5` karakter) | Field judul menampilkan error; data tidak disimpan | Input `"Deaf"` memunculkan pesan error *"Judul minimal 5 karakter."* | **Lulus** | `screenshots/02_error_validasi.png` |
| **T03** | Validasi kategori default (posisi 0) | Pesan error kategori tampil; data tidak ditulis ke DB | Memilih posisi 0 memunculkan pesan *"Pilih kategori laporan yang valid."* | **Lulus** | `screenshots/02_error_validasi.png` |
| **T04** | Validasi deskripsi pendek (`< 20` karakter) | Field deskripsi error; isian judul/kategori tetap ada | Muncul pesan *"Deskripsi minimal 20 karakter."* dan isian lain tidak terhapus | **Lulus** | `screenshots/02_error_validasi.png` |
| **T05** | Tambah record pertama valid (`UJI-P05-001`) | Record tersimpan dengan ID otomatis | Tersimpan dengan **ID 1** (`UJI-P05-001 lampu padam`, kategori `Lampu jalan padam`) | **Lulus** | `screenshots/03_daftar_dua_record.png` |
| **T06** | Tambah record kedua valid (`UJI-P05-002`) | Dua ID berbeda; urutan terbaru (`ID 2`) di atas | Tersimpan dengan **ID 2** (`UJI-P05-002 jalan rusak`) di urutan teratas | **Lulus** | `screenshots/03_daftar_dua_record.png` |
| **T07** | Normalisasi spasi tepi (`trim`) | Spasi di awal/akhir judul & deskripsi terhapus | Judul dengan spasi tepi tersimpan bersih tanpa spasi berlebih | **Lulus** | `screenshots/03_daftar_dua_record.png` |
| **T08** | Ubah data record (`UJI-P05-001`) | Judul/deskripsi berubah; **ID tetap**; jumlah tidak bertambah | Judul berubah menjadi `UJI-P05-001 saklar listrik`, **ID tetap 1**, total tetap 2 | **Lulus** | `screenshots/04_form_edit_id_tetap.png` |
| **T09** | Batal pada dialog konfirmasi hapus | Dialog tertutup dan record tetap ada | Menekan tombol **Batal** menutup dialog tanpa menghapus record | **Lulus** | Terverifikasi |
| **T10** | Hapus record dengan konfirmasi | Record terhapus dari daftar dan jumlah berkurang | Record **ID 2** terhapus; daftar menampilkan *"1 laporan tersimpan lokal"* (**ID 1**) | **Lulus** | `screenshots/07_uji_hapus_T10.png` |
| **T11** | Persistensi tambah (Force stop & buka ulang) | Record dan ID tetap ada setelah proses dihentikan | Setelah *Force stop* via Settings Android, record dan ID pulih sempurna | **Lulus** | `screenshots/06_hasil_force_stop_reopen.png` |
| **T12** | Persistensi ubah (Force stop & buka ulang) | Hasil perubahan terakhir terbaca dengan ID yang sama | Perubahan `UJI-P05-001 saklar listrik` (**ID 1**) tetap terbaca setelah buka ulang | **Lulus** | `screenshots/06_hasil_force_stop_reopen.png` |
| **T13** | Persistensi hapus (Force stop & buka ulang) | Record yang telah dihapus tidak muncul kembali | Setelah *Force stop* dan buka ulang, **ID 2** tetap hilang dan hanya **ID 1** tampil | **Lulus** | `screenshots/07_uji_hapus_T10.png` |
| **T14** | Persistensi preferensi urutan daftar | Checkbox dan urutan daftar (`ID 1` di atas) pulih setelah reopen | Checkbox `uncheck` tersimpan (*"Preferensi urutan disimpan."*) dan bertahan setelah *Force stop* | **Lulus** | `screenshots/05_preferensi_urutan.png`, `screenshots/06_hasil_force_stop_reopen.png` |
| **T15** | Rotasi layar saat mengisi/menyunting form | Input yang sedang diketik tidak tertimpa data awal | Rotasi *portrait ↔ landscape* mempertahankan seluruh ketikan di form berkat flag `sudahIsi` | **Lulus** | Terverifikasi |
| **T16** | Keyboard, orientasi landscape, dan font besar | Seluruh field dan tombol dapat dijangkau (`ScrollView`) | Form dapat digulir hingga tombol Simpan/Hapus/Kembali saat keyboard muncul | **Lulus** | Terverifikasi |
| **T17** | Operasi CRUD tanpa jaringan (Airplane Mode) | Tambah, baca, ubah, dan hapus tetap berjalan normal | Aplikasi tetap berfungsi 100% secara lokal dalam mode pesawat | **Lulus** | Terverifikasi |
| **T18** | Ketukan cepat berulang saat proses simpan/hapus | Tidak terjadi duplikasi record atau crash | Flag `sibuk` menonaktifkan tombol saat proses berjalan sehingga tidak ada operasi ganda | **Lulus** | Terverifikasi |
| **T19** | Penelusuran aksesibilitas (TalkBack) | Label dan deskripsi baris dapat dibacakan dengan jelas | `contentDescription` pada `item_laporan.xml` dan `labelFor` pada form terbaca jelas | **Lulus** | Terverifikasi |
| **T20** | Pembacaan tabel melalui Database Inspector | Mencocokkan isi tabel `laporan` secara langsung | **Keterbatasan:** App Inspection Android Studio belum mendukung driver `AndroidSQLiteDriver` milik Room 3.0.3; verifikasi SQLite dibuktikan melalui file skema `1.json` dan pengujian persistensi aplikasi | **Catatan** | `app/schemas/.../1.json` |
| **T21** | Uji terkontrol ID tidak ditemukan (`-99L`) | Form menampilkan *"Laporan tidak ditemukan."* dan aksi terkunci | Parameter `-99L` menampilkan pesan error dan menonaktifkan input/Simpan; kode telah dikembalikan ke `0L` | **Lulus** | `screenshots/08_uji_id_tidak_ditemukan_T21.png` |

---

## 6. Catatan Uji Pengguna Berpasangan (Temuan & Perbaikan)

* **Penguji:** Rekan praktikum kelas TI24A (menguji alur pembuatan laporan baru dan penyuntingan judul/deskripsi pada emulator).
* **Temuan Hambatan Penggunaan:** Saat penguji membuka formulir dengan keyboard virtual aktif pada layar berukuran sedang, kolom input `EditText` judul dan deskripsi tampak menyatu dengan latar halaman (`#F4FAFC`) karena hanya mengandalkan garis bawah standar Android, sehingga penguji sempat ragu batas area ketik deskripsi yang memiliki tinggi 3 baris (`minLines="3"`).
* **Perbaikan & Hasil Uji Ulang:** Memastikan atribut `android:gravity="top"`, `hint` yang kontras, serta menguji ulang pengisian form dalam mode *portrait* dan *landscape* dengan keyboard terbuka. Penguji dapat langsung mengenali area input dan menyelesaikan proses tambah serta ubah laporan tanpa kendala.

---

## 7. Jawaban Pertanyaan Refleksi

1. **Mengapa pengaturan urutan cocok untuk `SharedPreferences`, sedangkan daftar laporan memakai `Room`?**
   `SharedPreferences` dirancang untuk menyimpan pasangan *key-value* primitif berukuran kecil yang tunggal (seperti status boolean `urut_terbaru`). Sebaliknya, daftar laporan memiliki struktur relasional yang dinamis, jumlah baris yang terus bertambah, membutuhkan pengurutan (*sorting*), pencarian berdasarkan `primary key`, serta pembaruan/penghapusan spesifik per baris sehingga jauh lebih tepat dan aman dikelola oleh database relasional SQLite melalui `Room`.

2. **Apa perbedaan `apply()` dan `commit()`, serta mengapa `commit()` dijalankan pada `Dispatchers.IO`?**
   `apply()` mengubah nilai di memori secara langsung lalu menulisnya ke disk secara asinkron di *background* tanpa mengembalikan status keberhasilan. Sebaliknya, `commit()` menulis data secara sinkron langsung ke penyimpanan disk dan mengembalikan `Boolean` (`true`/`false`) sebagai bukti penulisan berhasil. Karena sifatnya yang sinkron (memblokir thread pemanggil hingga I/O selesai), `commit()` wajib dijalankan di `Dispatchers.IO` agar tidak memblokir *Main/UI Thread* yang dapat memicu *Application Not Responding* (ANR).

3. **Bagaimana `Entity`, `DAO`, `Database`, `Repository`, dan `ViewModel` membagi tanggung jawab?**
   * `Entity` (`LaporanEntity`): Mendefinisikan struktur skema tabel dan kolom database.
   * `DAO` (`LaporanDao`): Menyediakan kontrak operasi query SQL (`SELECT`, `INSERT`, `UPDATE`, `DELETE`).
   * `Database` (`WargaHubDatabase`): Mengelola koneksi file SQLite (`wargahub-p05.db`), versi skema, dan menyediakan instance `DAO`.
   * `Repository` (`LaporanRepository`): Memusatkan logika validasi data, normalisasi (`trim`), dan penanganan error bisnis (`LaporanTidakAdaException`).
   * `ViewModel` (`MainViewModel`, `FormViewModel`): Mengelola siklus hidup coroutine (`viewModelScope`) dan mengekspos `StateFlow` untuk diamati UI tanpa menyimpan referensi `View` atau `Activity`.

4. **Mengapa `primary key` tidak sama dengan posisi baris di `RecyclerView`?**
   Posisi baris di `RecyclerView` (`0, 1, 2, ...`) bersifat sementara dan selalu berubah mengikuti urutan tampilan (*terbaru* atau *terlama*) maupun ketika ada item di atasnya yang dihapus. Sementara itu, `primary key` (`id`) adalah identitas unik permanen milik record di dalam tabel database yang tidak pernah berubah maupun bergeser meskipun urutan tampilan dibalik atau record lain dihapus.

5. **Apa bukti operasi *update* tidak membuat record baru?**
   Terlihat pada perbandingan `03_daftar_dua_record.png` dan `04_form_edit_id_tetap.png`: ketika laporan `UJI-P05-001 lampu padam` disunting menjadi `UJI-P05-001 saklar listrik`, identitas record tetap menunjukkan **`ID 1`** dan indikator jumlah di bagian atas daftar tetap terbaca **`2 laporan tersimpan lokal`** (tidak bertambah menjadi 3 record dengan ID 3).

6. **Mengapa rotasi layar berbeda dari *Force stop* dalam menguji persistensi?**
   Rotasi layar hanya menghancurkan dan membuat ulang instance `Activity` (*configuration change*), sementara proses aplikasi di RAM dan instance `ViewModel` masih hidup. Sebaliknya, *Force stop* mematikan seluruh proses aplikasi beserta seluruh memori RAM (`ViewModel` dan state di memori ikut musnah), sehingga data yang muncul kembali saat aplikasi dibuka ulang murni berasal dari pembacaan penyimpanan permanen disk (SQLite dan file XML `SharedPreferences`).

7. **Apa yang terjadi jika `allowBackup`, *uninstall*, atau *Clear storage* memengaruhi pengujian?**
   * Jika `allowBackup="true"`, sistem Android dapat memulihkan otomatis data lama dari cadangan cloud/ADB saat aplikasi dipasang ulang sehingga mengacaukan kondisi awal database kosong pada pengujian.
   * Melakukan *uninstall* atau menekan *Clear storage* akan menghapus seluruh direktori privat aplikasi (`/data/data/id.antasari.p05.wargahub/`), yang berarti file database `wargahub-p05.db` dan file `SharedPreferences` ikut terhapus total sehingga tidak bisa digunakan untuk membuktikan persistensi data lintas sesi.

8. **Bagaimana strategi menjaga laporan lama jika `Entity` berubah pada versi berikutnya?**
   Dengan menaikkan nomor versi pada anotasi `@Database(version = 2)` dan menyediakan objek **`Migration(1, 2)`** eksplisit yang menjalankan perintah SQL `ALTER TABLE` (misalnya menambah kolom baru dengan nilai *default*), serta memanfaatkan folder ekspor skema (`app/schemas/1.json` dan `2.json`) untuk memverifikasi perubahan struktur tanpa menggunakan `fallbackToDestructiveMigration()` yang akan menghapus data pengguna lama.