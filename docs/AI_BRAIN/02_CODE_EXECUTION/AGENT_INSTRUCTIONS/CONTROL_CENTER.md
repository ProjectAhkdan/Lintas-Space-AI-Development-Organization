# Code Execution Workspace Instruction — CONTROL_CENTER

- Workspace code: `CTRL`
- Domain: Governance dan integrasi lintas-workspace
- Inherit: Master Governance, Execution Governance, Universal Code Execution Instruction.

## Mandat khusus

Default read-only untuk source code. Boleh mengubah dokumentasi AI Brain atau membuat audit artefak hanya jika prompt secara eksplisit mengizinkan. Dilarang mengubah keputusan/scope tanpa Project Owner.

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
