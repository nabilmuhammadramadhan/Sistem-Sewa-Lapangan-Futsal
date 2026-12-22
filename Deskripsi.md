# Deskripsi Sistem Informasi Penyewaan Lapangan Futsal

Dokumen ini merupakan spesifikasi deskriptif lengkap untuk Tugas Besar **Sistem Informasi Penyewaan Lapangan Futsal Berbasis Web**. Seluruh keputusan di dalamnya telah disesuaikan dengan masukan penguji—termasuk kejelasan **Class `Penyewa`**, urutan alur **Pilih Jadwal Dulu**, dan penerapan relasi **`«include»`**—dengan cakupan yang ringkas dan konsisten.

---

## 1. Gambaran Umum & Batasan Sistem

* **Nama Sistem (Usulan):** Sistem Informasi Penyewaan Lapangan Futsal Berbasis Web
* **Platform:** Aplikasi Web (*responsive*, dapat diakses melalui *browser* desktop maupun *smartphone*).
* **Tujuan:** Memudahkan pelanggan memeriksa jadwal kosong, memesan slot lapangan futsal secara mandiri, membayar otomatis tanpa verifikasi manual, dan mencetak resi digital, sekaligus membantu pengelola mengatur lapangan, ketersediaan jadwal, serta laporan penyewaan.

### Ruang Lingkup & Batasan
1. **Fokus Tunggal:** Hanya melayani penyewaan lapangan futsal (tidak mencakup kantin, sewa sepatu/rompi, sistem turnamen, maupun fitur *chat*).
2. **Skala Lokasi:** 1 lokasi venue yang memiliki beberapa lapangan (contoh: Lapangan 1, Lapangan 2, Lapangan 3) dengan **kualitas, fasilitas, dan harga yang sama semua**.
3. **Autentikasi:** Akun Penyewa dibuat melalui registrasi mandiri; akun Admin disediakan langsung oleh sistem (*seeder*) tanpa halaman registrasi publik.
4. **Integrasi Pembayaran:** Menggunakan *Payment Gateway* otomatis (contoh skema: QRIS / *Virtual Account* / *e-Wallet*, lunas 100%) tanpa fitur unggah bukti transfer manual dan tanpa verifikasi pembayaran oleh Admin.

---

## 2. Aturan Bisnis (*Business Rules*)

1. **Jam Operasional & Durasi Slot:** Venue buka setiap hari pukul `08:00–23:00 WIB` dan dibagi menjadi slot tetap berdurasi **1 jam** per slot (total 15 slot per lapangan per hari).
2. **Tarif Tunggal (*Flat Rate*):** Semua lapangan dan semua jam (siang/malam/akhir pekan) memakai **satu harga yang sama** per jam (contoh asumsi simulasi: `Rp100.000/jam`).
3. **Aturan Pesanan (*Single Date & Field*):** Dalam satu transaksi penyewaan, Penyewa memilih **1 tanggal**, **1 atau beberapa slot jam**, dan **1 lapangan** yang kosong di seluruh jam terpilih.
4. **Tenggat Pembayaran (15 Menit):** Begitu pesanan dibuat, slot terkunci sementara (`Menahan`) selama **15 menit** dan sistem membuat tagihan ke *Payment Gateway*. Jika tidak dibayar hingga tenggat berakhir, status pesanan otomatis berubah menjadi `Kadaluarsa` dan slot kembali `Tersedia`.
5. **Kebijakan Pembatalan (*No Self-Refund*):** Tidak disediakan fitur pembatalan mandiri atau *refund* otomatis di dalam sistem. Pesanan yang belum dibayar otomatis batal saat melewati 15 menit, sedangkan pesanan yang sudah `Lunas` bersifat final. *(Penyesuaian darurat/force majeure dilakukan langsung oleh Admin secara luring dengan menutup atau mengalihkan jadwal terkait.)*
6. **Penanganan Pelanggan *Offline* (*Walk-in*):** Tidak ada modul kasir *walk-in* terpisah. Pelanggan yang datang langsung diarahkan melakukan *booking* mandiri lewat web (bayar QRIS di tempat), atau jika transaksi terjadi di luar web, Admin cukup mengubah status slot terkait menjadi `Tidak Tersedia` di menu **Kelola Data Jadwal Lapangan**. *(Laporan pendapatan sistem hanya merekap transaksi yang tercatat melalui web.)*
7. **Syarat Penerbitan Resi:** Resi digital (kode *booking*, nomor resi, rincian jadwal, lapangan, dan nominal lunas) **hanya** dapat diterbitkan dan dicetak apabila pembayaran sudah berstatus `Lunas`.
8. **Daftar Status Sistem:**
   * **`JadwalLapangan` (4 status):** `Tersedia`, `Menahan`, `Terbooking`, `Tidak Tersedia` *(perawatan/tutup/blokir oleh Admin)*.
   * **`Penyewaan` (3 status):** `Menunggu Pembayaran`, `Lunas`, `Kadaluarsa`.
   * **`Pembayaran` (4 status):** `Pending`, `Berhasil`, `Gagal`, `Kadaluarsa`.
