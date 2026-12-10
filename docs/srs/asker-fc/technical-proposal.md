# Technical Proposal — Asker FC: Kick & Kumpul

**Draf keputusan anggaran.** Berdasarkan [Product Planning v2.12](./product-planning.md), [PRD](./prd.md) dan [Mockup SRS](./mockup-srs.md). Estimasi menggunakan skenario internal, bukan harga tetap.

## 1. Latar Belakang Masalah

Anggota Asker FC perlu tahu kapan bermain, bagaimana mendaftar dan membayar, serta siapa teman satu timnya. Pengurus perlu menyatukan kuota, pembagian tim, hasil dan keputusan pembayaran. Jika daftar dan bukti tersebar di chat dan spreadsheet, pengurus berpotensi harus mencocokkan informasi berulang kali dan anggota tidak punya satu rujukan resmi. Kondisi ini merupakan hipotesis kerja; belum ada pengukuran waktu rekap atau biaya kesalahan. Aplikasi tidak menggantikan obrolan komunitas.

## 2. Tujuan Proyek & Ruang Lingkup

Layani satu komunitas, 100–500 anggota berusia 18+, dengan web mobile-first. Keberhasilan awal diukur melalui pendaftaran mandiri, waktu menyiapkan tim/jadwal, ketepatan waktu hasil, cakupan presensi dan keterlacakan pembayaran (§7).

| Paket MVP | Yang diterima komunitas |
|---|---|
| Identitas (01/02) | Admin membuat profil; akun username/password atau Google mengajukan klaim; akses pribadi baru setelah verifikasi. Penugasan membatasi hak tiap petugas; profil dapat dikelola sebelum tertaut. |
| Kegiatan (03–06/12/15/16/20) | Salin konfigurasi, kalender/lokasi, RSVP individu mandiri atau dibantu dengan persetujuan, pembatalan dan kuota, tim acak berbasis skill dengan tinjau/kunci, jadwal rutin dan liga satu putaran. Tautan WhatsApp manual dan pengingat otomatis keduanya termasuk. |
| Pertandingan (07–10/21/28) | Presensi, partisipasi, insiden, skor/Gol/Assist dan metadata, finalisasi/koreksi, klasemen, voting laga dan bulanan, penilaian sembilan kategori dan achievement dengan sumber yang dapat dilacak. Radar dan angka untuk nilai relatif event dan akumulasi profil; keduanya bukan skill manual. |
| Kas (11/23) | Biaya kegiatan opsional per orang, iuran bulanan terpisah, bukti transfer privat, keputusan manual dan pencatatan kas/biaya lapangan; transfer dan refund tetap di luar sistem. |
| Publikasi (19/22/24/25) | Beranda dengan profil, total pemain, event aktif/selesai, top 3, galeri, sponsor dan navigasi; album dan tautan highlight, kontak, tema Terang/Gelap/Sesuai perangkat (default Gelap). Tayangkan hanya konten yang diizinkan. |
| Apresiasi (29/30) | Loyalitas berdasarkan partisipasi sah, saldo, katalog, klaim, pemenuhan manual, koreksi dan penghargaan tahunan. Basis top 3/peringkat menunggu keputusan; usulan poin loyalitas tahunan bersih dari koreksi, bukan saldo reward. |

**Roadmap, tidak ditawarkan atau dihitung:** multi-komunitas (13), gateway/tagihan berkala otomatis (14), format tambahan/liga beberapa putaran (17), peserta di bawah umur/alur wali (18). Toko (27) belum diaktifkan; roster antartim dan tagihan tim (26) historis. Tidak ada penempatan manual, acak murni, atau statistik yang membutuhkan data menit/tackle/passing/save.

## 3. Solusi yang Diusulkan & Gambaran Umum

Anggota membuka tautan WhatsApp, melihat jadwal dan biaya, masuk bila diperlukan lalu kembali ke sesi. Anggota yang memenuhi syarat dapat RSVP satu aksi. Pengelola meninjau keseimbangan tim yang dibuat sistem lalu mengunci hasil. Pencatat mengirim skor dan petugas berwenang memfinalisasi; anggota melihat hasil yang diterbitkan. Petugas kas memverifikasi bukti secara terpisah; iuran dapat dibuka tanpa menunggu hasil. Superadmin mengatur penugasan, bukan mengambil alih semua pekerjaan operasional.

