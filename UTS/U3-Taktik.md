# U3 – Taktik

Setiap skenario di U2 punya minimal satu taktik. Nama taktik mengikuti Bass dkk. [1].

| Skenario | Taktik | Cara kerja pada layanan ini | Harga yang dibayar |
| --- | --- | --- | --- |
| S1 Performance | Maintain multiple copies of data (caching) | Katalog mata kuliah, jadwal, dan sisa kuota disimpan di **Cache** selama 30 detik, sehingga **Course Catalog Service** tidak membaca database pada setiap permintaan | Sisa kuota yang tampil bisa terlambat hingga 30 detik; perlu aturan invalidasi cache |
| S1 Performance | Manage event arrival (rate limiting) dan Introduce concurrency (antrean) | **API Gateway** membatasi permintaan per mahasiswa. **KRS Service** hanya menaruh KRS ke **KRS Queue** lalu langsung membalas "sedang diproses", dan beberapa **KRS Worker** memprosesnya paralel | Mahasiswa tidak langsung tahu hasil akhir; ada tambahan komponen yang harus dikelola |
| S2 Availability | Heartbeat/health check dan Active redundancy | Load balancer memeriksa kesehatan setiap instance **KRS Service** tiap 5 detik. Minimal 2 instance selalu aktif, dan trafik dialihkan dari instance yang gagal | Biaya server minimal dua kali lipat; konfigurasi pemantauan lebih rumit |
| S2 Availability | Retry dengan antrean persisten | Pesan KRS di **KRS Queue** disimpan ke disk dan baru dihapus setelah **KRS Worker** selesai. Bila worker gagal, pesan diproses ulang | Pemrosesan bisa terjadi dua kali, sehingga **KRS Worker** harus idempoten (memakai ID KRS unik) |
| S3 Scalability | Horizontal scaling (Increase resources) dan Load balancing | Autoscaler menambah instance saat pemakaian CPU > 70% dan menguranginya sesudah periode KRS. Layanan dibuat stateless dengan token login sehingga instance mana pun bisa melayani | Biaya cloud naik saat puncak; database tetap menjadi batas atas bila tidak ikut diskalakan |

## Referensi

[1] L. Bass, P. Clements, and R. Kazman, *Software Architecture in Practice*, 4th ed. Boston, MA, USA: Addison-Wesley, 2021.

---
Sebelumnya: [U2](U2-Skenario-atribut-kualitas.md) · Selanjutnya: [U4 – Pola](U4-Pola.md)
