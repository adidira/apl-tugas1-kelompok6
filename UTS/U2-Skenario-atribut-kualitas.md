# U2 – Skenario Atribut Kualitas

Ketiga skenario di bawah menjawab masalah utama, yaitu sistem lambat atau down saat KRS. Skenario S1 menjawabnya secara langsung.

> Asumsi: beban puncak 3.000 pengguna bersamaan. Sesuaikan angka ini dengan perkiraan jumlah mahasiswa yang mengisi KRS pada periode yang sama. Kalau diubah, ubah juga di U6.

| Komponen | S1 Performance | S2 Availability | S3 Scalability |
| --- | --- | --- | --- |
| Sumber stimulus | 3.000 mahasiswa | Kegagalan internal (server/proses) | Lonjakan pengguna saat KRS dibuka |
| Stimulus | Membuka daftar mata kuliah dan mengirim KRS dalam 10 menit pertama setelah KRS dibuka | Satu instance KRS Service berhenti mendadak | Pengguna aktif naik dari sekitar 300 menjadi 3.000 dalam 15 menit |
| Artefak | API Gateway, Course Catalog Service, KRS Service | KRS Service dan KRS Queue | Seluruh layanan di belakang API Gateway |
| Lingkungan | Operasi beban puncak (periode KRS) | Operasi beban puncak (periode KRS) | Peralihan dari operasi normal ke beban puncak |
| Respons | Daftar mata kuliah ditampilkan; KRS diterima dan diberi status "sedang diproses" | Kegagalan terdeteksi, trafik dialihkan ke instance lain, instance pengganti dijalankan, dan KRS di antrean diproses ulang | Instance layanan ditambah otomatis dan beban dibagi rata |
| Ukuran respons | p95 tampil daftar mata kuliah ≤ 2 detik; konfirmasi penerimaan KRS ≤ 3 detik; tingkat error < 1% | Deteksi ≤ 10 detik; pemulihan ≤ 60 detik; 0 KRS terkirim yang hilang; ketersediaan ≥ 99,5% selama periode KRS | Kapasitas tambahan aktif ≤ 5 menit; p95 tetap ≤ 2 detik; 0 perubahan kode dan 0 downtime |

---
Sebelumnya: [U1](U1-Konteks-dan-ASR.md) · Selanjutnya: [U3 – Taktik](U3-Taktik.md)
