# Draft Surat Penawaran Harga — Asker FC: Kick & Kumpul

**Status:** Estimasi indikatif untuk pembahasan anggaran, bukan penawaran harga tetap.

**Nomor/tanggal:** [diisi saat penerbitan]  
**Penerima:** Pengurus Asker FC, u.p. [nama dan jabatan]  
**Penyedia:** [nama badan usaha dan kontak]  
**Perihal:** Penawaran pengembangan aplikasi web Asker FC

Yth. Pengurus Asker FC,

Kami mengajukan pengembangan aplikasi web yang mengutamakan penggunaan lewat ponsel untuk satu komunitas dengan 100–500 anggota dewasa. Aplikasi mencakup akses anggota, kegiatan dan pertandingan, pencatatan kas, publikasi, dan apresiasi. Pekerjaan meliputi pengujian, empat kegiatan pilot, dan serah terima.

Estimasi tenaga kerja adalah **Rp408.250.000–Rp637.850.000** untuk **341–533 hari-orang (HO)**. Angka tersebut belum mencakup setup eksternal, operasi rutin, domain, cadangan tambahan, maupun pajak yang belum dikonfirmasi. Durasi indikatif **24–34 minggu** mengikuti skenario fase berurutan, bukan tanggal rilis yang dijanjikan.

**Usulan pembayaran:** setiap termin dikaitkan dengan satu atau beberapa fase. Termin ditagihkan setelah pemeriksa yang ditunjuk Pengurus Asker FC menyatakan hasil fase terkait diterima secara tertulis berdasarkan bukti pada Lampiran A. Pembagian fase per termin, nilai, dan jatuh tempo [disepakati sebelum penerbitan]. **Masa berlaku penawaran:** [diisi saat penerbitan].

Atas perhatian Pengurus Asker FC, kami ucapkan terima kasih.

Hormat kami,  
[Nama dan jabatan penandatangan]

## Lampiran A — Ruang lingkup dan penerimaan

| Paket MVP | Fase biaya | Hasil dan bukti penerimaan yang diusulkan |
|---|---|---|
| Identitas (01/02) | 1 | Admin dapat membuat profil sebelum akun tertaut. Uji klaim, verifikasi, reset, pembatasan akses berdasarkan penugasan, dan jejak audit. |
| Kegiatan (03–06/12/15/16/20) | 2; pengingat 15 di fase 4 | Demonstrasikan salin konfigurasi, kalender/lokasi, RSVP mandiri dan dibantu dengan persetujuan, pembatalan, kuota, pembagian tim berbasis skill dengan tinjau/kunci, serta jadwal rutin dan liga satu putaran. Uji tautan WhatsApp manual dan pengingat otomatis secara terpisah. |
| Pertandingan (07–10/21/28) | 3 | Jalankan presensi, partisipasi, insiden, pencatatan dan koreksi hasil, klasemen, voting laga dan bulanan. Periksa sumber achievement dan penilaian sembilan kategori serta tampilan radar/angka event dan profil. |
| Kas (11/23) | 4 | Verifikasi biaya kegiatan opsional dan iuran bulanan terpisah. Hanya petugas berwenang dapat memeriksa bukti privat, mencatat keputusan manual, serta mencatat kas dan biaya lapangan. |
| Publikasi (19/22/24/25) | 4; integrasi top 3 di fase 5 | Periksa beranda, profil, total pemain, event aktif/selesai, galeri, sponsor, navigasi, album/tautan highlight, dan kontak. Uji tiga pilihan tema (default Gelap) dan pastikan hanya konten berizin yang tampil. |
| Apresiasi (29/30) | 5 | Telusuri kredit dari partisipasi sah hingga saldo, katalog, klaim, pemenuhan manual, koreksi dan penghargaan tahunan. Uji peringkat dan top 3 terhadap aturan dan audiens yang disetujui. |
| Rilis dan serah terima | 6 | Tinjau bukti uji lintas paket, catatan empat kegiatan pilot, tindak lanjut temuan, dan hasil serah terima. Pengurus menunjuk penanggung jawab retensi dan penghapusan data, dukungan, serta insiden sebelum peluncuran. |

**Target uji sebelum pilot (bukan SLA):** 500 akun tersimpan dan 50 pengguna serentak selama 15 menit; p95 baca ≤2 detik dan simpan ≤3 detik di luar layanan eksternal dan unggah, tanpa hasil atau kuota ganda. Uji pembatasan akses, privasi, audit, pengulangan permintaan setelah koneksi terputus, serta navigasi keyboard dan kontras pada tema Terang dan Gelap. Catat hasil latihan pemulihan backup dengan target usulan kehilangan data ≤24 jam dan waktu pemulihan ≤4 jam.

