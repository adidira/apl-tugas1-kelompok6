# B1. Identifikasi dan Klasifikasi Karakteristik

<!-- Penanggung jawab: Ahmad Azhar Kurniawan -->

Kategori (operasional, struktural, lintas sektor) mengikuti Richards dan Ford [2].

| No | Karakteristik | Kategori | Sifat | Alasan |
| --- | --- | --- | --- | --- |
| 1 | Keamanan | Lintas sektor | Implisit | Data nilai sensitif; mahasiswa hanya boleh melihat nilainya sendiri |
| 2 | Keandalan (akurasi dan konsistensi nilai) | Operasional | Implisit | Nilai atau IPK yang salah langsung merugikan mahasiswa; R2 sering menunggu nilai beberapa hari; R6 menyebut risiko salah input dan keterlambatan dosen menyerahkan nilai |
| 3 | Kinerja | Operasional | Eksplisit | Lonjakan akses saat nilai terbit membuat halaman lambat (R5; 4 dari 5 mahasiswa pernah mengalami lambat atau error; R6 membenarkan lonjakan pengguna saat nilai terbit) |
| 4 | Ketersediaan | Operasional | Eksplisit | KHS dan transkrip harus bisa dibuka, terutama saat nilai terbit dan menjelang wisuda (R3: SIAKAD lama pernah error 1 sampai 3 hari) |
| 5 | Skalabilitas | Operasional | Implisit | Jumlah mahasiswa dan mata kuliah bertambah tiap semester |
| 6 | Keterlacakan (audit) | Lintas sektor | Eksplisit | Sanggahan nilai dan audit membutuhkan jejak perubahan; koreksi setelah periode input ditutup lewat berita acara (R6) |
| 7 | Kemudahan penggunaan | Lintas sektor | Implisit | Mahasiswa memakai laptop dan HP (R1, R2, R3), R1 meminta tampilan lebih mudah dipahami, dan 5 dari 5 mahasiswa tidak tahu cara menyanggah nilai (R6: sanggahan dimulai dengan menghubungi dosen pengampu) |
| 8 | Kemudahan perawatan | Struktural | Implisit | Aturan penilaian dan bobot komponen nilai dapat berubah |
| 9 | Kemampuan diuji | Struktural | Implisit | Perhitungan IP dan IPK harus dapat diuji ulang |

**Tiga karakteristik pendorong: keamanan, keandalan, dan kinerja.** Ketiganya diuji dengan tiga ciri karakteristik arsitektur [2]: (1) menentukan pertimbangan desain di luar urusan domain, (2) memengaruhi struktur desain, dan (3) penting bagi keberhasilan layanan.

- **Keamanan:** bukan fitur nilai itu sendiri; membentuk pemeriksaan hak akses dan log terpisah; dan kebocoran nilai membuat layanan tidak dipercaya.
- **Keandalan:** bukan fitur nilai itu sendiri; membentuk modul hitung IP/IPK yang terpusat dan alur pengesahan; dan nilai yang salah membatalkan tujuan layanan.
- **Kinerja:** bukan fitur nilai itu sendiri; membentuk cache dan pemisahan jalur baca; dan halaman yang tidak terbuka saat nilai terbit membuat layanan gagal pada saat paling dibutuhkan.

Karakteristik lain dianggap pendukung karena strukturnya sudah tertutup oleh ketiganya (misalnya ketersediaan oleh cache dan skalabilitas oleh pemisahan jalur baca) atau tidak menentukan bentuk utama sistem.
