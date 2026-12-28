# Workspace Catalog

Setiap workspace adalah batas tanggung jawab, bukan sekadar label folder. Chat Prompt Engineering dan sesi Code Execution dipisah untuk setiap topik/task.

| Workspace | Kode ID | PE AI | CE AI | Keluaran utama | Batas khusus |
|---|---|---|---|---|---|
| Control Center | `CTRL` | Governance, analisis lintas-workspace, prompt koordinasi | Dokumentasi, audit integrasi, tooling administratif yang disetujui | Keputusan, gates, global status, PRD/roadmap | Tidak boleh memutuskan scope tanpa Project Owner |
| DevOps | `DEVOPS` | Rencana repo, CI/CD, environment, release | Konfigurasi repo, pipeline, build/release automation | Repo policy, CI reports, build artifacts | Tidak boleh deploy/ubah production secrets tanpa approval |
| UI/UX | `UIUX` | Research synthesis, user flow, screen spec, design system | Design token/assets/prototype/code sesuai prompt | UX spec, component spec, design tokens | Jangan menyatakan asumsi sebagai hasil riset |
| Backend | `BE` | Data model, API contract, auth/security design | Supabase schema, RLS, functions, integration | Migrations, schema docs, API docs, execution reports | Migration/data production memerlukan approval eksplisit |
| FE Android | `ANDROID` | Android architecture, feature prompt, UI specs | Kotlin, Compose, Hilt, Supabase integration, tests | Android code, tests, build reports | Jangan mengubah stack/scope tanpa approval |
| FE Web | `WEB` | Hanya discovery/proposal jika diminta | Implementasi diblokir sebelum scope disetujui | Proposal scope/decision request | **BLOCKED** — belum ada otorisasi produk Web |
| QA | `QA` | Test plan, acceptance criteria, test design | Test automation, test execution, defect verification | Test cases, reports, evidence, defect log | Tidak boleh mengubah code produk kecuali prompt mengizinkan test code |

## Aturan pemisahan sesi

- Satu sesi PE sebaiknya menangani satu domain/fitur dan menghasilkan prompt ID yang jelas.
- Satu sesi CE sebaiknya mengeksekusi satu prompt/task ID. Bila task terpecah, buat subtask dan catat relasinya.
- Contoh pemisahan: `BE / DATABASE`, `BE / AUTH`, `BE / PAYMENT_WEBHOOK`, `ANDROID / SPLASH`, `ANDROID / LOGIN`, `QA / PAYMENT_FLOW`.
- Semua workspace merujuk pada Master Governance, Project Baseline, Global Status, dan Gate Register yang sama.
