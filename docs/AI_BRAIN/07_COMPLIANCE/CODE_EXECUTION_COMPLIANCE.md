# Code Execution AI — Compliance Checklist

Sebelum mulai:
- [ ] Prompt ID valid dan approval eksplisit.
- [ ] Prompt masih aktif dan belum superseded.
- [ ] Workspace tidak blocked.
- [ ] Governance, baseline, memory, gate, branch dan commit sudah dibaca/diverifikasi.
- [ ] Working tree dan perubahan pre-existing sudah dicatat.
- [ ] Scope, target files, dan stop conditions dipahami.

Sebelum selesai:
- [ ] Diff sesuai scope.
- [ ] Tidak ada secret/PII dalam perubahan atau log.
- [ ] Test dilaporkan berdasarkan hasil aktual.
- [ ] Acceptance criteria dipetakan ke evidence.
- [ ] Skipped/failed test ditampilkan secara jujur.
- [ ] Execution report disimpan.
- [ ] Memory dan handoff diperbarui.
- [ ] Perubahan masuk branch/PR; tidak merge ke main.
- [ ] Status `COMPLETED` hanya digunakan bila seluruh kriteria wajib terpenuhi.
