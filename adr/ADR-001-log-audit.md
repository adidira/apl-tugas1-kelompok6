# ADR-001: Log audit perubahan nilai

- **Status:** Diusulkan
- **Tanggal:** 01-12-2026
- **Pengambil keputusan:** Ahmad Azhar Kurniawan

## Context
Nilai bersifat sensitif dan dapat disanggah mahasiswa. Program studi, akademik fakultas, BAA, dan auditor membutuhkan bukti siapa mengubah apa dan kapan (ASR-1 pada A4); R6 menyebut koreksi setelah periode input ditutup harus lewat berita acara perbaikan nilai. Tanpa jejak, sanggahan sulit diselesaikan.

## Decision
Kami akan mencatat setiap penambahan, perubahan, dan pengesahan nilai (pelaku, waktu, nilai lama, nilai baru) ke log audit terpisah yang hanya dapat ditambah, tidak dapat diubah, dan untuk koreksi setelah periode input ditutup mencantumkan rujukan berita acara perbaikan nilai.

## Consequences
Untung: perubahan dapat ditelusuri, sanggahan mudah dibuktikan, audit terbantu. Rugi: penyimpanan bertambah, ada sedikit waktu tambahan pada setiap perubahan, dan log harus dijaga serta dipantau tim IT.

## Compliance
Tiap akhir semester sampel perubahan nilai dicocokkan dengan log. Sebelum nilai dibuka, dilakukan uji skenario "ubah nilai lalu periksa log" di lingkungan uji.
