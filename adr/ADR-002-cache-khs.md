# ADR-002: Cache untuk tampilan KHS

- **Status:** Diusulkan
- **Tanggal:** 01-12-2026
- **Pengambil keputusan:** Muhammad Teguh Adiguna Arif

## Context
Saat nilai terbit, banyak mahasiswa membuka KHS bersamaan. Pembacaan langsung ke basis data akademik membuat halaman lambat (ASR-2 pada A4). Empat dari lima mahasiswa yang diwawancarai (R1, R3, R4, R5) pernah mengalami SIAKAD lambat atau error.

## Decision
Kami akan menyimpan hasil tampilan KHS per mahasiswa dan semester di cache, hanya dapat dibaca oleh pemilik akun, dan menghapus entri terkait setiap kali nilai berubah atau disahkan.

## Consequences
Untung: halaman cepat saat lonjakan dan beban basis data turun. Rugi: ada komponen tambahan yang harus dipantau, dan nilai lama dapat tampil bila cache terlambat diperbarui (dikelola dengan penghapusan saat nilai berubah dan batas waktu simpan singkat).

## Compliance
Uji beban sebelum nilai dibuka, uji "koreksi nilai lalu KHS berubah dalam 5 menit", dan tinjauan tiap akhir semester.