| Alternatif | Kecocokan dan konsekuensi |
|---|---|
| Chat + spreadsheet | Hambatan adopsi rendah dan sedikit perubahan teknis; rekap, akses dan pemeriksaan ganda tetap menjadi pekerjaan pengurus. Cocok sebagai pembanding pilot. |
| Adaptasi alat turnamen | Layak dievaluasi untuk jadwal/skor; belum ada bukti cocok untuk klaim profil, tim individu berbasis skill dan kas klub. Biaya lisensi, adaptasi dan pengelolaan data belum diverifikasi. |
| Web khusus Asker FC — rekomendasi | Paling langsung mengikuti alur klub, tetapi menuntut investasi pembangunan serta pemilik operasional setelah rilis. |

## 4. Pendekatan Teknis & Arsitektur

React + TypeScript melayani web; ASP.NET Core Web API sebagai satu aplikasi modular memisahkan identitas, kegiatan, pertandingan, kas, publikasi, dan apresiasi; PostgreSQL menyimpan transaksi dan agregasi; Docker untuk staging/produksi. Struktur ini menjaga batas tanggung jawab tanpa biaya operasi banyak layanan. Perluasan kapasitas didasarkan pada pengukuran, bukan jumlah anggota terdaftar saja.

RSVP, keputusan kas, finalisasi dan koreksi poin harus tetap konsisten saat permintaan diulang. Hak akses diperiksa di API; foto draft dan bukti disimpan privat. Riwayat merekam pelaku, waktu dan alasan koreksi; log tidak memuat rahasia atau bukti. Pekerjaan pengingat disimpan agar dapat dipulihkan setelah restart; pengiriman hanya untuk penerima yang menyetujui, dengan kontrol retry/duplikasi dan opt-out. Penyedia WhatsApp, akun, template, tarif, Google, email, peta, hosting dan penyimpanan belum dikonfirmasi. Tidak ada provider yang telah dipilih.

Dasar penerimaan dari PRD: uji 500 akun tersimpan/50 pengguna serentak selama 15 menit, p95 baca ≤2 detik dan simpan ≤3 detik di luar layanan eksternal/unggah, tanpa hasil atau kuota ganda. Uji pula akses lintas peran, keyboard/kontras kedua tema, koneksi terputus dan pemulihan backup (usulan kehilangan data ≤24 jam, pulih ≤4 jam). Ini target desain dan pengujian, bukan SLA atau hasil uji.

| Paket (ID FEAT di §2 dan §5) | Contoh bukti penerimaan sebelum rilis |
|---|---|
| Identitas | Akun belum tertaut ditolak saat mengakses data privat; persetujuan klaim menautkan profil tanpa menggandakan histori. |
| Kegiatan | RSVP ulang tidak menambah peserta; pembagian menjaga kapasitas dan mengikuti toleransi skill yang disahkan; hasil terkunci bisa dibaca tanpa penempatan manual. Jadwal menampilkan zona waktu kegiatan (NFR-09). |
| Pertandingan | Koreksi hasil memperbarui klasemen dan statistik tanpa poin ganda; voting kedua untuk pemilihan yang sama tidak menambah suara. |
| Kas | Sesi gratis tidak menimbulkan tagihan kegiatan; verifikasi berulang tidak menggandakan saldo; akun lain tidak dapat membaca bukti. |
| Publikasi dan pengingat | Draft tidak terlihat publik; tema tidak menghapus isi formulir; top 3 konsisten dengan audiens dan periode peringkat; retry pengingat tidak menyebabkan pesan ganda yang tidak disengaja. |
| Apresiasi | Kredit berasal dari partisipasi sah; klaim tidak dapat membelanjakan saldo dua kali; koreksi tercatat tanpa mengubah poin tahunan karena penukaran. |

