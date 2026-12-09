# U5 – Desain dan Diagram

Ketiga diagram memakai nama komponen yang sama dengan U3, U4, U6, dan U7. Diagram ditulis dengan Mermaid sehingga langsung tampil di GitHub.

## 5.1 Diagram Konteks

```mermaid
flowchart LR
    MHS[Mahasiswa]
    PA[Dosen PA]
    ADM[Admin Akademik]
    AMS(("Academic Management System<br/>Smart Campus UMI"))
    KEU[/"Sistem Keuangan (eksternal)"/]
    SLP[/"Student Learning Platform (eksternal)"/]

    MHS -- isi dan kirim KRS --> AMS
    PA -- setujui KRS --> AMS
    ADM -- atur kuota, jadwal --> AMS
    AMS -- cek status UKT --> KEU
    AMS -- peserta kelas --> SLP
```

**Gambar 1.** Mahasiswa, Dosen PA, dan Admin Akademik adalah pengguna langsung. Sistem Keuangan dipakai untuk mengecek status pembayaran sebelum KRS diterima, dan daftar peserta kelas dikirim ke Student Learning Platform.

## 5.2 Diagram Arsitektur (penerapan pola)

```mermaid
flowchart TB
    KL["Klien web/mobile<br/>Mahasiswa, Dosen PA, Admin akademik"]
    GW["API Gateway + Load Balancer<br/>rate limiting, cek token, health check, autoscaling"]

    subgraph Layanan["Layanan (stateless, minimal 2 instance)"]
        GS["Grade Service"]
        AS["Auth Service"]
        KS["KRS Service"]
        CS["Course Catalog Service"]
    end

    GDB[("Grade DB")]
    NS["Notification Service"]
    KQ[["KRS Queue<br/>persisten, 3 node"]]
    CA[("Cache<br/>TTL 30 detik")]
    KW["KRS Worker<br/>idempoten"]
    CDB[("Catalog DB")]
    KDB[("KRS DB<br/>KRS dan kuota final")]

    KL --> GW
    GW --> GS & AS & KS & CS
    GS --> GDB
    KS -- publish --> KQ
    KQ -- consume --> KW
    KQ -- subscribe event KRS --> NS
    KW -- cek kuota, simpan --> KDB
    CS --> CA
    CA -- jika miss --> CDB

    classDef pola fill:#dbeafe,stroke:#2563eb,stroke-width:2px;
    class GW,KQ,CA pola;
```

**Gambar 2.** Kotak berwarna adalah pola yang diterapkan: API Gateway, Message Queue (KRS Queue), dan Cache-Aside (Cache). KRS tidak langsung ditulis ke database. KRS Service menaruhnya di KRS Queue, lalu KRS Worker memprosesnya.

## 5.3 Diagram UML: Sequence Diagram Pengiriman KRS

```mermaid
sequenceDiagram
    actor M as Mahasiswa
    participant G as API Gateway
    participant S as KRS Service
    participant Q as KRS Queue
    participant W as KRS Worker
    participant D as KRS DB
    participant N as Notification Service

    M->>G: 1. POST /krs
    G->>S: 2. teruskan KRS
    S->>Q: 3. publish KRS
    S-->>G: 4. 202 diproses
    G-->>M: 5. status diproses
    Note over M,N: proses asinkron
    Q->>W: 6. kirim pesan
    W->>D: 7. cek kuota
    W->>D: 8. simpan KRS
    W->>Q: 9. event diproses
    Q->>N: 10. kirim event
    N->>M: 11. hasil KRS
```

**Gambar 3.** Mahasiswa menerima status "sedang diproses" pada langkah 5 tanpa menunggu database. Pengecekan kuota dan penyimpanan terjadi sesudahnya, lalu hasil akhirnya dikirim lewat Notification Service (lihat ADR-001).

## 5.4 Prinsip Desain yang Diterapkan

| Prinsip | Penerapan pada rancangan |
| --- | --- |
| Separation of concerns / Single responsibility | Course Catalog Service hanya melayani katalog dan jadwal, KRS Service hanya menerima KRS, KRS Worker hanya memproses KRS, dan Grade Service hanya mengelola nilai |
| Loose coupling | KRS Service dan KRS Worker berkomunikasi lewat KRS Queue, bukan panggilan langsung, sehingga masing-masing dapat diskalakan dan gagal tanpa saling menjatuhkan |
| Design for failure (stateless dan redundan) | Setiap layanan stateless dengan token login, minimal 2 instance di belakang load balancer, dan antrean persisten agar KRS tidak hilang |

---
Sebelumnya: [U4](U4-Pola.md) · Selanjutnya: [U6 – Evaluasi](U6-Evaluasi.md)
