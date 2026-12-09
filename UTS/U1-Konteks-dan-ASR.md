# U1 – Konteks dan ASR

**Kelompok II-3 · Layanan inti: Academic Management · Smart Campus UMI**

Masalah utama layanan ini: sistem akademik menjadi lambat atau tidak dapat diakses saat periode pengisian KRS. Bagian U2–U7 merancang ulang arsitektur layanan Academic Management agar tetap cepat dan tersedia pada beban puncak tersebut.

## 1.1 Ringkasan Layanan

Academic Management adalah layanan inti yang mengelola data akademik mahasiswa. Fungsi utamanya meliputi katalog mata kuliah dan jadwal, pengisian dan persetujuan KRS, nilai dan KHS, serta transkrip. Pengguna utamanya adalah mahasiswa, dosen pembimbing akademik (PA), dan admin akademik prodi/fakultas.

## 1.2 Masalah Utama dan Bukti

Halaman KRS lambat dimuat, gagal menyimpan, atau tidak dapat diakses pada hari-hari pertama pengisian KRS. Pada periode itu ribuan mahasiswa masuk hampir bersamaan untuk berebut kuota kelas. Mayoritas responden wawancara Tugas Kelompok 1 melaporkan masalah yang sama.

| Responden | Peran | Ringkasan keluhan | Bukti |
| --- | --- | --- | --- |
| R1 | [Mahasiswa, angkatan …] | [Isi dari hasil wawancara Tugas Kelompok 1] | [Ringkasan wawancara] |
| R2 | [Mahasiswa, angkatan …] | [Isi dari hasil wawancara Tugas Kelompok 1] | [Ringkasan wawancara] |
| R3 | [Mahasiswa/Dosen PA] | [Isi dari hasil wawancara Tugas Kelompok 1] | [Ringkasan wawancara] |
| Kelompok | Pengguna | [Pengalaman anggota saat KRS semester lalu, tanggal dan jam] | [Tangkapan layar, simpan di `bukti/`] |

> Catatan: kolom bertanda [ ] wajib diisi dengan data asli kelompok. Jangan cantumkan nama asli atau data pribadi responden.

## 1.3 Stakeholder

| Stakeholder | Kepentingan terhadap arsitektur |
| --- | --- |
| Mahasiswa | Dapat memilih kelas dengan cepat dan tidak kehilangan KRS yang sudah disimpan |
| Dosen PA | Dapat meninjau dan menyetujui KRS mahasiswa bimbingan tanpa gangguan |
| Admin akademik prodi/fakultas | Data kuota kelas, jadwal, dan KRS akurat dan konsisten |
| Tim IT kampus | Sistem mudah dipantau, diskalakan, dan dipulihkan dengan biaya terkendali |
| Pimpinan fakultas | Periode KRS berjalan tepat waktu sesuai kalender akademik |

## 1.4 Architecturally Significant Requirements (ASR)

| Kode | ASR | Karakteristik terkait |
| --- | --- | --- |
| ASR-1 | Daftar mata kuliah dan penyimpanan KRS tetap responsif saat ribuan mahasiswa mengakses bersamaan | Performance |
| ASR-2 | Kegagalan satu komponen tidak menghentikan seluruh layanan KRS, dan KRS yang sudah dikirim tidak hilang | Availability |
| ASR-3 | Kapasitas dapat ditambah saat periode KRS dan dikurangi sesudahnya tanpa mengubah kode | Scalability |
| ASR-4 | Kuota kelas tidak boleh terlampaui walaupun banyak mahasiswa memilih kelas yang sama pada waktu yang sama | Performance (konsistensi data) |

## 1.5 Karakteristik Pendorong

1. **Performance**: waktu tanggap pada beban puncak KRS. Karakteristik ini terkait langsung dengan masalah utama.
2. **Availability**: layanan tetap hidup dan data tidak hilang ketika terjadi kegagalan.
3. **Scalability (elasticity)**: kapasitas mengikuti lonjakan pengguna yang hanya terjadi beberapa hari per semester.

## 1.6 Pembaruan dari Tugas Kelompok 1

[Tulis singkat apa yang berubah dari Tugas Kelompok 1. Contoh: masalah utama kini difokuskan pada periode KRS, stakeholder Tim IT ditambahkan, dan ASR-4 tentang kuota kelas ditambahkan.]

---
Selanjutnya: [U2 – Skenario Atribut Kualitas](U2-Skenario-atribut-kualitas.md)
