<!-- Identifikasi Aktor dan Generalisasi -->

| Aktor | Kedudukan | Tujuan terhadap Sistem |
| --- | --- | --- |
| Penyewa | Umum (general), baru | Peran umum bagi penyewa lapangan futsal. Mewariskan fungsinya kepada Individu dan Tim/Klub. |
| Individu | Khusus dari Penyewa | Melihat ketersediaan dan mengajukan sewa (diwarisi dari Penyewa), ditambah mencetak bukti pengajuan sebagai asosiasi khususnya sendiri. |
| Tim/Klub | Khusus dari Penyewa | Melihat ketersediaan dan mengajukan sewa (diwarisi dari Penyewa). |
| Petugas | Tetap | Mengelola data lapangan, memproses keputusan sewa, dan mencatat check-in/pengembalian lapangan. |
| Pemilik/Pengelola | Tetap | Melihat laporan penyewaan. |

<!-- Katalog Use Case -->
| ID | Nama Use Case | Peran dalam Model | Sumber Kebutuhan |
|---|---|---|---|
| FTS-UC01 | Lihat Ketersediaan Jadwal | Fungsi aktor umum Penyewa | FTS-R01, FTS-R07 |
| FTS-UC02 | Kelola Data Lapangan | Use case UMUM bagi FTS-UC08, FTS-UC09, FTS-UC10 | FTS-R02, FTS-R08 |
| FTS-UC03 | Ajukan Sewa Lapangan | Fungsi aktor umum Penyewa; menyertakan FTS-UC04; direalisasikan FTS-CO01 | FTS-R03, FTS-R07 |
| FTS-UC04 | Periksa Ketersediaan Jadwal | Perilaku yang disertakan FTS-UC03 | FTS-R03 |
| FTS-UC05 | Cetak Bukti Pengajuan | Tambahan bersyarat pada FTS-UC03 melalui «extend» | FTS-R04 |
| FTS-UC06 | Proses Keputusan Sewa | Fungsi utama petugas | FTS-R05 |
| FTS-UC07 | Lihat Laporan Penyewaan | Fungsi utama pemilik/pengelola | FTS-R06 |
| FTS-UC08 | Tambah Data Lapangan | Use case KHUSUS dari FTS-UC02 | FTS-R08 |
| FTS-UC09 | Ubah Data Lapangan | Use case KHUSUS dari FTS-UC02 | FTS-R08 |
| FTS-UC10 | Hapus Data Lapangan | Use case KHUSUS dari FTS-UC02 | FTS-R08 |
| FTS-UC11 | Catat Check-in/Pengembalian Lapangan | Fungsi utama petugas; direalisasikan FTS-CO02 | FTS-R09 |
| FTS-UC12 | Periksa Kondisi Lapangan | Perilaku yang disertakan FTS-UC11 | FTS-R10 |

<!-- Generalization Aktor -->
• Individu adalah bentuk khusus dari Penyewa, dan Tim/Klub adalah bentuk khusus dari Penyewa. Alasan: keduanya berbagi fungsi yang sama, yaitu melihat ketersediaan jadwal dan mengajukan sewa.
• Asosiasi ke FTS-UC01 dan FTS-UC03 digambar satu kali, yaitu dari Penyewa. Jangan menggambar garis yang sama dari Individu dan dari Tim/Klub.
• Asosiasi Individu ke FTS-UC05 Cetak Bukti Pengajuan tidak ikut dipindahkan dan tidak dihapus, karena fungsi itu khusus individu. Asosiasi ini menjadi contoh asosiasi tambahan milik aktor khusus.
• Periksa arah panah pada gambar: ujung segitiga kosong harus menempel pada Penyewa, bukan pada Individu dan bukan pada Tim/Klub. Karena Penyewa digambar di tengah, panah Individu mengarah ke bawah dan panah Tim/Klub mengarah ke atas; keduanya berakhir pada Penyewa.

<!-- Generalization Use Case -->
• FTS-UC08, FTS-UC09, dan FTS-UC10 adalah bentuk khusus dari FTS-UC02 Kelola Data Lapangan. Alasan: ketiganya adalah bentuk khusus pengelolaan data lapangan.
• Tuliskan untuk setiap use case khusus satu kalimat perilaku pembedanya. Tambah menghasilkan data lapangan baru. Ubah menghasilkan data lapangan yang berubah. Hapus menghasilkan data lapangan yang terhapus dengan syarat pada aturan studi kasus.

<!-- Collaboration -->
| ID | Nama Collaboration (Sama dengan Nama Use Case) | Use Case yang Direalisasikan |
|---|---|---|
| FTS-CO01 | Ajukan Sewa Lapangan | FTS-UC03: Ajukan Sewa Lapangan |
| FTS-CO02 | Catat Check-in/Pengembalian Lapangan | FTS-UC11: Catat Check-in/Pengembalian Lapangan |

<!-- Skenario Use Case: FTS-UC11 -->

| Elemen | ID dan Nama |
|---|---|
| FTS-UC11: Catat Check-in/Pengembalian Lapangan | FTS-UC11: Catat Check-in/Pengembalian Lapangan |
| Elemen | FTS-UC11: Catat Check-in/Pengembalian Lapangan |
| Sumber kebutuhan | FTS-R09 dan FTS-R10 |
| Tujuan | Check-in/pengembalian lapangan tercatat dan status sewa serta kondisi lapangan terbarui |
| Aktor utama | Petugas |
| Pemicu | Petugas memilih fungsi pencatatan check-in/pengembalian dan menentukan sewa yang akan diproses |
| Prasyarat | Petugas telah terautentikasi; sewa terpilih berstatus Disetujui |
| Pascakondisi berhasil | Check-in/pengembalian tercatat dengan waktu dan kondisi lapangan; status sewa menjadi Digunakan/Selesai |
| Pascakondisi gagal | Tidak ada check-in/pengembalian baru yang tercatat; status sewa tidak berubah |
| Include | FTS-UC12: Periksa Kondisi Lapangan |
| Collaboration | FTS-CO02: Catat Check-in/Pengembalian Lapangan |

<!-- Alur Utama -->
| Langkah | Tindakan Petugas | Respons Sistem |
|---|---|---|
| 1 | Memilih sewa yang akan diproses | Menampilkan data sewa terpilih dan statusnya |
| 2 | Mengonfirmasi lapangan dan jadwal yang digunakan | Menampung konfirmasi petugas |
| 3 | Tidak ada | Memeriksa status sewa harus Disetujui |
| 4 | Tidak ada | Menjalankan FTS-UC12: memeriksa dan mencatat kondisi lapangan |
| 5 | Menyimpan pencatatan check-in/pengembalian | Menyimpan waktu dan kondisi; mengubah status sewa menjadi Digunakan/Selesai |
| 6 | Melihat konfirmasi | Menampilkan ringkasan check-in/pengembalian |

<!-- Alur alternatif atau pengecualian -->
• A1: Status bukan Disetujui (pada langkah 3): sistem menolak pencatatan dan menampilkan status sewa saat ini. Pascakondisi gagal berlaku; tidak ada data yang disimpan.
• A2: Kondisi Lapangan Rusak Ringan atau Rusak Berat (pada langkah 4): sistem tetap menyimpan pencatatan, menandai kondisi tersebut pada data lapangan, dan check-in/pengembalian tetap tercatat. Kerusakan tidak otomatis menimbulkan denda pada model ini.
• A3: Jadwal atau lapangan tidak sesuai (pada langkah 2): sistem meminta petugas memeriksa kembali isian sebelum penyimpanan; pencatatan tidak disimpan sampai data sesuai atau dikoreksi.