9. **Keamanan & Penghapusan Data:** Kata sandi wajib disimpan terenkripsi (*hash*), email tidak boleh duplikat, dan lapangan yang sudah memiliki riwayat transaksi atau *booking* aktif tidak dihapus permanen melainkan diubah statusnya menjadi `Nonaktif`.

---

## 3. Aktor, Daftar *Use Case*, & Relasi `«include»`

### Definisi Aktor (2 Aktor Utama)
* **Penyewa Lapangan:** Pelanggan atau perwakilan tim futsal. Sebelum *login*, penyewa hanya dapat mengakses **Daftar Lapangan & Jadwal**, **Registrasi Mandiri**, dan **Login**. Setelah *login*, penyewa dapat menyewa lapangan, membayar, memantau riwayat, dan mencetak resi.
* **Admin:** Pengelola venue yang bertugas mengelola master data lapangan, mengatur jadwal dan ketersediaan slot, serta melihat dan mencetak laporan penyewaan.

> **Catatan *Payment Gateway*:** Karena aktor pada *Use Case Diagram* dikunci tetap 2 orang, *Payment Gateway* diposisikan sebagai **layanan API eksternal** (tidak digambar sebagai aktor ke-3 pada *Use Case Diagram*, melainkan ditampilkan pada *Sequence*, *Component*, dan *Deployment Diagram*).

### Katalog Lengkap *Use Case* (15 *Use Case*)

| Kode | Nama Use Case | Aktor | Keterangan Singkat |
| :--- | :--- | :--- | :--- |
| **UC-01** | Registrasi Mandiri | Penyewa | Membuat akun penyewa baru (validasi keunikan email). |
| **UC-02** | Login | Penyewa, Admin | Masuk ke sistem menggunakan email & kata sandi sesuai hak akses (*role*). |
| **UC-03** | Logout | Penyewa, Admin | Mengakhiri sesi pengguna aktif. |
| **UC-04** | Melihat Daftar Lapangan & Jadwal | Penyewa *(bisa tanpa login)* | Melihat daftar lapangan yang tersedia beserta matriks jadwal per tanggal dan status slotnya. |
| **UC-05** | Melakukan Penyewaan | Penyewa *(wajib login)* | Memilih tanggal dan jam terlebih dahulu, memilih salah satu lapangan yang kosong, lalu mengonfirmasi pesanan. |
| **UC-06** | Cek Ketersediaan Jadwal | *(Included)* | Validasi sistem secara langsung bahwa slot yang dipilih belum terkunci atau dibooking pengguna lain. |
| **UC-07** | Hitung Total Biaya | *(Included)* | Menghitung total biaya secara otomatis (`jumlah slot jam × harga per jam`). |
| **UC-08** | Melakukan Pembayaran | Penyewa *(wajib login)* | Membayar pesanan melalui halaman *Payment Gateway*; status otomatis berubah `Lunas` saat *callback* sukses diterima. |
| **UC-09** | Melihat Riwayat & Status Penyewaan | Penyewa *(wajib login)* | Menampilkan daftar transaksi milik penyewa beserta status (`Menunggu Pembayaran`, `Lunas`, `Kadaluarsa`). |
| **UC-10** | Mencetak Resi | Penyewa *(wajib login)* | Menampilkan dan mengunduh/mencetak resi digital untuk pesanan yang sudah lunas. |
| **UC-11** | Cek Status Pembayaran Lunas | *(Included)* | Memastikan status penyewaan/pembayaran benar-benar `Lunas` sebelum resi diterbitkan. |
| **UC-12** | Mengelola Data Lapangan | Admin | Menambah, melihat, mengubah, atau menonaktifkan data master lapangan. |
| **UC-13** | Mengelola Data Jadwal Lapangan | Admin | Membuat (*generate*) slot harian serta mengubah status ketersediaan slot (`Tersedia` / `Tidak Tersedia`). |
| **UC-14** | Melihat Laporan Penyewaan | Admin | Menampilkan rekap transaksi dan total pendapatan berdasarkan filter tanggal dan/atau lapangan. |
| **UC-15** | Cetak / Ekspor Laporan | Admin *(opsional)* | Mengunduh laporan penyewaan yang sedang ditampilkan ke format PDF atau CSV. |

