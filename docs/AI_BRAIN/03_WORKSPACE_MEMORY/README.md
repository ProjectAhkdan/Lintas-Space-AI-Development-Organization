# Workspace Memory

Folder ini menyimpan konteks persisten agar AI berikutnya dapat melanjutkan tanpa membaca seluruh transcript chat.

## File wajib tiap workspace

- `CURRENT_STATE.md` — snapshot terbaru; boleh diperbarui, bukan log historis.
- `SESSION_HISTORY.md` — append-only, satu entri per sesi/kejadian penting.
- `HANDOFF.md` — instruksi kelanjutan untuk AI/agent berikutnya; ganti snapshot lama setelah handoff baru dibuat, tetapi pertahankan link ke sesi/report sebelumnya.
- `OPEN_ITEMS.md` — daftar pertanyaan, issue, blocker, risiko, dan keputusan yang dibutuhkan.
- `ARTIFACT_INDEX.md` — indeks prompt, report, PR, design/spec, migration, test evidence.

## Automatic update

Setelah event penting, AI yang menghasilkan event wajib menyiapkan pembaruan file terkait. Bila repository write tersedia, lakukan di branch/PR; bila tidak, berikan isi/diff file lengkap. Jangan menyatakan update tersimpan sampai write/commit berhasil dikonfirmasi.

## Invariant

- Jangan menghapus sejarah.
- Jangan mengubah keputusan global melalui memory workspace.
- Setiap status penting harus punya referensi bukti atau diberi label belum terverifikasi.
- Setiap item open harus memiliki status dan next action.
- Memori harus menyebut commit/branch yang menjadi dasar.
