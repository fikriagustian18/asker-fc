# Rencana penyusunan ERD Asker FC

**Rekomendasi:** perluas model logis pada [SDD draf, §1–8](./sdd.md), bukan merancang ulang basis data. SDD sudah memberi nama objek, pemilik data dan sejumlah aturan unik. Yang masih diperlukan ialah peta relasi antarmodul: objek mana yang dirujuk, apakah rujukan menuju identitas tetap atau versi tertentu, dan berapa minimum serta maksimum pada masing-masing ujung. Belum ditemukan skema SQL atau kamus data proyek yang dapat dipakai untuk membuktikan constraint fisik. Model usulan SDD bukan bukti implementasi.

**Keluaran:** bagian Markdown di SDD berisi diagram Mermaid per kelompok relasi dan catatan aturan yang tidak bisa dinyatakan oleh garis diagram. Draf sudah tersedia di [ERD logis](./sdd.md#erd-logis-asker-fc). Tetapkan satu definisi acuan per entitas; blok lain boleh mengulang identitas dan FK yang dibutuhkan untuk membaca relasi setempat. Rujuk narasi yang sudah lengkap, tanpa menyalin seluruh field. Lingkupnya desain logis, bukan DDL atau migrasi.

## Peta cakupan dan celah

Dasar: [SRS proses A–Q](./srs.md), [backlog dan kriteria penerimaan](./product-backlog.md), [PRD v2.12](./prd.md) serta [HLSD §2 dan §4](./hlsd.md). Lingkupnya MVP satu komunitas dewasa; tidak menambahkan tenant, gateway pembayaran, tagihan otomatis, toko merchandise atau proses lain di luar MVP. Kolom tengah merujuk rancangan yang **sudah diusulkan**, bukan tabel yang dipastikan ada.

| Proses SRS | Acuan model di SDD | Pekerjaan ERD yang tersisa |
|---|---|---|
| A–B · Identitas dan klaim | §1 Akun, MetodeMasuk, ProfilMember, Delegasi, KodeKlaim, Klaim, Tautan, TokenPemulihan | Bedakan pemohon, target profil, pemeriksa dan tautan aktif. Akun maupun profil dapat berdiri sendiri; masing-masing paling banyak punya satu tautan aktif, bukan satu tautan sepanjang histori. Petakan cakupan delegasi, pemeriksaan usia dan persetujuan. |
| C, E–F · Sesi sampai jadwal | §2 Sesi, RSVP, persetujuan bantuan, Skill, RosterVersi, anggota roster, JadwalVersi, Laga | Hubungkan satu RSVP aktif per sesi/profil dengan aktor konfirmasi. Tentukan identitas tim dalam versi roster serta versi roster yang dipakai jadwal. Petakan pasangan tim unik per jadwal liga, lapangan dan zona; jeda bukan laga. Bedakan versi sesi terbit dari draft salinan. |
| G · Distribusi | §5 PekerjaanPengingat | Hubungkan versi jadwal, penerima, jenis pengingat dan persetujuan kanal; bedakan satu pekerjaan dari percobaan dan hasil kirim. Berbagi tautan manual tidak menciptakan pekerjaan. |
| H · Keuangan | §4 Tagihan, Bukti, Putusan, EntriKas | Bedakan kewajiban per profil/sesi berbayar dari per profil/periode iuran. Telusuri putusan ke bukti dan efek kas, refund ke transaksi asal; jangan tarik relasi wajib dari RSVP ke tagihan atau dari pembatalan ke refund. |
| I–K · Fakta olahraga dan turunan | §3 Presensi, Partisipasi, FaktaGolAssist, Penalti, Keberatan, HasilVersi, PenilaianVersi | Bedakan presensi per sesi dari partisipasi per laga. Tautkan koreksi ke fakta dan kontribusi terdampak, penilaian ke baseline saat tim dibentuk; tunjukkan jalur ke sembilan kategori, achievement dan akumulasi profil. Skor dan penilaian final terpisah; klasemen hanya untuk liga. |
| L, P · Pemilihan dan penghargaan | §6 pemilihan, periode tahunan, versi sumber dan publikasi resmi | Pisahkan konteks laga MVP dan periode bulanan; satu suara per pemilihan/profil, pilihan privat. Telusuri penghargaan tahunan sampai penerima dan versi terbit. Jangan menetapkan satu pemenang wajib: tanpa suara atau seri perlu dapat dijelaskan. |
| O · Loyalitas dan reward | §6 versi program, ledger profil, Katalog, Stok, Klaim, Reservasi | Bedakan klaim reward dari klaim profil. Hubungkan kredit ke satu kegiatan/profil yang layak, bukan satu kredit per laga atau akun. Telusuri pembalikan, ketentuan saat klaim, reservasi poin **dan** stok, penyerahan serta rekonsiliasi. Koreksi biaya oleh kas hanya merujuk klaim bila relevan. |
| D, M–N · Publikasi dan tampilan | §7 KontenVersi, ReferensiMedia, sumber agenda, direktori dan top 3 | Petakan versi konten, media, audiens dan pencabutan akses. Kalender, direktori dan top 3 membaca sumber resmi berizin; bukan fakta baru. Tema tersimpan di browser, tidak perlu entitas server. |
| Q · Audit dan pengukuran | Konvensi SDD dan §8 | Petakan aktor, objek/versi, waktu dan alasan untuk koreksi resmi. Telusuri KPI-01 ke jalur RSVP, KPI-02 ke interval kerja aktif dan pembanding manual, KPI-03 ke selesai aktual/finalisasi, KPI-04 ke peserta saat penutupan dan presensi eksplisit, KPI-05 ke semua putusan bayar. Tandai bukti yang belum tersedia; jangan menganggap waktu kalender sama dengan menit kerja aktif. |

## Urutan kerja dan kriteria penerimaan

| Langkah | Bergantung pada | Hasil yang harus dapat diperiksa |
|---|---|---|
| 1. Susun indeks kebutuhan → objek → pemilik → sumber. | Peta di atas dan indeks PB pada SDD | Setiap proses A–Q berstatus dimodelkan, cukup dirujuk, turunan baca, lokal, atau di luar lingkup, dengan alasan. Istilah ambigu seperti “klaim” dan “versi” memiliki konteks. |
| 2. Tetapkan identitas dan grain (apa yang diwakili satu rekaman). | 1 | Untuk setiap objek inti tercatat identitas stabil, calon PK/FK, keunikan bersyarat serta objek yang memiliki versi. Histori profil tidak berpindah saat akun dilepas; versi resmi lama tetap dapat dirujuk. |
| 3. Dokumentasikan dasar relasi. | 2 | Untuk tiap relasi, gabungan diagram dan catatan menjelaskan kedua ujung, peran, target kunci, min–maks **di kedua ujung**, serta sumber atau asumsi. Pakai tabel ringkas hanya jika informasi itu tidak terbaca langsung dari diagram dan catatan terkait. Jika satu ujung belum diketahui, catat pertanyaannya; jangan isi dengan “opsional”. |
| 4. Gambar relasi yang cukup bukti. | 3; keputusan terbuka hanya menahan relasi terkait | Mulai dari profil–sesi–roster–laga, lalu fakta hasil, keuangan, apresiasi, dan publikasi/pengingat. Pakai Mermaid erDiagram, kunci dan atribut pembeda saja. Relasi alternatif diberi label **usulan** dan asumsi eksplisit. Jelaskan di luar diagram aturan seperti kuota terakhir, satu versi aktif dan reservasi atomik. |
| 5. Uji baca diagram terhadap skenario PB. | 4 | Telusuri klaim ulang tanpa memindah histori; RSVP mandiri/bantuan berebut slot terakhir; revisi jadwal tanpa pengingat lama; putusan bayar berulang tanpa kas ganda; koreksi skor tanpa kredit loyalitas; koreksi partisipasi dengan pembalikan sekali; penarikan media dan penggantian badge tanpa menghapus histori. Catat lintasan kunci atau celah untuk tiap skenario, bukan klaim bahwa transaksi telah diuji. |
| 6. Siapkan bagian SDD untuk review. | 5 | Nama dan kunci konsisten lintas diagram; tiap relasi baru punya sumber atau asumsi yang dinyatakan. Catat hasil pemeriksaan semantik dan render Mermaid secara terpisah. Draf boleh direview bila render belum tersedia, tetapi jangan menandainya lulus render. Sertakan rujukan balik, keputusan tersisa dan batas yang tidak dapat dijamin oleh ERD. |

### Pemeriksaan yang menentukan penerimaan

| Langkah | Bukti dan pemeriksaan |
|---|---|
| 1–2 · Penugasan | [PB-24](./product-backlog.md#ac-pb-24) membatasi hak kirim hasil pada laga tugas pencatat. Petakan akun petugas, laga, penugasan dan auditnya; bedakan dari pengelola sesi yang berhak mengesahkan. Jangan menyimpulkan hanya boleh ada satu pencatat per laga tanpa dasar. |
| 2–3 · Roster | [PB-49](./product-backlog.md#ac-pb-49) memeriksa nomor roster dalam tim terkait, bukan di seluruh komunitas. Identifikasi tim yang menjadi lingkup pemeriksaan dan bagaimana nomor pada event final tetap terbaca setelah profil diedit. Jangan menyamakan tim terkait dengan tim hasil pembagian sesi tanpa bukti. |
| 3 · Kunci dan kardinalitas | Baca tiap relasi dalam dua kalimat, satu per arah. Untuk RSVP, periksa keunikan **kombinasi** sesi dan profil hanya untuk RSVP aktif; bukan unik per kolom atau sepanjang histori. Bila skema fisik kemudian tersedia, cocokkan semua kolom FK, target, nullabilitas dan cakupan unik. Catat pertentangan dengan kebutuhan, jangan diam-diam memilih salah satunya. |
| 3–5 · Integritas lintas relasi | Periksa bahwa kedua tim pada laga berasal dari roster yang dirujuk versi jadwal, bukan sekadar bahwa kedua FK tim menunjuk baris yang valid. Telusuri kredit poin ke fakta partisipasi terverifikasi, bukan hanya ke sesi; bila bentuk referensinya belum diputuskan, tandai lintasan itu belum lengkap. |
| 5 · Uji batas | Telusuri dua klaim reward yang memperebutkan stok terakhir: harus dapat dibedakan klaim, reservasi dan efek pemenuhannya, tanpa mengklaim ERD menjamin atomisitas. Untuk voting, telusuri satu suara per profil **per pemilihan**, lalu pastikan pembacaan hasil terbit tidak memerlukan akses ke pilihan individu. |
| 6 · Bukti review | Periksa tautan sumber dan konsistensi makna secara terpisah dari render Mermaid. Catat blok yang berhasil dirender; bila hanya diperiksa statis, tandai render belum diverifikasi. Untuk kebutuhan yang cukup dirujuk, periksa sumber dan konteksnya tanpa membuat diagram duplikat. |

## Keputusan terbuka dan dampaknya

Gunakan [register SDD §9](./sdd.md#9-register-keputusan-terbuka) sebagai sumber status. Pertanyaan berikut menentukan bagian ERD yang dapat difinalkan; domain lain tetap dapat dikerjakan.

| ID sumber | Pertanyaan untuk dikonfirmasi | Bagian yang jangan dikunci dulu |
|---|---|---|
| D-01, R-01 | Dari mana skill dan baseline diperoleh, skala/toleransi mana yang berlaku? Bagaimana penalti, fakta tidak lengkap, seri klasemen, parameter penilaian dan achievement diberlakukan per versi? | Sumber skill, isi versi aturan dan kelengkapan kontribusi; skill privat tidak disamakan dengan rating. |
| D-02 | Siapa memverifikasi kepemilikan, bagaimana antrean, masa berlaku kode, batas percobaan dan pemulihan dicatat? | Rincian kode, percobaan dan bukti verifikasi; keunikan tautan aktif tetap berlaku. |
| D-03 | Bagaimana persetujuan kanal dibuktikan, kapan kirim jatuh tempo, dan bukti apa yang tersedia bila provider tidak memastikan hasil? | Riwayat persetujuan, percobaan dan referensi provider; bukan izin untuk mengirim ulang otomatis. |
| D-04, D-05 | Apa kebijakan akses, retensi/penghapusan berkas, izin media/lokasi, serta tarif, periode dan konsekuensi tagihan? Siapa pemilih dan calon yang layak? | Referensi bukti/media, versi kewajiban dan basis kelayakan suara. |
| D-06 | Periode/zona, nominal, kebijakan penukaran, stok dan petugas mana yang berlaku pada versi program? | Parameter dan ketentuan historis klaim; jangan mengubah klaim lama saat katalog berubah. |
| D-07 | Apa basis peringkat, periode, aturan seri, hadiah dan audiens publikasi? Apakah juara bersama diizinkan? | Dasar sumber serta jumlah penerima per posisi; jangan menganggap basisnya poin loyalitas. |
| D-08 | Apa zona default, baseline pilot dan bukti untuk menit aktif/jeda serta simulasi manual? | Penentuan batas periode dan kebutuhan rekaman tambahan KPI-02; target beban/pemulihan bukan entitas. |
| API-01 | Kontrak aplikasi/provider mana yang sudah dapat diperiksa? | Detail rujukan eksternal saja; tidak menghalangi ERD domain. |

**Pertanyaan desain tambahan (usulan, belum diputuskan):** pada SRS F–J / SDD §2–3, apakah laga mempertahankan ID saat jadwal direvisi, atau perlu pemetaan dari laga lama ke penggantinya? Jawaban menentukan target partisipasi dan hasil tanpa kehilangan asal versi. Pada SRS H / SDD §4, jika bukti ditolak dan diajukan kembali, apakah setiap putusan merujuk satu bukti atau satu pengajuan dengan beberapa berkas? Sampai terjawab, modelkan kewajiban dan riwayat keputusan yang sudah jelas; jangan menetapkan kardinalitas bukti–putusan sebagai fakta.
