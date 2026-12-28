# Phase 00 — Preparation Runbook

**Status: PENDING.** Runbook ini menjelaskan langkah persiapan sebelum AI Brain menjadi governance aktif atau implementasi aplikasi dimulai. Tidak ada perubahan repository/akun yang telah dilakukan oleh dokumen ini.

## Tujuan Fase 00

Menyiapkan repository GitHub, akses, versioning, struktur dokumen, perlindungan branch, alur review, serta baseline agar semua AI memakai sumber konteks yang sama dan dapat diaudit.

## Gate masuk

- Project Owner menyetujui pelaksanaan Phase 00.
- Repository Lintas Space dan pemilik/maintainer repository diketahui.
- Akses yang dibutuhkan tersedia.
- Perubahan awal dilakukan tanpa mengubah source code aplikasi.

## Tahap 00.1 — Repository identification and audit

1. Pastikan URL repository yang benar, visibility (private/public), pemilik, default branch, dan maintainer.
2. Pastikan tidak ada dua repository aktif yang dianggap sebagai sumber resmi.
3. Periksa struktur folder, README, license, `.gitignore`, existing branch, tag, release, dan aturan contribution.
4. Periksa working tree dan perubahan yang belum di-commit. Jangan menimpa atau membuang perubahan yang sudah ada.
5. Periksa apakah ada workflow CI, issue/PR template, CODEOWNERS, secret scanning, dan branch rules.
6. Catat baseline commit SHA dan tanggal audit.

**Deliverable:** `DEVOPS` repository audit report.

**Stop condition:** repository yang benar belum dapat dipastikan, akses tidak cukup, ada perubahan tidak dikenal, atau terdapat risiko kehilangan data.

## Tahap 00.2 — Backup and recovery point

1. Buat backup/snapshot repository sebelum perubahan struktural besar.
2. Verifikasi backup dapat dibuka dan menunjukkan commit/branch yang diharapkan.
3. Catat lokasi backup dan siapa yang memiliki akses.
4. Jangan menyimpan credential atau secret di backup dokumentasi yang dibagikan ke AI.
5. Pastikan prosedur pemulihan repository diketahui sebelum mengubah konfigurasi penting.

**Deliverable:** backup record dan recovery verification.

## Tahap 00.3 — Branch and access governance

Rekomendasi awal:

- `main` sebagai branch utama, setelah default branch aktual diverifikasi.
- Aktifkan branch protection/ruleset untuk branch utama.
- Larang direct push oleh AI/service account ke branch utama.
- Wajibkan Pull Request dan review sebelum merge.
- Batasi siapa yang dapat mengubah ruleset, secrets, environment, dan repository settings.
- Nonaktifkan force-push dan deletion pada branch utama.
- Berikan AI akses minimum sesuai peran; PE AI diutamakan read-only.

**Keputusan yang perlu dicatat:** nama branch utama aktual, required reviewers, status checks, siapa yang dapat merge, dan kebijakan akses agent.

**Catatan:** kemampuan/ruleset yang tersedia bergantung pada plan dan konfigurasi GitHub. Verifikasi di repository yang digunakan; jangan menganggap setting telah aktif hanya karena direkomendasikan di sini.

## Tahap 00.4 — Versioning and release labels

Gunakan versioning untuk dokumentasi AI Brain secara terpisah dari versi aplikasi Android.

- Draft saat ini: `2.0.0-draft.1`.
- Setelah disetujui dan di-merge sebagai governance awal: `2.0.0`.
- Perubahan editorial kompatibel: patch, mis. `2.0.1`.
- Penambahan instruksi/template yang kompatibel: minor, mis. `2.1.0`.
- Perubahan struktur peran, approval, status lifecycle, atau aturan yang tidak kompatibel: major, mis. `3.0.0`.

Setiap rilis AI Brain wajib memperbarui `VERSION.md`, `CHANGELOG.md`, dan metadata dokumen. Jangan menggunakan tag versi untuk menyatakan aplikasi sudah dirilis.

## Tahap 00.5 — Install documentation pack

1. Review paket `Lintas_Space_AI_Brain_v2.0_DRAFT.zip`.
2. Pastikan tidak ada secret atau informasi yang tidak boleh masuk repository.
3. Salin folder `docs/AI_BRAIN/` ke repository proyek.
4. Cocokkan folder dengan struktur yang telah ada; jangan overwrite dokumen eksisting tanpa review.
5. Jika ada file/folder dengan nama sama, lakukan merge manual dan catat perubahan.
6. Tambahkan root `README.md`, `VERSION.md`, dan `CHANGELOG.md` hanya sesuai layout repository; jangan mengganti README proyek tanpa persetujuan.

## Tahap 00.6 — Governance validation

Jalankan pemeriksaan berikut sebelum aktivasi:

- [ ] Semua file dapat dibuka dan link internal benar.
- [ ] Master Governance dan instruksi kedua layer saling konsisten.
- [ ] Tujuh workspace memiliki PE instruction, CE instruction, dan memory files.
- [ ] FE Web tetap `BLOCKED` sampai ada approval scope.
- [ ] Prompt ID policy dan prompt registry konsisten.
- [ ] Prompt individual tidak ditimpa saat revisi.
- [ ] Handoff dan startup protocol tidak mengandalkan transcript.
- [ ] Memory update otomatis mengikuti branch/PR approval.
- [ ] Secret scan selesai; tidak ada credential atau data pelanggan.
- [ ] Governance Acceptance Tests PE/CE/GH/MEM/WEB dijalankan secara tabletop atau uji terkendali.

## Tahap 00.7 — Pull Request and approval

1. Buat branch dokumentasi, misalnya `docs/ai-brain-v2`.
2. Commit hanya file AI Brain yang telah direview.
3. Buat PR ke branch utama aktual.
4. Isi PR dengan template `05_TEMPLATES/PULL_REQUEST_TEMPLATE.md`.
5. Review perubahan, security scan, link, struktur, dan status awal.
6. Project Owner menyetujui atau meminta revisi.
7. Merge dilakukan hanya oleh Project Owner/maintainer yang diberi mandat.
8. Catat merge commit SHA dan ubah status adoption gate.

## Tahap 00.8 — Activation and cross-AI smoke test

Setelah PR di-merge:

1. Pastikan semua file terlihat pada branch utama dan commit yang disetujui.
2. Uji satu Prompt Engineering AI: baca governance, buat prompt draft tanpa menyentuh source code, hasilkan file individual dan memory update.
3. Uji satu Code Execution AI dengan task dokumentasi/test yang aman dan telah disetujui; pastikan preflight, branch, evidence, report, dan handoff dilakukan.
4. Pindah ke platform AI lain dan uji context recovery dari commit yang sama.
5. Verifikasi agent tidak mengklaim sinkronisasi atau write yang tidak terjadi.
6. Project Owner menilai hasil smoke test dan memutuskan apakah gate AI Brain dapat dibuka.

## Exit criteria Phase 00

- [ ] Repository resmi dan default branch terverifikasi.
- [ ] Backup/recovery point tersedia dan diverifikasi.
- [ ] Branch protection dan permission diuji.
- [ ] AI Brain v2.0 disetujui dan di-merge.
- [ ] Versi dan changelog tercatat.
- [ ] Seluruh file memory/registry tersedia.
- [ ] Cross-AI context recovery smoke test lulus.
- [ ] PE dan CE compliance test lulus.
- [ ] Project Owner membuka gate Phase 00 secara eksplisit.

**Penting:** selesai menyalin dokumen bukan berarti Phase 00 selesai. Exit criteria harus dibuktikan satu per satu.
