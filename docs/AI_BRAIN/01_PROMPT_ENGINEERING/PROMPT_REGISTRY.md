# Prompt Registry — Master Index

Registry ini adalah indeks prompt individual; konten lengkap berada di file masing-masing.

| Prompt ID | Workspace | Domain | Judul | Type | Status | Previous Prompt | Target Agent | File | Approval / PR |
|---|---|---|---|---|---|---|---|---|---|
| — | — | — | Belum ada prompt implementasi yang diregistrasi dalam paket awal | — | — | — | — | — | — |

## Aturan pemeliharaan

- Tambahkan satu baris untuk setiap prompt individual.
- Jangan menghapus baris prompt lama; ubah status terkini dan catat setiap transisi di `PROMPT_STATUS_LOG.md`.
- Prompt yang direvisi mendapat ID baru, path baru, dan `Previous Prompt`.
- `COMPLETED` harus menunjuk execution report dan bukti.
- Prompt berstatus `READY_FOR_APPROVAL` atau `DRAFT` tidak boleh dianggap izin eksekusi.

Lihat `PROMPT_ID_AND_STATUS_POLICY.md`.
