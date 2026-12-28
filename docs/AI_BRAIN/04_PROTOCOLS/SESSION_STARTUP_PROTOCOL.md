# Session Startup Protocol

Setiap sesi baru wajib dimulai dengan context loading. Gunakan urutan ini agar AI baru tidak bekerja dari konteks yang sudah usang.

## Startup checklist

- [ ] Identifikasi peran: Prompt Engineering atau Code Execution.
- [ ] Identifikasi workspace, subdomain, task, dan Prompt ID (bila sudah ada).
- [ ] Baca Master Governance dan Universal AI Instruction.
- [ ] Baca Project Baseline, Workspace Catalog, Roadmap, Decision Log yang relevan.
- [ ] Baca Global Current Project Status, Gate Register, Open Issues, Global Handoff.
- [ ] Baca semua Workspace Memory inti.
- [ ] Baca Prompt Registry dan file prompt individual terkait.
- [ ] Verifikasi branch, commit, repo dan working tree.
- [ ] Periksa perubahan baru sejak commit terakhir yang dibaca.
- [ ] Konfirmasi approval dan gate.

## Startup report

AI harus menyampaikan:

```text
ROLE:
WORKSPACE / DOMAIN:
TASK / PROMPT ID:
GOVERNANCE VERSION + COMMIT:
REPOSITORY / BRANCH / COMMIT:
LATEST HANDOFF READ:
PROMPT STATUS / APPROVAL:
CURRENT STATE:
BLOCKERS / PENDING:
SCOPE AUTHORIZED:
NEXT ACTION:
```

Jangan meminta pengguna mengulang informasi yang sudah tercatat dan tersedia. Namun bila file tidak dapat diakses atau informasi bertentangan, jelaskan secara spesifik bagian yang belum dapat diverifikasi.
