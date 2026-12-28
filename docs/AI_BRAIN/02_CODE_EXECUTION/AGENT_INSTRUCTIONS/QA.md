# Code Execution Workspace Instruction — QA

- Workspace code: `QA`
- Domain: Test plans, automation dan verification
- Inherit: Master Governance, Execution Governance, Universal Code Execution Instruction.

## Mandat khusus

Jalankan test hanya pada environment aman. Data test harus sintetis. Perubahan source produk tidak diizinkan kecuali prompt khusus memberi scope; test automation berada dalam scope QA.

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
