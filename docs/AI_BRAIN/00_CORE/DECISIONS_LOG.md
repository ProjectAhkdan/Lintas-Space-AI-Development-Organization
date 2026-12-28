# Decisions Log

Log ini adalah catatan append-only untuk keputusan proyek lintas-workspace. Jangan menghapus atau menulis ulang keputusan lama. Koreksi dilakukan dengan entri baru yang merujuk ID sebelumnya.

## Format entri

```text
### DEC-YYYYMMDD-NNN — <judul>
- Status: PROPOSED | APPROVED | REJECTED | SUPERSEDED
- Tanggal:
- Diputuskan oleh:
- Workspace terdampak:
- Konteks:
- Keputusan:
- Alasan:
- Alternatif yang ditolak:
- Dampak:
- Syarat/gate:
- Referensi prompt/PR/artefak:
- Supersedes:
```

## Entri awal

### DEC-20261227-001 — Format penyimpanan prompt
- Status: APPROVED BY USER — menunggu penerapan governance di repository
- Tanggal: 27 Desember 2026
- Diputuskan oleh: Project Owner
- Workspace terdampak: Semua workspace
- Keputusan: Setiap prompt disimpan sebagai file Markdown individual dengan ID unik. Registry terpusat tetap disediakan sebagai indeks.
- Dampak: Prompt lama tidak ditimpa; setiap revisi mendapat ID/file baru dan relasi ke prompt sebelumnya.

### DEC-20261227-002 — Mekanisme perubahan GitHub
- Status: APPROVED BY USER — menunggu penerapan governance di repository
- Tanggal: 27 Desember 2026
- Diputuskan oleh: Project Owner
- Workspace terdampak: Semua workspace
- Keputusan: AI menyiapkan perubahan GitHub untuk ditinjau; perubahan masuk melalui branch/PR dan tidak boleh merge ke `main` tanpa persetujuan Project Owner.
- Dampak: Bila akses GitHub tidak tersedia, AI memberikan file/diff lengkap dan menyatakan bahwa perubahan belum ditulis ke repository.

### DEC-20261227-003 — Pembaruan Workspace Memory
- Status: APPROVED BY USER — menunggu penerapan governance di repository
- Tanggal: 27 Desember 2026
- Diputuskan oleh: Project Owner
- Workspace terdampak: Semua workspace
- Keputusan: Memori diperbarui otomatis setelah peristiwa penting dan pada akhir sesi.
- Dampak: Pembaruan memori merupakan perubahan yang dapat ditinjau melalui branch/PR; log historis bersifat append-only dan snapshot boleh diperbarui.

### DEC-20261227-004 — Arsitektur kolaborasi dua layer AI
- Status: DRAFT — perlu ratifikasi bersama Master Governance
- Tanggal: 27 Desember 2026
- Keputusan rancangan: Memisahkan Prompt Engineering AI (merancang prompt, tanpa implementasi source code) dan Code Execution AI (melaksanakan prompt yang disetujui, menghasilkan bukti).
- Catatan: Rancangan ini mengikuti keputusan desain AI Brain; status kebijakan aktif menunggu persetujuan paket secara keseluruhan.


### DEC-20261227-005 — Persetujuan baseline kesimpulan makalah UTS dan inference-first
- Status: APPROVED BY USER — disetujui dalam percakapan 27 Desember 2026
- Tanggal: 27 Desember 2026
- Diputuskan oleh: Project Owner
- Workspace terdampak: Semua workspace
- Konteks: Audit makalah UTS Lintas Space telah selesai; sebagian informasi yang idealnya diperoleh melalui wawancara/observasi belum tersedia.
- Keputusan: Gunakan kesimpulan kerja AI yang disusun dari dokumen dan konteks proyek untuk melengkapi AI Brain. AI tidak perlu meminta pengguna mengisi setiap detail yang dapat disimpulkan. Kesimpulan harus diberi label provenance dan disajikan untuk persetujuan bila material.
- Batas: Persetujuan kesimpulan kerja bukan bukti wawancara/observasi. AI dilarang membuat kutipan, transkrip, hasil observasi, angka pengukuran, atau bukti fiktif.
- Dampak: Tambah Business & Research Context, Source Register, Inference Register, dan aturan inference-first pada governance serta instruksi kedua layer.
- Referensi: `08_BUSINESS_AND_RESEARCH_CONTEXT/`.