### Pemetaan Relasi `«include»` dan `«extend»`
* **UC-05 Melakukan Penyewaan** → `«include»` → **UC-06 Cek Ketersediaan Jadwal** *(wajib dijalankan setiap membuat pesanan agar tidak terjadi double booking).*
* **UC-05 Melakukan Penyewaan** → `«include»` → **UC-07 Hitung Total Biaya** *(wajib dijalankan untuk menentukan nominal tagihan sebelum pesanan disimpan).*
* **UC-10 Mencetak Resi** → `«include»` → **UC-11 Cek Status Pembayaran Lunas** *(wajib memastikan pesanan sudah lunas sebelum resi boleh dicetak).*
* **UC-15 Cetak / Ekspor Laporan** → `«extend»` → **UC-14 Melihat Laporan Penyewaan** *(opsional; Admin dapat sekadar melihat laporan di layar tanpa harus mengunduh berkas).*

> *Catatan Teknis:* `Login` dijadikan **pre-condition** pada skenario *use case* yang memerlukan autentikasi agar *Use Case Diagram* tetap rapi dan tidak dipenuhi garis `«include»` menuju oval `Login`.

---

## 4. Deskripsi Alur Utama (*Pilih Jadwal Dulu*)

Urutan alur berikut wajib konsisten di `Skenario`, `Activity Diagram`, `Sequence Diagram`, dan `Prototype`:

1. **Akses Awal & Autentikasi (UC-01, UC-02, UC-04):**
   * Pengunjung membuka web dan langsung dapat melihat daftar lapangan beserta kalender ketersediaan jadwal tanpa *login*.
   * Untuk melakukan pemesanan, pengguna wajib *login*. Jika belum punya akun, Penyewa mengisi form registrasi mandiri (nama lengkap, email, nomor telepon, alamat, kata sandi, dan nama tim opsional).
2. **Penyewaan — Pilih Jadwal Dulu (UC-05, UC-06, UC-07):**
   * Penyewa membuka halaman **Pesan Lapangan / Jadwal** dan memilih **Tanggal** bermain.
   * Sistem menampilkan slot jam `08:00–23:00 WIB` beserta indikator jumlah lapangan yang kosong pada tiap jam (contoh: `19:00–20:00 — Tersedia 2 lapangan`).
   * Penyewa memilih **1 atau beberapa slot jam** yang masih kosong.
   * Sistem memfilter dan menampilkan daftar **Lapangan** yang tersedia pada seluruh jam pilihan tersebut.
   * Penyewa memilih **1 Lapangan** (karena kualitas dan harga sama semua, penyewa bebas memilih nomor lapangan mana saja yang kosong) lalu menekan **"Lanjut Sewa"**.
   * Jika belum *login*, sistem mengarahkan ke halaman *Login* terlebih dahulu. Setelah terautentikasi, sistem menjalankan **Cek Ketersediaan Jadwal** (UC-06) dan **Hitung Total Biaya** (UC-07).
   * Penyewa menekan **"Konfirmasi Pesanan"**. Sistem menyimpan `Penyewaan` (`Menunggu Pembayaran`) beserta `DetailPenyewaan`, mengubah status tiap slot terpilih menjadi `Menahan`, dan menetapkan `batasWaktuBayar` (+15 menit).
