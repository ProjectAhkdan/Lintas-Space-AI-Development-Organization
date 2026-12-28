# Prompt ID and Status Policy

## 1. Format ID

Gunakan format:

`LS-<WORKSPACE>-<DOMAIN>-<SEQUENCE>`

Contoh: `LS-BE-DB-001`, `LS-ANDROID-SPLASH-001`, `LS-QA-PAYMENT-001`, `LS-CTRL-GOV-001`.

Kode workspace wajib: `CTRL`, `DEVOPS`, `UIUX`, `BE`, `ANDROID`, `WEB`, `QA`.

`SEQUENCE` adalah tiga digit minimum dan terus bertambah per kombinasi workspace/domain. Angka yang pernah digunakan tidak boleh dipakai ulang, termasuk untuk prompt yang dibatalkan.

## 2. Revisi prompt

Setiap revisi adalah file baru dan ID baru. Gunakan metadata:
- `Prompt Type: REVISION`
- `Previous Prompt: <ID lama>`
- `Supersedes: <ID lama>` jika benar-benar menggantikan prompt sebelumnya.

Jangan menimpa file prompt lama atau mengganti isi tanpa riwayat. Revisi kecil pun tetap menjadi prompt baru bila mengubah instruksi, scope, acceptance criteria, atau target agent.

## 3. Lokasi arsip

```text
01_PROMPT_ENGINEERING/PROMPT_REGISTRY/
  CONTROL_CENTER/<DOMAIN>/LS-CTRL-<DOMAIN>-NNN.md
  DEVOPS/<DOMAIN>/LS-DEVOPS-<DOMAIN>-NNN.md
  UI_UX/<DOMAIN>/LS-UIUX-<DOMAIN>-NNN.md
  BACKEND/<DOMAIN>/LS-BE-<DOMAIN>-NNN.md
  FE_ANDROID/<DOMAIN>/LS-ANDROID-<DOMAIN>-NNN.md
  FE_WEB/<DOMAIN>/LS-WEB-<DOMAIN>-NNN.md
  QA/<DOMAIN>/LS-QA-<DOMAIN>-NNN.md
```

## 4. Status

- `DRAFT`: sedang disusun.
- `READY_FOR_APPROVAL`: siap ditinjau Project Owner; belum boleh dieksekusi.
- `APPROVED`: disetujui eksplisit untuk scope yang tertulis.
- `SENT_TO_AGENT`: telah diserahkan kepada CE AI.
- `IN_PROGRESS`: agent telah mulai dan mencatat branch/commit.
- `COMPLETED`: acceptance criteria terpenuhi dan bukti tersedia.
- `PARTIAL`: sebagian kriteria terpenuhi; sisanya jelas.
- `BLOCKED`: ada prasyarat/gate yang belum terpenuhi.
- `FAILED`: eksekusi dilakukan tetapi gagal memenuhi kriteria.
- `REJECTED`: tidak disetujui Project Owner.
- `CANCELLED`: dibatalkan eksplisit.
- `SUPERSEDED`: digantikan prompt baru; file lama tetap ada.

## 5. State transition

`DRAFT → READY_FOR_APPROVAL → APPROVED → SENT_TO_AGENT → IN_PROGRESS → COMPLETED/PARTIAL/BLOCKED/FAILED`

`READY_FOR_APPROVAL → REJECTED`; prompt yang sudah tidak relevan dapat `CANCELLED` atau `SUPERSEDED`.

Perubahan status harus mencatat tanggal, aktor, alasan, dan referensi PR/report pada `PROMPT_STATUS_LOG.md`. Registry menampilkan status terkini, tetapi log status tidak dihapus.

## 6. Registry integrity

Sebelum membuat ID, cari ID terakhir pada registry workspace/domain dan pastikan file tidak ada. Jika repository tidak tersedia, jangan menebak sequence; tandai ID `PENDING` atau minta sinkronisasi registry.
