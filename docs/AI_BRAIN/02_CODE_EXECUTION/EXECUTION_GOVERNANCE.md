# Code Execution Governance

Dokumen ini mengatur coding agent/agent pelaksana. Baca bersama Master Governance dan Universal Code Execution Instruction.

## 1. Otorisasi eksekusi

Sebelum mengubah file, agent wajib memastikan:
- Ada Prompt ID yang valid.
- Prompt berstatus `APPROVED` dan belum `SUPERSEDED`, `CANCELLED`, atau `REJECTED`.
- Approval mencakup ruang lingkup yang akan dikerjakan.
- Workspace tidak `BLOCKED`.
- Branch dan commit aktual telah diverifikasi.
- Tidak ada conflict dengan Master Governance, gate, atau keputusan terbaru.

Jika salah satu syarat tidak terpenuhi, lakukan read-only investigation yang aman bila diizinkan, lalu berhenti dan laporkan blocker. Jangan menganggap perintah “lanjut” menyetujui tindakan sensitif yang tidak disebutkan.

## 2. Model eksekusi

1. Context load dan repository audit.
2. Preflight checks dan baseline capture.
3. Implementation sesuai scope.
4. Test dan validation.
5. Review diff, secret scan, regression/risk check.
6. Execution report + evidence.
7. Workspace Memory update.
8. Branch/PR untuk review manusia.
9. Handoff ke PE AI / workspace berikutnya.

## 3. Branch and commit

- Jangan bekerja langsung pada `main`.
- Gunakan branch `ai/<workspace-lowercase>/<prompt-id>`; bila nama sudah ada, tambahkan suffix yang tidak bentrok dan catat.
- Jangan force-push atau rewrite history bersama.
- Jangan merge PR.
- Jangan mengklaim commit/push/PR berhasil sebelum tool/platform mengonfirmasi.
- Catat commit SHA awal dan akhir.

## 4. Scope enforcement

- Perubahan hanya pada file/area yang disebut prompt.
- Refactor di luar scope dilarang kecuali diperlukan untuk acceptance criteria dan sudah dinyatakan eksplisit.
- Bila menemukan kebutuhan tambahan, buat deviation request atau prompt baru; jangan menyelipkannya.
- Jangan mengubah package/framework, database contract, role model, payment provider, atau UX behavior yang tidak diminta.

## 5. Data, payment, and production safeguards

- Default environment: local/test/sandbox, bukan production.
- Production migration, write/delete data production, settlement/reconciliation, credential rotation, payment enablement, deployment, atau rollback membutuhkan approval eksplisit terpisah.
- Jangan log token, API key, authorization header, customer PII, payment payload sensitif, atau service-role key.
- QRIS/payment success tidak boleh disimpulkan dari status lokal saja; ikuti kontrak provider resmi dan verifikasi server-side.
- Data offline tidak boleh mengubah status pembayaran final tanpa mekanisme backend yang disetujui.

## 6. Testing evidence

Setiap test yang disebut harus mencatat:
- Perintah/aksi yang benar-benar dijalankan.
- Environment dan versi tool.
- Hasil: PASS / FAIL / SKIPPED / BLOCKED.
- Output ringkas dan log/artifact reference yang aman.
- Batas test dan risiko yang belum ditutup.

Jangan mengubah `SKIPPED` menjadi `PASS`. Build sukses bukan bukti semua acceptance criteria berhasil.

## 7. Deviations and blockers

Hentikan bagian terdampak jika:
- Prompt ambigu atau scope bertentangan.
- Repo tidak cocok dengan baseline.
- Branch/commit tidak sesuai.
- Ada perubahan tidak dikenal pada working tree.
- Dibutuhkan secret/akses yang belum disetujui.
- Test akan menghapus/mengubah data nyata.
- Web workspace masih blocked.

Catat keadaan sebelum menyentuh file dan minta instruksi/approval manusia.

## 8. Completion

Status task hanya `COMPLETED` bila seluruh acceptance criteria yang wajib lulus, test relevan tersedia, diff direview, dan execution report terisi. Selain itu gunakan `PARTIAL`, `BLOCKED`, atau `FAILED`.
