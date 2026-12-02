# BAB I. Pendahuluan

<!-- Penanggung jawab: Ahmad Azhar Kurniawan -->
<!-- Tanda [CEK] = asumsi yang harus dicocokkan dengan SIAKAD / wawancara. [ISI ...] = harus diisi data asli. Hapus komentar ini setelah selesai. -->

Layanan nilai di SIAKAD UMI mengubah nilai yang diberikan dosen menjadi KHS dan transkrip yang sah bagi mahasiswa. Laporan ini menganalisis dan merancang arsitektur layanan tersebut (kelompok II-3, subsistem Academic Management).

## 1.1 Gambaran layanan inti

Dari pengamatan langsung ke SIAKAD (siakad.umi.ac.id) [7], layanan berjalan sebagai aplikasi web pada platform "Gamelan ERP Academic Support System" yang tercantum di kaki halaman. Menu Nilai Matakuliah menyediakan empat tampilan: Nilai Lengkap, Nilai KHS, Nilai Akhir, dan Nilai Transkrip. Halaman Nilai KHS memilih data berdasarkan NPM/NIM, tahun akademik, dan semester (ganjil atau genap), lalu menampilkan tabel mata kuliah berisi kurikulum, kode MK, nama MK, SKS, kelas, dan komponen nilai (aktivitas partisipatif, hasil proyek, tugas, dan quiz).

Layanan inti yang ditugaskan juga mencakup input nilai oleh dosen, pengesahan, dan sanggahan nilai. Ketiganya tidak terlihat dari akun mahasiswa, sehingga dilengkapi lewat wawancara dosen (R6). Menurut R6, dosen menginput nilai lewat akun dosen di SIAKAD per mata kuliah dan kelas sesuai bobot penilaian RPS, lalu nilai diserahkan untuk validasi akademik oleh program studi dan bagian akademik fakultas. Sanggahan dimulai dengan mahasiswa menghubungi dosen pengampu dengan alasan dan bukti; bila periode penginputan sudah ditutup, perbaikan diteruskan lewat program studi dan administrasi akademik fakultas ke BAA dengan berita acara perbaikan nilai. R6 tidak menyebut fitur sanggahan di sistem, dan menu Nilai Matakuliah pada screenshot juga tidak memuatnya **[CEK]**.

## 1.2 Ruang lingkup (3-5 kasus penggunaan)

- **Dalam lingkup:** input nilai oleh dosen, pengesahan nilai, KHS, transkrip, dan sanggahan nilai.
- **Di luar lingkup:** KRS, presensi, ujian daring, dan SPADA UMI-Kalam. Layanan itu hanya disebut sebagai sumber atau tujuan data.

## 1.3 Sumber data

| Sumber | Yang dilakukan | Bukti |
| --- | --- | --- |
| Pengalaman sebagai pengguna | Membuka menu Nilai Matakuliah (Nilai Lengkap, KHS, Nilai Akhir, Transkrip) dengan akun sendiri pada 1 Desember 2026 | Screenshot halaman KHS (nama, NIM, dan nilai ditutup) di `bukti-data/` |
| Informasi publik | [ISI: tautan halaman umi.ac.id atau pedoman akademik yang dipakai] | Tautan |
| Wawancara | 5 mahasiswa (R1 sampai R5) diwawancarai pada 1 Desember 2026; 1 dosen (R6) diwawancarai [ISI tanggal] | `bukti-data/wawancara-01.md` dst. |
| Pengamatan langsung | [ISI bila ada] | Catatan singkat |

Tidak ada data pribadi orang lain yang dikumpulkan, dan responden ditulis sebagai R1, R2, dan seterusnya.

### Ringkasan temuan wawancara mahasiswa

| Topik | Temuan (R1 sampai R5) |
| --- | --- |
| Perangkat dan frekuensi | Laptop (R1, R3) dan HP (R2). Frekuensi dari jarang sampai tiap akhir semester (R5), sehingga akses terpusat pada akhir semester. |
| Kecepatan dan error | 4 dari 5 mahasiswa (R1, R3, R4, R5) pernah mengalami SIAKAD lambat atau error. R5 menyebut lambat setiap nilai baru terbit, dan R3 menyebut SIAKAD lama pernah error hingga 1 sampai 3 hari. |
| Nilai salah atau belum muncul | R1, R3, R4, dan R5 belum pernah mengalami. R2 sering menunggu beberapa hari tanpa melapor. |
| Cara menyanggah nilai | 5 dari 5 mahasiswa tidak tahu. |
| Harapan | Tampilan lebih mudah dipahami dan interaktif (R1), bug kecil diperbaiki (R4), nilai tetap terbuka saat banyak pengguna bersamaan (R3), dan perubahan jadwal kuliah (R2, di luar lingkup layanan nilai). R5 tidak ada. |
| Versi SIAKAD | R3 dan R4 menyebut ada tampilan SIAKAD baru di samping yang lama; R3 menilai versi baru menampilkan nilai lebih cepat. Versi yang dipakai pada screenshot laporan ini: **[CEK: baru atau lama]**. |

### Ringkasan wawancara dosen (R6)

| Topik | Temuan (R6, dosen pengampu) |
| --- | --- |
| Input nilai | Lewat akun dosen di SIAKAD, per mata kuliah dan kelas. Nilai direkap lebih dulu dari komponen penilaian (kehadiran, tugas, UTS, UAS, dan praktikum bila ada) sesuai bobot RPS, lalu diperiksa kembali sebelum diserahkan. |
| Pengesahan | Validasi akademik; program studi dan bagian akademik fakultas mengawasi dan memvalidasi nilai. |
| Periode penginputan | Ada periode penginputan yang dapat terbuka atau ditutup. R6 tidak menyebut tanggal atau lamanya. |
| Koreksi dan sanggahan | Mahasiswa menghubungi dosen pengampu dengan alasan dan bukti. Dosen memeriksa ulang rekap nilai, tugas, kehadiran, dan hasil ujian. Bila periode input masih terbuka, koreksi diupayakan lewat sistem. Bila sudah ditutup, perubahan dikoordinasikan dengan program studi dan administrasi akademik fakultas, lalu diteruskan ke BAA lewat berita acara perbaikan nilai. |
| Kendala saat nilai terbit | Lonjakan pengguna bersamaan karena mahasiswa ingin segera melihat nilai dan IPK. Kendala lain: kemungkinan salah input, dosen terlambat menyerahkan nilai, dan banyaknya permintaan klarifikasi. R6 tidak menyebut jumlah pengguna bersamaan. |

Karena R6 tidak memberi angka jumlah pengguna, angka 2.000 pada A4 dan B2 tetap asumsi perancang.
