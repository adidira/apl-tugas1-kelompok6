# A4. Kebutuhan Signifikan (ASR)

<!-- Penanggung jawab: Ahmad Azhar Kurniawan -->

| ASR | Kebutuhan | Mengapa sangat memengaruhi arsitektur |
| --- | --- | --- |
| ASR-1 (atribut kualitas: keamanan dan keterlacakan) | Setiap perubahan nilai tercatat (pelaku, waktu, nilai lama, nilai baru), dan mahasiswa hanya dapat melihat nilainya sendiri | Memaksa ada penyimpanan log yang terpisah dan pemeriksaan hak akses pada setiap permintaan data, bukan hanya di halaman login |
| ASR-2 (atribut kualitas: kinerja) | Saat nilai terbit, sekitar 2.000 mahasiswa **[CEK jumlah]** membuka KHS bersamaan dan 95% halaman tampil dalam kurang dari 3 detik | Satu jalur baca langsung ke basis data tidak cukup; dibutuhkan cache dan pemisahan jalur baca dari jalur tulis. Wawancara: 4 dari 5 mahasiswa (R1, R3, R4, R5) pernah mengalami SIAKAD lambat atau error, dan R5 menyebut lambat setiap nilai baru terbit. R6 (dosen) membenarkan lonjakan pengguna bersamaan saat nilai terbit, tetapi tidak menyebut jumlahnya, sehingga angka 2.000 tetap asumsi perancang |
| ASR-3 (fungsional dan keandalan) | KHS dan transkrip hanya memuat nilai sah, IP dan IPK selalu konsisten dengan nilai tersebut, dan koreksi nilai memperbarui keduanya, baik koreksi dalam periode input (lewat sistem) maupun setelah periode ditutup (lewat berita acara perbaikan nilai ke BAA, R6) | Menentukan model data (status nilai), urutan komponen (input, pengesahan, terbit), dan aturan hitung yang terpusat di satu modul |
