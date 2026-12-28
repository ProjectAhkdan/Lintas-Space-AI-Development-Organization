# Lintas Space AI Brain v2.0

**Dokumentasi tata kelola kolaborasi multi-AI untuk proyek Lintas Space**

| Metadata | Nilai |
|---|---|
| Versi paket | 2.0.0-draft.2 |
| Status | DRAFT — konten konteks disetujui; GitHub belum ditulis |
| Format | Markdown, GitHub-native |
| Pemilik keputusan | User / Project Owner |
| Pola penyimpanan prompt | Individual `.md` + registry terpusat |
| Perubahan GitHub | Branch/PR untuk ditinjau; tidak merge ke `main` tanpa persetujuan |
| Pembaruan memori | Otomatis pada peristiwa penting dan akhir sesi, sebagai perubahan yang dapat ditinjau |

## Tujuan

AI Brain menjadi sumber konteks proyek yang konsisten untuk AI platform dan coding agent yang berbeda. GitHub menyimpan governance, baseline, prompt, keputusan, status, riwayat, handoff, dan bukti eksekusi. Chat hanyalah ruang kerja sementara; chat bukan satu-satunya penyimpanan memori proyek.

## Cara membaca paket

1. Mulai dari `docs/AI_BRAIN/00_CORE/MASTER_GOVERNANCE.md`.
2. Baca `PROJECT_BASELINE.md` dan `WORKSPACE_CATALOG.md` untuk memahami fakta dan batas proyek. Baca juga `08_BUSINESS_AND_RESEARCH_CONTEXT/` untuk konteks bisnis/akademik dan inferensi yang disetujui.
3. AI yang menyusun prompt wajib membaca `01_PROMPT_ENGINEERING/`.
4. Agent pelaksana wajib membaca `02_CODE_EXECUTION/`.
5. Sebelum memulai atau mengakhiri sesi, ikuti `04_PROTOCOLS/` dan perbarui `03_WORKSPACE_MEMORY/`.
6. Status proyek yang terlihat lintas-workspace berada di `06_GLOBAL_STATUS/`.

## Struktur utama

```text
docs/AI_BRAIN/
├── 00_CORE/                  # Governance dan baseline tunggal
├── 01_PROMPT_ENGINEERING/    # Layer perancang prompt, registry, dan arsip prompt
├── 02_CODE_EXECUTION/        # Layer implementasi, laporan, dan bukti
├── 03_WORKSPACE_MEMORY/      # Memori persisten per workspace
├── 04_PROTOCOLS/             # Startup, context recovery, memory, handoff, GitHub
├── 05_TEMPLATES/             # Template standar
├── 06_GLOBAL_STATUS/         # Status, gate, isu, dan handoff global
├── 07_COMPLIANCE/             # Checklist kepatuhan kedua layer
└── 08_BUSINESS_AND_RESEARCH_CONTEXT/ # Sumber UTS, konteks bisnis, riset, audit, inference
```

## Keputusan desain yang sudah diterapkan dalam rancangan

- Setiap prompt disimpan sebagai satu file Markdown yang immutable. Revisi menghasilkan ID dan file baru, bukan menimpa file lama.
- Prompt Engineering AI menyiapkan prompt dan perubahan dokumentasi; ia tidak mengimplementasikan source code.
- Code Execution AI melaksanakan prompt yang telah disetujui dalam ruang lingkupnya dan wajib menyerahkan bukti.
- AI boleh menyiapkan perubahan pada branch dan Pull Request bila memiliki akses. Merge ke `main` tetap menunggu persetujuan manusia.
- Memori diperbarui otomatis sebagai draft perubahan setelah keputusan, prompt, perubahan status, hasil eksekusi, isu, atau handoff penting.
- Tidak ada sinkronisasi otomatis yang diasumsikan antar platform AI. Setiap AI wajib membaca ulang file dari branch/commit terkini.

## Penambahan draft.2

- Memasukkan konteks bisnis dan akademik dari makalah UTS.
- Menambahkan audit dokumen, source register, research framework, dan inference register.
- Menambahkan kebijakan inference-first untuk kedua layer AI.
- Persetujuan Project Owner berlaku untuk kesimpulan kerja, bukan sebagai bukti wawancara/observasi.

## Batas penting

Paket ini **belum dipasang ke repository GitHub** dan tidak mengubah source code aplikasi. Paket ini merupakan dokumen rancangan siap ditinjau. Semua status awal implementasi tetap `PENDING`, `NOT STARTED`, atau `BLOCKED` sesuai dokumen terkait; jangan menganggap dokumen sebagai bukti pekerjaan aplikasi telah selesai.

## Langkah penerapan yang direkomendasikan

1. Tinjau seluruh paket.
2. Buat branch dokumentasi khusus, misalnya `docs/ai-brain-v2`.
3. Salin folder `docs/AI_BRAIN/` ke repository Lintas Space.
4. Buka Pull Request ke `main`, tinjau semua file dan pastikan tidak ada rahasia/credential.
5. Merge hanya setelah persetujuan Project Owner.
6. Setelah merge, setiap AI harus melakukan context reload dari commit yang sudah disetujui.

Lihat `docs/AI_BRAIN/04_PROTOCOLS/GITHUB_APPROVAL_PROTOCOL.md` untuk alur rinci.
