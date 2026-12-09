# U4 – Pola

Gaya arsitektur yang dipakai adalah **Microservices** [2]. Di dalamnya diterapkan tiga pola dari kategori yang berbeda.

| Pola | Kategori | Alasan pada layanan ini | Kelebihan | Kekurangan |
| --- | --- | --- | --- | --- |
| API Gateway [3] | Integrasi/struktur akses | Satu pintu masuk untuk mahasiswa, dosen PA, dan admin; tempat menaruh rate limiting dan pemeriksaan token | Pembatasan beban dan keamanan diatur di satu tempat; klien tidak perlu tahu alamat tiap layanan | Bila tidak redundan, menjadi titik gagal tunggal; menambah sedikit latensi |
| Publish-Subscribe / Message Queue [1] | Komunikasi (event-driven) | Pengiriman KRS dipisah dari pemrosesannya; **Notification Service** berlangganan event "KRS diproses" | Lonjakan diserap antrean; **KRS Service** dan **KRS Worker** bisa diskalakan terpisah; pesan tidak hilang | Konsistensi tertunda (eventual consistency); alur lebih sulit dilacak saat debugging |
| Cache-Aside [3] | Akses data | Selama periode KRS, katalog dan jadwal dibaca jauh lebih sering daripada diubah | Beban database turun drastis; waktu tanggap baca lebih cepat | Data bisa basi; kuota final tetap harus dicek ke database oleh **KRS Worker** |

## Perbedaan Gaya dan Pola

Gaya arsitektur adalah cara menyusun keseluruhan sistem. Contohnya Microservices, yang memecah Academic Management menjadi layanan-layanan kecil yang dapat di-deploy sendiri [2].

Pola adalah solusi untuk masalah tertentu di dalam gaya itu. Contohnya Cache-Aside, yang khusus mengatasi pembacaan katalog yang berulang. Satu gaya dapat memuat beberapa pola.

## Referensi

[1] L. Bass, P. Clements, and R. Kazman, *Software Architecture in Practice*, 4th ed. Boston, MA, USA: Addison-Wesley, 2021.

[2] M. Richards and N. Ford, *Fundamentals of Software Architecture: An Engineering Approach*. Sebastopol, CA, USA: O'Reilly Media, 2020.

[3] C. Richardson, *Microservices Patterns*. Shelter Island, NY, USA: Manning, 2018.

---
Sebelumnya: [U3](U3-Taktik.md) · Selanjutnya: [U5 – Desain dan Diagram](U5-Desain-dan-diagram.md)
