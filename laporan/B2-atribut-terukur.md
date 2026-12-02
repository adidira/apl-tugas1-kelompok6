# B2. Atribut Kualitas yang Terukur

<!-- Penanggung jawab: Ahmad Azhar Kurniawan -->

Pengujian dilakukan pada lingkungan uji dari sistem yang dirancang, bukan pada SIAKAD kampus yang sebenarnya.

| Karakteristik | Angka target | Kondisi pengukuran | Cara uji |
| --- | --- | --- | --- |
| Keamanan | 100% permintaan data nilai mengembalikan hanya data milik akun yang login, dan 100% perubahan nilai tercatat di log (pelaku, waktu, nilai lama, nilai baru) | Seluruh akses pada satu skenario uji semester dengan akun uji mahasiswa, dosen, dan admin | Skenario uji akses antar akun uji, lalu pencocokan log dengan daftar perubahan yang dibuat |
| Keandalan | IP semester dan IPK sama dengan hitung manual pada 20 dari 20 sampel uji, dan koreksi nilai tampil di KHS dan transkrip dalam 5 menit | Data uji berisi nilai berbagai komponen dan bobot SKS, termasuk satu kasus koreksi dari sanggahan | Membandingkan hasil sistem dengan hitungan manual (spreadsheet), lalu mengubah satu nilai dan mencatat waktu tampilnya di KHS |
| Kinerja | 95% halaman KHS tampil dalam kurang dari 3 detik | 2.000 mahasiswa **[CEK jumlah]** membuka KHS bersamaan saat nilai terbit | Uji beban dengan alat uji beban, dijalankan sebelum nilai dibuka |
