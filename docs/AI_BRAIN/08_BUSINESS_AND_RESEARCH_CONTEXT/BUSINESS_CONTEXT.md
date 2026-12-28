# Business Context — Lintas Space

**Snapshot sumber:** Makalah UTS diperiksa 27 Desember 2026. Dokumen ini adalah konteks kerja, bukan pengganti validasi data operasional.

## 1. Identitas dan perjalanan usaha

- Nama usaha: **Lintas Space**.
- Jenis usaha: UMKM coffee shop/kedai kopi.
- Riwayat yang dicatat makalah: coffee car dekat Matahari Lama mulai 16 Mei 2025; ruko pertama di Jl. Ps. Kranggot/Jombang Wetan mulai 5 Oktober 2025; lokasi yang disebut sebagai lokasi saat makalah disusun berada di Jl. Kyai H. Tubagus Ismail, Ciwaduk, Cilegon, dekat SMAN 1 Cilegon, sejak 10 April 2026.
- Jam operasional yang dicatat makalah: 16.00–02.00 WIB. Perlakukan sebagai snapshot dokumen, bukan jaminan jam operasional hari ini.
- Makalah menggambarkan tiga co-owner yang menjalankan beberapa peran dan tidak memiliki karyawan tambahan. Ini dipakai sebagai working model yang disetujui, bukan hasil wawancara yang telah dilampirkan.

## 2. Kanal digital dan operasi awal

- Kanal front-end yang dicatat: Instagram `@lintasspace`, Linktree `linktr.ee/SobatLintas`, dan QRIS.
- Makalah menggambarkan back-end operasional masih banyak dilakukan secara manual.
- Makalah menyebut pernah menggunakan aplikasi POS berbayar dan kemudian berhenti karena pemilik mengalami kesulitan/keterbatasan penggunaan. Nama produk POS, biaya, lama penggunaan, dan rincian pain point belum tersedia.

## 3. Katalog awal

- Makalah mencatat 7 kategori dan 28 produk.
- Angka 7 kategori/28 produk boleh dipakai sebagai baseline katalog awal.
- Nama, ejaan, harga, ketersediaan, kategori, dan status menu harus dianggap sebagai snapshot makalah, bukan master data produksi.
- Belum tersedia resep/BOM, komposisi bahan, takaran, satuan inventori, HPP, margin, harga pemasok, stok awal, atau stok minimum.

## 4. Working model operasi (AI inference)

Model kerja yang paling konsisten dengan makalah dan keputusan proyek:

1. Pelanggan memesan menu untuk dine-in atau takeaway; delivery hanya dipertimbangkan jika alur operasional aktual mengonfirmasi.
2. Pesanan dicatat oleh fungsi kasir/operasional dan diteruskan ke fungsi peracikan/barista.
3. Pembayaran yang menjadi scope aplikasi adalah tunai dan QRIS.
4. Pesanan, pembayaran, dan penjualan perlu dapat direkap untuk closing.
5. Pemilik membutuhkan visibilitas terhadap penjualan, ketersediaan menu, dan kondisi stok.
6. Tiga co-owner kemungkinan berbagi fungsi operasional; desain role harus mendukung pemisahan tanggung jawab tanpa mengasumsikan struktur pegawai tambahan.

Poin di atas berstatus `APPROVED_AS_WORKING_INFERENCE`. Jangan menulisnya sebagai hasil wawancara atau bukti observasi.

## 5. Implikasi produk

- Prioritaskan workflow sederhana dan cepat dipahami karena pengalaman POS lama mengindikasikan adanya hambatan usability/workflow fit.
- Pisahkan kebutuhan transaksi (TPS), laporan operasional (MIS), dan dukungan keputusan pemilik (DSS) sebagai tingkat kapabilitas, bukan kewajiban membangun tiga modul terpisah sejak MVP.
- Jangan mengaktifkan pengurangan stok otomatis sebelum resep/BOM dan satuan bahan tersedia.
- Jangan menghitung HPP/margin dari asumsi takaran atau harga bahan.
- Jangan menyimpulkan bahwa semua layanan delivery, split bill, atau proses lain wajib ada hanya karena tercantum dalam kerangka penelitian.

## 6. Relasi dengan keputusan teknis yang dikunci

Arah aplikasi tetap native Android Kotlin + Jetpack Compose + Material 3 + Hilt, backend Supabase Kotlin, SQLite untuk operasi non-pembayaran, tunai + QRIS, provider DANA QRIS Acquirer API, dan verifikasi pembayaran berbasis webhook sesuai keputusan proyek terdahulu. Makalah UTS tidak mengganti keputusan teknis tersebut.
