<!-- Deskripsi -->

Penyewa mengajukan sewa lapangan futsal dengan memilih lapangan, tanggal, dan rentang jam sewa. Sistem memeriksa ketersediaan jadwal. Jika tersedia dan data lengkap, sistem menyimpan pengajuan sewa berstatus menunggu keputusan. Pada tampilan konfirmasi, penyewa dapat memilih mencetak bukti pengajuan sewa. Petugas mengelola data lapangan serta menyetujui atau menolak pengajuan sewa, dan juga melihat laporan penyewaan.

<!-- Tabel Kebutuhan -->
|  ID   |                                            Kebutuhan                                            |
|-------|-------------------------------------------------------------------------------------------------|
|FTS-R01|                          Penyewa dapat melihat ketersediaan jadwal lapangan                     |
|FTS-R02|                             Petugas dapat mengelola data lapangan                              |
|FTS-R03|Penyewa dapat mengajukan sewa; sistem memeriksa ketersediaan jadwal sebelum menyimpan pengajuan  |
|FTS-R04|            Penyewa dapat mencetak bukti pada konfirmasi pengajuan jika memilihnya              |
|FTS-R05|                  Petugas dapat menetapkan persetujuan atau penolakan pengajuan                  |
|FTS-R06|                      Petugas dapat melihat laporan penyewaan                                   |

<!-- Batas Sistem dan aturan -->
Batas sistem dan aturan: 
• Sistem mencatat dan menyediakan informasi; penggunaan fisik lapangan tidak 
terjadi di dalam perangkat lunak. 
• Pengguna telah terautentikasi dan memiliki hak akses sesuai peran. 
• Pengajuan yang diterima sistem berstatus Menunggu keputusan, bukan 
otomatis Disetujui. 
• Pengajuan dengan jadwal lapangan tidak tersedia tidak disimpan sebagai 
pengajuan berhasil. 
• Pencetakan bukti tidak menjadi syarat keberhasilan pengajuan. 
• Persetujuan petugas belum dimodelkan sebagai penguncian jadwal teknis. 
• Pembayaran, check-in, kondisi lapangan, dan pembatalan belum dianalisis 
pada potongan model ini.

<!-- Identifikasi Aktor -->

|         Aktor       |                     Tujuan terhadap sistem                        |
|---------------------|-------------------------------------------------------------------|
|Penyewa              | Melihat ketersediaan, mengajukan sewa, dan mencetak bukti         |
| Petugas             | Mengelola lapangan, memproses keputusan, dan melihat laporan      |

<!-- Tabel Katalog Use Case -->
|   ID    | Nama use case             |           Peran dalam model           |
|---------|---------------------------|---------------------------------------|
|FTS-UC01 | Lihat ketersediaan jadwal | Fungsi utama penyewa                  |
|FTS-UC02 | Kelola data lapangan      | Fungsi utama petugas                  |
|FTS-UC03 | Ajukan sewa lapangan      | Fungsi utama penyewa                  |
|FTS-UC04 | Periksa ketersediaan      | Perilaku yang disertakan UC03         |
|FTS-UC05 | Cetak bukti pengajuan     | Fungsi utama petugas/penyewa          |
|FTS-UC06 | Proses keputusan sewa     | Tambahan bersyarat pada UC03          |
|FTS-UC07 | Lihat laporan penyewaan   | Fungsi utama petugas                  |

<!-- Relasi Include -->
FTS-UC03 «include» FTS-UC04 
Alasan: pemeriksaan ketersediaan jadwal menjadi bagian validasi pengajuan.

<!-- Relasi Extends -->
FTS-UC05 «extend» FTS-UC03 
Extension point: Bukti pengajuan tersedia. 
Kondisi: [penyewa memilih cetak]. 
Alasan: pengajuan tetap berhasil tanpa pencetakan.