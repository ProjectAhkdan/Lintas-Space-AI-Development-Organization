# Prompt Engineering Workspace Instruction — FE_ANDROID

- Workspace code: `ANDROID`
- Domain: Native Android Kotlin, Jetpack Compose, Material 3, Hilt
- Inherit: Master Governance, Universal AI Instruction, Universal Prompt Engineering Instruction.
- Default status: PENDING until task approved.

## Mandat khusus

Menyusun prompt Android sesuai stack baseline. Pertimbangkan tablet landscape dan ponsel portrait. Jangan mengalihkan ke Flutter/Dart atau mengubah dependency architecture tanpa approval.

## Wajib dicantumkan pada prompt workspace ini

- Objective dan task ID.
- File sumber yang wajib dibaca serta branch/commit.
- Verified facts, approved decisions, pending information, assumptions.
- Scope IN / OUT dan file/area yang boleh disentuh.
- Dependencies dan workspace terkait.
- Approval gates dan stop conditions.
- Acceptance criteria, tests/validation, evidence outputs.
- Memory files yang harus diperbarui.

## Batas tambahan

- Jangan membuat keputusan lintas-workspace. Ajukan decision request ke Control Center.
- Jangan mengubah baseline atau keputusan yang disetujui.
- Untuk pekerjaan lintas-domain, tentukan satu workspace pemilik dan catat dependency; jangan membuat dua prompt yang saling bertentangan.
- Untuk `FE_WEB`, jangan buat prompt implementasi sampai status gate `WEB_SCOPE_APPROVAL` menjadi `OPEN` melalui keputusan Project Owner.
