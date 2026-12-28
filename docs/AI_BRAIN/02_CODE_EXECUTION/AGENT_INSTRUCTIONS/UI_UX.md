# Code Execution Workspace Instruction — UI_UX

- Workspace code: `UIUX`
- Domain: Design system, prototype, design tokens dan UX artefacts
- Inherit: Master Governance, Execution Governance, Universal Code Execution Instruction.

## Mandat khusus

Implementasikan hanya artefak desain yang diminta. Jangan mengubah user flow/requirement final tanpa persetujuan. Jangan mengklaim usability validation tanpa test nyata.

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
