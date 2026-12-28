# Change Control

## Kelas perubahan

| Kelas | Contoh | Perlakuan |
|---|---|---|
| C0 — Editorial | Typo, format, link internal | Branch/PR; ringkas perubahan; review sebelum merge |
| C1 — Workspace documentation | Template, instruksi satu workspace, status task | Branch/PR; owner workspace review bila ditetapkan; Project Owner merge approval |
| C2 — Technical design | Schema, RLS, API contract, offline sync, architecture | ADR/decision entry + impact analysis + explicit approval sebelum implementasi |
| C3 — Product scope/governance | User roles, features, payment provider, platform, roadmap, Master Governance | Project Owner approval eksplisit; perubahan governance/roadmap harus terlihat jelas |
| C4 — Sensitive/destructive | Production migration, delete data, deployment, secret rotation, force push | Approval terpisah sebelum aksi; rencana rollback dan bukti prasyarat wajib |

## PR wajib berisi

- Tujuan dan alasan.
- Kelas perubahan.
- Workspace dan prompt ID terkait.
- File yang berubah.
- Dampak terhadap baseline, keputusan, roadmap, gate, dan workspace lain.
- Test/validation dan bukti.
- Risiko, blocker, rollback (bila relevan).
- Memory updates yang dilakukan.
- Hal yang masih `PENDING`.

## Aturan penolakan

PR harus ditolak atau dikembalikan bila scope tidak jelas, prompt belum disetujui, rahasia masuk ke diff, bukti tidak mendukung klaim, acceptance criteria tidak terpenuhi, atau perubahan governance disisipkan tanpa approval yang tepat.
