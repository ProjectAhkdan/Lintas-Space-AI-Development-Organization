# Project Baseline — Lintas Space

**Status dokumen: DRAFT BASELINE.** Informasi berikut berasal dari keputusan/konteks proyek yang telah dinyatakan pengguna. Detail yang belum dipastikan tetap diberi label `PENDING` atau `ASSUMPTION`.

## 1. Identitas dan tujuan

Konteks bisnis dan akademik yang bersumber dari makalah UTS berada di `08_BUSINESS_AND_RESEARCH_CONTEXT/`. Gunakan `SOURCE_REGISTER.md`, `BUSINESS_CONTEXT.md`, dan `INFERENCE_REGISTER.md` untuk provenance. Persetujuan Project Owner atas kesimpulan kerja tidak mengubah AI inference menjadi hasil wawancara atau observasi.

- Nama proyek: **Lintas Space**.
- Jenis: aplikasi operasional untuk UMKM coffee shop.
- Konteks usaha: Lintas Space, Cilegon, Banten.
- Profil dan sejarah lebih rinci: lihat `08_BUSINESS_AND_RESEARCH_CONTEXT/BUSINESS_CONTEXT.md`; detail tersebut adalah snapshot makalah UTS dan harus mempertahankan label sumber/tanggal.
- Riwayat lokasi usaha yang pernah disampaikan: mulai sebagai coffee car pada 16 Mei 2025; pindah ke ruko pertama 5 Oktober 2025; lokasi sekarang sejak 10 April 2026 di Jl. Kyai H. Tubagus Ismail, Ciwaduk, dekat SMAN 1 Cilegon.
- Catatan: sejarah usaha bukan bukti kebutuhan sistem. Jangan mengarang hasil wawancara atau pendapat pemilik.

## 2. Arah platform dan teknologi

| Area | Baseline | Status |
|---|---|---|
| Android | Native Kotlin | `APPROVED` sebagai arah implementasi saat ini |
| UI | Jetpack Compose + Material 3 | `APPROVED` sebagai arah saat ini |
| Dependency injection | Hilt | `APPROVED` sebagai arah saat ini |
| Backend | Supabase Kotlin / Supabase services | Arah dipilih; rincian schema, policy, dan integrasi tetap `PENDING` |
| Offline local data | SQLite untuk operasi non-pembayaran | Requirement arah; desain sinkronisasi `PENDING` |
| AI coding workflow | OpenCode sebagai coding assistant utama yang pernah dinyatakan | Dapat berubah hanya dengan keputusan pengguna |
| Web application | Belum disetujui | `PENDING / BLOCKED` sampai Control Center menyetujui tujuan produk, pengguna, fitur, teknologi, dan arsitektur |

Jangan mengganti Kotlin menjadi Flutter/Dart, atau menganggap Web sudah masuk scope, tanpa keputusan baru yang eksplisit.

## 3. Pengguna dan perangkat operasional

- Konteks pengguna operasional yang pernah dinyatakan: tiga pemilik dan barista.
- Tablet meja/kasir: orientasi landscape.
- Ponsel pemilik: orientasi portrait.
- Detail jumlah akun, role matrix, permission, dan concurrency: `PENDING`.

## 4. Kebutuhan operasional yang telah dinyatakan

| Kebutuhan | Status baseline | Catatan batas |
|---|---|---|
| Pembayaran tunai dan QRIS | `APPROVED` sebagai metode yang direncanakan | Jangan menambah metode lain tanpa persetujuan |
| QRIS acquirer | DANA QRIS Acquirer API dipilih sebagai provider | Detail kontrak API, credential flow, callback, dan sertifikasi harus diverifikasi dari dokumentasi resmi/provider; jangan mengarang |
| Checkout tamu | Nama pelanggan saja | Field tambahan `PENDING` |
| QR meja | QR permanen per meja | Mekanisme mapping dan keamanan `PENDING` |
| Nama meja | Dapat diedit | Aturan audit/perubahan `PENDING` |
| FIFO stok | FIFO | Detail batch, expiry, dan costing `PENDING` |
| Override FIFO | Pemilik dapat override dengan audit | Role, alasan wajib, dan audit schema `PENDING` |
| Offline | SQLite untuk operasi non-pembayaran | Konflik sync dan daftar operasi offline `PENDING` |
| Kategori/produk seed | Target 7 kategori dan 28 produk | Nama dan isi katalog belum diverifikasi; jangan dibuat-buat |
| Cash balance module | Tidak ada modul auto cash-balance | Jangan menambah tanpa persetujuan |

## 5. Arah UI yang pernah dinyatakan

- Inspirasi visual: dark charcoal `#1C1A1D`, cosmic aurora, dan white glow pill.
- Ini adalah arah visual, bukan design system final. Token warna, typography, spacing, accessibility, komponen, dan screen specification masih perlu dipastikan oleh workspace UI/UX.
- Belum ada signup/onboarding/TOS yang disetujui sebagai bagian scope.

## 6. Provenance dan AI inference

- Gunakan `DOCUMENT_VERIFIED` untuk hal yang memang tercantum pada dokumen sumber.
- Gunakan `APPROVED_AS_WORKING_INFERENCE` untuk kesimpulan AI yang disetujui sebagai model kerja; jangan menyebutnya sebagai hasil wawancara/observasi.
- Gunakan `PENDING_EVIDENCE` untuk data yang tidak tersedia. AI wajib membuat kesimpulan kerja bila berguna, tetapi harus memberi label inferensi dan tidak mengarang kutipan, angka, bukti, atau kejadian.
- Rujuk `08_BUSINESS_AND_RESEARCH_CONTEXT/INFERENCE_REGISTER.md` sebelum menyimpulkan proses bisnis.

## 7. Guardrails produk dan implementasi

- Jangan membuat klaim hasil wawancara yang tidak diberikan pengguna.
- Gunakan `PENDING` untuk kebutuhan yang belum tervalidasi dan `ASSUMPTION` untuk hipotesis.
- Jangan menaruh business logic sensitif hanya pada UI.
- Jangan menaruh Supabase Service Role/admin key di Android/Web client.
- Payment callback/webhook wajib dirancang dengan verifikasi autentisitas/integritas sesuai dokumentasi resmi provider; implementasinya `PENDING`.
- Offline mode tidak boleh menganggap pembayaran QRIS berhasil hanya berdasarkan data lokal.
- Perubahan stok, FIFO override, dan transaksi harus dapat diaudit sesuai aturan yang akan disetujui.

## 8. Hal yang belum boleh dianggap final

- Database schema dan RLS.
- Role/permission matrix final.
- Kontrak API dan endpoint.
- Detail DANA QRIS Acquirer API, webhook, retry, reconciliation, settlement, dan idempotency.
- Offline queue, conflict resolution, dan sync protocol.
- Desain final seluruh screen.
- Web product scope dan technology choice.
- Daftar produk/kategori final.
- Release target, SLA, backup/restore, observability, dan compliance.

## 9. Baseline change policy

Perubahan pada baseline harus dibuat sebagai keputusan baru yang merujuk ke bagian terdampak, menyertakan alasan dan dampak lintas-workspace, lalu mendapatkan persetujuan Project Owner. Jangan mengedit baseline untuk menyamarkan perubahan arah.