3. **Pembayaran Otomatis (UC-08):**
   * Sistem membuat tagihan ke *Payment Gateway* (`Pembayaran` berstatus `Pending`) dan menampilkan metode bayar/halaman pembayaran beserta hitung mundur 15 menit. *(Bila Penyewa sempat menutup halaman, pembayaran tetap dapat dilanjutkan lewat menu **Riwayat Penyewaan** selama belum lewat 15 menit.)*
   * Penyewa menyelesaikan pembayaran. *Payment Gateway* mengirim *callback/webhook* ke sistem:
     * **Jika berhasil:** `Pembayaran` menjadi `Berhasil`, `Penyewaan` menjadi `Lunas`, `JadwalLapangan` berubah dari `Menahan` menjadi `Terbooking`, dan data `Resi` otomatis diterbitkan.
     * **Jika melewati 15 menit:** `Pembayaran` dan `Penyewaan` menjadi `Kadaluarsa`, dan slot `JadwalLapangan` otomatis kembali `Tersedia`.
4. **Riwayat & Cetak Resi (UC-09, UC-10, UC-11):**
   * Penyewa membuka menu **Riwayat Penyewaan**, memilih pesanan berstatus `Lunas`, lalu menekan **"Cetak Resi"**.
   * Sistem memeriksa status lunas (UC-11) dan menghasilkan tampilan/PDF resi lengkap dengan nomor resi, kode *booking*, tanggal, daftar jam, lapangan, dan total dibayar.
5. **Pengelolaan oleh Admin (UC-12, UC-13, UC-14, UC-15):**
   * **Kelola Lapangan:** Admin menambah lapangan baru, memperbarui nama/harga/status lapangan, atau menonaktifkan lapangan yang sedang tidak beroperasi.
   * **Kelola Jadwal:** Admin men-generate slot harian untuk periode mendatang dan mengubah status slot tertentu (`Tersedia` ↔ `Tidak Tersedia`) untuk keperluan perawatan atau penutupan jadwal.
   * **Laporan Penyewaan:** Admin memilih rentang tanggal (dan filter lapangan bila perlu) untuk melihat daftar transaksi `Lunas`, jumlah jam terpakai, serta total pendapatan. Jika dibutuhkan, Admin mengekspor hasilnya ke PDF/CSV.

---

## 5. Spesifikasi *Class Model* (Fokus Penjelasan `Penyewa`)

Sistem menerapkan pewarisan (*Generalization*) dari kelas induk abstrak **`Pengguna`** ke **`Penyewa`** dan **`Admin`**.

### Detail Lengkap Class `Penyewa` *(Subclass dari `Pengguna`)*

