# B3. Tiga Struktur Desain

<!-- Penanggung jawab: Ahmad Azhar Kurniawan -->

Tiga diagram berikut menggambarkan layanan nilai yang sama [1]. Struktur modul menunjukkan pembagian kode, struktur komponen dan konektor (C&C) menunjukkan elemen yang berjalan, dan struktur alokasi menunjukkan tempat berjalan dan pelaksananya. Nama elemen dibuat sama pada ketiganya.

![Gambar 2. Struktur modul](../diagram/B3-struktur-modul.png)

**Gambar 2. Struktur modul.** Kode dibagi menjadi tiga lapisan agar perubahan aturan penilaian hanya menyentuh lapisan logika. Lapisan antarmuka hanya memanggil lapisan logika dan tidak membaca data langsung, sedangkan modul pengendali akses dan pencatat log audit melayani ASR-1.

![Gambar 3. Struktur komponen dan konektor](../diagram/B3-struktur-cc.png)

**Gambar 3. Struktur komponen dan konektor.** Browser mengirim permintaan lewat HTTPS ke server aplikasi, yang memeriksa login, membaca KHS dari cache, dan membaca data lewat SQL dari basis data akademik. Setiap perubahan nilai ditulis ke log audit, dan cache serta log audit adalah komponen yang menjawab ASR-2 dan ASR-1.

![Gambar 4. Struktur alokasi](../diagram/B3-struktur-alokasi.png)

**Gambar 4. Struktur alokasi.** Browser berjalan di perangkat pengguna, server aplikasi bersama cache dan layanan login di server aplikasi kampus, serta basis data dan log audit di server data kampus. Penugasan modul dan server adalah usulan **[CEK dengan tim IT kampus]**.
