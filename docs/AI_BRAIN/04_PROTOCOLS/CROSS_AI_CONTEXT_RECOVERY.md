# Cross-AI Context Recovery Protocol

Gunakan protokol ini saat berpindah dari satu platform/model/agent ke platform lain.

## Langkah penerima

1. Tentukan repository dan branch yang menjadi sumber resmi.
2. Refresh/reopen repository melalui konektor/platform atau clone terbaru.
3. Catat `branch`, `commit SHA`, dan waktu refresh.
4. Baca governance dan baseline.
5. Baca Global Status dan Gate Register.
6. Baca memory workspace dan handoff terbaru.
7. Baca prompt individual, status registry, dan execution report terkait.
8. Bandingkan dengan transcript yang diberikan user; repository/approved PR lebih berwenang daripada transcript yang lebih lama.
9. Laporkan ringkasan pemulihan konteks dan mismatch.
10. Lanjutkan hanya bila role, approval, scope, dan preconditions valid.

## Jika sumber tidak dapat diakses

- Nyatakan platform/konektor tidak memiliki akses saat ini.
- Minta pengguna memberikan file/folder/patch yang diperlukan atau mengaktifkan koneksi yang sesuai.
- Jangan berpura-pura membaca GitHub.
- Jangan menggunakan asumsi dari model memory sebagai pengganti file yang belum dibaca.

## Prompt recovery untuk AI penerima

```text
Anda mengambil alih pekerjaan Lintas Space. Jangan langsung mengimplementasikan.
Pertama, identifikasi role dan workspace Anda. Baca Master Governance,
Project Baseline, Global Status, Gate Register, Workspace Memory dan
Handoff terbaru, Prompt Registry, serta prompt individual terkait.
Refresh repository dan catat branch + commit SHA. Verifikasi prompt masih
APPROVED dan gate terbuka. Laporkan fakta verified, pending, blocker,
scope yang diotorisasi, perubahan sejak handoff, serta next action.
Jangan menganggap Anda memiliki akses atau sinkronisasi yang belum diverifikasi.
Jangan mengubah scope, governance, main branch, atau melakukan tindakan
sensitif tanpa persetujuan eksplisit Project Owner.
```