Pengurus menunjuk pemeriksa hasil dan pengganti, menyiapkan aset/media berizin, menyepakati aturan pembagian tim dan reward, serta menyediakan kalender pilot. Akun WhatsApp, persetujuan template, dan alur persetujuan penerima pesan harus siap sebelum uji pengingat otomatis. Hak akses mendahului RSVP dan kas; peserta terkunci mendahului penyusunan jadwal dan hasil; partisipasi sah mendahului kredit loyalitas.

Untuk penerimaan fase 4, panel beranda dinilai berdasarkan fitur publikasi selain integrasi top 3. Integrasi top 3 diperiksa pada fase 5 setelah dasar peringkat dan audiensnya disetujui. Tautan WhatsApp manual tidak menggantikan uji pengingat otomatis.

**Di luar penawaran:** multi-komunitas, gateway dan tagihan berkala otomatis, format tambahan atau liga beberapa putaran, peserta di bawah umur/alur wali, toko, roster antartim dan tagihan tim. Transfer dan refund dilakukan di luar sistem; hadiah dan sewa lapangan bukan biaya sistem.

## Lampiran B — Rincian estimasi

Tarif ilustratif dalam **Rp juta/HO**: analisis/delivery (A) 1,20; UX (U) 1,00; frontend (F) 1,25; backend/arsitektur (B) 1,35; QA (Q) 0,90; DevOps (O) 1,40. Subtotal per fase adalah jumlah HO per peran dikalikan tarif masing-masing.

| Fase | A | U | F | B | Q | O | Total HO | Rp juta | Minggu |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1. Fondasi dan staging | 5–8 | 7–11 | 12–18 | 15–22 | 6–10 | 5–8 | 50–77 | 60,65–93,00 | 3–4 |
| 2. Kegiatan dan jadwal | 5–8 | 6–10 | 20–30 | 23–34 | 12–18 | 1–2 | 67–102 | 80,25–122,00 | 4–6 |
| 3. Pertandingan dan statistik | 5–8 | 5–8 | 17–26 | 20–30 | 10–16 | 2–4 | 59–92 | 71,05–110,60 | 4–5 |
| 4. Kas, pengingat, publikasi | 6–10 | 8–12 | 21–32 | 25–38 | 13–20 | 4–7 | 77–119 | 92,50–143,10 | 5–7 |
| 5. Apresiasi dan integrasi top 3 | 5–8 | 6–10 | 14–22 | 20–31 | 11–17 | 1–3 | 57–91 | 67,80–108,45 | 4–6 |
| 6. Uji lintas paket, pilot, serah terima | 5–8 | 1–3 | 5–9 | 5–9 | 10–15 | 5–8 | 31–52 | 36,00–60,70 | 4–6 |
| **Total tenaga kerja** | | | | | | | **341–533** | **408,25–637,85** | **24–34** |

Batas bawah mengasumsikan kebijakan, aset, dan akses siap. Batas atas mencakup iterasi tambahan untuk koreksi, koneksi, template, dan hak akses. Jadwal fase 6 mengasumsikan empat kegiatan pilot dapat dijalankan dalam 4–6 minggu; kalender klub, kesiapan provider, dan kapasitas tim aktual dapat mengubah durasi.

| Komponen | Dasar perhitungan | Nilai |
|---|---|---|
| Sekali bayar | Tenaga kerja + setup eksternal/aset yang disepakati + cadangan yang disepakati hanya untuk risiko yang belum tercakup dalam rentang estimasi | Baru tenaga kerja yang diestimasi |
| Operasi bulanan | Hosting/database + media dan backup (GB-bulan × tarif) + email/peta/WhatsApp (unit tertagih × tarif) + dukungan (HO × tarif) | Belum ditetapkan |
| Tahunan | Domain per tahun | Belum ditetapkan |
| Pajak dan kurs bila relevan | Mengikuti status penyedia dan ketentuan pembayaran provider | Belum dikonfirmasi |

Volume WhatsApp dihitung dari jumlah kegiatan × penerima yang bersetuju × pengingat per kegiatan, lalu disesuaikan dengan unit penagihan provider. Total tahun pertama menggabungkan biaya sekali bayar, jumlah biaya selama bulan operasi yang benar-benar diasumsikan, dan biaya tahunan, tanpa menghitung komponen yang sama dua kali. Total tersebut belum ditetapkan.

## Keputusan sebelum penerbitan

- **Pengurus:** konfirmasi pagu, tenggat, pemeriksa hasil, kalender pilot, serta dasar dan audiens peringkat. Usulan dasar peringkat: poin loyalitas tahunan setelah koreksi, bukan saldo reward.
- **Penyedia:** validasi kapasitas tim, dependensi dan akun provider; susun jadwal berdasarkan kapasitas aktual. Jika pagu atau tenggat tidak cocok, ajukan perubahan cakupan terpisah.
- **Keuangan dan para pihak:** konfirmasi tarif, volume, biaya eksternal, pajak, masa berlaku, nilai per termin dan jatuh tempo; lengkapi identitas dan penandatangan.

Acuan: [Technical Proposal — Asker FC: Kick & Kumpul](./technical-proposal.md).
