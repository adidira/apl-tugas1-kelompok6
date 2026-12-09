# C. Catatan Penyelesaian Folder UTS

## Ruang lingkup

Folder ini berisi bagian U1 sampai U7 untuk rancangan arsitektur layanan Academic Management (pengisian KRS) Smart Campus UMI, Kelompok II-3.

## Landasan yang digunakan

- Laporan Tugas Kelompok 1 Bagian I tentang layanan Academic Management ([sesuaikan dengan nama folder/file Tugas Kelompok 1 di repository])
- Hasil wawancara responden R1, R2, R3, dan seterusnya dari Tugas Kelompok 1, yang mayoritas melaporkan KRS lambat atau down saat periode pengisian
- Pengalaman anggota kelompok sebagai pengguna saat KRS semester lalu, beserta tangkapan layar
- Dua ADR baru: ADR-001 (antrean KRS) dan ADR-002 (Cache-Aside)
- Tiga diagram Mermaid di U5: konteks, arsitektur, dan sequence diagram pengiriman KRS
- Rujukan wajib: Bass dkk. (2021), Richards & Ford (2020), Kazman dkk. (2000), dan Nygard (2011)

## Pemetaan isi UTS

| Kode | Isi | Landasan utama |
| --- | --- | --- |
| U1 | Ringkasan layanan, masalah utama KRS lambat/down beserta bukti, 5 stakeholder, 4 ASR, dan 3 karakteristik pendorong | Laporan Tugas Kelompok 1, wawancara R1–R3, pengalaman anggota |
| U2 | Tiga skenario (Performance, Availability, Scalability), masing-masing 6 komponen dengan ukuran berupa angka | ASR-1 sampai ASR-3 di U1; Bass dkk. (2021) |
| U3 | Taktik caching, rate limiting, antrean, health check, redundansi, retry, dan horizontal scaling, beserta harganya | Skenario S1–S3 di U2; Bass dkk. (2021) |
| U4 | Gaya Microservices dengan pola API Gateway, Message Queue, dan Cache-Aside, serta perbedaan gaya dan pola | Taktik di U3; Richards & Ford (2020); Richardson (2018) |
| U5 | Diagram konteks, diagram arsitektur, sequence diagram KRS, dan 3 prinsip desain | Pola di U4 dan taktik di U3 |
| U6 | Pohon utilitas, trade-off berbobot (monolit 2,80 vs rancangan baru 4,00), analisis ala ATAM, dan jawaban atas masalah utama | Skenario di U2 dan desain di U5; Kazman dkk. (2000) |
| U7 | ADR-001 Pemrosesan KRS asinkron melalui antrean, ADR-002 Cache-Aside untuk katalog dan kuota | Hasil evaluasi di U6; Nygard (2011) |

## Catatan validasi

1. Angka pada skenario U2 (misalnya 3.000 pengguna bersamaan dan p95 ≤ 2 detik) adalah target desain, bukan hasil pengujian. Angka ini perlu dibuktikan dengan uji beban di lingkungan uji, bukan pada sistem kampus yang sedang berjalan.
2. Masalah utama dan bukti di U1 berasal dari wawancara Tugas Kelompok 1. Data pribadi responden tidak dicantumkan.
3. KRS Queue, KRS Worker, Cache, dan autoscaling adalah usulan baru pada UTS ini, bukan komponen sistem akademik yang sudah berjalan.
4. Kelompok perlu memeriksa ulang placeholder bertanda [ ], konsistensi nama komponen, dan angka antara U2 dan U6 sebelum dikumpulkan.
