# Handoff Protocol — Antar AI, Agent, dan Workspace

## Tujuan

Handoff memastikan AI/platform/agent pengganti dapat meneruskan pekerjaan dari repository tanpa bergantung pada transcript chat atau ingatan model sebelumnya.

## 1. Pemicu handoff

- Sesi akan berakhir atau context window hampir habis.
- Pengguna berpindah platform/model (mis. ChatGPT ke Claude/Gemini).
- PE AI menyerahkan prompt ke CE AI.
- CE AI menyelesaikan atau memblokir task.
- Pekerjaan berpindah workspace.
- Ada keputusan, blocker, atau perubahan scope yang perlu diteruskan.

## 2. Tanggung jawab pengirim

Sebelum handoff, pengirim wajib:
1. Menulis hasil yang benar-benar dicapai dan bukti pendukungnya.
2. Memisahkan completed, partial, pending, blocked, dan assumption.
3. Mencatat Prompt ID, status, report ID, branch, base/result commit, dan PR bila ada.
4. Memperbarui `CURRENT_STATE.md`, menambahkan entri `SESSION_HISTORY.md`, memperbarui `OPEN_ITEMS.md` dan `ARTIFACT_INDEX.md`.
5. Menulis `HANDOFF.md` yang menyebut langkah berikutnya dan hal yang tidak boleh diulang/diubah.
6. Mengusulkan pembaruan global status bila berdampak lintas-workspace.
7. Menyiapkan branch/PR atau memberikan file/diff lengkap jika write access tidak tersedia.

## 3. Isi wajib HANDOFF.md

- Workspace dan task.
- Tanggal/timezone.
- AI/agent asal dan tujuan.
- Repository, branch, commit SHA, PR.
- Prompt ID dan approval reference.
- Status task.
- File/artefak penting.
- Apa yang telah diverifikasi.
- Apa yang belum diverifikasi.
- Hasil test/bukti.
- Deviasi, blocker, risiko.
- Keputusan yang masih dibutuhkan.
- Next action tunggal yang disarankan.
- Larangan/batasan khusus.

## 4. Tanggung jawab penerima

Penerima tidak boleh langsung melanjutkan hanya berdasarkan pesan handoff. Ia wajib:
1. Baca Universal AI Instruction dan role-specific instruction.
2. Baca Master Governance, Project Baseline, Global Status, Gate Register.
3. Baca `CURRENT_STATE.md`, `SESSION_HISTORY.md`, `HANDOFF.md`, `OPEN_ITEMS.md`, `ARTIFACT_INDEX.md` workspace terkait.
4. Buka prompt individual dan pastikan status/approval masih valid.
5. Verifikasi repository, branch, commit, status working tree, dan apakah PR telah berubah.
6. Cocokkan handoff dengan file aktual. Repository lebih berwenang daripada ingatan/transcript.
7. Laporkan mismatch sebelum mengubah file.

## 5. Cross-platform handoff

Tidak boleh mengasumsikan bahwa ChatGPT, Claude, Gemini, Codex, atau OpenCode mempunyai file/branch yang sama secara otomatis. Penerima wajib menyegarkan sumber konteks melalui konektor GitHub, clone repository, atau file yang diberikan pengguna. Catat branch dan commit yang dibaca.

## 6. Handoff tidak sama dengan approval

Handoff hanya menyampaikan konteks. Handoff tidak mengesahkan prompt, membuka gate, menyetujui scope, atau memberi izin tindakan sensitif.

## 7. Format ringkasan handoff

```text
HANDOFF: <workspace>/<task>
FROM → TO: <agent> → <agent/platform>
PROMPT: <ID> | APPROVAL: <status>
TASK STATUS: COMPLETED | PARTIAL | BLOCKED | FAILED
REPO: <repo> | BRANCH: <branch> | BASE SHA: <sha> | RESULT SHA: <sha>
PR: <url or NONE>
VERIFIED: <facts/evidence>
NOT VERIFIED / PENDING: <items>
CHANGES: <paths>
TESTS: <actual results>
BLOCKERS / RISKS: <items>
MEMORY UPDATED: <paths + write/PR status>
NEXT ACTION: <one specific action>
DO NOT: <restrictions>
```
