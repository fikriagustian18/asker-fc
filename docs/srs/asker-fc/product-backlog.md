# Product Backlog — Asker FC

Sumber lingkup: [PRD v2.12](./prd.md). R01–R23 adalah kelompok rencana, bukan ID lama atau ID Jira. PB-01–PB-52 adalah ID lokal. P0 memprioritaskan alur inti dan risiko kritis; P1 tetap bagian MVP. Prioritas dan urutan pengerjaan adalah **usulan**, bukan komitmen sprint. Tidak ada estimasi tim yang dipakai.

**Urutan usulan:** siapkan otorisasi dan profil, lalu terbitkan sesi dan buka RSVP. Jalur petugas tidak menunggu klaim; jalur mandiri menunggu verifikasi profil. Lanjutkan ke tim terkunci, jadwal, hasil dan turunannya. Iuran manual, konten publik dan tema dapat berjalan paralel. Mulai rancangan pengukuran dan kontrol kualitas bersama alur yang diukur atau dilindungi; pelaksanaan uji menunggu alur terkait tersedia.

| ID item | Pekerjaan | Rujukan fitur/user story | Prioritas dan status | Alasan prioritas | Dependensi | AC / referensi tiket |
|---|---|---|---|---|---|---|
| PB-01 | Akun username/password dan Google tanpa membuat profil member | R02 · FEAT-01 US-01 | P0 — usulan | Pintu masuk klaim | Tidak ada | Lokasi utama AC perlu dikonfirmasi |
| PB-02 | Otorisasi Superadmin dan delegasi administrasi komunitas, termasuk pencabutan hak | R02 · FEAT-02 US-02/41 | P0 — usulan | Melindungi tindakan petugas sejak awal | Tidak ada | Lokasi utama AC perlu dikonfirmasi |
| PB-03 | Buat profil ber-ID tetap tanpa akun, catat usia/persetujuan dan tinjau dugaan duplikat | R01 · FEAT-01 US-37/41 | P0 — usulan | Membuka administrasi sebelum penautan | PB-02 | Lokasi utama AC perlu dikonfirmasi |
| PB-04 | Pulihkan akun dan kelola metode masuk terverifikasi tanpa penggabungan otomatis | R02 · FEAT-01 US-01/42 | P0 — usulan | Memulihkan akses tanpa mengambil alih histori | PB-01,PB-02 | Lokasi utama AC perlu dikonfirmasi |
| PB-05 | Terbitkan/cabut kode, ajukan klaim dan lihat atau batalkan status sendiri | R03 · FEAT-01 US-40/41 | P0 — usulan | Login saja tidak membuktikan kepemilikan | PB-01,PB-03 | Lokasi utama AC perlu dikonfirmasi |
| PB-06 | Verifikasi klaim dan tautkan satu akun secara atomik, tanpa menggandakan histori | R03 · FEAT-01/02 US-40/41 | P0 — usulan | Mencegah akses ke data member lain | PB-02,PB-05 | Lokasi utama AC perlu dikonfirmasi |
| PB-07 | Koreksi salah taut dengan alasan, pencabutan akses dan klaim ulang | R03 · FEAT-01/02 US-42 | P0 — usulan | Menghentikan akses keliru tanpa menghapus histori | PB-06 | Lokasi utama AC perlu dikonfirmasi |
| PB-08 | Buat atau salin draft tanpa transaksi lama dan tugaskan pengelola | R04 · FEAT-02/03 US-02/03 | P0 — usulan | Membuka persiapan sesi berizin | PB-02 | Lokasi utama AC perlu dikonfirmasi |
| PB-09 | Konfigurasi, terbitkan, ubah atau batalkan sesi dengan dampak terlihat | R04 · FEAT-03 US-03 | P0 — usulan | Sesi perlu aturan dan status resmi | PB-08 | Lokasi utama AC perlu dikonfirmasi |
| PB-10 | Temukan sesi publik di landing, kalender, daftar event dan detail lokasi/zona | R05 · FEAT-19/20 US-19/20 | P0 — usulan | Titik masuk alur Kick & Kumpul | PB-09 | Lokasi utama AC perlu dikonfirmasi |
| PB-11 | Petugas mendaftarkan individu dengan persetujuan tercatat, kuota konsisten dan tanpa duplikasi | R06 · FEAT-04 US-04/41 | P0 — usulan | Member tanpa akun tetap mendapat slot sah | PB-03,PB-09 | Lokasi utama AC perlu dikonfirmasi |
| PB-12 | Member terhubung mengambil satu slot dan melanjutkan dari detail sesi | R06 · FEAT-04/20 US-04/20 | P0 — usulan | Membuka pendaftaran mandiri | PB-06,PB-10,PB-11 (aturan kuota bersama) | Lokasi utama AC perlu dikonfirmasi |
| PB-13 | Batalkan RSVP sebelum kunci dan arahkan pengunduran setelah kunci ke pengelola | R06 · FEAT-04/05 US-04/05 | P0 — usulan | Melepas kuota tanpa merusak roster | PB-11,PB-12,PB-15 (status kunci) | Lokasi utama AC perlu dikonfirmasi |
| PB-14 | Siapkan data skill dan validasi kapasitas serta ukuran keseimbangan | R07 · FEAT-16 US-16 | P0 — usulan | Input tak valid menghentikan pembagian | PB-03; sumber/skala/toleransi belum ditetapkan | Lokasi utama AC perlu dikonfirmasi |
| PB-15 | Pratinjau, acak ulang dan kunci tim seimbang tanpa pemindahan manual atau fallback acak murni | R07 · FEAT-05/16 US-05/16 | P0 — usulan | Tim terkunci membuka jadwal laga | PB-11,PB-12,PB-14 | Lokasi utama AC perlu dikonfirmasi |
| PB-16 | Susun, terbitkan dan revisi jadwal laga dengan zona waktu, konflik dan dampak terlihat | R08 · FEAT-06 US-06 | P0 — usulan | Peserta perlu waktu dan lawan yang pasti | PB-09,PB-15 | Lokasi utama AC perlu dikonfirmasi |
| PB-17 | Bagikan tautan resmi melalui WhatsApp tanpa membuka data terbatas | R09 · FEAT-12 US-12 | P1 — usulan | Memudahkan distribusi jadwal | PB-09 | Lokasi utama AC perlu dikonfirmasi |
| PB-18 | Kirim pengingat jadwal otomatis via WhatsApp sesuai versi jadwal dan preferensi tanpa duplikasi | R09 · FEAT-15 US-15 | P0 — usulan | Peserta perlu mengetahui jadwal terkini | PB-11,PB-12,PB-16; penyedia, jadwal kirim dan persetujuan kanal perlu ditetapkan | Lokasi utama AC perlu dikonfirmasi |
| PB-19 | Catat unggahan bukti, verifikasi atau tolak dengan alasan dan jejak keputusan | R10/R11 · FEAT-11/23 US-11/23 | P0 — usulan | Keputusan pembayaran harus dapat ditelusuri | PB-02, PB-03 untuk mekanisme bersama; unggah/verifikasi pada tagihan terbit | Lokasi utama AC perlu dikonfirmasi |
| PB-20 | Terbitkan tagihan individu hanya untuk sesi berbayar; tampilkan instruksi, tenggat dan konsekuensi; tangani pembatalan/refund manual | R10 · FEAT-11 US-11/41 | P0 — usulan | Bayar biaya sesi tanpa menyamakan status bayar dan RSVP | PB-09,PB-11,PB-19;PB-06 hanya akses pribadi | Lokasi utama AC perlu dikonfirmasi |
| PB-21 | Kelola iuran bulanan manual, status pribadi dan buku kas sesuai izin | R11 · FEAT-23 US-23/41 | P0 — usulan | Iuran dapat dibayar tanpa menunggu pertandingan | PB-19;PB-06 hanya akses pribadi | Lokasi utama AC perlu dikonfirmasi |
| PB-22 | Catat hadir/tidak hadir dan partisipasi laga secara terpisah, lalu finalkan | R12 · FEAT-09 US-09/41 | P0 — usulan | RSVP bukan bukti hadir | PB-11,PB-16 | Lokasi utama AC perlu dikonfirmasi |
| PB-23 | Verifikasi penalti per kategori dan tangani keberatan/koreksi | R12 · FEAT-09 US-32 | P1 — usulan | Potongan nilai perlu dasar yang bisa dikoreksi | PB-22, PB-24 untuk sumber kartu; PB-06 hanya untuk keberatan mandiri; aturan penalti yang belum ditutup | Lokasi utama AC perlu dikonfirmasi |
| PB-24 | Tugaskan pencatat laga, simpan waktu selesai aktual dan kirim skor | R13 · FEAT-02/07 US-02/07 | P0 — usulan | Sumber skor dan waktu harus jelas | PB-02,PB-16 | Lokasi utama AC perlu dikonfirmasi |
| PB-25 | Finalkan skor dengan kewenangan terpisah dan koreksi berversi | R13 · FEAT-07 US-07/33 | P0 — usulan | Menetapkan hasil resmi tanpa menghapus histori | PB-24 | Lokasi utama AC perlu dikonfirmasi |
| PB-26 | Tampilkan klasemen liga dari hasil final dan perbarui setelah koreksi | R14 · FEAT-08 US-08 | P1 — usulan | Bernilai untuk liga, bukan syarat sesi persahabatan | PB-25 | Lokasi utama AC perlu dikonfirmasi |
| PB-27 | Tampilkan statistik dasar dan top skor dari gol sah, dengan filter periode, label kelengkapan dan pembatasan akses | R15 · FEAT-10 US-10 | P1 — usulan | Anggota tahu mana data lengkap dan belum tercatat | PB-22,PB-25;PB-06 untuk data privat | Lokasi utama AC perlu dikonfirmasi |
| PB-28 | Hitung sembilan kategori per event dan achievement individu/tim dengan asal nilai | R15 · FEAT-10/28 US-28/29/31 | P1 — usulan | Nilai harus dapat dijelaskan sebelum diagregasi | PB-15 untuk versi aturan/baseline, PB-22, PB-23, PB-25; PB-26 hanya untuk achievement yang mensyaratkan klasemen liga; parameter penilaian yang belum ditutup | Lokasi utama AC perlu dikonfirmasi |
| PB-29 | Finalkan dan koreksi penilaian berversi, lalu perbarui akumulasi profil tanpa menyamakan skor final dengan poin final | R15 · FEAT-07/10/28 US-30/33 PRD §14 | P1 — usulan | Koreksi harus konsisten pada seluruh turunan | PB-28;PB-06 untuk data privat | Lokasi utama AC perlu dikonfirmasi |
| PB-30 | Buka voting MVP laga dan Pemain Bulanan, batasi kelayakan dan suara ganda | R16 · FEAT-21 US-21 | P1 — usulan | Apresiasi tidak menghambat jalannya sesi | PB-06,PB-22,PB-25; petugas tidak memilih atas nama member | Lokasi utama AC perlu dikonfirmasi |
| PB-31 | Terbitkan album/highlight berizin dan cabut akses ke media saat publikasi ditarik | R17 · FEAT-22 US-22 | P1 — usulan | Mendukung kebersamaan tanpa menunda pembayaran | PB-02,PB-09; izin media | Lokasi utama AC perlu dikonfirmasi |
| PB-32 | Pratinjau dan terbitkan profil komunitas, kontak dan sponsor berizin dengan audit | R18 · FEAT-19/24 US-24/43 | P1 — usulan | Konten publik mengikuti versi resmi | PB-02 | Lokasi utama AC perlu dikonfirmasi |
| PB-33 | Tampilkan direktori berizin, agregat member/event dan tautan cepat | R05 · FEAT-01/19 US-19/37 | P1 — usulan | Pengunjung bisa menjelajah tanpa membuka data privat | PB-03,PB-10,PB-32; izin publikasi agregat/profil | Lokasi utama AC perlu dikonfirmasi |
| PB-34 | Tampilkan galeri dan top 3 dari sumber resmi, dengan status kosong atau gagal per blok | R05 · FEAT-19 US-19/43 | P1 — usulan | Ringkasan publik tidak perlu diisi manual | PB-10,PB-31,PB-42 (hanya blok top 3) | Lokasi utama AC perlu dikonfirmasi |
| PB-35 | Sediakan Terang/Gelap/Sesuai perangkat tanpa login, default Gelap dan simpan preferensi browser | R19 · FEAT-25 US-25 | P0 — usulan | Tampilan terbaca sejak kunjungan pertama | Tidak ada | Lokasi utama AC perlu dikonfirmasi |
| PB-36 | Ganti tema tanpa kehilangan fokus, form, unggahan atau mengulang aksi | R19 · FEAT-25 US-25 | P0 — usulan | Melindungi pekerjaan yang sedang berjalan | PB-35; verifikasi pada alur aktif | Lokasi utama AC perlu dikonfirmasi |
| PB-37 | Audit keterbacaan lintas tema seluruh layar aktif, keyboard dan viewport PRD | R19 · FEAT-25 US-25 NFR-03/04 | P0 — usulan | Menjamin alur tidak hanya terbaca di layar contoh | PB-36; layar aktif tersedia, SCR-36 hanya jika aktif | Lokasi utama AC perlu dikonfirmasi |
| PB-38 | Kredit dan koreksi poin loyalitas dari partisipasi terverifikasi tanpa menggandakan transaksi | R20 · FEAT-29 US-34/41 | P1 — usulan | Saldo andal diperlukan sebelum penukaran | PB-03, PB-22, PB-47 dan status kegiatan selesai; kredit tidak menunggu klaim akun | Lokasi utama AC perlu dikonfirmasi |
| PB-39 | Kelola katalog dan ketersediaan reward berizin | R20 · FEAT-29 US-36 | P1 — usulan | Katalog dapat disiapkan tanpa menunggu saldo anggota | PB-02 | Lokasi utama AC perlu dikonfirmasi |
| PB-40 | Ajukan penukaran, reservasi poin/stok secara atomik, batalkan klaim yang belum dipenuhi dan lihat status/riwayat | R20 · FEAT-29 US-35/36 | P1 — usulan | Anggota perlu kepastian reward dan saldo | PB-06,PB-38,PB-39; izin petugas dari PB-02 | Lokasi utama AC perlu dikonfirmasi |
| PB-41 | Hitung dan tinjau peringkat tahunan sesuai basis, periode dan seri | R21 · FEAT-30 US-38 | P1 — usulan | Peringkat harus dapat direkonsiliasi | PB-03; basis belum disahkan, PB-38 jika berbasis loyalitas | Lokasi utama AC perlu dikonfirmasi |
| PB-42 | Finalkan, revisi dan publikasikan penghargaan dari versi sah | R21 · FEAT-30 US-39 | P1 — usulan | Pemenang dan perubahan perlu jejak resmi | PB-02,PB-41; izin publikasi | Lokasi utama AC perlu dikonfirmasi |
| PB-43 | Catat indikator pilot: pelaku RSVP, menit kerja aktif dan simulasi manual, waktu skor, presensi dan keputusan bayar | R22 · PRD §3/10 KPI-01–05 | P0 — usulan | Data yang hilang sulit direkonstruksi | PB-11,PB-12,PB-16,PB-19,PB-22,PB-24,PB-25 (titik pengukuran, rancang sejak awal) | Lokasi utama AC perlu dikonfirmasi |
| PB-44 | Terapkan batas akses/privasi, audit, pemulihan status simpan dan zona kegiatan pada alur terkait | R23 · NFR-01/02/07/08/09 PRD §12/17 | P0 — usulan | Mencegah kebocoran dan efek ganda | PB-02; diterapkan bersama item yang dilindungi | Lokasi utama AC perlu dikonfirmasi |
| PB-45 | Uji beban baca/daftar/hasil dan pastikan tidak ada kuota atau hasil ganda | R23 · NFR-05 | P0 — usulan | Kapasitas dan konsistensi perlu diuji sebelum pilot | PB-10,PB-12,PB-25 | Lokasi utama AC perlu dikonfirmasi |
| PB-46 | Uji pemulihan backup dan tetapkan pemilik retensi, dukungan dan insiden | R23 · NFR-06/10 | P0 — usulan | Pengelola perlu bisa memulihkan dan menangani data | lingkungan hosting/backup dan pemilik operasional belum ditetapkan | Lokasi utama AC perlu dikonfirmasi |
| PB-47 | Aktifkan atau jeda program loyalitas berversi dengan nominal, zona, periode dan kebijakan lengkap | R20 · FEAT-29 US-36 | P1 — usulan | Kredit dan penukaran harus mengikuti versi program yang sah | PB-02; parameter program perlu ditetapkan | Lokasi utama AC perlu dikonfirmasi |
| PB-48 | Tinjau, tahan atau tolak klaim reward; penuhi dan rekonsiliasi penyerahan dengan jejak serta debit/stok tepat sekali | R20 · FEAT-29 US-34/36 | P1 — usulan | Pemenuhan tidak boleh menggandakan debit atau melunasi tagihan secara otomatis | PB-02, PB-40 | Lokasi utama AC perlu dikonfirmasi |
| PB-49 | Edit foto, nama panggilan, bio dan preferensi milik sendiri; petugas berwenang memelihara field resmi dengan audit | R01/R03 · FEAT-01/02 US-01/37 | P1 — usulan | Profil dapat dipelihara tanpa membuka field resmi atau histori final | PB-03; PB-06 hanya untuk edit mandiri | Lokasi utama AC perlu dikonfirmasi |
| PB-50 | Baca saldo dan riwayat loyalitas privat: tersedia, direservasi, kredit, debit serta pembalikan beserta sumber | R20 · FEAT-29 US-34 | P1 — usulan | Member dapat merekonsiliasi saldo tanpa mencampurnya dengan rating | PB-06, PB-38; PB-40/PB-48 memasok transaksi klaim ketika tersedia | Lokasi utama AC perlu dikonfirmasi |
| PB-51 | Tampilkan radar sembilan kategori dan daftar angka yang sinkron pada konteks Event/Profil, dengan overall terpisah dan data hilang bukan nol | R15 · FEAT-10/28 US-29/30 PRD §14 | P1 — usulan | Pemain dapat membaca dan memeriksa angka tanpa bergantung pada grafik | PB-29; PB-06 untuk data privat | Lokasi utama AC perlu dikonfirmasi |
| PB-52 | Terbitkan hasil voting berizin dan tautkan apresiasi dari direktori/profil dengan konteks periode atau laga | R16/R05 · FEAT-10/21 US-10/21 | P1 — usulan | Apresiasi dapat ditemukan tanpa membocorkan pilihan individu atau memberi bonus rating | PB-30, PB-33 | Lokasi utama AC perlu dikonfirmasi |

