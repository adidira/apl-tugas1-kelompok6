# A5. Keputusan Arsitektur dan ADR

<!-- Penanggung jawab: Ahmad Azhar Kurniawan -->

Keputusan dicatat dalam format ADR [3] dengan enam bagian. Keduanya menjawab ASR-1 dan ASR-2, dan berstatus Diusulkan (Proposed) karena belum ada pihak kampus yang menyetujuinya. ADR lengkap ada di folder `adr/`.

| ADR | Judul | Menjawab | Status |
| --- | --- | --- | --- |
| ADR-001 | Log audit perubahan nilai | ASR-1 | Diusulkan |
| ADR-002 | Cache untuk tampilan KHS | ASR-2 | Diusulkan |

**ADR-001, ringkasan.** Setiap penambahan, perubahan, dan pengesahan nilai dicatat (pelaku, waktu, nilai lama, nilai baru) ke log audit terpisah yang hanya dapat ditambah; koreksi setelah periode input ditutup mencantumkan rujukan berita acara perbaikan nilai. Untung: perubahan dapat ditelusuri dan sanggahan mudah dibuktikan. Rugi: penyimpanan bertambah dan ada sedikit waktu tambahan pada tiap perubahan.

**ADR-002, ringkasan.** Hasil tampilan KHS per mahasiswa dan semester disimpan di cache yang hanya dapat dibaca pemilik akun, dan entrinya dihapus setiap nilai berubah atau disahkan. Untung: halaman cepat saat lonjakan. Rugi: ada komponen tambahan, dan nilai lama dapat tampil bila cache terlambat diperbarui.

## Rencana komunikasi ADR

- **Disimpan di:** folder `adr/` pada repository ini, satu berkas per ADR.
- **Diberi tahu:** dosen pengampu, dan sebagai rekomendasi, program studi, akademik fakultas, BAA, dan tim IT kampus, lewat pesan singkat berisi tautan ADR.
- **Covering Your Assets** dihindari dengan memutuskan sesuai tenggat dan menuliskan status Diusulkan atau Diterima, sehingga keputusan dapat direvisi dan tidak ditunda karena takut salah [2].
- **Groundhog Day** dihindari dengan menuliskan alasan pada bagian Context dan Consequences, sehingga keputusan yang sama tidak dibahas ulang.
- **Email-Driven Architecture** dihindari dengan menjadikan berkas ADR sebagai sumber tunggal; pesan hanya berisi tautan, bukan isi keputusan.
