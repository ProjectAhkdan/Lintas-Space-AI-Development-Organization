# Security and Privacy Checklist

- [ ] Tidak ada API key, access token, password, private key, keystore, service-role key, atau recovery code.
- [ ] Tidak ada credential pada screenshot, terminal output, issue, prompt, commit message, report, atau handoff.
- [ ] Tidak ada data pribadi pelanggan atau transaksi nyata yang tidak diperlukan.
- [ ] Client-side code tidak memuat admin/service-role credential.
- [ ] Database/RLS/payment changes mengikuti keputusan dan dokumentasi provider yang diverifikasi.
- [ ] Semua sample/test data sintetis.
- [ ] Akses AI menggunakan least privilege.
- [ ] Production/destructive operations memiliki approval eksplisit dan rollback plan.
- [ ] Secret scan / review dilakukan bila tooling tersedia.
- [ ] Bila secret terlanjur terekspos, hentikan penyebaran dan laporkan; jangan menyalin ulang secret pada laporan.
