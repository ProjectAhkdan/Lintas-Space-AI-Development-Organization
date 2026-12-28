# Automatic Workspace Memory Update Protocol

## 1. Tujuan

Memory update otomatis berarti AI yang menghasilkan perubahan penting wajib menyiapkan pembaruan record terkait pada sesi yang sama. Ini **bukan** izin untuk menulis langsung ke `main` atau melewati review.

## 2. Trigger wajib

| Event | File yang diperbarui |
|---|---|
| Prompt dibuat/revisi | Individual prompt file, Prompt Registry, Prompt Status Log, workspace Artifact Index, Current State bila relevan |
| Prompt approved/rejected/superseded | Registry, Status Log, Session History, Handoff bila berdampak |
| Keputusan baru | Decisions Log, Current State, Open Items, Global Status, affected workspace memory |
| Task mulai | Current State, Session History, Handoff, Artifact Index |
| Task selesai/partial/failed/blocked | Execution Report, Session History, Current State, Open Items, Handoff, registry status, Global Status bila relevan |
| Test/build/audit penting | Execution Report/evidence, Session History, Artifact Index, Open Items |
| Issue/risiko/gate berubah | Open Issues, Gate Register, Current State, Handoff |
| Sesi ditutup/agent berganti | Session History, Current State, Handoff, Artifact Index |

## 3. Aturan penulisan

- `SESSION_HISTORY.md`, `DECISIONS_LOG.md`, `PROMPT_STATUS_LOG.md`, dan execution reports: append-only.
- `CURRENT_STATE.md`, `HANDOFF.md`, `OPEN_ITEMS.md`, `ARTIFACT_INDEX.md`, dan master registry: snapshot/index terkini; perubahan tetap terlacak via Git.
- Setiap fakta penting harus punya sumber, commit, report, atau label epistemik.
- Jangan mencatat secret atau data pelanggan.
- Jangan menandai status `COMPLETED` tanpa evidence.
- Catat `updated_at`, actor, branch, dan commit/PR bila tersedia.

## 4. Alur akses GitHub

Jika AI memiliki akses write:
1. Buat/gunakan branch task.
2. Ubah hanya file memory yang relevan.
3. Tinjau diff dan secret scan.
4. Commit/push dan buka PR bila diizinkan.
5. Laporkan URL PR/commit setelah dikonfirmasi.
6. Tunggu persetujuan Project Owner sebelum merge.

Jika AI tidak memiliki akses write:
1. Jangan mengaku telah menulis GitHub.
2. Berikan file lengkap atau unified diff untuk setiap file memory yang perlu diubah.
3. Nyatakan status: `PREPARED LOCALLY / NOT WRITTEN TO GITHUB`.
4. Sediakan urutan file dan alasan perubahan agar pengguna dapat menerapkannya.

## 5. No-op juga dicatat

Bila tidak ada perubahan memori yang diperlukan, tulis pada session summary: `Memory update: no material state change` disertai alasan. Jangan membuat churn dokumentasi yang tidak memberi nilai.