Gunakan NFR-01/02/07/08 pada pengujian akses, privasi, audit dan retry; NFR-03/04 pada kedua tema, dan NFR-05/06 pada uji beban dan latihan pemulihan sebelum pilot. Untuk NFR-10, pengurus menunjuk penanggung jawab retensi, penghapusan, dukungan dan insiden sebelum peluncuran. Pengujian paket masuk fase masing-masing; uji lintas paket dan latihan pemulihan masuk fase terakhir (§5).

## 5. Estimasi Proyek

Rentang dibangun dari jumlah alur dan cabang koreksi tiap paket, termasuk QA dan operasi rilis. Semua angka adalah **asumsi perencanaan**, bukan tarif pasar maupun komitmen tim. Satuan effort hari-orang (HO); A = analisis/delivery, U = UX, F = frontend, B = backend/arsitektur, Q = QA, O = DevOps. Tarif ilustratif per HO, berurutan: **Rp1,20 / 1,00 / 1,25 / 1,35 / 0,90 / 1,40 juta**. Subtotal menghitung setiap kolom effort × tarif.

| Fase/hasil (FEAT) | A | U | F | B | Q | O | Rp juta | Minggu |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Fondasi, staging, pembuatan profil, klaim/reset, hak dan audit (01/02) | 5–8 | 7–11 | 12–18 | 15–22 | 6–10 | 5–8 | 60,65–93,00 | 3–4 |
| Kalender, RSVP, pembagian/toleransi skill, jadwal (03–06/12/16/20) | 5–8 | 6–10 | 20–30 | 23–34 | 12–18 | 1–2 | 80,25–122,00 | 4–6 |
| Presensi, hasil/koreksi, statistik, radar dan dua voting (07–10/21/28) | 5–8 | 5–8 | 17–26 | 20–30 | 10–16 | 2–4 | 71,05–110,60 | 4–5 |
| Bukti/iuran/kas, pengingat, publikasi, media dan tema (11/15/19/22/23/24/25) | 6–10 | 8–12 | 21–32 | 25–38 | 13–20 | 4–7 | 92,50–143,10 | 5–7 |
| Kredit, reservasi/fulfillment, koreksi, peringkat dan top 3 (29/30; finalisasi 19) | 5–8 | 6–10 | 14–22 | 20–31 | 11–17 | 1–3 | 67,80–108,45 | 4–6 |
| Uji lintas paket/NFR, latihan pemulihan, empat pilot, perbaikan/serah terima | 5–8 | 1–3 | 5–9 | 5–9 | 10–15 | 5–8 | 36,00–60,70 | 4–6 |
| **Total tenaga kerja** | | | | | | | **408,25–637,85** | **24–34** |

Total **341–533 HO**. Batas bawah mengasumsikan kebijakan, aset dan akses siap; batas atas menambah iterasi implementasi dan pengujian alur koreksi, koneksi, template serta hak akses. Tidak menghitung ulang audit bersama atau panel beranda saat menghubungkan top 3. Durasi memakai fase berurutan sebagai skenario dengan pekerjaan lintas peran paralel di tiap fase: asumsi kapasitas efektif A/U/Q/O masing-masing 3/3/4/3 HO per minggu serta F/B masing-masing 6 HO per minggu (lebih dari satu orang per disiplin). Contoh: 38 HO backend / 6 = 6,33 minggu, dibulatkan 7. Pilot diasumsikan empat kegiatan dalam 4–6 minggu; kalender klub, antrean provider atau kapasitas yang lebih kecil dapat menambah waktu. Estimasi ini tidak memakai jadwal historis 10–12 minggu.

**Dependensi kalender:** hak akses mendahului RSVP dan kas; peserta terkunci mendahului jadwal dan hasil; presensi/partisipasi sah mendahului kredit loyalitas; aturan serta audiens peringkat disahkan sebelum top 3 dihubungkan. Akun provider dan persetujuan template dapat diurus paralel, tetapi harus siap sebelum uji pengingat. Rentang 24–34 minggu adalah skenario berurutan, bukan jalur kritis yang sudah disahkan. Saat kapasitas aktual diketahui, jadwalkan ulang paket yang dapat berjalan paralel (misalnya kas dan pertandingan setelah fondasi) tanpa menghitung orang yang sama dua kali.

