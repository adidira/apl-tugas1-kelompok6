# U6 – Evaluasi

Alternatif B (Microservices + antrean + cache + autoscaling) mendapat skor 4,00 dari 5 dan dipilih. Di atas kertas rancangan ini mengatasi masalah utama, dengan dua risiko yang harus dikendalikan.

## 6.1 Pohon Utilitas Mini

Prioritas ditulis sebagai (Kepentingan, Kesulitan) dengan H = tinggi, M = sedang, dan L = rendah [1].

| Utilitas | Atribut kualitas | Penajaman | Skenario | Prioritas |
| --- | --- | --- | --- | --- |
| Layanan KRS yang andal | Performance | Waktu tanggap saat puncak | S1: p95 ≤ 2 detik untuk 3.000 pengguna | (H, H) |
| Layanan KRS yang andal | Availability | Pemulihan dari kegagalan | S2: pulih ≤ 60 detik, 0 KRS hilang | (H, M) |
| Layanan KRS yang andal | Scalability | Elastisitas kapasitas | S3: kapasitas tambahan aktif ≤ 5 menit | (M, M) |

## 6.2 Trade-off Berbobot Dua Alternatif

- **Alternatif A**: monolit yang ada dipertahankan dengan server yang diperbesar (vertical scaling).
- **Alternatif B**: rancangan pada U3–U5.

Skor 1–5; nilai = bobot × skor.

| Kriteria | Bobot | Skor A | Nilai A | Skor B | Nilai B |
| --- | --- | --- | --- | --- | --- |
| Performance saat puncak | 0,30 | 3 | 0,90 | 5 | 1,50 |
| Availability | 0,25 | 2 | 0,50 | 4 | 1,00 |
| Scalability | 0,20 | 2 | 0,40 | 5 | 1,00 |
| Biaya operasional | 0,15 | 4 | 0,60 | 2 | 0,30 |
| Kemudahan pengembangan | 0,10 | 4 | 0,40 | 2 | 0,20 |
| **Total** | **1,00** | | **2,80** | | **4,00** |

Alternatif A lebih murah dan sederhana. Namun satu server besar tetap bisa jatuh, dan kapasitasnya tidak bisa menyusut setelah KRS selesai.

## 6.3 Analisis ala ATAM

| Jenis | Temuan |
| --- | --- |
| Risiko 1 | KRS Queue dijalankan pada satu node broker. Bila broker mati, KRS baru tidak bisa diterima. Mitigasi: broker dijalankan dalam klaster minimal 3 node. |
| Risiko 2 | Sisa kuota di Cache bisa berbeda dari database hingga 30 detik, sehingga mahasiswa melihat kelas "tersedia" padahal sudah penuh. Mitigasi: KRS Worker selalu mengecek kuota final ke KRS DB dan memberi notifikasi bila kelas penuh. |
| Non-risiko | Grade Service dipisah dari KRS Service. Puncak input nilai (akhir semester) dan puncak KRS (awal semester) tidak bersamaan, sehingga keduanya tidak saling membebani. |
| Sensitivity point | Waktu kedaluwarsa (TTL) cache katalog. TTL yang lebih panjang mempercepat respons (S1), tetapi menambah ketidakakuratan kuota (Risiko 2). |
| Trade-off point | Pemrosesan KRS secara asinkron lewat KRS Queue menaikkan performance dan availability (S1, S2), tetapi mahasiswa tidak langsung menerima hasil akhir KRS. |

## 6.4 Apakah Masalah Utama Teratasi?

Secara rancangan, ya. Daftar mata kuliah dilayani dari Cache, pengiriman KRS diserap KRS Queue, dan jumlah instance bertambah otomatis. Akibatnya beban puncak tidak lagi menumpuk pada satu server.

Bukti akhirnya memerlukan uji beban (misalnya simulasi 3.000 pengguna) di lingkungan uji, bukan pada sistem kampus yang sedang berjalan.

## Referensi

[1] R. Kazman, M. Klein, and P. Clements, "ATAM: Method for architecture evaluation," Software Engineering Institute, Carnegie Mellon Univ., Pittsburgh, PA, USA, Tech. Rep. CMU/SEI-2000-TR-004, 2000.

---
Sebelumnya: [U5](U5-Desain-dan-diagram.md) · Selanjutnya: [U7 – ADR](U7-ADR.md)