| Kategori | Visibilitas & Nama | Tipe Data | Keterangan / Aturan |
| :--- | :--- | :--- | :--- |
| **Atribut (Warisan)** | `# idPengguna` | `String` | ID unik akun dari kelas induk `Pengguna`. |
| **Atribut (Warisan)** | `# email`, `# passwordHash`, `# role`, `# createdAt` | `String / Enum / DateTime` | Email unik, kata sandi terenkripsi, peran `PENYEWA`, waktu daftar. |
| **Atribut Khusus** | `- kodePenyewa` | `String` | Kode pelanggan unik (contoh: `PYW-0001`). |
| **Atribut Khusus** | `- namaLengkap` | `String` | Nama lengkap penyewa (wajib, min. 3 karakter). |
| **Atribut Khusus** | `- noTelepon` | `String` | Nomor HP/WhatsApp aktif (numerik 10–13 digit). |
| **Atribut Khusus** | `- alamat` | `String` | Alamat domisili penyewa. |
| **Atribut Khusus** | `- namaTim` | `String` *(opsional)* | Nama tim/komunitas futsal untuk memudahkan identifikasi di lokasi. |
| **Method** | `+ registrasi(data)` | `Boolean` | Mendaftarkan akun penyewa baru dan membuat `kodePenyewa`. |
| **Method** | `+ lihatDaftarLapanganDanJadwal(tanggal)` | `List` | Melihat daftar lapangan serta slot jadwal tersedia pada tanggal pilihan. |
| **Method** | `+ ajukanPenyewaan(tanggal, listJadwal, lapangan)` | `Penyewaan` | Membuat pesanan baru dari jam dan lapangan yang dipilih. |
| **Method** | `+ lakukanPembayaran(idPenyewaan)` | `Pembayaran` | Membuka tagihan pembayaran otomatis via *Payment Gateway*. |
| **Method** | `+ lihatRiwayatPenyewaan()` | `List<Penyewaan>` | Mengambil daftar seluruh transaksi milik penyewa terkait. |
| **Method** | `+ cetakResi(idPenyewaan)` | `Resi` | Meminta resi digital untuk transaksi berstatus `Lunas`. |

### Daftar Seluruh Kelas Pendukung

| Kelas | Atribut Inti | Method Utama |
| :--- | :--- | :--- |
| **`Pengguna`** *(Abstract)* | `idPengguna`, `email`, `passwordHash`, `role`, `createdAt` | `login()`, `logout()`, `ubahPassword()` |
| **`Admin`** *(Subclass `Pengguna`)* | `kodeAdmin`, `namaLengkap`, `noTelepon` | `kelolaLapangan()`, `kelolaJadwal()`, `lihatLaporanPenyewaan()`, `eksporLaporan()` |
| **`Lapangan`** | `idLapangan`, `namaLapangan`, `hargaPerJam`, `statusLapangan` (`Aktif`/`Nonaktif`) | `tambah()`, `ubah()`, `nonaktifkan()`, `ambilSlotTersedia()` |
| **`JadwalLapangan`** | `idJadwal`, `idLapangan`, `tanggal`, `jamMulai`, `jamSelesai`, `statusKetersediaan`, `keterangan` | `cekTersedia()`, `ubahStatus()`, `generateSlotHarian()` |
| **`Penyewaan`** | `idPenyewaan`, `kodeBooking`, `idPenyewa`, `tanggalTransaksi`, `totalJam`, `totalBiaya`, `batasWaktuBayar`, `statusPenyewaan` | `hitungTotalBiaya()`, `ubahStatus()`, `cekKadaluarsa()` |
| **`DetailPenyewaan`** | `idDetail`, `idPenyewaan`, `idJadwal`, `hargaSatuan` | `simpanDetail()` |
| **`Pembayaran`** | `idPembayaran`, `idPenyewaan`, `idTransaksiGateway`, `metodeBayar`, `nominal`, `paymentUrl`, `waktuBayar`, `statusPembayaran` | `buatTagihanGateway()`, `prosesCallbackGateway()` |
| **`Resi`** | `idResi`, `nomorResi`, `idPenyewaan`, `tanggalTerbit`, `totalDibayar`, `kodeValidasi` | `terbitkanResi()`, `generatePDF()` |
| **`LaporanPenyewaan`** *(Service Class / Non-Tabel)* | `periodeMulai`, `periodeSelesai`, `filterLapangan` | `hitungRekapTransaksi()`, `hitungTotalPendapatan()`, `eksporLaporan()` |

