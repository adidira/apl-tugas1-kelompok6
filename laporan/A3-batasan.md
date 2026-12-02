# A3. Batasan Sistem

<!-- Penanggung jawab: Ahmad Azhar Kurniawan -->

Batasan di bawah adalah hal yang sudah ditetapkan dan tidak bisa ditawar oleh perancang layanan nilai.

| Kategori | Batasan | Dampak pada arsitektur |
| --- | --- | --- |
| Teknologi | Layanan harus berjalan di SIAKAD pada platform Gamelan ERP yang sudah ada (kaki halaman SIAKAD) | Modul nilai ditambahkan atau dikonfigurasi di dalam platform dan berhubungan lewat antarmukanya, bukan sistem terpisah |
| Teknologi | Akses lewat browser dengan akun yang terhubung ke platform (identitas akun tampil dalam bentuk NPM@GamelanERP) | Autentikasi memakai mekanisme platform; layanan nilai hanya menambah pemeriksaan hak akses per pengguna **[CEK]** |
| Bisnis | Nilai melewati validasi akademik oleh program studi dan akademik fakultas sebelum final (R6); kapan nilai mulai tampil ke mahasiswa belum diketahui **[CEK]** | Setiap nilai memiliki status (draf atau sah) dan alur input, pengesahan, lalu terbit |
| Bisnis | Dosen hanya dapat menginput dan mengoreksi nilai dalam periode penginputan; setelah ditutup, perubahan hanya lewat berita acara perbaikan nilai (program studi, akademik fakultas, lalu BAA) (R6) | Sistem perlu status periode input (terbuka atau ditutup), jalur koreksi setelah penutupan dengan persetujuan berjenjang yang tercatat di log, dan kesiapan menghadapi lonjakan saat nilai terbit |
| Operasional | Tim IT kampus kecil dengan jam dukungan terbatas **[CEK]** | Pilih komponen sedikit dan mudah dipantau; hindari rancangan yang butuh perawatan rumit |
| Operasional | Lonjakan akses terjadi saat nilai terbit dan akhir semester (R3, R5) **[CEK]** | Perlu cache untuk KHS dan pemeliharaan di luar jam puncak |
