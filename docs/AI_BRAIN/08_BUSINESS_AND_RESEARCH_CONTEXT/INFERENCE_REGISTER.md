# AI Inference Register — Lintas Space

**Approval:** Project Owner menyetujui paket kesimpulan pada 27 Desember 2026 sebagai baseline interpretatif. Persetujuan ini tidak mengubah inferensi menjadi bukti wawancara/observasi.

## Status dan arti

- `DOCUMENT_VERIFIED`: pernyataan memang tercantum pada dokumen sumber.
- `APPROVED_AS_WORKING_INFERENCE`: kesimpulan AI yang disetujui untuk dipakai sebagai model kerja.
- `OWNER_DECISION`: keputusan teknis/produk yang secara eksplisit ditetapkan pemilik.
- `PENDING_EVIDENCE`: data yang belum ada dan tidak boleh direkayasa.
- `NOT_IN_SCOPE`: tidak boleh ditambahkan tanpa keputusan baru.

## Register kesimpulan

| ID | Kesimpulan kerja | Klasifikasi | Status | Batas penggunaan |
|---|---|---|---|---|
| INF-001 | Lintas Space adalah UMKM coffee shop di Cilegon yang berkembang dari coffee car menjadi kedai lokasi tetap. | Document fact | DOCUMENT_VERIFIED | Sejarah sesuai makalah; lokasi/jam terkini tetap perlu sumber bertanggal |
| INF-002 | Tiga co-owner menjalankan beberapa fungsi operasional yang saling tumpang tindih. | AI inference | APPROVED_AS_WORKING_INFERENCE | Model peran untuk desain workflow; jangan klaim hasil wawancara |
| INF-003 | Baseline organisasi dalam makalah adalah tiga co-owner tanpa karyawan tambahan. | Document fact + inference | APPROVED_AS_WORKING_INFERENCE | Berlaku sebagai baseline kerja sampai ada pembaruan |
| INF-004 | Operasi back-end masih banyak manual, sementara front-end menggunakan kanal digital seperti Instagram, Linktree, dan QRIS. | Document fact | DOCUMENT_VERIFIED | Snapshot makalah, bukan audit sistem terkini |
| INF-005 | Pengalaman POS lama mengindikasikan masalah usability dan workflow fit. | AI inference | APPROVED_AS_WORKING_INFERENCE | Jangan menyatakan akar masalah spesifik sebagai fakta |
| INF-006 | Sistem baru harus mengutamakan alur sederhana, cepat dipahami, dan sesuai pembagian kerja aktual. | Product inference | APPROVED_AS_WORKING_INFERENCE | Prinsip desain; validasi usability tetap dibutuhkan |
| INF-007 | Katalog awal terdiri dari 7 kategori dan 28 produk. | Document fact | DOCUMENT_VERIFIED | Bukan katalog produksi terkini |
| INF-008 | Kebutuhan sistem sebaiknya dikelompokkan menjadi TPS, MIS, dan DSS. | Analytical inference | APPROVED_AS_WORKING_INFERENCE | Pengelompokan kapabilitas; bukan kewajiban tiga modul terpisah |
| INF-009 | A1–C20 adalah kerangka pemeriksaan gap, bukan hasil gap final. | Document fact | DOCUMENT_VERIFIED | Tidak boleh dipakai sebagai temuan lapangan |
| INF-010 | Split bill, delivery, BOM, HPP, dan pengurangan stok otomatis belum menjadi fitur final hanya karena disebut di makalah. | Scope interpretation | APPROVED_AS_WORKING_INFERENCE | Perlu keputusan/requirement tersendiri |
| INF-011 | BOM dan stok otomatis membutuhkan resep, takaran, satuan, dan aturan konsumsi bahan yang belum tersedia. | Technical inference | APPROVED_AS_WORKING_INFERENCE | Jangan membangun kalkulasi stok tanpa master resep |
| INF-012 | Lima indikator efisiensi adalah kandidat evaluasi, belum memiliki baseline atau target terukur. | Research inference | APPROVED_AS_WORKING_INFERENCE | Jangan klaim dampak/peningkatan kuantitatif |
| INF-013 | Prototype, Black Box, dan UAT adalah rencana tahap lanjutan. | Document fact | DOCUMENT_VERIFIED | Jangan tandai selesai tanpa report/bukti |
| INF-014 | Jadwal Nov–Des 2026 perlu rekonsiliasi karena tanggal rencana telah lewat. | Temporal inference | APPROVED_AS_WORKING_INFERENCE | Jangan menyimpulkan kegiatan telah/gagal dilakukan |
| INF-015 | Tujuh pilar ekosistem digital belum dapat dijadikan kerangka aktif karena definisinya tidak lengkap di makalah. | Audit conclusion | APPROVED_AS_WORKING_INFERENCE | Jangan mengarang isi pilar |

## Pending evidence register

| ID | Hal belum diketahui | Perlakuan AI |
|---|---|---|
| PEV-001 | Nama dan rincian aplikasi POS lama | Jangan menebak nama vendor/fitur/biaya |
| PEV-002 | Detail aktual wawancara November 2026 | Jangan membuat transkrip atau kutipan |
| PEV-003 | Hasil observasi dan kondisi aktual 20 aspek | Jangan mengisi seolah-olah hasil observasi |
| PEV-004 | Harga dan ketersediaan terkini 28 produk | Perlakukan katalog sebagai snapshot |
| PEV-005 | Resep, BOM, takaran, bahan, HPP, margin | Jangan menghitung dari asumsi |
| PEV-006 | Durasi transaksi/closing, selisih kas, kecepatan layanan | Jangan membuat angka baseline |
| PEV-007 | Definisi 7 pilar ekosistem digital | Jangan mengarang atau mengutip tanpa sumber |
| PEV-008 | Status jadwal penelitian dan prototipe | Status tetap pending sampai ada bukti |

## Aturan penggunaan

AI boleh membuat keputusan kerja dan rekomendasi berdasarkan register ini. Saat menyajikan informasi ke pengguna, gunakan frasa seperti “kesimpulan kerja”, “model operasional yang saya simpulkan”, atau “inferensi yang disetujui”. Jangan menulis “hasil wawancara menunjukkan” atau “observasi membuktikan” kecuali bukti tersebut benar-benar tersedia.
