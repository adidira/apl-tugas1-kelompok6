# U7 – Architecture Decision Records (ADR)

Format mengikuti Nygard [1]: Title, Status, Context, Decision, Consequences.

## ADR-001: Pemrosesan KRS secara asinkron melalui antrean pesan

- **Status**: Diterima ([isi tanggal keputusan])
- **Context**: Saat KRS dibuka, ribuan pengiriman KRS datang bersamaan dan langsung menulis ke database, sehingga sistem lambat atau down (masalah utama; skenario S1 dan S2).
- **Decision**: KRS Service menaruh setiap KRS ke KRS Queue (persisten, klaster 3 node) dan langsung membalas "sedang diproses". KRS Worker memproses antrean, mengecek kuota, dan menyimpan ke KRS DB. Hasilnya dikirim lewat Notification Service.
- **Consequences**: Lonjakan diserap dan KRS tidak hilang saat worker gagal. Mahasiswa menunggu beberapa detik untuk hasil akhir. KRS Worker harus idempoten, dan Tim IT perlu memantau panjang antrean.

## ADR-002: Cache-Aside untuk katalog, jadwal, dan sisa kuota

- **Status**: Diterima ([isi tanggal keputusan])
- **Context**: Selama periode KRS, daftar mata kuliah dibaca ribuan kali per menit tetapi jarang berubah (skenario S1).
- **Decision**: Course Catalog Service memakai pola Cache-Aside dengan TTL 30 detik. Kuota final tidak diambil dari cache, melainkan dicek KRS Worker ke KRS DB.
- **Consequences**: Beban database turun dan p95 tampil daftar mata kuliah dapat dijaga ≤ 2 detik. Sisa kuota yang tampil bisa terlambat hingga 30 detik (Risiko 2 di U6). TTL menjadi sensitivity point yang perlu ditinjau setelah uji beban.

## Referensi

[1] M. Nygard, "Documenting architecture decisions," Cognitect Blog, Nov. 15, 2011. [Online]. Available: https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions

---
Sebelumnya: [U6](U6-Evaluasi.md) · Lihat juga: [C – Pembagian Tugas](C-pembagian-tugas.md)
