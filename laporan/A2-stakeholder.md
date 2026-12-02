# A2. Stakeholder dan Peta Power/Interest

<!-- Penanggung jawab: [ISI nama] -->

Stakeholder diidentifikasi dari lima kelompok [5] dan dinilai dengan model Mendelow [4]. Pengaruh dinilai dari kemampuan memengaruhi keputusan layanan, bukan dari jumlah orang. Penempatan ini adalah rekomendasi berdasarkan pengamatan dan wawancara mahasiswa (R1 sampai R5). Peran dosen, program studi, akademik fakultas, dan BAA dikonfirmasi oleh wawancara dosen (R6); peran tim IT kampus dan pengembang platform belum dikonfirmasi [CEK].

| Stakeholder | Kelompok | Kebutuhan utama dan ekspektasi kualitas | Prioritas | Power / interest | Strategi |
| --- | --- | --- | --- | --- | --- |
| Mahasiswa | Pengguna akhir | Melihat KHS dan transkrip yang benar, cepat dibuka, dan mudah dipahami; bisa menyanggah nilai yang keliru | Tinggi | Rendah / tinggi | Keep informed |
| Dosen pengampu | Pengguna akhir | Menginput nilai per mata kuliah dan kelas sesuai bobot RPS, mengoreksi nilai saat periode input terbuka, dan menjadi pintu pertama sanggahan mahasiswa (R6); perubahan tercatat | Tinggi | Rendah / tinggi | Keep informed |
| Pengembang platform SIAKAD (kaki halaman: Boegis Media) **[CEK]** | Tim pengembang | Perubahan terkendali, kompatibel dengan platform, perawatan mudah | Sedang | Tinggi / rendah | Keep satisfied |
| Tim IT kampus (PDTI) **[CEK]** | Tim operasional | Sistem stabil saat nilai terbit, mudah dipantau, jejak audit jelas | Tinggi | Tinggi / tinggi | Manage closely |
| Program studi, akademik fakultas, dan BAA | Manajer bisnis | Mengawasi dan memvalidasi nilai, menerima berita acara perbaikan nilai, nilai akurat dan sah, terbit sesuai kalender akademik | Tinggi | Tinggi / tinggi | Manage closely |
| PDDikti (pelaporan nilai) **[CEK]** | Pihak eksternal | Data nilai konsisten dan sesuai format pelaporan | Sedang | Tinggi / rendah | Keep satisfied |
| Lembaga akreditasi dan auditor mutu | Pihak eksternal | Data nilai dapat ditelusuri dan diaudit | Rendah | Rendah / rendah | Monitor |

![Gambar 1. Peta power/interest stakeholder layanan nilai](../diagram/A2-peta-power-interest.png)

**Gambar 1. Peta power/interest stakeholder layanan nilai.** Tim IT kampus serta program studi, akademik fakultas, dan BAA berpengaruh dan berkepentingan tinggi sehingga dilibatkan dalam setiap keputusan penting. Mahasiswa dan dosen sangat berkepentingan tetapi tidak ikut memutuskan arsitektur, sehingga cukup diberi informasi dan dimintai umpan balik.

Strategi tiap kuadran:

- **Manage closely (Tim IT kampus; prodi, akademik fakultas, dan BAA):** libatkan dalam setiap keputusan penting dan tinjauan ADR.
- **Keep satisfied (pengembang platform, PDDikti):** penuhi batasan dan format mereka, dan beri tahu hanya perubahan yang berdampak.
- **Keep informed (mahasiswa, dosen):** umumkan jadwal nilai terbit dan perubahan layanan, lalu kumpulkan umpan balik lewat survei atau wawancara.
- **Monitor (lembaga akreditasi dan auditor):** pantau kebutuhan data menjelang audit.

Mahasiswa dan dosen berada pada kuadran keep informed bukan karena tidak penting, tetapi karena keduanya tidak ikut memutuskan arsitektur layanan. R6 menunjukkan dosen menilai sesuai bobot RPS dan menjadi pintu pertama sanggahan, tetapi tidak menentukan arsitektur layanan, sehingga posisinya tetap keep informed.