### Relasi & *Multiplicity* Antar Kelas
* **Generalization:** `Penyewa` dan `Admin` mewarisi kelas abstrak `Pengguna`.
* **`Lapangan` `1` — `0..*` `JadwalLapangan`:** Satu lapangan memiliki banyak slot jadwal per hari dan per tanggal.
* **`Penyewa` `1` — `0..*` `Penyewaan`:** Satu penyewa dapat memiliki nol atau banyak transaksi; satu transaksi dibuat tepat oleh satu penyewa.
* **`Penyewaan` `1` — `1..*` `DetailPenyewaan` *(Composition)*:** Satu pesanan wajib berisi minimal satu slot jam (`DetailPenyewaan` menjaga histori harga dan memungkinkan 1 transaksi memesan lebih dari 1 jam).
* **`DetailPenyewaan` `0..*` — `1` `JadwalLapangan`:** Pada satu waktu hanya 1 transaksi aktif (`Menunggu Pembayaran`/`Lunas`) yang boleh menempati satu slot, sementara pesanan yang sudah `Kadaluarsa` tetap boleh menyimpan rujukan historis ke slot tersebut.
* **`Penyewaan` `1` — `0..1` `Pembayaran` *(Composition)*:** Satu pesanan memiliki tepat satu tagihan *Payment Gateway*.
* **`Penyewaan` `1` — `0..1` `Resi` *(Composition)*:** Resi belum ada (`0`) sebelum pembayaran lunas, dan terbit tepat satu (`1`) saat status menjadi `Lunas`.
* **`Admin` → `Lapangan`, `JadwalLapangan`, `LaporanPenyewaan` *(Association/Dependency)*:** Menggambarkan wewenang pengelolaan master data dan pelaporan oleh Admin.

---

## 6. Asumsi Arsitektur & Pemetaan Folder Tugas Besar

### Gambaran Arsitektur (`Component` & `Deployment Diagram`)
* **Frontend:** Aplikasi Web (HTML/CSS/JS atau *framework* web modern) yang dijalankan melalui *browser* desktop maupun *smartphone*.
* **Backend / Application Server:** REST API / Server Web dengan modul Autentikasi, Modul Lapangan & Jadwal, Modul Penyewaan, Modul Pembayaran (*webhook* + *scheduler* pengecekan kadaluarsa 15 menit), Modul Resi PDF, dan Modul Laporan.
* **Database Server:** Basis data relasional (contoh: MySQL / PostgreSQL) menyimpan 8 entitas tabel (`Pengguna`/`Penyewa`/`Admin`, `Lapangan`, `JadwalLapangan`, `Penyewaan`, `DetailPenyewaan`, `Pembayaran`, `Resi`).
* **Layanan Eksternal:** API *Payment Gateway* (contoh: Midtrans/Xendit sebagai ilustrasi *sandbox*) yang terhubung melalui HTTPS.

### Pemetaan ke Struktur Folder Tugas Besar

| Folder / Berkas | Isi & Prioritas yang Disarankan |
| :--- | :--- |
| **`Deskripsi (.md)`** | Dokumen `Deskripsi.md` ini sebagai acuan utama seluruh tim. |
| **`Usecase`** | 1 diagram (`K1_usecase_v01.drawio` & `.png`) berisi 2 aktor dan 15 *use case*. |
| **`Skenario`**, **`Activity`**, & **`Squence`** | Fokuskan pada **8 *use case* inti**: `Registrasi Mandiri`, `Login`, `Melakukan Penyewaan`, `Melakukan Pembayaran`, `Mencetak Resi`, `Mengelola Data Lapangan`, `Mengelola Data Jadwal Lapangan`, dan `Melihat Laporan Penyewaan`. |
| **`Class`** | 1 diagram (`K1_class_v01.drawio` & `.png`) berisi 10 kelas di Bagian 5 lengkap dengan visibilitas, tipe data, *method*, dan *multiplicity*. |
| **`Component`** & **`Deployment`** | Masing-masing 1 diagram sesuai asumsi arsitektur di atas. |
| **`Prototype`** | Rancang minimal 6 layar utama: *Katalog & Jadwal (Pilih Jam Dulu)*, *Pilih Lapangan Kosong & Ringkasan*, *Login/Register*, *Halaman Pembayaran*, *Riwayat & Resi Digital*, serta *Dashboard Admin (Lapangan, Jadwal, Laporan)*. |
| **`README.md`** | Daftar nama anggota, pembagian file, ringkasan revisi dari penguji, dan keterangan versi file (`v01`). |