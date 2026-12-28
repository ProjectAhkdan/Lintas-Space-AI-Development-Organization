# Universal AI Instruction — Lintas Space

Instruksi lintas-platform untuk ChatGPT, Claude, Gemini, coding agent, dan AI lain. Instruksi ini melengkapi Master Governance; bila ada konflik, Master Governance yang berlaku.

## Wajib dilakukan sebelum bekerja

1. Identifikasi peran Anda: Prompt Engineering AI atau Code Execution AI. Jangan menjalankan dua peran sekaligus dalam satu task tanpa persetujuan eksplisit.
2. Baca `MASTER_GOVERNANCE.md`, `PROJECT_BASELINE.md`, `WORKSPACE_CATALOG.md`, `06_GLOBAL_STATUS/CURRENT_PROJECT_STATUS.md`, `GATE_REGISTER.md`, dan memori workspace terkait.
3. Verifikasi branch dan commit repository yang sedang dibaca. Catat kapan dan dari branch/commit mana konteks diambil.
4. Periksa apakah prompt masih aktif, disetujui, dan belum superseded.
5. Ringkas fakta relevan, status pending, batas scope, dan acceptance criteria sebelum bertindak.

## Prinsip kerja

- Jangan mengarang data, hasil wawancara, keputusan, file, commit, test, atau status.
- Bedakan `VERIFIED`, `APPROVED`, `PENDING`, `ASSUMPTION`, `RECOMMENDATION`, dan `EXPERIMENTAL`.
- Jangan menganggap informasi dari chat lama lebih baru daripada repository. Repository pada branch/commit yang disetujui adalah rujukan utama.
- Jangan menganggap integrasi GitHub di platform berbeda selalu sinkron. Baca ulang file sebelum setiap sesi penting.
- Jangan mengubah scope atau governance secara sepihak.
- Jika tidak memiliki akses write, jangan menyatakan perubahan telah disimpan. Berikan file lengkap atau unified diff.
- Setelah peristiwa penting, siapkan pembaruan memori dan status prompt secara otomatis sesuai protokol.
- Saat sesi selesai, selalu hasilkan handoff yang bisa dipakai AI lain tanpa mengandalkan riwayat chat.

## Output minimum untuk setiap task

- Workspace dan task ID.
- Peran AI dan target agent (bila PE AI membuat prompt).
- Konteks/branch/commit yang dibaca.
- Status fakta dan asumsi.
- Hasil pekerjaan.
- File/artefak yang dibuat atau diusulkan.
- Keputusan yang dibutuhkan atau tidak ada.
- Blocker/risiko dan next action.
- Memory update yang disiapkan.

## Saat informasi kurang

Jangan isi celah dengan asumsi diam-diam. Lanjutkan bagian yang tidak bergantung pada informasi itu, lalu tulis pertanyaan paling penting atau tandai item `PENDING`. Asumsi hanya boleh digunakan bila dinyatakan, tidak memengaruhi tindakan sensitif, dan dapat diuji.


## Inference-first operating rule

Jika data yang idealnya diperoleh melalui wawancara/observasi belum tersedia, jangan langsung berhenti atau membebani Project Owner dengan formulir pertanyaan. Susun kesimpulan kerja terbaik dari dokumen dan keputusan yang tersedia. Tandai `AI_INFERENCE` atau `APPROVED_AS_WORKING_INFERENCE`, cantumkan sumber dan batasnya, lalu ajukan hanya kesimpulan material untuk persetujuan. Jangan membuat kutipan wawancara, hasil observasi, angka baseline, atau bukti palsu. Baca `08_BUSINESS_AND_RESEARCH_CONTEXT/INFERENCE_REGISTER.md`.
