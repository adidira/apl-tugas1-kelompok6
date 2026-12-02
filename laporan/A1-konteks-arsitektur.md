# A1. Analisis Empat Konteks Arsitektur

<!-- Penanggung jawab: Muhammad Teguh Adiguna Arif -->

Empat konteks arsitektur mengikuti Bass dkk. [1]. Tiap baris menjelaskan kondisi layanan nilai pada konteks tersebut.

| Konteks | Kondisi layanan nilai SIAKAD |
| --- | --- |
| Teknis | Aplikasi web dengan navigasi berbasis tanda #, berjalan di platform Gamelan ERP buatan pihak ketiga. Data dipilih lewat filter NPM, tahun akademik, dan semester, dan disimpan di basis data akademik kampus **[CEK]**. |
| Siklus hidup proyek | Sistem sudah lama berjalan (kaki halaman platform bertahun 2014), sehingga pekerjaan berupa perawatan dan penyempurnaan bertahap, bukan pembangunan dari nol; R3 dan R4 menyebut ada tampilan SIAKAD baru di samping yang lama **[CEK jadwal rilis]**. |
| Bisnis | Kampus perlu nilai yang akurat, sah, dan terbit tepat waktu sesuai kalender akademik, karena KHS dan transkrip menjadi dasar kelulusan dan pelaporan. |
| Profesional | Layanan dikelola tim IT kampus **[CEK]** dengan aturan penilaian UMI. Dosen dan staf akademik menjaga kebenaran isi nilai. |
