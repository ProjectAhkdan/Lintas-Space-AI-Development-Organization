# Project Roadmap — Draft

**Status: DRAFT / PROPOSED.** Roadmap ini adalah kerangka urutan kerja, bukan persetujuan otomatis untuk memulai semua fase. Setiap fase tetap membutuhkan gate dan prompt yang disetujui.

| Fase | Nama | Fokus | Exit gate minimum | Status awal |
|---|---|---|---|---|
| 00 | Preparation | GitHub, akses, branch protection, versioning, folder AI Brain, baseline, cara kerja AI | Repository dan governance disetujui; backup/restore repo diketahui; branch/PR workflow tervalidasi | `PENDING` |
| 01 | Discovery & Requirements | Validasi masalah, peran pengguna, alur operasional, requirement fungsional/nonfungsional | Requirement tervalidasi pemilik; asumsi dipisahkan; scope disetujui | `PENDING` |
| 02 | Product & UX | User journeys, IA, wireframe, screen specs, design system | UI/UX spec dan acceptance criteria disetujui | `PENDING` |
| 03 | Architecture & Data | Android architecture, Supabase schema, RLS, API, offline/sync, payment integration | Architecture Decision Records dan kontrak data/API disetujui | `PENDING` |
| 04 | Foundation | Repo app, build config, environment, auth foundation, observability dasar | Build baseline dan security checks lolos | `PENDING` |
| 05 | Feature Implementation | Fitur Android dan backend sesuai urutan prioritas yang disetujui | Acceptance criteria per fitur terpenuhi | `PENDING` |
| 06 | Integration | Integrasi online/offline, payment provider sandbox, role/permission, QR meja | End-to-end integration evidence tersedia | `PENDING` |
| 07 | QA & Hardening | Functional, regression, security, concurrency, offline, recovery | Semua blocker ditutup atau diterima eksplisit; test evidence tersedia | `PENDING` |
| 08 | Release Readiness | Backup, deployment checklist, monitoring, support, rollback | Owner menyetujui release gate | `PENDING` |

## Aturan

- Fase 00 adalah prasyarat tata kelola sebelum implementasi besar.
- Urutan dan isi fase dapat dipecah menjadi milestone yang lebih rinci setelah requirement disetujui.
- FE Web tidak otomatis menjadi bagian roadmap implementasi. Workspace `WEB` tetap `BLOCKED` sampai scope Web disetujui.
- Tidak ada estimasi tanggal atau durasi dalam dokumen ini karena belum ada jadwal yang disetujui.
- Perubahan roadmap harus tercatat pada Decision Log dan mendapat approval Project Owner.