**Biaya sekali bayar:** subtotal tenaga kerja di atas + biaya setup eksternal/aset yang disetujui + cadangan untuk risiko residual yang belum dicakup rentang, jika disepakati. **Operasi (IDR/bulan):** hosting/database + media dan backup (GB-bulan × tarif masing-masing) + email/peta dan WhatsApp (unit tertagih × tarif provider) + pemeliharaan/dukungan (HO × tarif). Domain dihitung tahunan. Ukur volume WA dari kegiatan × penerima yang menyetujui × pengingat per kegiatan, lalu sesuaikan dengan unit penagihan provider. Total tahun pertama adalah biaya sekali bayar + biaya tiap bulan operasi + biaya tahunan tanpa duplikasi. Belum ada volume, tarif provider, pajak/kurs, atau cadangan yang disetujui, sehingga tidak diberikan total final. Hadiah, sewa lapangan dan transfer klub bukan biaya sistem.

## 6. Risiko & Strategi Mitigasi

| Risiko / dampak | Strategi dan bukti sebelum komitmen | Pemilik usulan |
|---|---|---|
| WhatsApp belum siap; pengingat terlambat | Bukti akses akun, persetujuan template, prosedur opt-in/out dan tarif. Tautan manual bukan pengganti pengingat. | Lead integrasi |
| Skill tidak lengkap, tim dianggap tidak adil | Sahkan penilai, skala, toleransi, dan simulasi hasil dengan data sintetis. | Pengelola kegiatan |
| Salah klaim atau data privat terbuka | Verifikasi kepemilikan, uji penolakan akses, audit keputusan dan persetujuan tayang media. | Admin dan QA |
| Koneksi buruk atau koreksi menggandakan transaksi/poin | Uji cek status dan retry, koreksi bersumber serta pemulihan backup. | Lead teknis |
| Pengurus kembali ke daftar chat atau petugas hasil tidak tersedia | Satu tautan resmi, tunjuk petugas/pengganti dan amati kebutuhan bantuan. | Pengurus klub |
| Biaya atau tenggat tidak cocok; reward tidak terpenuhi | Cocokkan pagu/kapasitas dan sahkan kuota serta aturan reward/peringkat. Perubahan cakupan harus disetujui eksplisit. | Sponsor dan petugas reward |

## 7. Nilai Bisnis

Gunakan simulasi manual yang sebanding lalu empat kegiatan pilot. Baseline belum diukur; target berikut usulan, bukan hasil atau jaminan.

| Indikator | Target dan pengukuran |
|---|---|
| RSVP mandiri | ≥80% peserta terdaftar unik; yang dibantu tetap di penyebut. |
| Persiapan tim/jadwal | Median menit kerja aktif turun ≥30% dari simulasi manual setara. |
| Hasil tepat waktu | ≥90% laga selesai aktual final dalam 15 menit; hasil belum final tetap dihitung di penyebut. |
| Presensi | ≥95% peserta tercatat hadir/tidak hadir secara eksplisit. |
| Keputusan pembayaran | 100% verifikasi/penolakan kegiatan dan iuran mencatat petugas, waktu dan alasan penolakan. |

Amati keterlambatan klaim, keadilan tim dan rasa kebersamaan. Untuk loyalitas, hitung bagian penerima kredit sah bulan M yang kembali bermain di M+1 setelah bulan berikutnya berakhir; tanpa target dan tanpa menyimpulkan sebab-akibat. Akses peringkat tahunan hanya diukur bila instrumentasi disetujui. Produk ini alat internal, bukan sumber pendapatan baru; tidak ada dasar mengklaim ROI.

## 8. Kesimpulan & Call to Action

Rekomendasi: **setujui arah MVP secara bersyarat**, bukan pemesanan atau tanggal rilis. Pengurus menetapkan pagu, tenggat dan pemilik operasional; lead teknis memverifikasi integrasi serta menilai ulang estimasi berdasarkan kapasitas dan aturan domain yang disahkan; keuangan memeriksa tarif dan biaya operasi. Setujui implementasi penuh setelah hasilnya cocok dengan anggaran dan risiko. Jika biaya melebihi pagu, ubah kapasitas atau ajukan perubahan cakupan untuk keputusan terpisah, tanpa memasukkan roadmap ke penawaran.
