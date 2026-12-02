# BAB IV. Penutup

<!-- Penanggung jawab: Ahmad Azhar Kurniawan -->

## 4.1 Kesimpulan

Layanan nilai SIAKAD UMI paling dipengaruhi tiga karakteristik: keamanan, keandalan, dan kinerja. Keamanan dijawab dengan pemeriksaan hak akses dan log audit (ADR-001), kinerja dengan cache KHS (ADR-002), dan keandalan dengan modul hitung IP dan IPK yang terpusat serta alur pengesahan. Dua pasang trade-off (keamanan dan kinerja, keandalan dan kinerja) diputuskan dengan mendahulukan keamanan dan keandalan pada jalur tulis dan data yang ditampilkan.

## 4.2 Saran

- Validasi rancangan dengan tim IT kampus dan staf akademik, terutama jumlah pengguna puncak, jadwal periode penginputan, dan alur koreksi setelah periode ditutup; alur input, validasi, dan sanggahan sudah dikonfirmasi satu dosen (R6).
- Jalankan uji beban dan uji koreksi nilai pada lingkungan uji sebelum nilai dibuka pada semester berikutnya.
- Tinjau ADR tiap akhir semester dan perbarui statusnya setelah mendapat persetujuan pihak kampus.
- Umumkan jalur sanggahan nilai (dosen pengampu, lalu program studi dan fakultas, lalu BAA) dan beri pemberitahuan status nilai, karena 5 dari 5 mahasiswa yang diwawancarai tidak tahu cara menyanggah, R2 menunggu nilai beberapa hari, dan R6 menyebut permintaan klarifikasi meningkat saat nilai terbit.