## Perubahan sejak pelaksanaan awal

- PB-40 tetap menangani klaim member; pemenuhan dan rekonsiliasi petugas dipisah ke PB-48. PB-29 tetap menangani finalisasi dan akumulasi; visualisasi dipisah ke PB-51. ID lain dipertahankan; PB-47, PB-49, PB-50 dan PB-52 menutup kebutuhan yang sebelumnya belum eksplisit.

## Di luar backlog pelaksanaan MVP

- **Roadmap:** FEAT-13/US-13 multi-komunitas, FEAT-14/US-14 pembayaran terintegrasi dan tagihan otomatis, FEAT-17/US-17 format tambahan, FEAT-18/US-18 partisipasi anak. Iuran bulanan manual tetap di PB-21.
- **Historis nonaktif:** FEAT-26/US-26 dan alur undangan/pengajuan roster antartim. Pembagian aktif berbasis individu dan skill (PRD §16).
- **Opsional:** FEAT-27/US-27 toko merchandise; bukan katalog reward PB-39.

## Perlu dikonfirmasi

- Lokasi utama AC per item belum ditetapkan pada acuan yang diperiksa. Rujukan PRD menunjukkan lingkup, bukan penetapan sumber utama AC; tidak ada teks AC yang disalin atau ID Jira yang diasumsikan.
- PB-05–PB-07: pemilik antrean klaim, prosedur verifikasi/pemulihan, masa berlaku kode, batas percobaan dan kanal reset.
- PB-14/PB-18: sumber dan skala skill, toleransi keseimbangan, serta mekanisme pengiriman dan preferensi pengingat WhatsApp. Keputusan ini tidak menahan publikasi sesi atau berbagi tautan.
- PB-28/PB-38/PB-41–PB-42: parameter penilaian dan loyalitas yang belum diputuskan, basis peringkat serta izin publikasi. Pembukaan landing tidak menunggu penghargaan.
- PB-43/PB-45–PB-46: baseline pilot belum diukur; target KPI, beban dan pemulihan masih usulan sesuai PRD; pemilik operasional dan hosting perlu ditetapkan.

## Skenario untuk refinement

- Petugas mendaftarkan profil tanpa akun; klaim yang disetujui kemudian membuka histori yang sama, tanpa menggandakan slot, tagihan, suara atau poin.
- Sesi gratis tidak membuat tagihan kegiatan; iuran tetap dapat dibuka sebelum hasil atau foto terbit.
- Koreksi skor final memperbarui klasemen dan penilaian terdampak tanpa menghapus riwayat.
- Sesi publik tetap ditemukan saat top 3 belum terbit atau galeri gagal. Ganti tema saat unggah bukti tidak kehilangan berkas atau mengulang pembayaran.
