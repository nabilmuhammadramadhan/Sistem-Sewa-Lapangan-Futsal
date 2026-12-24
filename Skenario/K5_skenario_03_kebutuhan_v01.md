<!-- Deskripsi -->
Skenario berikut merupakan bahan latihan yang ditetapkan untuk jobsheet, bukan hasil pengumpulan kebutuhan lapangan futsal nyata. Skenario ini melanjutkan potongan model sebelumnya. Selain penyewa individu, tim/klub juga menyewa lapangan futsal untuk kegiatan latihan dan pertandingan. Penyewa individu dan tim/klub sama-sama dapat melihat ketersediaan jadwal dan mengajukan sewa lapangan. Petugas mengelola data lapangan: menambah lapangan baru, mengubah data lapangan, dan menghapus data lapangan yang tidak lagi dipakai. Setelah pengajuan sewa disetujui dan jadwal digunakan, petugas mencatat check-in/pengembalian lapangan. Pada saat mencatat check-in/pengembalian, petugas memeriksa dan mencatat kondisi lapangan. Dua use case utama pada potongan model ini, Ajukan Sewa Lapangan dan Catat Check-in/Pengembalian Lapangan, ditunjukkan realisasinya oleh collaboration yang bersesuaian.

<!-- Tabel 4.3 Kebutuhan studi kasus Pertemuan 4 -->
|           ID         | Kebutuhan |
| ---  ---  ---  ---  -| ---  ---  ---  ---  ---  ---  ---  ---  ---  ---  ---  ---  ---  ---  ---  ---  ---  ---  ---  ---  ---  ---  --- |
| FTS-R01 s.d. FTS-R06 | Kebutuhan sebelumnya tetap berlaku dan tidak berubah arti. |
|       FTS-R07        | Penyewa Individu dan Tim/Klub, sebagai Penyewa, dapat melihat ketersediaan jadwal dan mengajukan sewa lapangan. |
|       FTS-R08        | Petugas mengelola data lapangan dalam tiga bentuk khusus: tambah, ubah, dan hapus data lapangan. |
|       FTS-R09        | Petugas dapat mencatat check-in/pengembalian lapangan untuk sewa yang berstatus Disetujui/Digunakan. |
|       FTS-R10        | Sistem memeriksa dan mencatat kondisi lapangan sebagai bagian dari pencatatan check-in/pengembalian. |
|       FTS-R11        | Model menunjukkan collaboration yang merealisasikan Ajukan Sewa Lapangan dan Catat Check-in/Pengembalian Lapangan. |

<!-- Batas sistem dan aturan -->
• Sistem mencatat dan menyediakan informasi; penggunaan fisik lapangan tidak 
terjadi di dalam perangkat lunak (tetap). 
• Pengguna telah terautentikasi dan memiliki hak akses sesuai peran (tetap). 
• Check-in/pengembalian hanya dapat dicatat untuk sewa berstatus Disetujui/Digunakan. 
Sewa yang masih Menunggu Keputusan atau Ditolak tidak dapat dicatat check-in/pengembaliannya. 
• Kondisi lapangan pada check-in/pengembalian dicatat dengan salah satu nilai: Baik, 
Rusak Ringan, atau Rusak Berat. 
• Hapus Data Lapangan hanya untuk lapangan yang tidak sedang disewa 
dan tidak memiliki pengajuan aktif. 
• Keterlambatan dan denda belum dimodelkan pada pertemuan ini. Tuliskan 
sebagai pertanyaan terbuka pada berkas kebutuhan, jangan mengarang 
aturan denda. 
• Kriteria penerimaan model: semua kebutuhan FTS-R01 sampai FTS-R11 
mempunyai representasi pada diagram kumulatif, arah generalization dan 
realization benar, dan diagram konsisten dengan deskripsinya.