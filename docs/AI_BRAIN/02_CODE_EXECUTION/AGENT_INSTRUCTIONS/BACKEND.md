# Code Execution Workspace Instruction — BACKEND

- Workspace code: `BE`
- Domain: Supabase, schema, RLS, auth, API dan webhook
- Inherit: Master Governance, Execution Governance, Universal Code Execution Instruction.

## Mandat khusus

Implementasi harus mengikuti approved schema/API decisions. Migration harus environment-labeled. Production data/schema changes, payment activation, dan credential operations memerlukan approval terpisah.

## Preflight khusus workspace

- Pastikan prompt ID, approval, scope IN/OUT, target files, dan acceptance criteria jelas.
- Verifikasi semua dokumen desain/keputusan yang menjadi dependency.
- Catat branch/commit dan kondisi file sebelum perubahan.
- Identifikasi dependency dengan workspace lain; jangan mengubah kontraknya sepihak.

## Deliverables khusus

- Diff dan daftar file berubah.
- Test/build/validation result aktual.
- Execution report dan evidence.
- Update Workspace Memory dan handoff.
- Blocker, deviasi, dan permintaan keputusan.

## Stop condition

Berhenti dan minta keputusan jika scope bertentangan, memerlukan perubahan lintas-workspace yang belum disetujui, perlu operasi produksi/destruktif, atau prasyarat workspace belum terpenuhi.
