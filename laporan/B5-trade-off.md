# B5. Analisis Trade-off

<!-- Penanggung jawab: Ahmad Azhar Kurniawan -->

| Pasangan | Dampak | Yang didahulukan dan alasannya |
| --- | --- | --- |
| Keamanan dan kinerja | Pemeriksaan hak akses pada setiap permintaan dan pencatatan log menambah waktu proses, sehingga KHS bisa melambat saat lonjakan | **Keamanan didahulukan** untuk input, pengesahan, dan sanggahan nilai (jalur tulis), karena kesalahan di sini merugikan mahasiswa dan sulit diperbaiki. **Kinerja didahulukan** untuk pembacaan KHS lewat cache yang tetap hanya dapat dibaca pemilik akun (ADR-002). |
| Keandalan dan kinerja | Cache mempercepat KHS, tetapi bisa menampilkan nilai lama setelah koreksi | **Keandalan didahulukan**: entri cache dihapus setiap nilai berubah, dengan batas waktu simpan singkat. Cache hanya dipakai bila nilai yang tampil tetap benar; target koreksi tampil dalam 5 menit (B2). |
