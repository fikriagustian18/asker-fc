# Product Backlog — Asker FC

Sumber lingkup: [PRD v2.12](./prd.md). R01–R23 adalah kelompok rencana, bukan ID lama atau ID Jira. PB-01–PB-52 adalah ID lokal. P0 memprioritaskan alur inti dan risiko kritis; P1 tetap bagian MVP. Prioritas dan urutan pengerjaan adalah **usulan**, bukan komitmen sprint. Tidak ada estimasi tim yang dipakai.

**Urutan usulan:** siapkan otorisasi dan profil, lalu terbitkan sesi dan buka RSVP. Jalur petugas tidak menunggu klaim; jalur mandiri menunggu verifikasi profil. Lanjutkan ke tim terkunci, jadwal, hasil dan turunannya. Iuran manual, konten publik dan tema dapat berjalan paralel. Mulai rancangan pengukuran dan kontrol kualitas bersama alur yang diukur atau dilindungi; pelaksanaan uji menunggu alur terkait tersedia.

| ID item | Pekerjaan | Rujukan fitur/user story | Prioritas dan status | Alasan prioritas | Dependensi | AC / referensi tiket |
|---|---|---|---|---|---|---|
| PB-01 | Akun username/password dan Google tanpa membuat profil member | R02 · FEAT-01 US-01 | P0 — usulan | Pintu masuk klaim | Tidak ada | [PB-01](#ac-pb-01) |
| PB-02 | Otorisasi Superadmin dan delegasi administrasi komunitas, termasuk pencabutan hak | R02 · FEAT-02 US-02/41 | P0 — usulan | Melindungi tindakan petugas sejak awal | Tidak ada | [PB-02](#ac-pb-02) |
| PB-03 | Buat profil ber-ID tetap tanpa akun, catat usia/persetujuan dan tinjau dugaan duplikat | R01 · FEAT-01 US-37/41 | P0 — usulan | Membuka administrasi sebelum penautan | PB-02 | [PB-03](#ac-pb-03) |
| PB-04 | Pulihkan akun dan kelola metode masuk terverifikasi tanpa penggabungan otomatis | R02 · FEAT-01 US-01/42 | P0 — usulan | Memulihkan akses tanpa mengambil alih histori | PB-01,PB-02 | [PB-04](#ac-pb-04) |
| PB-05 | Terbitkan/cabut kode, ajukan klaim dan lihat atau batalkan status sendiri | R03 · FEAT-01 US-40/41 | P0 — usulan | Login saja tidak membuktikan kepemilikan | PB-01,PB-03 | [PB-05](#ac-pb-05) |
| PB-06 | Verifikasi klaim dan tautkan satu akun secara atomik, tanpa menggandakan histori | R03 · FEAT-01/02 US-40/41 | P0 — usulan | Mencegah akses ke data member lain | PB-02,PB-05 | [PB-06](#ac-pb-06) |
| PB-07 | Koreksi salah taut dengan alasan, pencabutan akses dan klaim ulang | R03 · FEAT-01/02 US-42 | P0 — usulan | Menghentikan akses keliru tanpa menghapus histori | PB-06 | [PB-07](#ac-pb-07) |
| PB-08 | Buat atau salin draft tanpa transaksi lama dan tugaskan pengelola | R04 · FEAT-02/03 US-02/03 | P0 — usulan | Membuka persiapan sesi berizin | PB-02 | [PB-08](#ac-pb-08) |
| PB-09 | Konfigurasi, terbitkan, ubah atau batalkan sesi dengan dampak terlihat | R04 · FEAT-03 US-03 | P0 — usulan | Sesi perlu aturan dan status resmi | PB-08 | [PB-09](#ac-pb-09) |
| PB-10 | Temukan sesi publik di landing, kalender, daftar event dan detail lokasi/zona | R05 · FEAT-19/20 US-19/20 | P0 — usulan | Titik masuk alur Kick & Kumpul | PB-09 | [PB-10](#ac-pb-10) |
| PB-11 | Petugas mendaftarkan individu dengan persetujuan tercatat, kuota konsisten dan tanpa duplikasi | R06 · FEAT-04 US-04/41 | P0 — usulan | Member tanpa akun tetap mendapat slot sah | PB-03,PB-09 | [PB-11](#ac-pb-11) |
| PB-12 | Member terhubung mengambil satu slot dan melanjutkan dari detail sesi | R06 · FEAT-04/20 US-04/20 | P0 — usulan | Membuka pendaftaran mandiri | PB-06,PB-10,PB-11 (aturan kuota bersama) | [PB-12](#ac-pb-12) |
| PB-13 | Batalkan RSVP sebelum kunci dan arahkan pengunduran setelah kunci ke pengelola | R06 · FEAT-04/05 US-04/05 | P0 — usulan | Melepas kuota tanpa merusak roster | PB-11,PB-12,PB-15 (status kunci) | [PB-13](#ac-pb-13) |
| PB-14 | Siapkan data skill dan validasi kapasitas serta ukuran keseimbangan | R07 · FEAT-16 US-16 | P0 — usulan | Input tak valid menghentikan pembagian | PB-03; sumber/skala/toleransi belum ditetapkan | [PB-14](#ac-pb-14) |
| PB-15 | Pratinjau, acak ulang dan kunci tim seimbang tanpa pemindahan manual atau fallback acak murni | R07 · FEAT-05/16 US-05/16 | P0 — usulan | Tim terkunci membuka jadwal laga | PB-11,PB-12,PB-14 | [PB-15](#ac-pb-15) |
| PB-16 | Susun, terbitkan dan revisi jadwal laga dengan zona waktu, konflik dan dampak terlihat | R08 · FEAT-06 US-06 | P0 — usulan | Peserta perlu waktu dan lawan yang pasti | PB-09,PB-15 | [PB-16](#ac-pb-16) |
| PB-17 | Bagikan tautan resmi melalui WhatsApp tanpa membuka data terbatas | R09 · FEAT-12 US-12 | P1 — usulan | Memudahkan distribusi jadwal | PB-09 | [PB-17](#ac-pb-17) |
| PB-18 | Kirim pengingat jadwal otomatis via WhatsApp sesuai versi jadwal dan preferensi tanpa duplikasi | R09 · FEAT-15 US-15 | P0 — usulan | Peserta perlu mengetahui jadwal terkini | PB-11,PB-12,PB-16; penyedia, jadwal kirim dan persetujuan kanal perlu ditetapkan | [PB-18](#ac-pb-18) |
| PB-19 | Catat unggahan bukti, verifikasi atau tolak dengan alasan dan jejak keputusan | R10/R11 · FEAT-11/23 US-11/23 | P0 — usulan | Keputusan pembayaran harus dapat ditelusuri | PB-02, PB-03 untuk mekanisme bersama; unggah/verifikasi pada tagihan terbit | [PB-19](#ac-pb-19) |
| PB-20 | Terbitkan tagihan individu hanya untuk sesi berbayar; tampilkan instruksi, tenggat dan konsekuensi; tangani pembatalan/refund manual | R10 · FEAT-11 US-11/41 | P0 — usulan | Bayar biaya sesi tanpa menyamakan status bayar dan RSVP | PB-09,PB-11,PB-19;PB-06 hanya akses pribadi | [PB-20](#ac-pb-20) |
| PB-21 | Kelola iuran bulanan manual, status pribadi dan buku kas sesuai izin | R11 · FEAT-23 US-23/41 | P0 — usulan | Iuran dapat dibayar tanpa menunggu pertandingan | PB-19;PB-06 hanya akses pribadi | [PB-21](#ac-pb-21) |
| PB-22 | Catat hadir/tidak hadir dan partisipasi laga secara terpisah, lalu finalkan | R12 · FEAT-09 US-09/41 | P0 — usulan | RSVP bukan bukti hadir | PB-11,PB-16 | [PB-22](#ac-pb-22) |
| PB-23 | Verifikasi penalti per kategori dan tangani keberatan/koreksi | R12 · FEAT-09 US-32 | P1 — usulan | Potongan nilai perlu dasar yang bisa dikoreksi | PB-22, PB-24 untuk sumber kartu; PB-06 hanya untuk keberatan mandiri; aturan penalti yang belum ditutup | [PB-23](#ac-pb-23) |
| PB-24 | Tugaskan pencatat laga, simpan waktu selesai aktual dan kirim skor | R13 · FEAT-02/07 US-02/07 | P0 — usulan | Sumber skor dan waktu harus jelas | PB-02,PB-16 | [PB-24](#ac-pb-24) |
| PB-25 | Finalkan skor dengan kewenangan terpisah dan koreksi berversi | R13 · FEAT-07 US-07/33 | P0 — usulan | Menetapkan hasil resmi tanpa menghapus histori | PB-24 | [PB-25](#ac-pb-25) |
| PB-26 | Tampilkan klasemen liga dari hasil final dan perbarui setelah koreksi | R14 · FEAT-08 US-08 | P1 — usulan | Bernilai untuk liga, bukan syarat sesi persahabatan | PB-25 | [PB-26](#ac-pb-26) |
| PB-27 | Tampilkan statistik dasar dan top skor dari gol sah, dengan filter periode, label kelengkapan dan pembatasan akses | R15 · FEAT-10 US-10 | P1 — usulan | Anggota tahu mana data lengkap dan belum tercatat | PB-22,PB-25;PB-06 untuk data privat | [PB-27](#ac-pb-27) |
| PB-28 | Hitung sembilan kategori per event dan achievement individu/tim dengan asal nilai | R15 · FEAT-10/28 US-28/29/31 | P1 — usulan | Nilai harus dapat dijelaskan sebelum diagregasi | PB-15 untuk versi aturan/baseline, PB-22, PB-23, PB-25; PB-26 hanya untuk achievement yang mensyaratkan klasemen liga; parameter penilaian yang belum ditutup | [PB-28](#ac-pb-28) |
| PB-29 | Finalkan dan koreksi penilaian berversi, lalu perbarui akumulasi profil tanpa menyamakan skor final dengan poin final | R15 · FEAT-07/10/28 US-30/33 PRD §14 | P1 — usulan | Koreksi harus konsisten pada seluruh turunan | PB-28;PB-06 untuk data privat | [PB-29](#ac-pb-29) |
| PB-30 | Buka voting MVP laga dan Pemain Bulanan, batasi kelayakan dan suara ganda | R16 · FEAT-21 US-21 | P1 — usulan | Apresiasi tidak menghambat jalannya sesi | PB-06,PB-22,PB-25; petugas tidak memilih atas nama member | [PB-30](#ac-pb-30) |
| PB-31 | Terbitkan album/highlight berizin dan cabut akses ke media saat publikasi ditarik | R17 · FEAT-22 US-22 | P1 — usulan | Mendukung kebersamaan tanpa menunda pembayaran | PB-02,PB-09; izin media | [PB-31](#ac-pb-31) |
| PB-32 | Pratinjau dan terbitkan profil komunitas, kontak dan sponsor berizin dengan audit | R18 · FEAT-19/24 US-24/43 | P1 — usulan | Konten publik mengikuti versi resmi | PB-02 | [PB-32](#ac-pb-32) |
| PB-33 | Tampilkan direktori berizin, agregat member/event dan tautan cepat | R05 · FEAT-01/19 US-19/37 | P1 — usulan | Pengunjung bisa menjelajah tanpa membuka data privat | PB-03,PB-10,PB-32; izin publikasi agregat/profil | [PB-33](#ac-pb-33) |
| PB-34 | Tampilkan galeri dan top 3 dari sumber resmi, dengan status kosong atau gagal per blok | R05 · FEAT-19 US-19/43 | P1 — usulan | Ringkasan publik tidak perlu diisi manual | PB-10,PB-31,PB-42 (hanya blok top 3) | [PB-34](#ac-pb-34) |
| PB-35 | Sediakan Terang/Gelap/Sesuai perangkat tanpa login, default Gelap dan simpan preferensi browser | R19 · FEAT-25 US-25 | P0 — usulan | Tampilan terbaca sejak kunjungan pertama | Tidak ada | [PB-35](#ac-pb-35) |
| PB-36 | Ganti tema tanpa kehilangan fokus, form, unggahan atau mengulang aksi | R19 · FEAT-25 US-25 | P0 — usulan | Melindungi pekerjaan yang sedang berjalan | PB-35; verifikasi pada alur aktif | [PB-36](#ac-pb-36) |
| PB-37 | Audit keterbacaan lintas tema seluruh layar aktif, keyboard dan viewport PRD | R19 · FEAT-25 US-25 NFR-03/04 | P0 — usulan | Menjamin alur tidak hanya terbaca di layar contoh | PB-36; layar aktif tersedia, SCR-36 hanya jika aktif | [PB-37](#ac-pb-37) |
| PB-38 | Kredit dan koreksi poin loyalitas dari partisipasi terverifikasi tanpa menggandakan transaksi | R20 · FEAT-29 US-34/41 | P1 — usulan | Saldo andal diperlukan sebelum penukaran | PB-03, PB-22, PB-47 dan status kegiatan selesai; kredit tidak menunggu klaim akun | [PB-38](#ac-pb-38) |
| PB-39 | Kelola katalog dan ketersediaan reward berizin | R20 · FEAT-29 US-36 | P1 — usulan | Katalog dapat disiapkan tanpa menunggu saldo anggota | PB-02 | [PB-39](#ac-pb-39) |
| PB-40 | Ajukan penukaran, reservasi poin/stok secara atomik, batalkan klaim yang belum dipenuhi dan lihat status/riwayat | R20 · FEAT-29 US-35/36 | P1 — usulan | Anggota perlu kepastian reward dan saldo | PB-06,PB-38,PB-39; izin petugas dari PB-02 | [PB-40](#ac-pb-40) |
| PB-41 | Hitung dan tinjau peringkat tahunan sesuai basis, periode dan seri | R21 · FEAT-30 US-38 | P1 — usulan | Peringkat harus dapat direkonsiliasi | PB-03; basis belum disahkan, PB-38 jika berbasis loyalitas | [PB-41](#ac-pb-41) |
| PB-42 | Finalkan, revisi dan publikasikan penghargaan dari versi sah | R21 · FEAT-30 US-39 | P1 — usulan | Pemenang dan perubahan perlu jejak resmi | PB-02,PB-41; izin publikasi | [PB-42](#ac-pb-42) |
| PB-43 | Catat indikator pilot: pelaku RSVP, menit kerja aktif dan simulasi manual, waktu skor, presensi dan keputusan bayar | R22 · PRD §3/10 KPI-01–05 | P0 — usulan | Data yang hilang sulit direkonstruksi | PB-11,PB-12,PB-16,PB-19,PB-22,PB-24,PB-25 (titik pengukuran, rancang sejak awal) | [PB-43](#ac-pb-43) |
| PB-44 | Terapkan batas akses/privasi, audit, pemulihan status simpan dan zona kegiatan pada alur terkait | R23 · NFR-01/02/07/08/09 PRD §12/17 | P0 — usulan | Mencegah kebocoran dan efek ganda | PB-02; diterapkan bersama item yang dilindungi | [PB-44](#ac-pb-44) |
| PB-45 | Uji beban baca/daftar/hasil dan pastikan tidak ada kuota atau hasil ganda | R23 · NFR-05 | P0 — usulan | Kapasitas dan konsistensi perlu diuji sebelum pilot | PB-10,PB-12,PB-25 | [PB-45](#ac-pb-45) |
| PB-46 | Uji pemulihan backup dan tetapkan pemilik retensi, dukungan dan insiden | R23 · NFR-06/10 | P0 — usulan | Pengelola perlu bisa memulihkan dan menangani data | lingkungan hosting/backup dan pemilik operasional belum ditetapkan | [PB-46](#ac-pb-46) |
| PB-47 | Aktifkan atau jeda program loyalitas berversi dengan nominal, zona, periode dan kebijakan lengkap | R20 · FEAT-29 US-36 | P1 — usulan | Kredit dan penukaran harus mengikuti versi program yang sah | PB-02; parameter program perlu ditetapkan | [PB-47](#ac-pb-47) |
| PB-48 | Tinjau, tahan atau tolak klaim reward; penuhi dan rekonsiliasi penyerahan dengan jejak serta debit/stok tepat sekali | R20 · FEAT-29 US-34/36 | P1 — usulan | Pemenuhan tidak boleh menggandakan debit atau melunasi tagihan secara otomatis | PB-02, PB-40 | [PB-48](#ac-pb-48) |
| PB-49 | Edit foto, nama panggilan, bio dan preferensi milik sendiri; petugas berwenang memelihara field resmi dengan audit | R01/R03 · FEAT-01/02 US-01/37 | P1 — usulan | Profil dapat dipelihara tanpa membuka field resmi atau histori final | PB-03; PB-06 hanya untuk edit mandiri | [PB-49](#ac-pb-49) |
| PB-50 | Baca saldo dan riwayat loyalitas privat: tersedia, direservasi, kredit, debit serta pembalikan beserta sumber | R20 · FEAT-29 US-34 | P1 — usulan | Member dapat merekonsiliasi saldo tanpa mencampurnya dengan rating | PB-06, PB-38; PB-40/PB-48 memasok transaksi klaim ketika tersedia | [PB-50](#ac-pb-50) |
| PB-51 | Tampilkan radar sembilan kategori dan daftar angka yang sinkron pada konteks Event/Profil, dengan overall terpisah dan data hilang bukan nol | R15 · FEAT-10/28 US-29/30 PRD §14 | P1 — usulan | Pemain dapat membaca dan memeriksa angka tanpa bergantung pada grafik | PB-29; PB-06 untuk data privat | [PB-51](#ac-pb-51) |
| PB-52 | Terbitkan hasil voting berizin dan tautkan apresiasi dari direktori/profil dengan konteks periode atau laga | R16/R05 · FEAT-10/21 US-10/21 | P1 — usulan | Apresiasi dapat ditemukan tanpa membocorkan pilihan individu atau memberi bonus rating | PB-30, PB-33 | [PB-52](#ac-pb-52) |

## Perubahan sejak pelaksanaan awal

- PB-40 tetap menangani klaim member; pemenuhan dan rekonsiliasi petugas dipisah ke PB-48. PB-29 tetap menangani finalisasi dan akumulasi; visualisasi dipisah ke PB-51. ID lain dipertahankan; PB-47, PB-49, PB-50 dan PB-52 menutup kebutuhan yang sebelumnya belum eksplisit.

## Di luar backlog pelaksanaan MVP

- **Roadmap:** FEAT-13/US-13 multi-komunitas, FEAT-14/US-14 pembayaran terintegrasi dan tagihan otomatis, FEAT-17/US-17 format tambahan, FEAT-18/US-18 partisipasi anak. Iuran bulanan manual tetap di PB-21.
- **Historis nonaktif:** FEAT-26/US-26 dan alur undangan/pengajuan roster antartim. Pembagian aktif berbasis individu dan skill (PRD §16).
- **Opsional:** FEAT-27/US-27 toko merchandise; bukan katalog reward PB-39.

## Perlu dikonfirmasi

- Blok AC di bawah merupakan salinan kerja yang dipetakan dari PRD. Lokasi utama (SRS atau Jira) dan ID tiket belum ditetapkan; tautan pada tabel menunjuk blok lokal, bukan tiket Jira.
- PB-05–PB-07: pemilik antrean klaim, prosedur verifikasi/pemulihan, masa berlaku kode, batas percobaan dan kanal reset.
- PB-14/PB-18: sumber dan skala skill, toleransi keseimbangan, serta mekanisme pengiriman dan preferensi pengingat WhatsApp. Keputusan ini tidak menahan publikasi sesi atau berbagi tautan.
- PB-28/PB-38/PB-41–PB-42: parameter penilaian dan loyalitas yang belum diputuskan, basis peringkat serta izin publikasi. Pembukaan landing tidak menunggu penghargaan.
- PB-43/PB-45–PB-46: baseline pilot belum diukur; target KPI, beban dan pemulihan masih usulan sesuai PRD; pemilik operasional dan hosting perlu ditetapkan.

## Skenario untuk refinement

- Petugas mendaftarkan profil tanpa akun; klaim yang disetujui kemudian membuka histori yang sama, tanpa menggandakan slot, tagihan, suara atau poin.
- Sesi gratis tidak membuat tagihan kegiatan; iuran tetap dapat dibuka sebelum hasil atau foto terbit.
- Koreksi skor final memperbarui klasemen dan penilaian terdampak tanpa menghapus riwayat.
- Sesi publik tetap ditemukan saat top 3 belum terbit atau galeri gagal. Ganti tema saat unggah bukti tidak kehilangan berkas atau mengulang pembayaran.

## Acceptance Criteria per item

Blok per item siap disalin ke SRS atau Jira. ID AC dari [PRD v2.12](./prd.md) dipertahankan untuk perilaku yang sama; skenario tanpa ID AC asal memakai ID lokal. Lokasi utama dan pemetaan Jira belum dikonfirmasi. Skenario operasional loyalitas (§15) dipakai untuk spesifikasi dan pengujian dengan konfigurasi contoh; tidak menyatakan program atau parameternya telah disahkan untuk produksi.

<a id="ac-pb-01"></a>

### PB-01 — Akun username/password dan Google tanpa membuat profil member

#### Acceptance Criteria

**AC-01**

- **Rujukan:** PB-01 · R02 · FEAT-01 US-01 · [AC-01](./prd.md)
- **Dengan kondisi:** username tersedia dan pengguna menyatakan usia ≥18 serta menyetujui kebijakan
- **Ketika:** form username/password valid dikirim
- **Maka (termasuk dampak data):** satu akun Aktif dibuat tanpa profil member baru; pengguna dapat menuju klaim, email pemulihan opsional dan belum terverifikasi tidak menghalangi klaim.

**AC-02**

- **Rujukan:** PB-01 · R02 · FEAT-01 US-01 · [AC-02](./prd.md)
- **Dengan kondisi:** pengguna memilih Google
- **Ketika:** identitas penyedia valid dan persetujuan usia/kebijakan lengkap
- **Maka (termasuk dampak data):** akun baru dibuat sekali atau akun yang sudah terhubung digunakan; username/password tambahan tidak diwajibkan dan kepemilikan profil tetap menunggu persetujuan klaim. Pembatalan Google tidak membuat peserta atau tautan profil.

**AC-03**

- **Rujukan:** PB-01 · R02 · FEAT-01 US-01 · [AC-03](./prd.md)
- **Dengan kondisi:** usia tidak memenuhi syarat, akun Nonaktif, keanggotaan Nonaktif atau klaim belum disetujui
- **Ketika:** tindakan anggota aktif dicoba
- **Maka (termasuk dampak data):** ditolak dengan alasan yang sesuai tanpa mengubah peserta/data; login saja tidak mengesahkan kepemilikan. Akun Aktif terhubung dengan keanggotaan Nonaktif boleh membaca riwayat pribadinya.

<a id="ac-pb-02"></a>

### PB-02 — Otorisasi Superadmin dan delegasi administrasi komunitas, termasuk pencabutan hak

#### Acceptance Criteria

**AC-05**

- **Rujukan:** PB-02 · R02 · FEAT-02 US-02/41 · [AC-05](./prd.md)
- **Dengan kondisi:** superadmin memilih anggota aktif dan objek penugasan yang valid
- **Ketika:** penugasan disimpan
- **Maka (termasuk dampak data):** anggota memperoleh hanya tindakan untuk cakupan itu dan riwayat perubahan tercatat.

**AC-06**

- **Rujukan:** PB-02 · R02 · FEAT-02 US-02/41 · [AC-06](./prd.md)
- **Dengan kondisi:** anggota tidak ditugaskan pada kegiatan/tim/laga
- **Ketika:** membuka tautan atau mencoba mengubah data terbatas
- **Maka (termasuk dampak data):** data/tindakan ditolak dan data tetap sama.

**AC-07**

- **Rujukan:** PB-02 · R02 · FEAT-02 US-02/41 · [AC-07](./prd.md)
- **Dengan kondisi:** hak akses dicabut atau akun dinonaktifkan
- **Ketika:** permintaan berikutnya dilakukan
- **Maka (termasuk dampak data):** kewenangan lama tidak berlaku; sistem mencegah pencabutan superadmin aktif terakhir.

**AC-178**

- **Rujukan:** PB-02 · R02 · FEAT-02 US-02/41 · [AC-178](./prd.md)
- **Dengan kondisi:** pengguna tanpa delegasi member
- **Ketika:** membuat profil, melihat antrean privat atau memutus klaim
- **Maka (termasuk dampak data):** akses ditolak; petugas berwenang juga tidak dapat memutus klaimnya sendiri; pemberian peran tetap khusus superadmin dan Admin event tidak otomatis memperoleh delegasi komunitas.

<a id="ac-pb-03"></a>

### PB-03 — Buat profil ber-ID tetap tanpa akun, catat usia/persetujuan dan tinjau dugaan duplikat

#### Acceptance Criteria

**AC-173**

- **Rujukan:** PB-03 · R01 · FEAT-01 US-37/41 · [AC-173](./prd.md)
- **Dengan kondisi:** petugas memiliki delegasi administrasi member
- **Ketika:** profil minimum valid dibuat
- **Maka (termasuk dampak data):** ID member tetap diterbitkan tanpa akun/password, status keanggotaan dan hubungan akun terpisah, kandidat duplikat dapat ditinjau tanpa merge otomatis; tautan/kode dapat dibuat, dicabut dan dibagikan manual.

<a id="ac-pb-04"></a>

### PB-04 — Pulihkan akun dan kelola metode masuk terverifikasi tanpa penggabungan otomatis

#### Acceptance Criteria

**AC-04**

- **Rujukan:** PB-04 · R02 · FEAT-01 US-01/42 · [AC-04](./prd.md)
- **Dengan kondisi:** pengguna lupa password
- **Ketika:** pemulihan diminta
- **Maka (termasuk dampak data):** pesan publik tidak mengungkap keberadaan akun; email terverifikasi dapat menerima tautan sekali pakai, sementara tanpa email tersedia bantuan Admin terverifikasi. Email pemulihan tidak mengesahkan klaim; token kedaluwarsa/terpakai tidak dapat mengganti password.

**AC-179**

- **Rujukan:** PB-04 · R02 · FEAT-01 US-01/42 · [AC-179](./prd.md)
- **Dengan kondisi:** pemilik tidak memiliki email pemulihan terverifikasi
- **Ketika:** petugas member memeriksa kepemilikan melalui prosedur terpisah dan menerbitkan tautan reset
- **Maka (termasuk dampak data):** tautan berumur terbatas/sekali pakai diserahkan melalui kanal yang telah diverifikasi; password ditetapkan pemilik, bukan dibaca Admin. Pemulihan akun petugas hanya oleh superadmin lain; reset berhasil mencabut sesi/token reset lama tanpa mengubah keanggotaan/klaim.

**AC-180**

- **Rujukan:** PB-04 · R02 · FEAT-01 US-01/42 · [AC-180](./prd.md)
- **Dengan kondisi:** pemilik sudah masuk dan mengautentikasi ulang akun
- **Ketika:** menambahkan Google, email pemulihan atau username/password untuk akun Google-only
- **Maka (termasuk dampak data):** kendali metode baru diverifikasi dan ditambahkan pada akun yang sama; kecocokan nama/email tidak menggabungkan akun, metode Google yang sudah dipakai akun lain ditolak, dan metode terakhir tidak dapat dilepas tanpa pengganti terverifikasi.

#### Perlu konfirmasi

- Prosedur dan kanal reset terverifikasi (§17)?

<a id="ac-pb-05"></a>

### PB-05 — Terbitkan/cabut kode, ajukan klaim dan lihat atau batalkan status sendiri

#### Acceptance Criteria

**AC-167**

- **Rujukan:** PB-05 · R03 · FEAT-01 US-40/41 · [AC-167](./prd.md)
- **Dengan kondisi:** akun Aktif belum terhubung dan kode/tautan valid
- **Ketika:** profil tujuan dibuka
- **Maka (termasuk dampak data):** hanya nama tampilan, ID member dan avatar berizin tampil; kode invalid/kedaluwarsa/dicabut atau profil sudah terhubung memberi pesan netral tanpa kontak, tagihan atau daftar anggota.

**AC-168**

- **Rujukan:** PB-05 · R03 · FEAT-01 US-40/41 · [AC-168](./prd.md)
- **Dengan kondisi:** profil tujuan belum terhubung dan akun tidak memiliki klaim Menunggu
- **Ketika:** Ini profil saya dipilih
- **Maka (termasuk dampak data):** satu klaim Menunggu tercatat dengan akun, profil dan waktu; pengajuan ulang aksi yang sama mengembalikan klaim semula dan belum membuka akses pribadi.

**AC-169**

- **Rujukan:** PB-05 · R03 · FEAT-01 US-40/41 · [AC-169](./prd.md)
- **Dengan kondisi:** klaim Menunggu atau Ditolak
- **Ketika:** pemohon membuka status atau mencoba data/tindakan member
- **Maka (termasuk dampak data):** hanya status sendiri, alasan yang boleh dibaca, kontak Admin dan informasi publik tersedia; iuran, poin, statistik privat, edit profil, RSVP dan voting tidak tersedia.

**AC-172**

- **Rujukan:** PB-05 · R03 · FEAT-01 US-40/41 · [AC-172](./prd.md)
- **Dengan kondisi:** klaim Ditolak/Dibatalkan
- **Ketika:** pemohon mengajukan lagi dengan kode valid setelah koreksi
- **Maka (termasuk dampak data):** tercatat pengajuan baru berjejak tanpa menghapus keputusan lama; maksimal satu klaim Menunggu per akun dan tidak ada penggabungan otomatis karena nama/email sama.

#### Perlu konfirmasi

- Pemilik antrean, masa berlaku dan batas percobaan kode (§17)?

<a id="ac-pb-06"></a>

### PB-06 — Verifikasi klaim dan tautkan satu akun secara atomik, tanpa menggandakan histori

#### Acceptance Criteria

**AC-170**

- **Rujukan:** PB-06 · R03 · FEAT-01/02 US-40/41 · [AC-170](./prd.md)
- **Dengan kondisi:** klaim Menunggu milik pemohon
- **Ketika:** pembatalan dikonfirmasi
- **Maka (termasuk dampak data):** klaim Dibatalkan tanpa mengubah profil; jika persetujuan sudah lebih dahulu tersimpan, tampilkan keputusan terbaru dan jangan melepas tautan secara otomatis.

**AC-171**

- **Rujukan:** PB-06 · R03 · FEAT-01/02 US-40/41 · [AC-171](./prd.md)
- **Dengan kondisi:** klaim disetujui
- **Ketika:** akun memuat status terbaru
- **Maka (termasuk dampak data):** profil dan histori lama terbuka sesuai izin dengan ID member tetap; tidak ada peserta, tagihan, suara, kredit poin atau penghargaan baru akibat penautan. Tujuan internal dipulihkan tanpa menjalankan RSVP otomatis.

**AC-174**

- **Rujukan:** PB-06 · FEAT-01/02 US-41 · [AC-174](./prd.md)
- **Dengan kondisi:** Klaim Menunggu dan petugas berwenang yang bukan pemohon telah memeriksa bukti kepemilikan.
- **Ketika:** Petugas mengonfirmasi Setujui dan hubungkan dengan catatan verifikasi.
- **Maka (termasuk dampak data):** Akun dan profil ditautkan bersamaan dengan keputusan Disetujui dan audit pelaku/waktu. Jika akun Nonaktif atau akun/profil sudah terhubung, keputusan ditolak tanpa penautan sebagian.

**AC-175**

- **Rujukan:** PB-06 · R03 · FEAT-01/02 US-40/41 · [AC-175](./prd.md)
- **Dengan kondisi:** beberapa klaim menarget profil yang sama atau keputusan dilakukan bersamaan
- **Ketika:** persetujuan disimpan
- **Maka (termasuk dampak data):** hanya satu akun terhubung, klaim pesaing Menunggu menjadi Ditolak dengan alasan netral, dan versi usang tidak menimpa hasil. Penolakan manual wajib alasan untuk pemohon; catatan internal tetap privat.

#### Perlu konfirmasi

- Bukti verifikasi dan pemilik keputusan klaim (§17)?

<a id="ac-pb-07"></a>

### PB-07 — Koreksi salah taut dengan alasan, pencabutan akses dan klaim ulang

#### Acceptance Criteria

**AC-181**

- **Rujukan:** PB-07 · R03 · FEAT-01/02 US-42 · [AC-181](./prd.md)
- **Dengan kondisi:** salah taut/pergantian akun telah diverifikasi
- **Ketika:** superadmin mengonfirmasi pelepasan dengan alasan dan dampak
- **Maka (termasuk dampak data):** akses member serta delegasi yang berasal dari hubungan lama dicabut pada permintaan berikutnya, sesi terkait dicabut, ID/histori tetap, dan akun pengganti wajib mengajukan klaim yang ditinjau ulang. Suara/poin tidak dapat diduplikasi; superadmin aktif terakhir tidak boleh terputus tanpa pengganti.

**AC-182**

- **Rujukan:** PB-07 · R03 · FEAT-01/02 US-42 · [AC-182](./prd.md)
- **Dengan kondisi:** timeout, sesi habis, kode dicabut, izin berubah atau operasi bersamaan pada klaim/reset/penautan
- **Ketika:** pengguna mencoba melanjutkan
- **Maka (termasuk dampak data):** izin/status terbaru diperiksa dan hasil semula dipulihkan sebelum retry; tidak ada keputusan, tautan, reset atau perubahan akses sebagian/ganda.

#### Perlu konfirmasi

- Prosedur pembuktian salah taut (§17)?

<a id="ac-pb-08"></a>

### PB-08 — Buat atau salin draft tanpa transaksi lama dan tugaskan pengelola

#### Acceptance Criteria

**AC-10**

- **Rujukan:** PB-08 · R04 · FEAT-02/03 US-02/03 · [AC-10](./prd.md)
- **Dengan kondisi:** Superadmin memilih kegiatan lama untuk disalin
- **Ketika:** salinan dibuat
- **Maka (termasuk dampak data):** hanya konfigurasi disalin menjadi draft; peserta, bukti bayar, skor dan presensi tidak ikut.

**AC-PB-08-01 — Draft baru dan penugasan pengelola**

- **Rujukan:** PB-08 · FEAT-02/03 · [PRD §2 dan AC-05](./prd.md)
- **Dengan kondisi:** Superadmin menyiapkan kegiatan baru dan memilih pengelola yang valid.
- **Ketika:** Superadmin membuat draft dan menyimpan penugasan.
- **Maka (termasuk dampak data):** Kegiatan tersimpan sebagai draft, belum tayang publik. Penugasan tercatat dan pengelola dapat mengonfigurasi serta menerbitkan hanya draft yang ditugaskan, sesuai validasi publikasi.

<a id="ac-pb-09"></a>

### PB-09 — Konfigurasi, terbitkan, ubah atau batalkan sesi dengan dampak terlihat

#### Acceptance Criteria

**AC-08**

- **Rujukan:** PB-09 · R04 · FEAT-03 US-03 · [AC-08](./prd.md)
- **Dengan kondisi:** kegiatan masih draft
- **Ketika:** pengelola mengisi jenis liga/rutin, satu mode daftar, kapasitas, tanggal, lokasi, aturan dan biaya bila ada
- **Maka (termasuk dampak data):** kegiatan dapat dipublikasikan jika seluruh kondisi wajib valid.

**AC-09**

- **Rujukan:** PB-09 · R04 · FEAT-03 US-03 · [AC-09](./prd.md)
- **Dengan kondisi:** ada pendaftaran terkonfirmasi
- **Ketika:** pengelola mencoba mengganti mode daftar
- **Maka (termasuk dampak data):** perubahan ditolak; perubahan konfigurasi lain yang memengaruhi peserta/jadwal memperlihatkan dampak dan memerlukan konfirmasi.

**AC-11**

- **Rujukan:** PB-09 · R04 · FEAT-03 US-03 · [AC-11](./prd.md)
- **Dengan kondisi:** kegiatan dipublikasikan
- **Ketika:** pengelola membatalkannya dengan alasan
- **Maka (termasuk dampak data):** status pembatalan dan alasan terlihat bagi peserta, pendaftaran baru ditutup, dan catatan yang sudah ada dipertahankan.

#### Perlu konfirmasi

- Kebijakan walkover, pengunduran, seri dan bayar untuk kegiatan terkait (§9)?

<a id="ac-pb-10"></a>

### PB-10 — Temukan sesi publik di landing, kalender, daftar event dan detail lokasi/zona

#### Acceptance Criteria

**AC-45**

- **Rujukan:** PB-10 · R05 · FEAT-19/20 US-19/20 · [AC-45](./prd.md)
- **Dengan kondisi:** halaman publik dibuka
- **Ketika:** Beranda dimuat
- **Maka (termasuk dampak data):** profil komunitas yang diterbitkan (logo, nama, deskripsi, pesan Kick & Kumpul), statistik, event aktif, top 3, galeri, sponsorship dan navigasi Daftar pemain / Daftar event / Papan peringkat tersedia sesuai state masing-masing; konten draft tidak ditampilkan dan jadwal terdekat tetap dapat dibuka.

**AC-48**

- **Rujukan:** PB-10 · R05 · FEAT-19/20 US-19/20 · [AC-48](./prd.md)
- **Dengan kondisi:** sesi terbit yang boleh dibaca tersedia
- **Ketika:** kalender/agenda difilter
- **Maka (termasuk dampak data):** tanggal, zona, lokasi, kuota dan status sesuai sesi; kalender desktop dan agenda HP membuka detail sesi yang sama.

**AC-49**

- **Rujukan:** PB-10 · R05 · FEAT-19/20 US-19/20 · [AC-49](./prd.md)
- **Dengan kondisi:** lokasi memiliki alamat dan pin
- **Ketika:** detail dibuka
- **Maka (termasuk dampak data):** alamat dan aksi petunjuk arah tersedia; kegagalan peta tidak menghilangkan alamat atau menghalangi RSVP.

**AC-183**

- **Rujukan:** PB-10 · R05 · FEAT-19/20 US-19/20 · [AC-183](./prd.md)
- **Dengan kondisi:** kegiatan publik Terbit/Berjalan tersedia
- **Ketika:** blok Event aktif dimuat
- **Maka (termasuk dampak data):** tampil nama, tanggal/zona, lokasi, status dan tautan detail; kegiatan Selesai/Dibatalkan/Draft tidak masuk, status Aktif tidak berarti pendaftaran masih terbuka.

<a id="ac-pb-11"></a>

### PB-11 — Petugas mendaftarkan individu dengan persetujuan tercatat, kuota konsisten dan tanpa duplikasi

#### Acceptance Criteria

**AC-177**

- **Rujukan:** PB-11 · R06 · FEAT-04 US-04/41 · [AC-177](./prd.md)
- **Dengan kondisi:** anggota layak sudah menyetujui partisipasi dan usia/kebijakan tercatat
- **Ketika:** petugas kegiatan mendaftarkan profil tanpa akun
- **Maka (termasuk dampak data):** satu peserta individu dibuat dengan pelaku serta sumber/waktu persetujuan, tunduk kuota/tenggat dan pemeriksaan skill yang sama; tim tetap dibentuk sistem. Tanpa persetujuan ditolak, Admin tidak memberikan suara voting atas nama member.

<a id="ac-pb-12"></a>

### PB-12 — Member terhubung mengambil satu slot dan melanjutkan dari detail sesi

#### Acceptance Criteria

**AC-12**

- **Rujukan:** PB-12 · R06 · FEAT-04/20 US-04/20 · [AC-12](./prd.md)
- **Dengan kondisi:** pendaftaran individu terbuka dan kuota tersedia
- **Ketika:** anggota aktif dengan akun terhubung mengonfirmasi
- **Maka (termasuk dampak data):** satu pendaftaran terdaftar dibuat; permintaan ganda mengembalikan pendaftaran yang sama, bukan tambahan kuota.

**AC-14**

- **Rujukan:** PB-12 · R06 · FEAT-04/20 US-04/20 · [AC-14](./prd.md)
- **Dengan kondisi:** kuota penuh, periode tertutup, anggota sudah masuk roster kegiatan, atau roster tidak memenuhi syarat
- **Ketika:** pendaftaran/konfirmasi dicoba termasuk secara bersamaan
- **Maka (termasuk dampak data):** pelanggaran ditolak tanpa melebihi kuota atau menduplikasi peserta.

**AC-50**

- **Rujukan:** PB-12 · R06 · FEAT-04/20 US-04/20 · [AC-50](./prd.md)
- **Dengan kondisi:** anggota aktif dengan akun terhubung memenuhi syarat pada sesi individu terbuka
- **Ketika:** Gabung Main dipilih
- **Maka (termasuk dampak data):** RSVP dan status dikonfirmasi dalam satu aksi tanpa formulir panjang tambahan; pengunjung masuk dan menyelesaikan klaim bila perlu lalu kembali ke sesi yang sama tanpa RSVP otomatis; kuota/duplikasi tetap diperiksa.

<a id="ac-pb-13"></a>

### PB-13 — Batalkan RSVP sebelum kunci dan arahkan pengunduran setelah kunci ke pengelola

#### Acceptance Criteria

**AC-15**

- **Rujukan:** PB-13 · R06 · FEAT-04/05 US-04/05 · [AC-15](./prd.md)
- **Dengan kondisi:** roster belum terkunci
- **Ketika:** anggota membatalkan dengan konfirmasi
- **Maka (termasuk dampak data):** Jika roster belum terkunci, status menjadi dibatalkan dan kuota dilepas. Jika roster sudah terkunci, pengunduran diarahkan ke pengelola dan hasil lama tidak berubah.

<a id="ac-pb-14"></a>

### PB-14 — Siapkan data skill dan validasi kapasitas serta ukuran keseimbangan

#### Acceptance Criteria

**AC-79**

- **Rujukan:** PB-14 · R07 · FEAT-16 US-16 · [AC-79](./prd.md)
- **Dengan kondisi:** penilai diberi kewenangan
- **Ketika:** nilai skill pada skala yang disepakati disimpan
- **Maka (termasuk dampak data):** pemain, penilai, nilai dan waktu/versi tercatat; pihak tanpa kewenangan tidak dapat mengubah atau membaca nilai privat.

**AC-80**

- **Rujukan:** PB-14 · R07 · FEAT-16 US-16 · [AC-80](./prd.md)
- **Dengan kondisi:** skill peserta belum lengkap
- **Ketika:** pembagian diminta
- **Maka (termasuk dampak data):** pembagian ditahan dengan daftar data kurang; tidak mengisi nilai rekaan atau beralih ke acak murni.

#### Perlu konfirmasi

- Sumber/skala skill serta ukuran dan toleransi keseimbangan (US-16)?

<a id="ac-pb-15"></a>

### PB-15 — Pratinjau, acak ulang dan kunci tim seimbang tanpa pemindahan manual atau fallback acak murni

#### Acceptance Criteria

**AC-42 — Dasar dan keterbatasan pembagian terlihat**

- **Rujukan:** PB-15 · FEAT-16 US-16 · [AC-42 dan keputusan v2.9](./prd.md)
- **Dengan kondisi:** Data skill dan definisi keseimbangan telah divalidasi.
- **Ketika:** Pengelola meninjau hasil pembagian.
- **Maka (termasuk dampak data):** Dasar pembagian dan keterbatasannya terlihat. Koreksi mengikuti alur acak ulang atau koreksi roster yang berwenang, bukan penempatan pemain manual.

**AC-13**

- **Rujukan:** PB-15 · R07 · FEAT-05/16 US-05/16 · [AC-13](./prd.md)
- **Dengan kondisi:** anggota sudah RSVP dan daftar ditutup
- **Ketika:** pembagian dimulai
- **Maka (termasuk dampak data):** hanya peserta sah masuk kumpulan pengacakan berbasis skill; tidak ada undangan atau pengajuan roster oleh Admin.

**AC-16**

- **Rujukan:** PB-15 · R07 · FEAT-05/16 US-05/16 · [AC-16](./prd.md)
- **Dengan kondisi:** peserta individu sah dan seluruh skill serta kapasitas valid
- **Ketika:** pembagian diminta
- **Maka (termasuk dampak data):** setiap ID member muncul tepat sekali, selisih jumlah pemain maksimal satu dan ukuran keseimbangan skill diperiksa; kekurangan data menahan pembagian tanpa fallback acak murni.

**AC-17**

- **Rujukan:** PB-15 · R07 · FEAT-05/16 US-05/16 · [AC-17](./prd.md)
- **Dengan kondisi:** pratinjau belum terkunci
- **Ketika:** pengelola mengacak ulang
- **Maka (termasuk dampak data):** kapasitas/keunikan/keseimbangan diperiksa; Batal mempertahankan versi tersimpan dan pemindahan pemain manual ditolak.

**AC-18**

- **Rujukan:** PB-15 · R07 · FEAT-05/16 US-05/16 · [AC-18](./prd.md)
- **Dengan kondisi:** roster memenuhi batas
- **Ketika:** pengelola menguncinya
- **Maka (termasuk dampak data):** anggota tidak dapat mengubah roster; koreksi oleh pengelola memerlukan alasan dan pemeriksaan dampak pada jadwal/partisipasi.

**AC-81**

- **Rujukan:** PB-15 · R07 · FEAT-05/16 US-05/16 · [AC-81](./prd.md)
- **Dengan kondisi:** semua skill valid
- **Ketika:** sistem mengacak susunan
- **Maka (termasuk dampak data):** kapasitas, keunikan peserta dan metrik keseimbangan diperiksa; acak ulang tetap memakai batas yang sama dan tidak tersedia pemindahan pemain manual.

**AC-124**

- **Rujukan:** PB-15 · R07 · FEAT-05/16 US-05/16 · [AC-124](./prd.md)
- **Dengan kondisi:** tim dibentuk
- **Ketika:** versi aturan dipasangkan
- **Maka (termasuk dampak data):** baseline, posisi, bobot, katalog/tumpukan dan sumber point memakai versi event; perubahan aturan berikutnya tidak mengubah histori diam-diam dan tidak menutup aturan penalti yang belum ditetapkan.

#### Perlu konfirmasi

- Toleransi keseimbangan yang berlaku sebelum kunci (US-16)?

<a id="ac-pb-16"></a>

### PB-16 — Susun, terbitkan dan revisi jadwal laga dengan zona waktu, konflik dan dampak terlihat

#### Acceptance Criteria

**AC-19**

- **Rujukan:** PB-16 · R08 · FEAT-06 US-06 · [AC-19](./prd.md)
- **Dengan kondisi:** liga satu putaran dengan n tim terkunci
- **Ketika:** jadwal dibuat
- **Maka (termasuk dampak data):** terdapat n(n−1)/2 pasangan unik; tim ganjil mendapat jeda tanpa pertandingan palsu. Laga rutin dapat disusun sebagai persahabatan tanpa klasemen.

**AC-20**

- **Rujukan:** PB-16 · R08 · FEAT-06 US-06 · [AC-20](./prd.md)
- **Dengan kondisi:** slot, durasi, lapangan, jeda dan istirahat minimum ditentukan
- **Ketika:** jadwal dibuat/diubah
- **Maka (termasuk dampak data):** benturan tim/lapangan dan pelanggaran slot ditolak; bila tidak layak, kendala ditampilkan dan jadwal sebelumnya tidak ditimpa.

**AC-21**

- **Rujukan:** PB-16 · R08 · FEAT-06 US-06 · [AC-21](./prd.md)
- **Dengan kondisi:** pratinjau valid
- **Ketika:** dipublikasikan
- **Maka (termasuk dampak data):** peserta melihat versi terbaru dan waktunya; pertandingan yang sudah final tidak dapat dijadwal ulang dengan menghapus hasilnya.

**AC-91**

- **Rujukan:** PB-16 · R08 · FEAT-06 US-06 · [AC-91](./prd.md)
- **Dengan kondisi:** preset empat tim dipilih
- **Ketika:** jadwal dibuat
- **Maka (termasuk dampak data):** enam pasangan unik dan tiga laga per tim tersedia tanpa melanggar benturan/istirahat; preset tidak menghapus konfigurasi kegiatan lain.

<a id="ac-pb-17"></a>

### PB-17 — Bagikan tautan resmi melalui WhatsApp tanpa membuka data terbatas

#### Acceptance Criteria

**AC-37**

- **Rujukan:** PB-17 · R09 · FEAT-12 US-12 · [AC-37](./prd.md)
- **Dengan kondisi:** kegiatan telah dipublikasikan
- **Ketika:** Bagikan dipilih
- **Maka (termasuk dampak data):** pesan berisi nama dan tautan kegiatan dapat dibuka di WhatsApp untuk dikirim pengguna; bukti bayar, telepon dan email tidak ikut.

**AC-38**

- **Rujukan:** PB-17 · R09 · FEAT-12 US-12 · [AC-38](./prd.md)
- **Dengan kondisi:** WhatsApp tidak dapat dibuka atau penerima belum masuk
- **Ketika:** berbagi/tautan digunakan
- **Maka (termasuk dampak data):** tersedia salin tautan atau alur masuk kembali ke tujuan; sistem tidak mengklaim pesan terkirim/dibaca dan tidak melewati izin kegiatan.

<a id="ac-pb-18"></a>

### PB-18 — Kirim pengingat jadwal otomatis via WhatsApp sesuai versi jadwal dan preferensi tanpa duplikasi

#### Acceptance Criteria

**AC-82**

- **Rujukan:** PB-18 · R09 · FEAT-15 US-15 · [AC-82](./prd.md)
- **Dengan kondisi:** peserta terkonfirmasi memiliki nomor dan persetujuan yang berlaku
- **Ketika:** waktu pengingat sebelum sesi tiba
- **Maka (termasuk dampak data):** satu pengingat berisi sesi, waktu/zona, lokasi dan tautan diproses; RSVP bukan persetujuan kanal secara otomatis.

**AC-83**

- **Rujukan:** PB-18 · R09 · FEAT-15 US-15 · [AC-83](./prd.md)
- **Dengan kondisi:** sesi batal, peserta mundur, preferensi dimatikan atau jadwal direvisi
- **Ketika:** pengingat belum dikirim dievaluasi
- **Maka (termasuk dampak data):** pekerjaan lama dibatalkan/diperbarui; tidak mengirim jadwal usang.

**AC-84**

- **Rujukan:** PB-18 · R09 · FEAT-15 US-15 · [AC-84](./prd.md)
- **Dengan kondisi:** pengiriman gagal atau hasil belum diketahui
- **Ketika:** petugas meninjau status
- **Maka (termasuk dampak data):** alasan/status tersedia, retry hanya dilakukan sesuai batas dan setelah memeriksa kiriman yang mungkin berhasil; kegagalan tidak membatalkan RSVP.

**AC-85**

- **Rujukan:** PB-18 · R09 · FEAT-15 US-15 · [AC-85](./prd.md)
- **Dengan kondisi:** layanan pulih atau status pengiriman diterima berulang
- **Ketika:** pekerjaan dilanjutkan
- **Maka (termasuk dampak data):** tidak membuat pengingat tambahan untuk konteks yang sama; status diproses tanpa mundur dari bukti yang lebih baru.

**AC-86**

- **Rujukan:** PB-18 · R09 · FEAT-15 US-15 · [AC-86](./prd.md)
- **Dengan kondisi:** anggota menolak atau mencabut persetujuan pengingat
- **Ketika:** preferensi disimpan
- **Maka (termasuk dampak data):** pengingat berikutnya dihentikan dan jadwal tetap dapat dilihat di situs; publik tidak dapat membaca nomor peserta.

#### Perlu konfirmasi

- Penyedia, waktu kirim dan persetujuan WhatsApp (US-15)?

<a id="ac-pb-19"></a>

### PB-19 — Catat unggahan bukti, verifikasi atau tolak dengan alasan dan jejak keputusan

#### Acceptance Criteria

**AC-34**

- **Rujukan:** PB-19 · R10/R11 · FEAT-11/23 US-11/23 · [AC-34](./prd.md)
- **Dengan kondisi:** pengirim berhak dan berkas memenuhi batas
- **Ketika:** bukti diunggah
- **Maka (termasuk dampak data):** status menjadi menunggu verifikasi dan hanya pengirim serta pengelola berwenang yang dapat mengakses bukti.

**AC-35**

- **Rujukan:** PB-19 · R10/R11 · FEAT-11/23 US-11/23 · [AC-35](./prd.md)
- **Dengan kondisi:** bukti menunggu verifikasi
- **Ketika:** pengelola menerima/menolak
- **Maka (termasuk dampak data):** keputusan, pelaku dan waktu tercatat; penolakan wajib beralasan dan pengirim dapat mengirim bukti pengganti dengan riwayat terjaga.

<a id="ac-pb-20"></a>

### PB-20 — Terbitkan tagihan individu hanya untuk sesi berbayar; tampilkan instruksi, tenggat dan konsekuensi; tangani pembatalan/refund manual

#### Acceptance Criteria

**AC-33**

- **Rujukan:** PB-20 · R10 · FEAT-11 US-11/41 · [AC-33](./prd.md)
- **Dengan kondisi:** kegiatan berbayar
- **Ketika:** pemilik membuka tagihan individunya
- **Maka (termasuk dampak data):** nominal, tujuan transfer, tenggat dan dampak belum bayar terlihat; kegiatan gratis tidak meminta bukti.

**AC-PB-20-01 — Sesi gratis tidak memiliki tagihan kegiatan**

- **Rujukan:** PB-20 · FEAT-11 · [PRD AC-33 dan keputusan v2.9](./prd.md)
- **Dengan kondisi:** Sesi dikonfigurasi gratis dan peserta sah terdaftar.
- **Ketika:** Peserta membuka status biaya sesi.
- **Maka (termasuk dampak data):** Tidak ada tagihan kegiatan atau permintaan bukti transfer untuk sesi tersebut; iuran bulanan bukan bagian dari tagihan sesi.

**AC-36**

- **Rujukan:** PB-20 · R10 · FEAT-11 US-11/41 · [AC-36](./prd.md)
- **Dengan kondisi:** tagihan belum terverifikasi
- **Ketika:** tenggat terlewati
- **Maka (termasuk dampak data):** konsekuensi yang sudah ditetapkan ditampilkan; perubahan peserta tidak terjadi diam-diam. Pembatalan/refund diproses manual dan tidak otomatis memindahkan uang.

#### Perlu konfirmasi

- Tenggat dan konsekuensi bayar yang berlaku (AC-36)?

<a id="ac-pb-21"></a>

### PB-21 — Kelola iuran bulanan manual, status pribadi dan buku kas sesuai izin

#### Acceptance Criteria

**AC-62**

- **Rujukan:** PB-21 · R11 · FEAT-23 US-23/41 · [AC-62](./prd.md)
- **Dengan kondisi:** petugas kas berwenang memilih anggota, periode, nominal dan tenggat
- **Ketika:** tagihan bulanan diterbitkan manual
- **Maka (termasuk dampak data):** satu tagihan aktif per anggota/periode tercatat; penerbitan ulang tidak menggandakan kewajiban dan tagihan kegiatan tetap terpisah.

**AC-63**

- **Rujukan:** PB-21 · R11 · FEAT-23 US-23/41 · [AC-63](./prd.md)
- **Dengan kondisi:** anggota membuka Kas & Iuran
- **Ketika:** data dimuat
- **Maka (termasuk dampak data):** ia melihat ringkasan saldo, pemasukan/pengeluaran dan kewajiban/status miliknya; bukti serta status individu lain tidak terbuka.

**AC-64**

- **Rujukan:** PB-21 · R11 · FEAT-23 US-23/41 · [AC-64](./prd.md)
- **Dengan kondisi:** bukti iuran diverifikasi
- **Ketika:** pembayaran dinyatakan lunas
- **Maka (termasuk dampak data):** satu pemasukan ditautkan ke pembayaran; keputusan ulang tidak menambah saldo kedua kali. Unggah bukti saja tetap menunggu verifikasi.

**AC-65**

- **Rujukan:** PB-21 · R11 · FEAT-23 US-23/41 · [AC-65](./prd.md)
- **Dengan kondisi:** petugas kas mencatat saldo awal atau biaya sewa lapangan dengan tanggal, nominal, kategori dan keterangan
- **Ketika:** disimpan
- **Maka (termasuk dampak data):** saldo = saldo awal + pemasukan sah − pengeluaran sah; draft tidak ikut saldo dan transaksi terkait kegiatan tidak dicatat ganda.

**AC-66**

- **Rujukan:** PB-21 · R11 · FEAT-23 US-23/41 · [AC-66](./prd.md)
- **Dengan kondisi:** transaksi/tagihan sudah tercatat
- **Ketika:** koreksi atau pembatalan beralasan dilakukan oleh petugas berhak
- **Maka (termasuk dampak data):** versi/penyesuaian berjejak mengoreksi saldo tanpa menghapus jejak lama; pihak tanpa delegasi ditolak.

**AC-67**

- **Rujukan:** PB-21 · R11 · FEAT-23 US-23/41 · [AC-67](./prd.md)
- **Dengan kondisi:** alur selesai bermain dan melihat skor/foto
- **Ketika:** Bayar iuran dipilih
- **Maka (termasuk dampak data):** kewajiban yang sama dapat dibuka dan dibayar manual; belum ada foto/hasil atau tidak ada tagihan tidak menghalangi navigasi dan tidak membuat tagihan baru.

<a id="ac-pb-22"></a>

### PB-22 — Catat hadir/tidak hadir dan partisipasi laga secara terpisah, lalu finalkan

#### Acceptance Criteria

**AC-28**

- **Rujukan:** PB-22 · R12 · FEAT-09 US-09/41 · [AC-28](./prd.md)
- **Dengan kondisi:** pengelola membuka daftar peserta kegiatan
- **Ketika:** hadir/tidak hadir disimpan
- **Maka (termasuk dampak data):** pencatat dan waktu tercatat; peserta yang belum dicatat tetap “belum dicatat”, bukan otomatis tidak hadir.

**AC-29**

- **Rujukan:** PB-22 · R12 · FEAT-09 US-09/41 · [AC-29](./prd.md)
- **Dengan kondisi:** pencatat mengisi partisipasi laga
- **Ketika:** pemain roster dipilih sebagai tampil
- **Maka (termasuk dampak data):** penampilan terkait laga tersebut; presensi kegiatan tidak otomatis membuat semua anggota tampil di setiap laga. Pemain tidak hadir memerlukan koreksi presensi sebelum dicatat tampil.

**AC-30**

- **Rujukan:** PB-22 · R12 · FEAT-09 US-09/41 · [AC-30](./prd.md)
- **Dengan kondisi:** kegiatan/hasil telah selesai
- **Ketika:** koreksi presensi/partisipasi dilakukan oleh pengelola dengan alasan
- **Maka (termasuk dampak data):** statistik diperbarui tanpa menduplikasi penampilan.

**AC-176**

- **Rujukan:** PB-22 · R12 · FEAT-09 US-09/41 · [AC-176](./prd.md)
- **Dengan kondisi:** profil member belum terhubung
- **Ketika:** petugas yang sesuai mencatat presensi, tagihan, pembayaran atau hasil
- **Maka (termasuk dampak data):** sumber tetap memakai ID member dan aturan validasi/izin biasa; klaim berikutnya tidak menghitung ulang sebagai kontribusi baru. Poin mengikuti kelayakan keanggotaan saat event dan program aktif, bukan kepemilikan akun saat kredit.

<a id="ac-pb-23"></a>

### PB-23 — Verifikasi penalti per kategori dan tangani keberatan/koreksi

#### Acceptance Criteria

**AC-115**

- **Rujukan:** PB-23 · R12 · FEAT-09 US-32 · [AC-115](./prd.md)
- **Dengan kondisi:** kartu kuning lalu merah tercatat sah pada laga
- **Ketika:** potongan diproses
- **Maka (termasuk dampak data):** Discipline −13 dan Teamwork −3; dua kuning lalu merah menjadi −16/−3 kecuali aturan komunitas berversi menetapkan pengecualian, tanpa menggandakan kartu sama.

**AC-116**

- **Rujukan:** PB-23 · R12 · FEAT-09 US-32 · [AC-116](./prd.md)
- **Dengan kondisi:** outlist
- **Ketika:** waktunya dibandingkan pembagian tim dan alasan diperiksa
- **Maka (termasuk dampak data):** sebelum pembagian bebas penalti; sesudah pengacakan tanpa alasan mendesak memberi Discipline −12/Commitment −8 dan tidak otomatis ditambah absen.

**AC-117**

- **Rujukan:** PB-23 · R12 · FEAT-09 US-32 · [AC-117](./prd.md)
- **Dengan kondisi:** waktu hadir dan alasan telah diverifikasi
- **Ketika:** keterlambatan diklasifikasikan
- **Maka (termasuk dampak data):** hanya satu tingkat berlaku: 1–10 menit Discipline −2; 11–20 menit Discipline −4 dan Commitment −2; >20 menit Discipline −6 dan Commitment −3. Tepat waktu bebas dan ketiga tingkat tidak dijumlah.

**AC-118**

- **Rujukan:** PB-23 · R12 · FEAT-09 US-32 · [AC-118](./prd.md)
- **Dengan kondisi:** tidak hadir tanpa alasan mendesak telah diverifikasi admin
- **Ketika:** penalti disahkan
- **Maka (termasuk dampak data):** Discipline dikurangi 15, Commitment 12 dan Teamwork 5 sekali pada event terkait; bukan Commitment 17, dan tidak ditambah tiga penalti tidak mengikuti laga untuk kejadian yang sama.

**AC-119**

- **Rujukan:** PB-23 · R12 · FEAT-09 US-32 · [AC-119](./prd.md)
- **Dengan kondisi:** pemain diwajibkan mengikuti laga namun menolak tanpa alasan disetujui
- **Ketika:** admin memverifikasi kejadian
- **Maka (termasuk dampak data):** Commitment −4 per laga sah; dicadangkan, cedera disetujui, larangan akibat merah atau laga batal tidak otomatis menjadi pelanggaran ini.

**AC-120**

- **Rujukan:** PB-23 · R12 · FEAT-09 US-32 · [AC-120](./prd.md)
- **Dengan kondisi:** satu kejadian menyebabkan outlist/absen/terlambat/laga terlewat
- **Ketika:** penalti direkonsiliasi
- **Maka (termasuk dampak data):** fakta yang sama tidak dipotong dua kali; tidak hadir seluruh event tidak ditambah tiga penalti tidak mengikuti laga.

**AC-121**

- **Rujukan:** PB-23 · R12 · FEAT-09 US-32 · [AC-121](./prd.md)
- **Dengan kondisi:** insiden kehadiran dicatat
- **Ketika:** admin meninjau status, waktu, tanggung jawab dan alasan
- **Maka (termasuk dampak data):** hanya keputusan disahkan mengubah poin final; alasan diterima membebaskan sesuai aturan, status belum diverifikasi terlihat sementara.

**AC-122**

- **Rujukan:** PB-23 · R12 · FEAT-09 US-32 · [AC-122](./prd.md)
- **Dengan kondisi:** pemain mengajukan koreksi penalti miliknya
- **Ketika:** alasan/bukti dikirim
- **Maka (termasuk dampak data):** pengajuan dapat ditinjau petugas berhak dengan keputusan beralasan; pengajuan tidak otomatis menghapus potongan dan data sensitif tidak dibuka ke pemain lain.

**AC-123**

- **Rujukan:** PB-23 · R12 · FEAT-09 US-32 · [AC-123](./prd.md)
- **Dengan kondisi:** koreksi diterima/ditolak atau retry terjadi
- **Ketika:** hasil dikonfirmasi
- **Maka (termasuk dampak data):** sumber aktif, riwayat sebelum/sesudah, kategori/overall/streak terkait konsisten; tidak ada permohonan atau pengurangan ganda.

<a id="ac-pb-24"></a>

### PB-24 — Tugaskan pencatat laga, simpan waktu selesai aktual dan kirim skor

#### Acceptance Criteria

**AC-PB-24-01 — Penugasan pencatat per laga**

- **Rujukan:** PB-24 · FEAT-02/07 · [PRD §2 dan AC-05–06](./prd.md)
- **Dengan kondisi:** Superadmin memilih pencatat aktif dan laga yang valid.
- **Ketika:** Penugasan pencatat disimpan.
- **Maka (termasuk dampak data):** Penugasan dan audit tercatat; hak kirim hasil berlaku pada laga yang ditugaskan. Penugasan pencatat saja tidak memberi hak finalisasi.

**AC-22**

- **Rujukan:** PB-24 · R13 · FEAT-02/07 US-02/07 · [AC-22](./prd.md)
- **Dengan kondisi:** petugas ditugaskan pada laga
- **Ketika:** skor bilangan bulat nonnegatif dan waktu selesai aktual yang valid dikirim
- **Maka (termasuk dampak data):** hasil berstatus diajukan; klasemen belum berubah. Rincian Gol/Assist boleh belum lengkap dan ditandai demikian.

<a id="ac-pb-25"></a>

### PB-25 — Finalkan skor dengan kewenangan terpisah dan koreksi berversi

#### Acceptance Criteria

**AC-23**

- **Rujukan:** PB-25 · R13 · FEAT-07 US-07/33 · [AC-23](./prd.md)
- **Dengan kondisi:** hasil diajukan
- **Ketika:** pengelola memfinalkan setelah pemeriksaan
- **Maka (termasuk dampak data):** hasil final memperbarui klasemen/statistik satu kali. Pencatat tanpa peran pengelola tidak dapat memfinalkan.

**AC-24**

- **Rujukan:** PB-25 · R13 · FEAT-07 US-07/33 · [AC-24](./prd.md)
- **Dengan kondisi:** hasil final
- **Ketika:** pengelola mengonfirmasi koreksi beserta alasan
- **Maka (termasuk dampak data):** versi baru menjadi resmi, dampak dihitung ulang dan versi lama tetap dapat ditelusuri.

**AC-25**

- **Rujukan:** PB-25 · R13 · FEAT-07 US-07/33 · [AC-25](./prd.md)
- **Dengan kondisi:** data sudah berubah oleh petugas lain atau hasil penyimpanan belum diketahui karena koneksi
- **Ketika:** pengguna mencoba menyimpan ulang
- **Maka (termasuk dampak data):** sistem memeriksa status terbaru dan mencegah penimpaan diam-diam maupun hasil ganda.

<a id="ac-pb-26"></a>

### PB-26 — Tampilkan klasemen liga dari hasil final dan perbarui setelah koreksi

#### Acceptance Criteria

**AC-26**

- **Rujukan:** PB-26 · R14 · FEAT-08 US-08 · [AC-26](./prd.md)
- **Dengan kondisi:** hasil final liga tersedia
- **Ketika:** klasemen dibuka atau hasil dikoreksi
- **Maka (termasuk dampak data):** main/menang/seri/kalah/gol/selisih/poin konsisten dengan hasil final dan aturan kegiatan; hasil diajukan, ditunda dan dibatalkan tidak dihitung sebagai 0–0.

**AC-27**

- **Rujukan:** PB-26 · R14 · FEAT-08 US-08 · [AC-27](./prd.md)
- **Dengan kondisi:** poin, selisih dan gol memasukkan sama
- **Ketika:** peringkat ditampilkan
- **Maka (termasuk dampak data):** tim mendapat peringkat bersama; aturan penentuan juara yang ditetapkan sebelum liga ditampilkan, tanpa tiebreak ad hoc.

#### Perlu konfirmasi

- Aturan penentuan juara ketika peringkat bersama (AC-27)?

<a id="ac-pb-27"></a>

### PB-27 — Tampilkan statistik dasar dan top skor dari gol sah, dengan filter periode, label kelengkapan dan pembatasan akses

#### Acceptance Criteria

**AC-31**

- **Rujukan:** PB-27 · R15 · FEAT-10 US-10 · [AC-31](./prd.md)
- **Dengan kondisi:** data sah tersedia dan filter periode/kegiatan dipilih
- **Ketika:** statistik ditampilkan
- **Maka (termasuk dampak data):** kehadiran dihitung per kegiatan, penampilan per laga final serta Gol/Assist dari rincian terkonfirmasi pada hasil final; gol bunuh diri tidak dikreditkan pada pemain lawan.

**AC-32**

- **Rujukan:** PB-27 · R15 · FEAT-10 US-10 · [AC-32](./prd.md)
- **Dengan kondisi:** rincian Gol/Assist belum lengkap atau belum ada laga final
- **Ketika:** statistik dibuka
- **Maka (termasuk dampak data):** kelengkapan/keadaan kosong ditampilkan dan tidak mengarang angka pemain; koreksi hasil tercermin pada ringkasan.

**AC-89**

- **Rujukan:** PB-27 · R15 · FEAT-10 US-10 · [AC-89](./prd.md)
- **Dengan kondisi:** daftar top skor dibuka
- **Ketika:** periode dipilih
- **Maka (termasuk dampak data):** urutan memakai gol sah dari hasil final tanpa gol bunuh diri dan cakupan data/seri terlihat.

<a id="ac-pb-28"></a>

### PB-28 — Hitung sembilan kategori per event dan achievement individu/tim dengan asal nilai

#### Acceptance Criteria

**AC-78**

- **Rujukan:** PB-28 · R15 · FEAT-10/28 US-28/29/31 · [AC-78](./prd.md)
- **Dengan kondisi:** aturan penilaian kegiatan ditetapkan
- **Ketika:** pemain membaca sembilan kategori
- **Maka (termasuk dampak data):** poin mentah, nilai relatif event dan profil akumulasi diberi label berbeda, posisi penilaian/sumber terlihat, dan data yang belum lengkap tidak direkayasa; analitik yang memerlukan data tambahan tetap lanjutan.

**AC-92**

- **Rujukan:** PB-28 · R15 · FEAT-10/28 US-28/29/31 · [AC-92](./prd.md)
- **Dengan kondisi:** pembagian tim disimpan
- **Ketika:** penilaian event dibuka
- **Maka (termasuk dampak data):** satu baseline 50 pada sembilan kategori tersedia per pemain; pratinjau, simpan ulang dan pengacakan ulang pada event sama tidak menambah baseline atau menghapus perubahan.

**AC-93**

- **Rujukan:** PB-28 · R15 · FEAT-10/28 US-28/29/31 · [AC-93](./prd.md)
- **Dengan kondisi:** pemain tampil
- **Ketika:** petugas mencatat statistik individu
- **Maka (termasuk dampak data):** hanya Gol/Assist nonnegatif diperlukan; nol terkonfirmasi dibedakan dari belum diisi, kebobolan bersumber skor lawan, dan total kontribusi diperiksa terhadap skor/roster.

**AC-94**

- **Rujukan:** PB-28 · R15 · FEAT-10/28 US-28/29/31 · [AC-94](./prd.md)
- **Dengan kondisi:** First Blood/Match Winner/Comeback dievaluasi
- **Ketika:** urutan kejadian tidak tersedia
- **Maka (termasuk dampak data):** status belum diketahui terlihat dan bonus tidak dibuat dari total Gol/Assist; konfirmasi khusus dapat ditinjau tanpa meminta seluruh menit gol.

**AC-95**

- **Rujukan:** PB-28 · R15 · FEAT-10/28 US-28/29/31 · [AC-95](./prd.md)
- **Dengan kondisi:** ada partisipasi sah
- **Ketika:** pembanding event ditetapkan
- **Maka (termasuk dampak data):** hanya pemain terkonfirmasi tampil masuk maksimum lintas empat tim; pemain tidak tampil tetap memiliki riwayat penalti tetapi tidak memperoleh peringkat relatif.

**AC-96**

- **Rujukan:** PB-28 · R15 · FEAT-10/28 US-28/29/31 · [AC-96](./prd.md)
- **Dengan kondisi:** pembanding berpoin positif
- **Ketika:** kategori dibandingkan
- **Maka (termasuk dampak data):** poin tertinggi menjadi 100 dan seri tertinggi bersama; semua sama positif menjadi 100 relatif. Pembanding kosong atau seluruh poin nol mempunyai state penjelasan, tanpa pembagian nol.

**AC-97**

- **Rujukan:** PB-28 · R15 · FEAT-10/28 US-28/29/31 · [AC-97](./prd.md)
- **Dengan kondisi:** poin mentah melebihi 100
- **Ketika:** ditampilkan
- **Maka (termasuk dampak data):** poin tetap dapat dibedakan sebelum normalisasi; batas 0–100 hanya berlaku pada nilai relatif dan profil, bukan memotong poin mentah sebelum perbandingan.

**AC-98**

- **Rujukan:** PB-28 · R15 · FEAT-10/28 US-28/29/31 · [AC-98](./prd.md)
- **Dengan kondisi:** nilai event tersedia
- **Ketika:** overall/peringkat dibaca
- **Maka (termasuk dampak data):** posisi penilaian dan konteks relatif terlihat, pembulatan tampilan tidak menentukan seri, dan nilai 100 tidak dianggap bukti bebas pelanggaran atau performa absolut sempurna.

**AC-106**

- **Rujukan:** PB-28 · R15 · FEAT-10/28 US-28/29/31 · [AC-106](./prd.md)
- **Dengan kondisi:** katalog penilaian berlaku
- **Ketika:** penghargaan dievaluasi
- **Maka (termasuk dampak data):** 12 achievement individu, 7 tim dan 2 penyesuaian negatif tim mempunyai syarat/kategori/nominal yang terlihat; tidak ada bonus universal atau poin voting tersembunyi.

**AC-107**

- **Rujukan:** PB-28 · R15 · FEAT-10/28 US-28/29/31 · [AC-107](./prd.md)
- **Dengan kondisi:** pemain mencetak 1/2/≥3 gol dalam satu laga
- **Ketika:** bonus dievaluasi
- **Maka (termasuk dampak data):** Finishing mendapat +3/+6/+8 sebelum First Blood; Brace tidak ditumpuk dengan Hat-Trick dan bonus dasar tidak dikali jumlah gol.

**AC-108**

- **Rujukan:** PB-28 · R15 · FEAT-10/28 US-28/29/31 · [AC-108](./prd.md)
- **Dengan kondisi:** pemain mempunyai ≥2 assist atau Gol dan Assist pada laga sama
- **Ketika:** achievement dievaluasi
- **Maka (termasuk dampak data):** Assist Maker/Playmaker memberi Playmaking +7 dan Goal Contribution memberi Impact +3 bila sah, tanpa assist diri sendiri.

**AC-109**

- **Rujukan:** PB-28 · R15 · FEAT-10/28 US-28/29/31 · [AC-109](./prd.md)
- **Dengan kondisi:** Defender/Goalkeeper tampil
- **Ketika:** kebobolan dan bonus defensif diproses
- **Maka (termasuk dampak data):** Clean Sheet menggantikan Resilience pada nol kebobolan, bonus serta potongan kebobolan bersumber laga tampil saja; pemain tidak tampil tidak menerima poin defensif laga.

**AC-110**

- **Rujukan:** PB-28 · R15 · FEAT-10/28 US-28/29/31 · [AC-110](./prd.md)
- **Dengan kondisi:** pemain hadir dan bermain ketiga laga event
- **Ketika:** Perfect Attendance dievaluasi
- **Maka (termasuk dampak data):** Commitment bertambah 4 sekali; terlambat/kartu tidak menghapus fakta tampil tetapi penalti terkait tetap diproses terpisah.

**AC-111**

- **Rujukan:** PB-28 · R15 · FEAT-10/28 US-28/29/31 · [AC-111](./prd.md)
- **Dengan kondisi:** tiga/enam event komitmen berkontribusi berurutan
- **Ketika:** streak dievaluasi
- **Maka (termasuk dampak data):** satu/dua bonus Consistency +4 ditempatkan pada event penutup blok; data belum lengkap menahan penetapan dan koreksi lama memperbaiki streak berikutnya.

**AC-112**

- **Rujukan:** PB-28 · R15 · FEAT-10/28 US-28/29/31 · [AC-112](./prd.md)
- **Dengan kondisi:** event selesai dan klasemen sah
- **Ketika:** achievement tim diterapkan
- **Maka (termasuk dampak data):** Champion/Runner-Up, Unbeaten/Perfect Victory, Best Defense/Attack mengikuti aturan sekali per event, posisi/partisipasi dan seri; Comeback tetap per laga.

**AC-113**

- **Rujukan:** PB-28 · R15 · FEAT-10/28 US-28/29/31 · [AC-113](./prd.md)
- **Dengan kondisi:** tim terakhir dan tanpa kemenangan
- **Ketika:** penyesuaian tim diterapkan
- **Maka (termasuk dampak data):** hanya Teamwork pemain yang benar-benar berpartisipasi dipotong 6+3 sekali; peserta batal sebelum pembagian tidak dihukum dan potongan tidak masuk lagi sebagai pelanggaran individu.

**AC-114**

- **Rujukan:** PB-28 · R15 · FEAT-10/28 US-28/29/31 · [AC-114](./prd.md)
- **Dengan kondisi:** sumber badge diubah atau diproses ulang
- **Ketika:** hasil terbaru diterbitkan
- **Maka (termasuk dampak data):** award lama diganti/dibatalkan dengan jejak; retry tidak memberi poin kedua dan voting laga/bulanan tetap badge tanpa bonus katalog ini.

#### Perlu konfirmasi

- Parameter pembanding, bobot dan baseline yang belum disahkan untuk event nyata (§13)?

<a id="ac-pb-29"></a>

### PB-29 — Finalkan dan koreksi penilaian berversi, lalu perbarui akumulasi profil tanpa menyamakan skor final dengan poin final

#### Acceptance Criteria

**AC-99**

- **Rujukan:** PB-29 · R15 · FEAT-07/10/28 US-30/33 PRD §14 · [AC-99](./prd.md)
- **Dengan kondisi:** belum ada riwayat final
- **Ketika:** profil dibuka
- **Maka (termasuk dampak data):** baseline profil 50 satu kali berlabel awal dan tidak mengarang penampilan; event berikutnya mulai mentah 50 tanpa mereset profil.

**AC-100**

- **Rujukan:** PB-29 · R15 · FEAT-07/10/28 US-30/33 PRD §14 · [AC-100](./prd.md)
- **Dengan kondisi:** perubahan Finishing +10, +3 dan 0 dari tiga event final
- **Ketika:** profil diperbarui
- **Maka (termasuk dampak data):** Finishing menjadi 63; tidak dirata-ratakan atau ditambah baseline/nilai relatif tiap event.

**AC-101**

- **Rujukan:** PB-29 · R15 · FEAT-07/10/28 US-30/33 PRD §14 · [AC-101](./prd.md)
- **Dengan kondisi:** saldo 50 lalu event +70 dan event berikutnya −3
- **Ketika:** akumulasi diproses
- **Maka (termasuk dampak data):** profil menjadi 100 lalu 97; saldo 50 lalu −70 dan +3 menjadi 0 lalu 3, dengan perubahan nominal/efektif tersimpan untuk penjelasan.

**AC-102**

- **Rujukan:** PB-29 · R15 · FEAT-07/10/28 US-30/33 PRD §14 · [AC-102](./prd.md)
- **Dengan kondisi:** event lama dikoreksi
- **Ketika:** perubahan disahkan
- **Maka (termasuk dampak data):** seluruh event sesudahnya diproses ulang menurut urutan bermain dan aturan historis; saldo terkini tidak sekadar ditambah selisih yang mengabaikan batas historis.

**AC-103**

- **Rujukan:** PB-29 · R15 · FEAT-07/10/28 US-30/33 PRD §14 · [AC-103](./prd.md)
- **Dengan kondisi:** koreksi pemain A mengubah maksimum event
- **Ketika:** nilai relatif pemain B berubah tetapi sumber B sama
- **Maka (termasuk dampak data):** profil B tetap sama.

**AC-104**

- **Rujukan:** PB-29 · R15 · FEAT-07/10/28 US-30/33 PRD §14 · [AC-104](./prd.md)
- **Dengan kondisi:** posisi atau bobot berbeda antar-event
- **Ketika:** overall profil dihitung
- **Maka (termasuk dampak data):** perubahan efektif kategori memakai posisi/versi event sumber; overall bukan rerata relatif dan bonus yang tertahan batas kategori tidak menaikkannya.

**AC-105**

- **Rujukan:** PB-29 · R15 · FEAT-07/10/28 US-30/33 PRD §14 · [AC-105](./prd.md)
- **Dengan kondisi:** profil atau rincian poin diminta
- **Ketika:** hak baca diperiksa
- **Maka (termasuk dampak data):** pemain membaca miliknya dan petugas cakupan berhak saja; data pribadi/alasan sensitif tidak tampil di direktori publik.

**AC-125**

- **Rujukan:** PB-29 · R15 · FEAT-07/10/28 US-30/33 PRD §14 · [AC-125](./prd.md)
- **Dengan kondisi:** skor final namun rincian belum lengkap
- **Ketika:** penilaian dibuka
- **Maka (termasuk dampak data):** status skor, kelengkapan statistik, metadata, insiden, koreksi dan poin dibedakan; skor final bukan otomatis semua poin final.

**AC-126**

- **Rujukan:** PB-29 · R15 · FEAT-07/10/28 US-30/33 PRD §14 · [AC-126](./prd.md)
- **Dengan kondisi:** sumber wajib diperiksa dan event lengkap
- **Ketika:** pengelola memfinalkan poin
- **Maka (termasuk dampak data):** poin mentah, pembanding/maksimum, nilai relatif dan perubahan profil diterbitkan pada satu versi konsisten; retry versi sama tidak menambah poin.

**AC-127**

- **Rujukan:** PB-29 · R15 · FEAT-07/10/28 US-30/33 PRD §14 · [AC-127](./prd.md)
- **Dengan kondisi:** dua pengelola mengubah sumber bersamaan atau simpan tidak diketahui
- **Ketika:** simpan dicoba
- **Maka (termasuk dampak data):** versi terbaru/status diperiksa sebelum retry dan hasil lama tidak menimpa diam-diam.

**AC-128**

- **Rujukan:** PB-29 · R15 · FEAT-07/10/28 US-30/33 PRD §14 · [AC-128](./prd.md)
- **Dengan kondisi:** metadata kejadian opsional tidak dapat dibuktikan
- **Ketika:** admin menutup dengan alasan “Tidak dapat diverifikasi”
- **Maka (termasuk dampak data):** badge terkait tidak diberikan dan kekurangan bukti tetap terlihat; data wajib Gol/Assist/partisipasi/kehadiran tidak boleh ditutup dengan pengecualian tersebut.

**AC-129**

- **Rujukan:** PB-29 · R15 · FEAT-07/10/28 US-30/33 PRD §14 · [AC-129](./prd.md)
- **Dengan kondisi:** pengacakan ulang, pembatalan atau penarikan roster resmi
- **Ketika:** dampak dinilai
- **Maka (termasuk dampak data):** tidak membuat baseline/posting ganda, tidak menghapus penalti sah tanpa audit dan tidak memberi bonus pertandingan administratif; sumber yang dibatalkan ditarik secara konsisten.

**AC-130**

- **Rujukan:** PB-29 · R15 · FEAT-07/10/28 US-30/33 PRD §14 · [AC-130](./prd.md)
- **Dengan kondisi:** contoh sintetis enam laga dan 16 pemain pada Details
- **Ketika:** dihitung dengan baseline dokumentasi
- **Maka (termasuk dampak data):** jadwal/klasemen, sembilan maksimum, nilai event serta profil cocok dengan contoh; hasil simulasi bukan klaim validasi keadilan lapangan.

<a id="ac-pb-30"></a>

### PB-30 — Buka voting MVP laga dan Pemain Bulanan, batasi kelayakan dan suara ganda

#### Acceptance Criteria

**AC-51**

- **Rujukan:** PB-30 · R16 · FEAT-21 US-21 · [AC-51](./prd.md)
- **Dengan kondisi:** petugas berhak menetapkan pemilihan
- **Ketika:** kandidat, pemilih, waktu buka/tutup, zona dan aturan seri valid
- **Maka (termasuk dampak data):** pemilihan per laga atau per bulan dibuka dengan konteks dan aturan yang terlihat; keduanya tidak mencampur suara.

**AC-52**

- **Rujukan:** PB-30 · R16 · FEAT-21 US-21 · [AC-52](./prd.md)
- **Dengan kondisi:** pemilih dan kandidat memenuhi aturan pada periode terbuka
- **Ketika:** pilihan dikonfirmasi
- **Maka (termasuk dampak data):** tepat satu suara aktif tercatat per ID member per pemilihan melalui akun terhubung; pergantian akun tidak memberi suara tambahan; klik ganda atau permintaan bersamaan tidak menambah suara.

**AC-53**

- **Rujukan:** PB-30 · R16 · FEAT-21 US-21 · [AC-53](./prd.md)
- **Dengan kondisi:** pemilih tidak berhak, kandidat tidak sah, memilih diri dilarang, atau tenggat lewat
- **Ketika:** suara dikirim
- **Maka (termasuk dampak data):** ditolak dengan alasan dan hasil tidak berubah.

<a id="ac-pb-31"></a>

### PB-31 — Terbitkan album/highlight berizin dan cabut akses ke media saat publikasi ditarik

#### Acceptance Criteria

**AC-57**

- **Rujukan:** PB-31 · R17 · FEAT-22 US-22 · [AC-57](./prd.md)
- **Dengan kondisi:** petugas mengelola pertandingan tugasnya
- **Ketika:** foto valid atau tautan highlight disimpan
- **Maka (termasuk dampak data):** album draft terkait pertandingan tersedia untuk ditinjau, belum publik.

**AC-58**

- **Rujukan:** PB-31 · R17 · FEAT-22 US-22 · [AC-58](./prd.md)
- **Dengan kondisi:** izin tayang dan cakupan audiens ditetapkan
- **Ketika:** album/media diterbitkan
- **Maka (termasuk dampak data):** hanya audiens yang diizinkan dapat melihat foto/video; pencabutan publikasi menghentikan akses berikutnya.

**AC-59**

- **Rujukan:** PB-31 · R17 · FEAT-22 US-22 · [AC-59](./prd.md)
- **Dengan kondisi:** anggota melihat hasil
- **Ketika:** Lihat foto dipilih
- **Maka (termasuk dampak data):** album pertandingan yang sesuai dibuka; jika belum ada foto, state kosong dan akses Kas & Iuran tetap tersedia.

**AC-60**

- **Rujukan:** PB-31 · R17 · FEAT-22 US-22 · [AC-60](./prd.md)
- **Dengan kondisi:** berkas tidak sah, gagal unggah, atau video tidak dapat diputar
- **Ketika:** media digunakan
- **Maka (termasuk dampak data):** status per item dan aksi pemulihan terlihat tanpa publikasi parsial yang disangka lengkap; tautan video dapat dibuka sebagai alternatif.

**AC-61**

- **Rujukan:** PB-31 · R17 · FEAT-22 US-22 · [AC-61](./prd.md)
- **Dengan kondisi:** petugas menarik media dengan alasan
- **Ketika:** dikonfirmasi
- **Maka (termasuk dampak data):** media tidak lagi muncul pada halaman/tautan terbatas yang dilayani sistem dan riwayat disimpan; sistem tidak menjanjikan menarik salinan yang telah diunduh orang lain.

<a id="ac-pb-32"></a>

### PB-32 — Pratinjau dan terbitkan profil komunitas, kontak dan sponsor berizin dengan audit

#### Acceptance Criteria

**AC-68**

- **Rujukan:** PB-32 · R18 · FEAT-19/24 US-24/43 · [AC-68](./prd.md)
- **Dengan kondisi:** kontak diterbitkan
- **Ketika:** halaman dibuka
- **Maka (termasuk dampak data):** WhatsApp admin publik dan media sosial yang diaktifkan terlihat; kontak pribadi anggota tidak ikut.

**AC-69**

- **Rujukan:** PB-32 · R18 · FEAT-19/24 US-24/43 · [AC-69](./prd.md)
- **Dengan kondisi:** petugas publikasi berwenang menyimpan logo sponsor asli dan tautan yang valid
- **Ketika:** dipublikasikan
- **Maka (termasuk dampak data):** logo/urutan sesuai konfigurasi; tanpa sponsor tampil state kosong tanpa logo rekaan.

**AC-70**

- **Rujukan:** PB-32 · R18 · FEAT-19/24 US-24/43 · [AC-70](./prd.md)
- **Dengan kondisi:** tautan kontak/sponsor tidak lengkap atau tidak valid
- **Ketika:** disimpan/dibuka
- **Maka (termasuk dampak data):** alasan terlihat dan tidak mengarahkan ke tujuan yang tidak disetujui; draft atau kontak dinonaktifkan tidak tampil publik.

**AC-187**

- **Rujukan:** PB-32 · R18 · FEAT-19/24 US-24/43 · [AC-187](./prd.md)
- **Dengan kondisi:** sponsor aktif diterbitkan
- **Ketika:** sponsorship ditampilkan
- **Maka (termasuk dampak data):** nama/logo berizin mengikuti urutan publikasi, tautan hanya tersedia jika valid; sponsor kosong/nonaktif tidak diisi logo rekaan dan aksi Hubungi Admin mengikuti kontak resmi yang tersedia.

**AC-191**

- **Rujukan:** PB-32 · R18 · FEAT-19/24 US-24/43 · [AC-191](./prd.md)
- **Dengan kondisi:** petugas memiliki delegasi komunitas
- **Ketika:** profil/sponsor direvisi dan diterbitkan dengan pratinjau
- **Maka (termasuk dampak data):** landing page memakai versi terbit dan menyimpan audit; draft tidak mengubah tampilan publik, pembatalan tidak menyimpan dan konflik versi meminta muat ulang.

**AC-192**

- **Rujukan:** PB-32 · R18 · FEAT-19/24 US-24/43 · [AC-192](./prd.md)
- **Dengan kondisi:** petugas tanpa delegasi atau upaya mengedit angka/top 3 langsung
- **Ketika:** tindakan dicoba
- **Maka (termasuk dampak data):** ditolak tanpa perubahan; koreksi statistik, media dan peringkat hanya melalui sumber berwenang masing-masing, timeout diperiksa statusnya sebelum pengulangan publikasi.

<a id="ac-pb-33"></a>

### PB-33 — Tampilkan direktori berizin, agregat member/event dan tautan cepat

#### Acceptance Criteria

**AC-46**

- **Rujukan:** PB-33 · R05 · FEAT-01/19 US-19/37 · [AC-46](./prd.md)
- **Dengan kondisi:** data sah tersedia
- **Ketika:** statistik Beranda dimuat
- **Maka (termasuk dampak data):** Total pemain menghitung ID member unik berkeanggotaan Aktif tanpa mensyaratkan akun, Event selesai menghitung kegiatan publik Selesai, dan Event aktif menghitung kegiatan publik Terbit atau Berjalan; tampilkan cakupan/waktu pembaruan, jangan menghitung laga sebagai event atau data gagal sebagai nol.

**AC-88**

- **Rujukan:** PB-33 · R05 · FEAT-01/19 US-19/37 · [AC-88](./prd.md)
- **Dengan kondisi:** profil belum lengkap atau foto tidak diizinkan
- **Ketika:** direktori dibuka
- **Maka (termasuk dampak data):** hanya informasi yang boleh dilihat dan placeholder berlabel tampil; email/nomor WhatsApp pribadi tidak ikut.

**AC-188**

- **Rujukan:** PB-33 · R05 · FEAT-01/19 US-19/37 · [AC-188](./prd.md)
- **Dengan kondisi:** landing page terbuka
- **Ketika:** navigasi cepat dipilih
- **Maka (termasuk dampak data):** Daftar pemain membuka direktori pemain, Daftar event membuka daftar kegiatan dan Papan peringkat membuka peringkat pemain dengan konteks tahun/basis yang sama; tidak menjalankan RSVP, membuka klasemen tim, atau meminta login untuk konten yang sudah publik.

<a id="ac-pb-34"></a>

### PB-34 — Tampilkan galeri dan top 3 dari sumber resmi, dengan status kosong atau gagal per blok

#### Acceptance Criteria

**AC-47**

- **Rujukan:** PB-34 · R05 · FEAT-19 US-19/43 · [AC-47](./prd.md)
- **Dengan kondisi:** foto aksi asli belum tersedia atau belum diizinkan
- **Ketika:** hero dibuka
- **Maka (termasuk dampak data):** area foto berlabel belum tersedia tanpa mengaku menampilkan dokumentasi anggota; tidak ada sesi membuka state kosong yang jelas.

**AC-184**

- **Rujukan:** PB-34 · R05 · FEAT-19 US-19/43 · [AC-184](./prd.md)
- **Dengan kondisi:** basis tahunan dan publikasi sudah disahkan
- **Ketika:** top 3 dimuat
- **Maka (termasuk dampak data):** nama tampilan/avatar berizin, peringkat, poin, tahun, basis, status serta waktu pembaruan sama dengan papan peringkat pada cakupan/versi yang sama; Admin tidak memilih nama atau mengisi poin manual.

**AC-185**

- **Rujukan:** PB-34 · R05 · FEAT-19 US-19/43 · [AC-185](./prd.md)
- **Dengan kondisi:** peserta layak kurang dari tiga, seri, atau publikasi belum tersedia
- **Ketika:** preview dibuat
- **Maka (termasuk dampak data):** tidak mengisi slot dengan pemain fiktif, seri tetap diberi peringkat sama, dan aturan pemotongan preview tidak mengubah hasil; aturan belum aktif, kosong dan gagal muat memiliki pesan berbeda.

**AC-186**

- **Rujukan:** PB-34 · R05 · FEAT-19 US-19/43 · [AC-186](./prd.md)
- **Dengan kondisi:** album/media publik tersedia
- **Ketika:** galeri landing page dibuka
- **Maka (termasuk dampak data):** hanya thumbnail berizin dengan judul/teks alternatif dan tautan album tampil; penarikan publikasi mencegah akses berikutnya termasuk berkas, dan ketiadaan foto tidak diganti foto anggota sintetis.

**AC-189**

- **Rujukan:** PB-34 · R05 · FEAT-19 US-19/43 · [AC-189](./prd.md)
- **Dengan kondisi:** salah satu blok gagal dimuat atau izin ditarik
- **Ketika:** halaman diperbarui
- **Maka (termasuk dampak data):** blok lain tetap dapat digunakan, blok gagal menawarkan Coba lagi tanpa nilai nol palsu, dan konten yang tidak lagi publik disembunyikan; akun belum terhubung tetap hanya memperoleh informasi publik.

<a id="ac-pb-35"></a>

### PB-35 — Sediakan Terang/Gelap/Sesuai perangkat tanpa login, default Gelap dan simpan preferensi browser

#### Acceptance Criteria

**AC-71**

- **Rujukan:** PB-35 · R19 · FEAT-25 US-25 · [AC-71](./prd.md)
- **Dengan kondisi:** belum memilih tema
- **Ketika:** situs dibuka
- **Maka (termasuk dampak data):** tema gelap hitam–gold menjadi awal; pilihan eksplisit Terang/Gelap/Sesuai perangkat tersimpan setelah muat ulang pada perangkat yang sama, dan pilihan Sesuai perangkat mengikuti preferensi perangkat.

**AC-193**

- **Rujukan:** PB-35 · R19 · FEAT-25 US-25 · [AC-193](./prd.md)
- **Dengan kondisi:** pembaca publik, akun belum terhubung, anggota atau petugas membuka layar aktif
- **Ketika:** mengakses Tema
- **Maka (termasuk dampak data):** tersedia pilihan berlabel Terang/Gelap/Sesuai perangkat tanpa kewajiban login; pilihan terpilih dapat dikenali tanpa warna saja.

**AC-194**

- **Rujukan:** PB-35 · R19 · FEAT-25 US-25 · [AC-194](./prd.md)
- **Dengan kondisi:** kunjungan baru, preferensi hilang/tidak dikenali, atau preferensi sah tersimpan
- **Ketika:** halaman pertama dimuat ulang
- **Maka (termasuk dampak data):** kondisi pertama memakai Gelap dan kondisi kedua memakai pilihan tersimpan tanpa kilatan tema yang berlawanan pada tampilan awal dalam lingkungan yang didukung.

**AC-195**

- **Rujukan:** PB-35 · R19 · FEAT-25 US-25 · [AC-195](./prd.md)
- **Dengan kondisi:** Sesuai perangkat dipilih
- **Ketika:** preferensi perangkat berubah selama halaman terbuka
- **Maka (termasuk dampak data):** tema aktif mengikuti tanpa reload dan pilihan tetap Sesuai perangkat; Terang/Gelap eksplisit tidak berubah; bila preferensi tidak dapat dideteksi gunakan Gelap.

**AC-197**

- **Rujukan:** PB-35 · R19 · FEAT-25 US-25 · [AC-197](./prd.md)
- **Dengan kondisi:** penyimpanan pilihan ditolak
- **Ketika:** memilih tema
- **Maka (termasuk dampak data):** tema tetap diterapkan selama sesi aplikasi aktif dan pesan “Tema diterapkan, tetapi tidak dapat disimpan di browser ini.” muncul nonblokir; reload tidak dijanjikan mempertahankannya dan aksi utama tetap tersedia.

**AC-198**

- **Rujukan:** PB-35 · R19 · FEAT-25 US-25 · [AC-198](./prd.md)
- **Dengan kondisi:** beberapa tab pada browser/situs yang sama
- **Ketika:** pilihan berhasil disimpan dari salah satu tab
- **Maka (termasuk dampak data):** tab lain mengikuti pilihan tersimpan terbaru tanpa pengulangan aksi bisnis; penghapusan pilihan kembali Gelap. Login/logout/pergantian peran mempertahankan preferensi browser tanpa mengubah hak akses atau menjanjikan sinkronisasi lintas perangkat.

<a id="ac-pb-36"></a>

### PB-36 — Ganti tema tanpa kehilangan fokus, form, unggahan atau mengulang aksi

#### Acceptance Criteria

**AC-196**

- **Rujukan:** PB-36 · R19 · FEAT-25 US-25 · [AC-196](./prd.md)
- **Dengan kondisi:** form terisi, filter/scroll aktif, modal terbuka atau unggahan berjalan
- **Ketika:** tema diganti
- **Maka (termasuk dampak data):** nilai, fokus, posisi, dialog dan proses dipertahankan tanpa submit ulang, kehilangan berkas atau perubahan status bisnis.

<a id="ac-pb-37"></a>

### PB-37 — Audit keterbacaan lintas tema seluruh layar aktif, keyboard dan viewport PRD

#### Acceptance Criteria

**AC-72**

- **Rujukan:** PB-37 · R19 · FEAT-25 US-25 NFR-03/04 · [AC-72](./prd.md)
- **Dengan kondisi:** kedua tema dan lebar 360/390/430 px atau desktop
- **Ketika:** anggota menjalankan RSVP, voting, unggah bukti atau pengelola membagi tim
- **Maka (termasuk dampak data):** kontrol/state terbaca dan dapat dipakai tanpa luapan horizontal halaman atau drag wajib.

**AC-73**

- **Rujukan:** PB-37 · R19 · FEAT-25 US-25 NFR-03/04 · [AC-73](./prd.md)
- **Dengan kondisi:** gaya terbaru diterapkan
- **Ketika:** layar ditinjau
- **Maka (termasuk dampak data):** hitam dan gold dominan sesuai logo, tema gelap default, tema terang netral dengan header hitam dan gold, judul tebal dan copy akrab/humoris konsisten; pesan pembayaran/error menyebut status dan tindakan jelas, foto contoh tidak diklaim asli.

**AC-190**

- **Rujukan:** PB-37 · R19 · FEAT-25 US-25 NFR-03/04 · [AC-190](./prd.md)
- **Dengan kondisi:** layar sempit atau pengguna memakai keyboard
- **Ketika:** menelusuri landing page
- **Maka (termasuk dampak data):** seluruh bagian dan navigasi dapat dicapai dengan urutan logis tanpa konten tertutup navigasi tetap; status/angka dapat dibaca tanpa bergantung warna, foto atau hover.

**AC-199**

- **Rujukan:** PB-37 · R19 · FEAT-25 US-25 NFR-03/04 · [AC-199](./prd.md)
- **Dengan kondisi:** salah satu tema aktif
- **Ketika:** memeriksa seluruh layar aktif, dialog, tabel, grafik, status dan kontrol
- **Maka (termasuk dampak data):** state default/hover/pressed/selected/disabled/loading/error/success/focus tetap dapat dibedakan, aset foto/logo/bukti tidak diubah warnanya, dan label/angka grafik tetap terbaca; target kontras teks normal ≥4,5:1, teks besar ≥3:1 serta indikator kontrol/fokus yang relevan ≥3:1 terhadap warna bersebelahan.

**AC-200**

- **Rujukan:** PB-37 · R19 · FEAT-25 US-25 NFR-03/04 · [AC-200](./prd.md)
- **Dengan kondisi:** navigasi keyboard/pembaca layar atau preferensi pengurangan gerakan
- **Ketika:** membuka pemilih tema, memilih opsi dan menutupnya
- **Maka (termasuk dampak data):** label serta pilihan terbaca, fokus terlihat/tidak terjebak, Escape pada popover mengembalikan fokus ke pemicu, dan pergantian tema tidak memaksakan animasi; lebar 360/390/430 px dan desktop tetap memenuhi NFR-03/04.

<a id="ac-pb-38"></a>

### PB-38 — Kredit dan koreksi poin loyalitas dari partisipasi terverifikasi tanpa menggandakan transaksi

#### Acceptance Criteria

**AC-135**

- **Rujukan:** PB-38 · R20 · FEAT-29 US-34/41 · [AC-135](./prd.md)
- **Dengan kondisi:** program berlaku pada event selesai dan anggota aktif saat event hadir serta bermain minimal satu laga terverifikasi
- **Ketika:** kelayakan diproses
- **Maka (termasuk dampak data):** nominal versi program event diberikan sekali tanpa syarat gol/assist/kemenangan atau dikali jumlah laga.

**AC-136**

- **Rujukan:** PB-38 · R20 · FEAT-29 US-34/41 · [AC-136](./prd.md)
- **Dengan kondisi:** hanya RSVP/bayar/roster, verifikasi belum lengkap, event batal/sebelum aktivasi atau peserta tamu
- **Ketika:** kelayakan diperiksa
- **Maka (termasuk dampak data):** tidak dikreditkan; kekurangan data berlabel menunggu, bukan otomatis tidak hadir.

**AC-137**

- **Rujukan:** PB-38 · R20 · FEAT-29 US-34/41 · [AC-137](./prd.md)
- **Dengan kondisi:** kredit telah diproses
- **Ketika:** verifikasi diulang atau aturan baru terbit
- **Maka (termasuk dampak data):** tidak terjadi kredit ganda/perubahan histori diam-diam; koreksi memakai versi historis dan jejak sumber.

**AC-139**

- **Rujukan:** PB-38 · R20 · FEAT-29 US-34/41 · [AC-139](./prd.md)
- **Dengan kondisi:** sumber kehadiran/partisipasi dikoreksi berwenang
- **Ketika:** disahkan
- **Maka (termasuk dampak data):** kredit disesuaikan sekali, klaim belum dipenuhi yang kekurangan saldo ditahan, dan saldo negatif setelah pemenuhan ditampilkan sebagai selisih poin tanpa tagihan uang; rumus statistik tidak berubah.

#### Perlu konfirmasi

- Nominal kredit, periode dan zona program (§15)?

<a id="ac-pb-39"></a>

### PB-39 — Kelola katalog dan ketersediaan reward berizin

#### Acceptance Criteria

**AC-140**

- **Rujukan:** PB-39 · R20 · FEAT-29 US-36 · [AC-140](./prd.md)
- **Dengan kondisi:** katalog dibuka
- **Ketika:** hadiah ditinjau
- **Maka (termasuk dampak data):** nama, deskripsi, harga poin positif, stok tersedia, periode/zona, syarat dan cara pemenuhan terlihat; hadiah belum terbit/kedaluwarsa tidak dapat diklaim.

**AC-148**

- **Rujukan:** PB-39 · R20 · FEAT-29 US-36 · [AC-148](./prd.md)
- **Dengan kondisi:** katalog dikelola
- **Ketika:** harga/stok/publikasi diubah
- **Maka (termasuk dampak data):** perubahan hanya berlaku bagi klaim baru; stok total tidak boleh di bawah yang telah dipenuhi dan direservasi; histori tetap ada.

#### Perlu konfirmasi

- Hadiah, harga dan anggaran yang disetujui (§15)?

<a id="ac-pb-40"></a>

### PB-40 — Ajukan penukaran, reservasi poin/stok secara atomik, batalkan klaim yang belum dipenuhi dan lihat status/riwayat

#### Acceptance Criteria

**AC-146**

- **Rujukan:** PB-40 · FEAT-29 US-35 · [AC-146](./prd.md)
- **Dengan kondisi:** Program dijeda atau akun tidak aktif.
- **Ketika:** Member mencoba membuat klaim baru.
- **Maka (termasuk dampak data):** Klaim baru ditolak; saldo dan riwayat tidak dihapus. Klaim lama tetap ditangani petugas sesuai ketentuan tersimpan.

**AC-141**

- **Rujukan:** PB-40 · R20 · FEAT-29 US-35/36 · [AC-141](./prd.md)
- **Dengan kondisi:** anggota/program aktif, hadiah valid, saldo dan stok cukup
- **Ketika:** klaim dikonfirmasi
- **Maka (termasuk dampak data):** satu klaim Menunggu dibuat dengan reservasi poin dan satu stok bersama serta snapshot harga/ketentuan.

**AC-142**

- **Rujukan:** PB-40 · R20 · FEAT-29 US-35/36 · [AC-142](./prd.md)
- **Dengan kondisi:** klaim bersamaan berebut saldo/stok terakhir
- **Ketika:** dikonfirmasi
- **Maka (termasuk dampak data):** hanya yang memenuhi kondisi terkini diterima; lainnya ditolak tanpa reservasi sebagian atau saldo tersedia negatif.

**AC-143**

- **Rujukan:** PB-40 · R20 · FEAT-29 US-35/36 · [AC-143](./prd.md)
- **Dengan kondisi:** respons klaim belum diketahui atau aksi diulang
- **Ketika:** status diperiksa/retry
- **Maka (termasuk dampak data):** klaim semula dipulihkan tanpa klaim/debit/reservasi kedua.

**AC-144**

- **Rujukan:** PB-40 · R20 · FEAT-29 US-35/36 · [AC-144](./prd.md)
- **Dengan kondisi:** klaim belum dipenuhi
- **Ketika:** pemilik membatalkan atau petugas menolak dengan alasan
- **Maka (termasuk dampak data):** status Dibatalkan/Ditolak dan reservasi poin/stok dilepas sekali; klaim Dipenuhi tidak dapat dibatalkan mandiri.

**AC-145**

- **Rujukan:** PB-40 · R20 · FEAT-29 US-35/36 · [AC-145](./prd.md)
- **Dengan kondisi:** riwayat klaim dibuka
- **Ketika:** status ditinjau
- **Maka (termasuk dampak data):** Menunggu/Ditahan/Dipenuhi/Ditolak/Dibatalkan dan alasan/catatan penyerahan yang diizinkan terlihat; perubahan katalog tidak mengganti ketentuan klaim lama.

#### Perlu konfirmasi

- Kebijakan penukaran yang disahkan (§15)?

<a id="ac-pb-41"></a>

### PB-41 — Hitung dan tinjau peringkat tahunan sesuai basis, periode dan seri

#### Acceptance Criteria

**AC-159**

- **Rujukan:** PB-41 · R21 · FEAT-30 US-38 · [AC-159](./prd.md)
- **Dengan kondisi:** basis loyalitas disahkan
- **Ketika:** periode tahun dipilih
- **Maka (termasuk dampak data):** total berasal dari kredit partisipasi sah pada periode itu dikurangi pembalikan sumber; saldo awal, reservasi dan penukaran reward tidak memengaruhi total tahunan.

**AC-160**

- **Rujukan:** PB-41 · R21 · FEAT-30 US-38 · [AC-160](./prd.md)
- **Dengan kondisi:** aturan belum disahkan atau sumber belum lengkap
- **Ketika:** peringkat dibuka
- **Maka (termasuk dampak data):** tampil Belum aktif atau Sementara dengan penjelasan; tidak ada pemenang final rekaan, dan data kosong dibedakan dari gagal muat.

**AC-161**

- **Rujukan:** PB-41 · R21 · FEAT-30 US-38 · [AC-161](./prd.md)
- **Dengan kondisi:** tahun berganti
- **Ketika:** membuka tahun baru
- **Maka (termasuk dampak data):** perolehan tahunan mulai dari sumber tahun baru; saldo loyalitas dan riwayat penghargaan tahun lalu tetap. Zona/periode terlihat dan batas waktu tidak mengikuti zona perangkat.

**AC-162**

- **Rujukan:** PB-41 · R21 · FEAT-30 US-38 · [AC-162](./prd.md)
- **Dengan kondisi:** hasil final sudah dipublikasikan
- **Ketika:** profil penerima dibuka sesuai izin
- **Maka (termasuk dampak data):** nama status, tahun dan tautan hasil tampil; rating privat tidak ikut dibuka dan badge tidak dapat diedit Member.

#### Perlu konfirmasi

- Basis, zona, kelayakan dan aturan seri tahunan (§16)?

<a id="ac-pb-42"></a>

### PB-42 — Finalkan, revisi dan publikasikan penghargaan dari versi sah

#### Acceptance Criteria

**AC-163**

- **Rujukan:** PB-42 · R21 · FEAT-30 US-39 · [AC-163](./prd.md)
- **Dengan kondisi:** aturan periode lengkap, periode ditutup dan sumber terverifikasi
- **Ketika:** petugas komunitas berwenang memfinalisasi
- **Maka (termasuk dampak data):** sistem memilih poin tertinggi sesuai aturan seri tersimpan; Admin tidak memilih penerima manual. Tanpa peserta layak tidak ada penerima.

**AC-164**

- **Rujukan:** PB-42 · R21 · FEAT-30 US-39 · [AC-164](./prd.md)
- **Dengan kondisi:** finalisasi diulang atau dikirim bersamaan
- **Ketika:** diproses
- **Maka (termasuk dampak data):** hanya satu versi aktif penghargaan per periode dan penerima; sumber yang berubah membatalkan pratinjau lama dan meminta hitung ulang.

**AC-165**

- **Rujukan:** PB-42 · R21 · FEAT-30 US-39 · [AC-165](./prd.md)
- **Dengan kondisi:** koreksi sumber disahkan setelah publikasi
- **Ketika:** dihitung ulang
- **Maka (termasuk dampak data):** revisi dengan alasan, versi dan penerima sebelum/sesudah disimpan; publikasi ulang mengganti badge aktif tanpa menghapus histori.

**AC-166**

- **Rujukan:** PB-42 · R21 · FEAT-30 US-39 · [AC-166](./prd.md)
- **Dengan kondisi:** poin seri
- **Ketika:** hasil diproses
- **Maka (termasuk dampak data):** aturan yang ditetapkan sebelum periode berlaku; baseline usulan juara bersama, tanpa pemecah seri ad hoc atau pemilihan manual.

#### Perlu konfirmasi

- Nama resmi, hadiah tambahan dan izin publikasi (§16)?

<a id="ac-pb-43"></a>

### PB-43 — Catat indikator pilot: pelaku RSVP, menit kerja aktif dan simulasi manual, waktu skor, presensi dan keputusan bayar

#### Acceptance Criteria

**AC-PB-43-01**

- **Rujukan:** PB-43 · R22 · PRD §3/10 KPI-01–05 · [KPI-01](./prd.md)
- **Dengan kondisi:** ID peserta dan pelaku konfirmasi tersedia
- **Ketika:** RSVP mandiri dihitung
- **Maka (termasuk dampak data):** pembilang berisi peserta unik yang mengonfirmasi sendiri; penyebut termasuk peserta dibantu.

**AC-PB-43-02**

- **Rujukan:** PB-43 · R22 · PRD §3/10 KPI-01–05 · [KPI-02](./prd.md)
- **Dengan kondisi:** waktu kerja pengelola dan simulasi setara tercatat
- **Ketika:** pengukuran direkap
- **Maka (termasuk dampak data):** menit kerja aktif dari penutupan peserta hingga publikasi pertama tidak memasukkan jeda dan dibandingkan dengan simulasi manual.

**AC-PB-43-03**

- **Rujukan:** PB-43 · R22 · PRD §3/10 KPI-01–05 · [KPI-03](./prd.md)
- **Dengan kondisi:** waktu selesai aktual tersedia
- **Ketika:** ketepatan finalisasi dihitung
- **Maka (termasuk dampak data):** seluruh laga selesai aktual termasuk yang belum final masuk penyebut; hanya hasil final ≤15 menit masuk pembilang.

**AC-PB-43-04**

- **Rujukan:** PB-43 · R22 · PRD §3/10 KPI-01–05 · [KPI-04](./prd.md)
- **Dengan kondisi:** presensi ditutup
- **Ketika:** kelengkapan dihitung
- **Maka (termasuk dampak data):** peserta berstatus hadir/tidak hadir eksplisit menjadi pembilang dan seluruh peserta terdaftar saat penutupan menjadi penyebut.

**AC-PB-43-05**

- **Rujukan:** PB-43 · R22 · PRD §3/10 KPI-01–05 · [KPI-05](./prd.md)
- **Dengan kondisi:** keputusan pembayaran sesi dan iuran tersedia
- **Ketika:** kelengkapan dihitung
- **Maka (termasuk dampak data):** keputusan dengan verifikator, waktu, serta alasan jika ditolak masuk pembilang; seluruh keputusan menjadi penyebut. Untuk setiap KPI berbentuk rasio, penyebut nol dilaporkan tidak berlaku.

#### Perlu konfirmasi

- Kapan baseline diukur dan target pilot mana yang disahkan (§3/10)?

<a id="ac-pb-44"></a>

### PB-44 — Terapkan batas akses/privasi, audit, pemulihan status simpan dan zona kegiatan pada alur terkait

#### Acceptance Criteria

**AC-PB-44-01**

- **Rujukan:** PB-44 · R23 · NFR-01/02/07/08/09 PRD §12/17 · [NFR-01](./prd.md)
- **Dengan kondisi:** akun di luar cakupan atau hak baru dicabut
- **Ketika:** permintaan terbatas berikutnya dibuat
- **Maka (termasuk dampak data):** akses ditolak tanpa membuka atau mengubah data terlindungi.

**AC-PB-44-02**

- **Rujukan:** PB-44 · R23 · NFR-01/02/07/08/09 PRD §12/17 · [NFR-02](./prd.md)
- **Dengan kondisi:** kontak, penilaian usia, bukti bayar atau rahasia diproses
- **Ketika:** tampilan dan log diperiksa
- **Maka (termasuk dampak data):** data privat hanya terlihat pihak berhak dan sandi, kode, token serta isi bukti tidak masuk log operasional.

**AC-PB-44-03**

- **Rujukan:** PB-44 · R23 · NFR-01/02/07/08/09 PRD §12/17 · [NFR-07](./prd.md)
- **Dengan kondisi:** peran, roster terkunci, jadwal terbit, hasil/presensi final atau keputusan bayar berubah
- **Ketika:** audit diperiksa
- **Maka (termasuk dampak data):** riwayat hanya terbuka kepada petugas berhak dan mencatat pelaku, waktu, alasan koreksi serta nilai sebelum/sesudah yang relevan.

**AC-PB-44-04**

- **Rujukan:** PB-44 · R23 · NFR-01/02/07/08/09 PRD §12/17 · [NFR-08](./prd.md)
- **Dengan kondisi:** respons simpan tidak diketahui
- **Ketika:** status dilihat
- **Maka (termasuk dampak data):** tampil Status penyimpanan belum diketahui dengan opsi cek status sebelum kirim ulang; aksi yang ternyata berhasil tidak berefek ganda.

**AC-PB-44-05**

- **Rujukan:** PB-44 · R23 · NFR-01/02/07/08/09 PRD §12/17 · [NFR-09](./prd.md)
- **Dengan kondisi:** zona perangkat berbeda dari zona kegiatan
- **Ketika:** tanggal dan waktu sesi dilihat
- **Maka (termasuk dampak data):** zona kegiatan terlihat dan jadwal tidak bergeser tanpa label.

#### Perlu konfirmasi

- Apakah default Asia/Jakarta disahkan (NFR-09)?

<a id="ac-pb-45"></a>

### PB-45 — Uji beban baca/daftar/hasil dan pastikan tidak ada kuota atau hasil ganda

#### Acceptance Criteria

**AC-PB-45-01**

- **Rujukan:** PB-45 · R23 · NFR-05 · [NFR-05](./prd.md)
- **Dengan kondisi:** skenario beban baca, daftar dan input hasil berjalan
- **Ketika:** hasil direkonsiliasi
- **Maka (termasuk dampak data):** tidak ada kuota atau hasil ganda dan p95 baca/simpan dicatat terpisah tanpa penyedia eksternal atau unggah.

#### Perlu konfirmasi

- Apakah usulan 500 akun, 50 pengguna bersamaan, 15 menit dan p95 baca ≤2 dtk/simpan ≤3 dtk disahkan (NFR-05)?

<a id="ac-pb-46"></a>

### PB-46 — Uji pemulihan backup dan tetapkan pemilik retensi, dukungan dan insiden

#### Acceptance Criteria

**AC-PB-46-01**

- **Rujukan:** PB-46 · R23 · NFR-06/10 · [NFR-06](./prd.md)
- **Dengan kondisi:** cadangan tersedia sebelum pilot produksi
- **Ketika:** latihan pemulihan dilakukan
- **Maka (termasuk dampak data):** data hasil pemulihan, durasi dan kehilangan aktual dicatat.

**AC-PB-46-02**

- **Rujukan:** PB-46 · R23 · NFR-06/10 · [NFR-10](./prd.md)
- **Dengan kondisi:** persiapan peluncuran
- **Ketika:** kesiapan operasi diperiksa
- **Maka (termasuk dampak data):** penanggung jawab retensi, penghapusan, laporan usia/privasi, dukungan dan insiden ditetapkan serta jalur permintaan tersedia melalui kontak pengelola.

#### Perlu konfirmasi

- Hosting, pemilik, retensi, frekuensi backup dan target kehilangan/pemulihan mana yang disahkan (NFR-06/10)?

<a id="ac-pb-47"></a>

### PB-47 — Aktifkan atau jeda program loyalitas berversi dengan nominal, zona, periode dan kebijakan lengkap

#### Acceptance Criteria

**AC-PB-47-01 — Perubahan status program oleh petugas berwenang**

- **Rujukan:** PB-47 · FEAT-29 US-36 · [PRD §15, AC-146–147](./prd.md)
- **Dengan kondisi:** Petugas memiliki delegasi reward eksplisit atau merupakan Superadmin; konfigurasi versi program lengkap dan disahkan.
- **Ketika:** Petugas mengaktifkan versi program atau menjeda program yang aktif.
- **Maka (termasuk dampak data):** Status versi program yang berlaku berubah menjadi aktif atau dijeda sesuai tindakan, tanpa menghapus saldo atau histori. Dampak jeda terhadap klaim baru diverifikasi di PB-40.

**AC-147**

- **Rujukan:** PB-47 · R20 · FEAT-29 US-36 · [AC-147](./prd.md)
- **Dengan kondisi:** program belum lengkap
- **Ketika:** aktivasi dicoba
- **Maka (termasuk dampak data):** nominal, waktu/zona dan kebijakan wajib harus lengkap; hanya superadmin/petugas delegasi reward eksplisit boleh mengelola, bukan otomatis semua pengelola event.

#### Perlu konfirmasi

- Nominal, zona, periode dan kebijakan versi pertama (§15)?

<a id="ac-pb-48"></a>

### PB-48 — Tinjau, tahan atau tolak klaim reward; penuhi dan rekonsiliasi penyerahan dengan jejak serta debit/stok tepat sekali

#### Acceptance Criteria

**AC-149**

- **Rujukan:** PB-48 · R20 · FEAT-29 US-34/36 · [AC-149](./prd.md)
- **Dengan kondisi:** klaim Menunggu dengan saldo/sumber sah
- **Ketika:** penyerahan dikonfirmasi dengan catatan/bukti dan waktu
- **Maka (termasuk dampak data):** Dipenuhi, poin didebit dan stok dikonsumsi sekali meskipun aksi diulang/bersamaan.

**AC-150**

- **Rujukan:** PB-48 · R20 · FEAT-29 US-34/36 · [AC-150](./prd.md)
- **Dengan kondisi:** klaim Ditahan
- **Ketika:** ditinjau
- **Maka (termasuk dampak data):** petugas hanya dapat melanjutkan ke Menunggu jika saldo/sumber cukup atau menolak dengan alasan; klaim Ditahan tidak dapat dipenuhi.

**AC-151**

- **Rujukan:** PB-48 · R20 · FEAT-29 US-34/36 · [AC-151](./prd.md)
- **Dengan kondisi:** akses tidak sah, versi usang atau simpan belum diketahui
- **Ketika:** perubahan dicoba
- **Maka (termasuk dampak data):** ditolak atau status diperiksa dahulu tanpa menimpa versi terbaru atau efek ganda.

**AC-152**

- **Rujukan:** PB-48 · R20 · FEAT-29 US-34/36 · [AC-152](./prd.md)
- **Dengan kondisi:** reward gratis main/merchandise
- **Ketika:** dipenuhi
- **Maka (termasuk dampak data):** manfaat/penyerahan dicatat; tidak otomatis melunasi tagihan, mencatat kas atau mengaktifkan toko. Koreksi biaya dilakukan petugas kas dengan rujukan klaim.

**AC-153**

- **Rujukan:** PB-48 · R20 · FEAT-29 US-34/36 · [AC-153](./prd.md)
- **Dengan kondisi:** klaim Dipenuhi perlu dikoreksi
- **Ketika:** petugas merekonsiliasi dengan alasan/bukti
- **Maka (termasuk dampak data):** histori asli tetap ada, poin dikembalikan sekali setelah manfaat dibatalkan/dikembalikan dan stok hanya dipulihkan bila dapat digunakan kembali; retry tidak menggandakan pengembalian.

<a id="ac-pb-49"></a>

### PB-49 — Edit foto, nama panggilan, bio dan preferensi milik sendiri; petugas berwenang memelihara field resmi dengan audit

#### Acceptance Criteria

**AC-87**

- **Rujukan:** PB-49 · R01/R03 · FEAT-01/02 US-01/37 · [AC-87](./prd.md)
- **Dengan kondisi:** pemilik dengan akun Aktif terhubung mengisi foto, nama panggilan, bio dan preferensi yang diizinkan
- **Ketika:** disimpan
- **Maka (termasuk dampak data):** hanya field tersebut diperbarui; posisi resmi dan nomor roster hanya dapat diubah Admin/pengelola berwenang, dengan nomor diperiksa dalam tim terkait dan histori event final tetap.

**AC-154**

- **Rujukan:** PB-49 · R01/R03 · FEAT-01/02 US-01/37 · [AC-154](./prd.md)
- **Dengan kondisi:** Member masuk dengan klaim disetujui dan profil terhubung
- **Ketika:** mengubah foto, nama panggilan, bio atau preferensi miliknya
- **Maka (termasuk dampak data):** hanya field dalam daftar izin diperbarui; edit milik anggota lain atau field resmi ditolak di API tanpa perubahan parsial.

**AC-155**

- **Rujukan:** PB-49 · R01/R03 · FEAT-01/02 US-01/37 · [AC-155](./prd.md)
- **Dengan kondisi:** Admin/pengelola memiliki penugasan yang sesuai
- **Ketika:** memelihara profil klub atau data resmi pemain
- **Maka (termasuk dampak data):** cakupan diperiksa dan perubahan diaudit; pengelola event tanpa delegasi komunitas tidak dapat mengedit profil klub atau peran anggota.

**AC-157**

- **Rujukan:** PB-49 · R01/R03 · FEAT-01/02 US-01/37 · [AC-157](./prd.md)
- **Dengan kondisi:** pengguna termasuk Admin mengirim nilai rating, overall, achievement atau poin secara langsung
- **Ketika:** request diproses
- **Maka (termasuk dampak data):** ditolak; koreksi hanya melalui fakta sumber, verifikasi dan hitung ulang sistem berversi.

<a id="ac-pb-50"></a>

### PB-50 — Baca saldo dan riwayat loyalitas privat: tersedia, direservasi, kredit, debit serta pembalikan beserta sumber

#### Acceptance Criteria

**AC-134**

- **Rujukan:** PB-50 · R20 · FEAT-29 US-34 · [AC-134](./prd.md)
- **Dengan kondisi:** belum ada kredit
- **Ketika:** saldo dibuka
- **Maka (termasuk dampak data):** loyalitas mulai 0 dan terpisah dari sembilan kategori, overall, skill, voting dan klasemen; tidak ada konversi antar-sistem.

**AC-138**

- **Rujukan:** PB-50 · R20 · FEAT-29 US-34 · [AC-138](./prd.md)
- **Dengan kondisi:** pemilik membuka riwayat
- **Ketika:** saldo dibaca
- **Maka (termasuk dampak data):** total, direservasi, tersedia, kredit/debit/pembalikan, sumber event/klaim, waktu dan alasan terlihat; anggota lain/publik/tamu ditolak.

<a id="ac-pb-51"></a>

### PB-51 — Tampilkan radar sembilan kategori dan daftar angka yang sinkron pada konteks Event/Profil, dengan overall terpisah dan data hilang bukan nol

#### Acceptance Criteria

**AC-131**

- **Rujukan:** PB-51 · R15 · FEAT-10/28 US-29/30 PRD §14 · [AC-131](./prd.md)
- **Dengan kondisi:** pemain membuka statistik
- **Ketika:** Event atau Profil ditampilkan
- **Maka (termasuk dampak data):** spider chart/radar adalah satu-satunya jenis grafik dengan sembilan kategori berlabel dan overall terpisah; tidak ada pemilih jenis grafik. Tabel/daftar angka tetap tersedia.

**AC-132**

- **Rujukan:** PB-51 · R15 · FEAT-10/28 US-29/30 PRD §14 · [AC-132](./prd.md)
- **Dengan kondisi:** pemain melihat statistik Event/Profil
- **Ketika:** pemain beralih tab atau memilih event
- **Maka (termasuk dampak data):** spider chart dan daftar angka menampilkan seri konteks aktif yang sama dengan label sumber/periode jelas. Pilihan event dipertahankan saat kembali dari Profil; filter rincian tidak mengubah akumulasi karier, izin baca atau poin. Profil tidak dinormalisasi ulang sebagai nilai relatif event.

**AC-133**

- **Rujukan:** PB-51 · R15 · FEAT-10/28 US-29/30 PRD §14 · [AC-133](./prd.md)
- **Dengan kondisi:** grafik dapat dibaca
- **Ketika:** nilai ditinjau
- **Maka (termasuk dampak data):** urutan sembilan kategori dan skala 0–100 tetap sama pada kedua jenis grafik, data numerik tersedia dengan keyboard/pembaca layar, data hilang tidak diisi 0 dan tidak bergantung warna/hover; poin mentah >100 hanya dibaca pada rincian sumber.

<a id="ac-pb-52"></a>

### PB-52 — Terbitkan hasil voting berizin dan tautkan apresiasi dari direktori/profil dengan konteks periode atau laga

#### Acceptance Criteria

**AC-54**

- **Rujukan:** PB-52 · R16/R05 · FEAT-10/21 US-10/21 · [AC-54](./prd.md)
- **Dengan kondisi:** pemilihan ditutup
- **Ketika:** hasil diterbitkan
- **Maka (termasuk dampak data):** hitungan suara sah dan pemenang mengikuti aturan; seri dan tanpa suara diberi status eksplisit, bukan pemenang rekaan.

**AC-55**

- **Rujukan:** PB-52 · R16/R05 · FEAT-10/21 US-10/21 · [AC-55](./prd.md)
- **Dengan kondisi:** hasil bulanan dibuka
- **Ketika:** periode dipilih
- **Maka (termasuk dampak data):** nama periode, hasil dan riwayat revisi terlihat; pemenang tidak otomatis dihitung dari gol atau akumulasi MVP pertandingan.

**AC-56**

- **Rujukan:** PB-52 · R16/R05 · FEAT-10/21 US-10/21 · [AC-56](./prd.md)
- **Dengan kondisi:** pemilihan dikoreksi/dibatalkan petugas berhak
- **Ketika:** alasan dan dampak dikonfirmasi
- **Maka (termasuk dampak data):** perubahan tercatat dan pemilih melihat status terbaru; pilihan pribadi tidak dibuka ke anggota lain.

**AC-90**

- **Rujukan:** PB-52 · R16/R05 · FEAT-10/21 US-10/21 · [AC-90](./prd.md)
- **Dengan kondisi:** apresiasi pemain ditampilkan pada direktori/profil
- **Ketika:** periode atau laga dipilih
- **Maka (termasuk dampak data):** hasil voting yang sudah diterbitkan ditautkan dengan konteksnya; belum ada pemenang tidak ditampilkan sebagai nol prestasi yang pasti.
