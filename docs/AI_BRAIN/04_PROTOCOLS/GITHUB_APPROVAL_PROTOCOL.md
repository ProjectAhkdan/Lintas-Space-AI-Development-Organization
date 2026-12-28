# GitHub Approval Protocol

## 1. Prinsip

AI menyiapkan perubahan; Project Owner mengendalikan persetujuan dan merge. `main` tidak menjadi ruang kerja langsung AI.

## 2. Branch model

- `main`: branch utama terlindungi.
- Prompt/task branch: `ai/<workspace-lowercase>/<prompt-id>`.
- Governance/doc-only branch tanpa prompt: `docs/ai-brain/<change-id>`.
- Hindari dua agent menulis branch yang sama secara bersamaan.
- Jangan force-push, reset history bersama, atau menghapus branch orang lain tanpa approval.

## 3. PR flow

1. Konfirmasi prompt/kelas perubahan dan approval.
2. Ambil branch/commit terbaru dari `main`.
3. Buat branch terisolasi.
4. Terapkan perubahan dan memory updates.
5. Jalankan validation yang sesuai.
6. Review seluruh diff dan scan secret.
7. Buat PR dengan template `05_TEMPLATES/PULL_REQUEST_TEMPLATE.md`.
8. Laporkan PR, commit, test, risiko, dan status.
9. Project Owner meninjau dan menyetujui/menolak.
10. Hanya Project Owner atau maintainer yang diberi mandat eksplisit yang merge ke `main`.

## 4. Batas akses

- PE AI: read-only diutamakan; write hanya untuk prompt/docs melalui branch/PR bila diberikan.
- CE AI: akses minimum untuk task yang disetujui; tidak otomatis memperoleh akses admin, secrets, production, atau billing.
- Token harus memiliki scope minimum dan disimpan pada secure credential manager/platform, bukan dokumentasi/chat.

## 5. Jika integrasi gagal/tidak tersedia

- Jangan mengklaim commit, push, branch, atau PR telah dibuat.
- Berikan file Markdown utuh atau patch, nama path yang tepat, dan instruksi penerapan.
- Status memori menjadi `PREPARED — NOT PUBLISHED` sampai terkonfirmasi di GitHub.

## 6. Approval yang diperlukan

- Merge ke `main`: selalu Project Owner/authorized maintainer.
- Governance/scope/roadmap: Project Owner eksplisit.
- Production/destructive/security-sensitive action: approval eksplisit terpisah sebelum aksi.
- PR approval tidak menggantikan approval operasional jika tindakan lanjutan sensitif.
