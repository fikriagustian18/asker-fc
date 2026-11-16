# Product Requirements Document — Asker FC

- Versi: 2.12 · Tanggal: 17 November 2026
- Status: selesai — revisi tema v2.12; enam dokumen diselaraskan dan empat PNG Light Mode diperiksa. Batas raster dan keputusan produksi lama dicatat; bukan implementasi atau uji aplikasi.
- Upstream: [Product Planning v2.12](./01-product-planning.md), [Implementation Plan v2.20](./00-implementation-plan.md), pelaksanaan rencana v2.7 yang disetujui pengguna 11 November 2026. ID lama dipertahankan. Perluasan loyalitas diotorisasi pengguna 14 November 2026. Revisi akses member disetujui pengguna 15 November 2026; scope dan progres pada rencana v2.20 bagian 15. Revisi landing page: instruksi pengguna 15 November 2026; rencana v2.20 bagian 16. Revisi tema: persetujuan pengguna 17 November 2026 atas analisis v1.0; rencana v2.20 bagian 17.
- Asumsi relevan: satu komunitas, peserta 18+, 100–500 anggota, koneksi internet, proses saat ini belum divalidasi lapangan.


> **Keputusan berlaku v2.9 — pembagian tim:** Anggota mendaftar kegiatan secara individu; sistem mengacak peserta dengan mempertimbangkan skill agar tim seimbang. Admin mengatur jumlah/kapasitas tim, memeriksa kelengkapan data, memicu pembagian, meninjau hasil dan mengunci susunan; bukan memilih pemain ke tim secara manual. UI Roster Admin, undangan/pengajuan/penerimaan roster antartim dan mode acak murni tidak digunakan pada alur ini. Ketentuan antartim/tagihan tim pada bagian lama menjadi catatan scope sebelumnya, bukan alur aktif; bila dibutuhkan sebagai format terpisah harus ditentukan kembali. Daftar tim hasil sistem tetap dapat dibaca. Rating tetap dihitung sistem; sumber/skala skill dan toleransi keseimbangan harus ditetapkan sebelum implementasi, tanpa otomatis menyamakan skill dengan rating.

> **Keputusan berlaku v2.10 — akses member:** Admin berwenang membuat profil member terlebih dahulu. Member membuat akun username/password atau masuk dengan Google, mengajukan klaim profil, lalu Admin memverifikasi kepemilikannya. Akun, keanggotaan dan klaim memiliki status terpisah; login berhasil tidak otomatis memberi akses pribadi. Administrasi profil member dapat berjalan sebelum akun terhubung. Rincian berlaku pada PRD revisi akses member, Details bagian 16 dan Mockup SRS bagian 13; ketentuan lama yang mewajibkan akun/email terverifikasi untuk seluruh administrasi member digantikan oleh revisi ini. Aturan pembagian tim v2.9 tetap berlaku; bantuan pendaftaran individu oleh petugas tidak memberikan hak memilih pemain ke tim secara manual.

## 1. Produk, masalah dan nilai

**Tujuan utama: memudahkan anggota tahu jadwal main, daftar, dan bayar, sekaligus membangun rasa kebersamaan tim.** Jadwal, pendaftaran dan pembayaran membentuk pengalaman inti anggota menuju kegiatan Kick & Kumpul. Alur utama: **buka link → lihat jadwal → RSVP → terima pengingat → main → lihat skor dan foto → bayar iuran**. Kas & Iuran dapat dibuka langsung tanpa menunggu foto/hasil. Biaya kegiatan di muka hanya cabang jika diumumkan sejak awal; kegiatan gratis tidak menimbulkan tagihan kegiatan tetapi iuran bulanan tetap terpisah.

Asker FC adalah **website komunitas fun football berkonsep “Kick & Kumpul”**, yang memudahkan anggota main bola, bertemu teman, dan berkumpul melalui sesi rutin. Anggota memperoleh kepastian slot, teman satu tim dan jadwal; pengelola memperoleh satu catatan operasional. Liga, turnamen, hasil dan klasemen menjadi sarana pendukung kegiatan komunitas. Pencatat hasil dan pengelola menjalankan tugas dengan kewenangan terbatas.

Hipotesis masalah awal adalah informasi pendaftaran, jadwal dan skor tersebar di chat dan spreadsheet. Hipotesis ini tidak diperlakukan sebagai hasil wawancara. Keberhasilan produk dinilai dari penyelesaian kegiatan dan pengurangan bantuan/rekap, bukan jumlah fitur yang dibuat.

## 2. Target pengguna dan konteks

| Aktor | Kebutuhan dan perilaku (hipotesis) | Batas kewenangan |
|---|---|---|
| Anggota | Membuka tautan dari grup di HP, mengetahui jadwal main, daftar, membayar bila berbayar dan mengenal teman satu tim | Data sendiri dan informasi kegiatan yang diizinkan |
| Pencatat skor | Mengirim hasil dari lapangan | Pertandingan yang ditugaskan; bukan memfinalkan karena peran pencatat saja |
| Pengelola | Mengatur kegiatan, peserta, jadwal dan validasi | Kegiatan yang ditugaskan |
| Superadmin | Mengelola keanggotaan dan penugasan akses | Seluruh komunitas MVP |

Semua fungsi harus dapat digunakan di HP. Satu akun boleh memiliki beberapa peran; tindakan mengikuti cakupan penugasan yang berlaku. Pengguna tanpa akses tidak memperoleh data hanya dengan mengetahui tautannya.

Identitas visual memakai logo asli Asker FC, **hitam dan gold dominan sesuai logo**, ditetapkan pengguna 10 November 2026, judul tebal, foto aksi asli anggota dengan izin, serta bahasa akrab/humoris, dengan keterbacaan dan kejelasan status tetap mengikuti NFR-03/NFR-04. Revisi visual tidak mengubah fungsi, hak akses atau target KPI.

Superadmin membuat/menyalin draft lalu menunjuk pengelola. Admin dapat mengonfigurasi dan memublikasikan draft yang ditugaskan, bukan membuat akses sendiri ke kegiatan di luar penugasannya.

## 3. Goals dan success metrics

Definisi mengikuti Planning v2.10 dan tidak diubah di PRD. KPI mengukur kelancaran operasional untuk mendukung pengalaman Kick & Kumpul. Observasi pilot memeriksa apakah anggota dapat menemukan jadwal, menyelesaikan pendaftaran dan proses bayar/statusnya; umpan balik kualitatif memeriksa rasa dilibatkan dan kebersamaan tim. Kehadiran atau skor tidak otomatis menjadi bukti kebersamaan. Baseline seluruh KPI **belum diukur**; target **usulan**. Denominator nol berarti tidak berlaku.

| Goal/KPI | Definisi operasional | Target usulan dan periode | Cara ukur |
|---|---|---|---|
| GOAL-01 / KPI-01 | Peserta terdaftar yang menyelesaikan sendiri pendaftaran/konfirmasi ÷ seluruh peserta terdaftar ×100%; berbasis ID member; pendaftaran dibantu masuk denominator, bukan numerator | ≥80% per kegiatan selama empat kegiatan pilot | Pelaku konfirmasi dan peserta unik |
| GOAL-02 / KPI-02 | Menit kerja aktif pengelola dari penutupan peserta sampai publikasi jadwal pertama; jeda nonkerja dikecualikan | Median turun ≥30% terhadap simulasi manual setara, empat kegiatan pilot | Catatan waktu pengelola |
| GOAL-03 / KPI-03 | Laga selesai aktual dengan hasil final ≤15 menit dari selesai aktual ÷ seluruh laga selesai aktual ×100%; hasil belum final tetap denominator | ≥90% per kegiatan pilot | Waktu selesai aktual dan finalisasi |
| GOAL-04 / KPI-04 | Peserta terdaftar dengan hadir/tidak hadir eksplisit ÷ peserta terdaftar saat penutupan presensi ×100% | ≥95% pada akhir tiap kegiatan pilot | Rekap presensi |
| GOAL-05 / KPI-05 | Keputusan verifikasi/penolakan dengan verifikator, waktu dan alasan saat ditolak ÷ seluruh keputusan verifikasi/penolakan ×100%; termasuk iuran bulanan | 100% tiap kegiatan berbayar atau periode bulanan pilot | Riwayat keputusan pembayaran |

## 4. Skenario utama

1. **Sesi individu:** pengelola menyiapkan kegiatan → anggota mendaftar → kuota dikonfirmasi → tim dibagi dan dikunci → jadwal dipublikasikan → presensi dicatat → hasil dikirim dan difinalkan → anggota melihat klasemen/statistik.
2. **Member belum memiliki akun:** Admin membuat profil → mencatat persetujuan/usia → petugas membantu daftar individu → tim dibentuk sistem → member register dan mengklaim profil → Admin menyetujui → histori yang sama dapat dibaca member.
3. **Koreksi hasil:** pengelola membuka hasil final yang salah → mencatat alasan dan hasil revisi → memeriksa dampak → menyimpan koreksi → peringkat dan statistik diperbarui dengan riwayat tetap terlihat.
4. **Kegiatan berbayar:** pemilik tagihan melihat tagihan → mengunggah bukti → pengelola menerima/menolak → pengirim melihat keputusan. Status bayar tidak disamakan dengan status peserta.
5. **Sesi rutin:** pengelola menyalin konfigurasi kegiatan lama → memilih tanggal baru → mengosongkan peserta/hasil lama → menjalankan laga persahabatan tanpa klasemen liga.

## 5. Scope dan kebutuhan fungsional MVP

Setiap US mengacu fitur Planning. Setiap AC memuat kondisi, aksi dan hasil yang dapat diamati; detail mekanika terdapat dalam Product Details.

### FEAT-01 — Akun dan anggota

**US-01 → FEAT-01:** As a member, I want to register with a username and password or sign in with Google so that I can claim my existing club profile without re-entering member data.

- **AC-01 → US-01:** Given username tersedia dan pengguna menyatakan usia ≥18 serta menyetujui kebijakan, when form username/password valid dikirim, then satu akun Aktif dibuat tanpa profil member baru; pengguna dapat menuju klaim, email pemulihan opsional dan belum terverifikasi tidak menghalangi klaim.
- **AC-02 → US-01:** Given pengguna memilih Google, when identitas penyedia valid dan persetujuan usia/kebijakan lengkap, then akun baru dibuat sekali atau akun yang sudah terhubung digunakan; username/password tambahan tidak diwajibkan dan kepemilikan profil tetap menunggu persetujuan klaim. Pembatalan Google tidak membuat peserta atau tautan profil.
- **AC-03 → US-01:** Given usia tidak memenuhi syarat, akun Nonaktif, keanggotaan Nonaktif atau klaim belum disetujui, when tindakan anggota aktif dicoba, then ditolak dengan alasan yang sesuai tanpa mengubah peserta/data; login saja tidak mengesahkan kepemilikan. Akun Aktif terhubung dengan keanggotaan Nonaktif boleh membaca riwayat pribadinya.
- **AC-04 → US-01:** Given pengguna lupa password, when pemulihan diminta, then pesan publik tidak mengungkap keberadaan akun; email terverifikasi dapat menerima tautan sekali pakai, sementara tanpa email tersedia bantuan Admin terverifikasi. Email pemulihan tidak mengesahkan klaim; token kedaluwarsa/terpakai tidak dapat mengganti password.

### FEAT-02 — Hak akses dan penugasan

**US-02 → FEAT-02:** As a superadmin, I want to assign scoped roles so that each operator can manage only their responsibilities.

- **AC-05 → US-02:** Given superadmin memilih anggota aktif dan objek penugasan yang valid, when penugasan disimpan, then anggota memperoleh hanya tindakan untuk cakupan itu dan riwayat perubahan tercatat.
- **AC-06 → US-02:** Given anggota tidak ditugaskan pada kegiatan/tim/laga, when membuka tautan atau mencoba mengubah data terbatas, then data/tindakan ditolak dan data tetap sama.
- **AC-07 → US-02:** Given hak akses dicabut atau akun dinonaktifkan, when permintaan berikutnya dilakukan, then kewenangan lama tidak berlaku; sistem mencegah pencabutan superadmin aktif terakhir.

### FEAT-03 — Kegiatan

**US-03 → FEAT-03:** As an organizer, I want to configure and publish an event so that members can join under clear rules.

- **AC-08 → US-03:** Given kegiatan masih draft, when pengelola mengisi jenis liga/rutin, satu mode daftar, kapasitas, tanggal, lokasi, aturan dan biaya bila ada, then kegiatan dapat dipublikasikan jika seluruh kondisi wajib valid.
- **AC-09 → US-03:** Given ada pendaftaran terkonfirmasi, when pengelola mencoba mengganti mode daftar, then perubahan ditolak; perubahan konfigurasi lain yang memengaruhi peserta/jadwal memperlihatkan dampak dan memerlukan konfirmasi.
- **AC-10 → US-03:** Given kegiatan lama dipilih untuk disalin, when salinan dibuat, then hanya konfigurasi disalin menjadi draft; peserta, bukti bayar, skor dan presensi tidak ikut.
- **AC-11 → US-03:** Given kegiatan dipublikasikan, when pengelola membatalkannya dengan alasan, then status pembatalan dan alasan terlihat bagi peserta, pendaftaran baru ditutup, dan catatan yang sudah ada dipertahankan.

### FEAT-04 — Pendaftaran individu dan bantuan petugas

**US-04 → FEAT-04:** As a member or assigned administrator, I want to confirm individual participation with recorded consent so that each member has one clear event slot.

- **AC-12 → US-04:** Given pendaftaran individu terbuka dan kuota tersedia, when anggota aktif dengan akun terhubung mengonfirmasi, then satu pendaftaran terdaftar dibuat; permintaan ganda mengembalikan pendaftaran yang sama, bukan tambahan kuota.
- **AC-13 → US-04:** Given anggota sudah RSVP dan daftar ditutup, when pembagian dimulai, then hanya peserta sah masuk kumpulan pengacakan berbasis skill; tidak ada undangan atau pengajuan roster oleh Admin.
- **AC-14 → US-04:** Given kuota penuh, periode tertutup, anggota sudah masuk roster kegiatan, atau roster tidak memenuhi syarat, when pendaftaran/konfirmasi dicoba termasuk secara bersamaan, then pelanggaran ditolak tanpa melebihi kuota atau menduplikasi peserta.
- **AC-15 → US-04:** Given roster belum terkunci, when anggota membatalkan dengan konfirmasi, then status menjadi dibatalkan dan kuota dilepas; jika roster sudah terkunci, then pengunduran diarahkan ke pengelola dan tidak mengubah hasil lama.

### FEAT-05 — Pembagian dan penguncian tim

**US-05 → FEAT-05:** As an organizer, I want to preview and regenerate skill-balanced teams so that confirmed individuals have a usable roster without manual player placement.

- **AC-16 → US-05:** Given peserta individu sah dan seluruh skill serta kapasitas valid, when pembagian diminta, then setiap ID member muncul tepat sekali, selisih jumlah pemain maksimal satu dan ukuran keseimbangan skill diperiksa; kekurangan data menahan pembagian tanpa fallback acak murni.
- **AC-17 → US-05:** Given pratinjau belum terkunci, when pengelola mengacak ulang, then kapasitas/keunikan/keseimbangan diperiksa; Batal mempertahankan versi tersimpan dan pemindahan pemain manual ditolak.
- **AC-18 → US-05:** Given roster memenuhi batas, when pengelola menguncinya, then anggota tidak dapat mengubah roster; koreksi oleh pengelola memerlukan alasan dan pemeriksaan dampak pada jadwal/partisipasi.

### FEAT-06 — Jadwal

**US-06 → FEAT-06:** As an organizer, I want to publish a feasible match schedule so that teams know when and where to play.

- **AC-19 → US-06:** Given liga satu putaran dengan n tim terkunci, when jadwal dibuat, then terdapat n(n−1)/2 pasangan unik; tim ganjil mendapat jeda tanpa pertandingan palsu. Laga rutin dapat disusun sebagai persahabatan tanpa klasemen.
- **AC-20 → US-06:** Given slot, durasi, lapangan, jeda dan istirahat minimum ditentukan, when jadwal dibuat/diubah, then benturan tim/lapangan dan pelanggaran slot ditolak; bila tidak layak, kendala ditampilkan dan jadwal sebelumnya tidak ditimpa.
- **AC-21 → US-06:** Given pratinjau valid, when dipublikasikan, then peserta melihat versi terbaru dan waktunya; pertandingan yang sudah final tidak dapat dijadwal ulang dengan menghapus hasilnya.

### FEAT-07 — Hasil dan koreksi

**US-07 → FEAT-07:** As a scorekeeper or organizer, I want to submit and validate match results so that official results are accountable.

- **AC-22 → US-07:** Given petugas ditugaskan pada laga, when skor bilangan bulat nonnegatif dan waktu selesai aktual yang valid dikirim, then hasil berstatus diajukan; klasemen belum berubah. Rincian Gol/Assist boleh belum lengkap dan ditandai demikian.
- **AC-23 → US-07:** Given hasil diajukan, when pengelola memfinalkan setelah pemeriksaan, then hasil final memperbarui klasemen/statistik satu kali. Pencatat tanpa peran pengelola tidak dapat memfinalkan.
- **AC-24 → US-07:** Given hasil final, when pengelola mengonfirmasi koreksi beserta alasan, then versi baru menjadi resmi, dampak dihitung ulang dan versi lama tetap dapat ditelusuri.
- **AC-25 → US-07:** Given data sudah berubah oleh petugas lain atau hasil penyimpanan belum diketahui karena koneksi, when pengguna mencoba menyimpan ulang, then sistem memeriksa status terbaru dan mencegah penimpaan diam-diam maupun hasil ganda.

### FEAT-08 — Klasemen

**US-08 → FEAT-08:** As a member, I want to view standings based on official results so that I can understand the league position.

- **AC-26 → US-08:** Given hasil final liga tersedia, when klasemen dibuka atau hasil dikoreksi, then main/menang/seri/kalah/gol/selisih/poin konsisten dengan hasil final dan aturan kegiatan; hasil diajukan, ditunda dan dibatalkan tidak dihitung sebagai 0–0.
- **AC-27 → US-08:** Given poin, selisih dan gol memasukkan sama, when peringkat ditampilkan, then tim mendapat peringkat bersama; aturan penentuan juara yang ditetapkan sebelum liga ditampilkan, tanpa tiebreak ad hoc.

### FEAT-09 — Presensi dan partisipasi

**US-09 → FEAT-09:** As an organizer or assigned scorekeeper, I want to record attendance and match participation separately so that involvement is accurate.

- **AC-28 → US-09:** Given pengelola membuka daftar peserta kegiatan, when hadir/tidak hadir disimpan, then pencatat dan waktu tercatat; peserta yang belum dicatat tetap “belum dicatat”, bukan otomatis tidak hadir.
- **AC-29 → US-09:** Given pencatat mengisi partisipasi laga, when pemain roster dipilih sebagai tampil, then penampilan terkait laga tersebut; presensi kegiatan tidak otomatis membuat semua anggota tampil di setiap laga. Pemain tidak hadir memerlukan koreksi presensi sebelum dicatat tampil.
- **AC-30 → US-09:** Given kegiatan/hasil telah selesai, when koreksi presensi/partisipasi dilakukan oleh pengelola dengan alasan, then statistik diperbarui tanpa menduplikasi penampilan.

### FEAT-10 — Statistik dasar

**US-10 → FEAT-10:** As a member, I want to see attendance, appearances, goals and assists with completeness labels so that I can interpret my contribution correctly.

- **AC-31 → US-10:** Given data sah tersedia dan filter periode/kegiatan dipilih, when statistik ditampilkan, then kehadiran dihitung per kegiatan, penampilan per laga final serta Gol/Assist dari rincian terkonfirmasi pada hasil final; gol bunuh diri tidak dikreditkan pada pemain lawan.
- **AC-32 → US-10:** Given rincian Gol/Assist belum lengkap atau belum ada laga final, when statistik dibuka, then kelengkapan/keadaan kosong ditampilkan dan tidak mengarang angka pemain; koreksi hasil tercermin pada ringkasan.

### FEAT-11 — Pembayaran manual

**US-11 → FEAT-11:** As a payer or organizer, I want to submit and verify transfer evidence so that event fees are traceable.

- **AC-33 → US-11:** Given kegiatan berbayar, when pemilik tagihan individu atau penanggung jawab tagihan tim membuka tagihan, then nominal, tujuan transfer, tenggat dan dampak belum bayar terlihat; kegiatan gratis tidak meminta bukti.
- **AC-34 → US-11:** Given pengirim berhak dan berkas memenuhi batas, when bukti diunggah, then status menjadi menunggu verifikasi dan hanya pengirim serta pengelola berwenang yang dapat mengakses bukti.
- **AC-35 → US-11:** Given bukti menunggu verifikasi, when pengelola menerima/menolak, then keputusan, pelaku dan waktu tercatat; penolakan wajib beralasan dan pengirim dapat mengirim bukti pengganti dengan riwayat terjaga.
- **AC-36 → US-11:** Given tagihan belum terverifikasi, when tenggat terlewati, then konsekuensi yang sudah ditetapkan ditampilkan; perubahan peserta tidak terjadi diam-diam. Pembatalan/refund diproses manual dan tidak otomatis memindahkan uang.

### FEAT-12 — Berbagi WhatsApp

**US-12 → FEAT-12:** As a member or organizer, I want to share the official event link through WhatsApp so that others can find current information.

- **AC-37 → US-12:** Given kegiatan telah dipublikasikan, when Bagikan dipilih, then pesan berisi nama dan tautan kegiatan dapat dibuka di WhatsApp untuk dikirim pengguna; bukti bayar, telepon dan email tidak ikut.
- **AC-38 → US-12:** Given WhatsApp tidak dapat dibuka atau penerima belum masuk, when berbagi/tautan digunakan, then tersedia salin tautan atau alur masuk kembali ke tujuan; sistem tidak mengklaim pesan terkirim/dibaca dan tidak melewati izin kegiatan.

## 6. Perubahan fase fitur lama dan roadmap lanjutan

FEAT-15 dan FEAT-16 dipromosikan ke MVP sesuai instruksi pengguna; ID lama tetap dipakai. Fitur lainnya pada tabel tetap konseptual lanjutan. Iuran bulanan manual berada di FEAT-23, bukan tertunda bersama penerbitan tagihan otomatis FEAT-14.

| Fitur | User story | Acceptance criteria konseptual |
|---|---|---|
| FEAT-13 | **US-13:** As a superadmin, I want to operate separate communities so that each community controls its own data. | **AC-39 → US-13:** Given dua komunitas, when pengguna komunitas A mencoba data B tanpa penugasan, then akses ditolak termasuk pada pencarian, laporan dan berkas |
| FEAT-14 | **US-14:** As a payer, I want integrated payments and automatically issued recurring dues so that payment status does not require repeated manual checks. | **AC-40 → US-14:** Given penyedia dan aturan tagihan telah dipilih, when konfirmasi transaksi yang sama diterima lebih dari sekali, then pembayaran tercatat satu kali; gagal/refund mengikuti status yang dapat ditelusuri |
| FEAT-15 / MVP | **US-15:** As a member, I want configurable automatic reminders so that I can act on important event updates. | **AC-41 → US-15:** Given kanal, preferensi dan jadwal terbaru disepakati, when waktu pengingat tiba, then penerima berhak mendapat pengingat jadwal terbaru sesuai preferensi tanpa pengingat ganda untuk sesi yang sama; revisi setelah pesan terkirim ditandai untuk tindak lanjut petugas |
| FEAT-16 / MVP | **US-16:** As an organizer, I want skill assessment and ability-aware allocation so that team balance can be assessed with agreed data. | **AC-42 → US-16:** Given data kemampuan dan definisi keseimbangan divalidasi, when pembagian dibuat, then dasar pembagian dan keterbatasan terlihat serta pengelola dapat mengoreksinya |
| FEAT-17 | **US-17:** As an organizer, I want additional competition formats so that event rules can match future needs. | **AC-43 → US-17:** Given format tambahan disepakati, when jadwal/hasil dihitung, then jumlah pertemuan, kelolosan dan peringkat mengikuti format itu dan tidak mengubah riwayat kompetisi lama |
| FEAT-18 | **US-18:** As a guardian, I want controlled participation for a minor so that the minor's data and permissions are handled appropriately. | **AC-44 → US-18:** Given kebijakan usia/wali telah ditetapkan, when anak didaftarkan tanpa persetujuan/verifikasi yang diwajibkan, then partisipasi tidak diaktifkan; penarikan persetujuan memiliki tindak lanjut yang dapat ditelusuri |

## 7. Kebutuhan kualitas dan operasional

Target numerik di bawah adalah **usulan perancangan**, perlu diuji pada lingkungan representatif sebelum disahkan untuk produksi; bukan SLA yang dijanjikan.

| ID | Outcome dan kriteria penerimaan |
|---|---|
| NFR-01 | Pada seluruh tindakan baca/tulis terbatas, uji akun di luar cakupan harus menolak akses tanpa mengubah data; penonaktifan/penarikan peran berlaku pada permintaan berikutnya |
| NFR-02 | Email, telepon, bukti transfer dan penilaian usia hanya terlihat oleh subjek/petugas yang memerlukan. Log operasional tidak memuat sandi, token pemulihan atau isi bukti transfer |
| NFR-03 | Pada viewport 360 px hingga desktop, tugas utama tidak membutuhkan scroll horizontal halaman; tabel dapat digulir dalam area berlabel. Semua aksi dapat dilakukan tanpa drag dan dengan keyboard |
| NFR-04 | Usulan target kontras teks normal ≥4,5:1, fokus terlihat, label input programatis dan pesan kesalahan tidak hanya warna; audit dilakukan pada layar dan modal utama |
| NFR-05 | Usulan skenario uji: 500 akun tersimpan dan 50 pengguna bersamaan menjalankan baca/daftar/input hasil selama 15 menit; persentil 95 respons baca ≤2 detik dan simpan ≤3 detik, tidak termasuk penyedia eksternal/unggah berkas. Nol kuota/hasil ganda pada skenario tersebut |
| NFR-06 | Usulan backup harian, toleransi kehilangan data ≤24 jam dan pemulihan ≤4 jam setelah insiden dinyatakan; satu latihan pemulihan dilakukan sebelum pilot produksi. Target perlu disesuaikan dengan hosting dan biaya |
| NFR-07 | Perubahan peran, roster terkunci, jadwal terbit, hasil final, presensi final dan keputusan pembayaran mencatat pelaku, waktu, alasan bila koreksi, serta nilai sebelum/sesudah yang relevan; hanya petugas berhak dapat membaca riwayat |
| NFR-08 | Jika hasil simpan belum diketahui, antarmuka menunjukkan “Status penyimpanan belum diketahui” dan menawarkan cek status sebelum kirim ulang; setelah diketahui berhasil, aksi yang sama tidak menggandakan efek |
| NFR-09 | Tanggal/jam kegiatan memuat zona waktu kegiatan; usulan default Asia/Jakarta yang dapat diatur pengelola sebelum publikasi. Zona sesi komputer tidak boleh menggeser jadwal tanpa label |
| NFR-10 | Penanggung jawab retensi, penghapusan, laporan usia/privasi, dukungan dan insiden ditunjuk sebelum peluncuran; mekanisme permintaan tersedia melalui kontak pengelola, tanpa menambahkan portal layanan baru pada MVP |

## 8. Pain → solusi → manfaat → indikator

| Pain | Solusi | Manfaat | Indikator |
|---|---|---|---|
| PAIN-01 | FEAT-01,04 | Peserta unik, konfirmasi jelas | KPI-01; uji kuota/duplikasi |
| PAIN-02 | FEAT-03,05,06 | Persiapan lebih ringkas dan jadwal layak | KPI-02; nol benturan pada jadwal terbit |
| PAIN-03 | FEAT-07,08,12 | Sumber hasil resmi mudah ditemukan | KPI-03; uji konsistensi koreksi |
| PAIN-04 | FEAT-09,10 | Keterlibatan tidak disimpulkan dari roster saja | KPI-04; label rincian statistik |
| PAIN-05 | FEAT-02,11 | Akses dan verifikasi dapat ditelusuri | KPI-05; uji akses negatif |

## 9. Asumsi, batas dan keputusan terbuka

- Satu komunitas penyelenggara, peserta 18+ dengan profil member tetap. Profil tanpa akun dapat diadministrasikan petugas berwenang dengan persetujuan tercatat; akses mandiri membutuhkan akun Aktif terhubung. Pendaftaran individu dilanjutkan pembagian otomatis berbasis skill; koneksi dibutuhkan.
- Jenis liga satu putaran; kegiatan rutin adalah sesi terpisah dengan laga persahabatan, bukan pengulangan kalender otomatis.
- Alur tim tamu lama tidak aktif sesuai v2.9; profil member tanpa akun diperbolehkan sesuai revisi v2.10. Tidak ada waiting list otomatis, sinkronisasi offline, refund otomatis, streaming sendiri, marketplace atau pembukuan penuh. Halaman publik/foto masuk MVP dengan izin publikasi; video berupa tautan/preview.
- Multi-komunitas operasional, format tambahan, kanal notifikasi selain pengingat jadwal WhatsApp, gateway/penerbitan tagihan otomatis, analitik di luar penilaian sederhana dan peserta anak merupakan roadmap. Toko opsional tidak aktif otomatis.
- Kebijakan walkover, pengunduran tim, penentuan juara ketika seri, tenggat bayar, retensi dan kontak laporan harus jelas sebelum kegiatan relevan dipublikasikan/produksi. Details menyediakan default usulan yang ditandai.
- Negara operasional Indonesia masih asumsi. Kebijakan 18+ membatasi scope, bukan bukti kepatuhan hukum.

## 10. Risiko adopsi dan validasi

Risiko utama: daftar paralel di chat, kesulitan masuk, petugas skor tidak tersedia dan koneksi lapangan. Mitigasi: satu tautan resmi, bantuan saat pilot, petugas cadangan, pemulihan submit dan pengukuran KPI yang sama dengan Planning. Validasi berupa simulasi serta satu kegiatan pilot diikuti evaluasi empat kegiatan pertama; belum dilakukan pada tahap dokumentasi.

Tidak ada klaim riset pengguna, performa atau keamanan yang telah lulus. Keputusan terbuka operasional tidak menghalangi kelengkapan paket dokumen, tetapi menghalangi kesiapan produksi pada area terkait.

## 11. Kebutuhan perluasan v2.0

Pemetaan fase ini mengikuti Planning v2.5; US-19–US-26 adalah MVP, US-27 opsional dan US-28 kini MVP penilaian sederhana. Rincian default di Details berlabel usulan untuk diuji, bukan aturan klub yang sudah disahkan.

### FEAT-19 — Beranda / landing page komunitas

**US-19 → FEAT-19:** As a visitor, I want to see the community profile, activity summary, top players, gallery and sponsors so that I can discover the club and quickly explore players, events and rankings.

- **AC-45 → US-19:** Given halaman publik dibuka, when Beranda dimuat, then profil komunitas yang diterbitkan (logo, nama, deskripsi, pesan Kick & Kumpul), statistik, event aktif, top 3, galeri, sponsorship dan navigasi Daftar pemain / Daftar event / Papan peringkat tersedia sesuai state masing-masing; konten draft tidak ditampilkan dan jadwal terdekat tetap dapat dibuka.
- **AC-46 → US-19:** Given data sah tersedia, when statistik Beranda dimuat, then Total pemain menghitung ID member unik berkeanggotaan Aktif tanpa mensyaratkan akun, Event selesai menghitung kegiatan publik Selesai, dan Event aktif menghitung kegiatan publik Terbit atau Berjalan; tampilkan cakupan/waktu pembaruan, jangan menghitung laga sebagai event atau data gagal sebagai nol.
- **AC-47 → US-19:** Given foto aksi asli belum tersedia atau belum diizinkan, when hero dibuka, then area foto berlabel belum tersedia tanpa mengaku menampilkan dokumentasi anggota; tidak ada sesi membuka state kosong yang jelas.

### FEAT-20 — Kalender, lokasi dan RSVP

**US-20 → FEAT-20:** As a member, I want to find a session on a calendar and join in one action so that I can arrange my game day.

- **AC-48 → US-20:** Given sesi terbit yang boleh dibaca tersedia, when kalender/agenda difilter, then tanggal, zona, lokasi, kuota dan status sesuai sesi; kalender desktop dan agenda HP membuka detail sesi yang sama.
- **AC-49 → US-20:** Given lokasi memiliki alamat dan pin, when detail dibuka, then alamat dan aksi petunjuk arah tersedia; kegagalan peta tidak menghilangkan alamat atau menghalangi RSVP.
- **AC-50 → US-20:** Given anggota aktif dengan akun terhubung memenuhi syarat pada sesi individu terbuka, when Gabung Main dipilih, then RSVP dan status dikonfirmasi dalam satu aksi tanpa formulir panjang tambahan; pengunjung masuk dan menyelesaikan klaim bila perlu lalu kembali ke sesi yang sama tanpa RSVP otomatis; kuota/duplikasi tetap diperiksa.

### FEAT-21 — Dua voting apresiasi

**US-21 → FEAT-21:** As an eligible member, I want to vote for match MVP and Player of the Month so that we can appreciate fellow players.

- **AC-51 → US-21:** Given petugas berhak menetapkan pemilihan, when kandidat, pemilih, waktu buka/tutup, zona dan aturan seri valid, then pemilihan per laga atau per bulan dibuka dengan konteks dan aturan yang terlihat; keduanya tidak mencampur suara.
- **AC-52 → US-21:** Given pemilih dan kandidat memenuhi aturan pada periode terbuka, when pilihan dikonfirmasi, then tepat satu suara aktif tercatat per ID member per pemilihan melalui akun terhubung; pergantian akun tidak memberi suara tambahan; klik ganda atau permintaan bersamaan tidak menambah suara.
- **AC-53 → US-21:** Given pemilih tidak berhak, kandidat tidak sah, memilih diri dilarang, atau tenggat lewat, when suara dikirim, then ditolak dengan alasan dan hasil tidak berubah.
- **AC-54 → US-21:** Given pemilihan ditutup, when hasil diterbitkan, then hitungan suara sah dan pemenang mengikuti aturan; seri dan tanpa suara diberi status eksplisit, bukan pemenang rekaan.
- **AC-55 → US-21:** Given hasil bulanan dibuka, when periode dipilih, then nama periode, hasil dan riwayat revisi terlihat; pemenang tidak otomatis dihitung dari gol atau akumulasi MVP pertandingan.
- **AC-56 → US-21:** Given pemilihan dikoreksi/dibatalkan petugas berhak, when alasan dan dampak dikonfirmasi, then perubahan tercatat dan pemilih melihat status terbaru; pilihan pribadi tidak dibuka ke anggota lain.

### FEAT-22 — Galeri dan highlight

**US-22 → FEAT-22:** As a member, I want to browse match albums so that I can relive our time together.

- **AC-57 → US-22:** Given petugas mengelola pertandingan tugasnya, when foto valid atau tautan highlight disimpan, then album draft terkait pertandingan tersedia untuk ditinjau, belum publik.
- **AC-58 → US-22:** Given izin tayang dan cakupan audiens ditetapkan, when album/media diterbitkan, then hanya audiens yang diizinkan dapat melihat foto/video; pencabutan publikasi menghentikan akses berikutnya.
- **AC-59 → US-22:** Given anggota melihat hasil, when Lihat foto dipilih, then album pertandingan yang sesuai dibuka; jika belum ada foto, state kosong dan akses Kas & Iuran tetap tersedia.
- **AC-60 → US-22:** Given berkas tidak sah, gagal unggah, atau video tidak dapat diputar, when media digunakan, then status per item dan aksi pemulihan terlihat tanpa publikasi parsial yang disangka lengkap; tautan video dapat dibuka sebagai alternatif.
- **AC-61 → US-22:** Given petugas menarik media dengan alasan, when dikonfirmasi, then media tidak lagi muncul pada halaman/tautan terbatas yang dilayani sistem dan riwayat disimpan; sistem tidak menjanjikan menarik salinan yang telah diunduh orang lain.

### FEAT-23 — Kas dan iuran bulanan

**US-23 → FEAT-23:** As a member or authorized treasurer, I want clear monthly dues and a simple cash ledger so that obligations and field costs are transparent.

- **AC-62 → US-23:** Given petugas kas berwenang memilih anggota, periode, nominal dan tenggat, when tagihan bulanan diterbitkan manual, then satu tagihan aktif per anggota/periode tercatat; penerbitan ulang tidak menggandakan kewajiban dan tagihan kegiatan tetap terpisah.
- **AC-63 → US-23:** Given anggota membuka Kas & Iuran, when data dimuat, then ia melihat ringkasan saldo, pemasukan/pengeluaran dan kewajiban/status miliknya; bukti serta status individu lain tidak terbuka.
- **AC-64 → US-23:** Given bukti iuran diverifikasi, when pembayaran dinyatakan lunas, then satu pemasukan ditautkan ke pembayaran; keputusan ulang tidak menambah saldo kedua kali. Unggah bukti saja tetap menunggu verifikasi.
- **AC-65 → US-23:** Given petugas kas mencatat saldo awal atau biaya sewa lapangan dengan tanggal, nominal, kategori dan keterangan, when disimpan, then saldo = saldo awal + pemasukan sah − pengeluaran sah; draft tidak ikut saldo dan transaksi terkait kegiatan tidak dicatat ganda.
- **AC-66 → US-23:** Given transaksi/tagihan sudah tercatat, when koreksi atau pembatalan beralasan dilakukan oleh petugas berhak, then versi/penyesuaian berjejak mengoreksi saldo tanpa menghapus jejak lama; pihak tanpa delegasi ditolak.
- **AC-67 → US-23:** Given alur selesai bermain dan melihat skor/foto, when Bayar iuran dipilih, then kewajiban yang sama dapat dibuka dan dibayar manual; belum ada foto/hasil atau tidak ada tagihan tidak menghalangi navigasi dan tidak membuat tagihan baru.

### FEAT-24 — Kontak dan sponsor

**US-24 → FEAT-24:** As a visitor, I want official contact and sponsor information so that I can reach the club and recognize its supporters.

- **AC-68 → US-24:** Given kontak diterbitkan, when halaman dibuka, then WhatsApp admin publik dan media sosial yang diaktifkan terlihat; kontak pribadi anggota tidak ikut.
- **AC-69 → US-24:** Given petugas publikasi berwenang menyimpan logo sponsor asli dan tautan yang valid, when dipublikasikan, then logo/urutan sesuai konfigurasi; tanpa sponsor tampil state kosong tanpa logo rekaan.
- **AC-70 → US-24:** Given tautan kontak/sponsor tidak lengkap atau tidak valid, when disimpan/dibuka, then alasan terlihat dan tidak mengarahkan ke tujuan yang tidak disetujui; draft atau kontak dinonaktifkan tidak tampil publik.

### FEAT-25 — Tema dan mobile-first

Perincian v2.12: [bagian 19](#19-penyempurnaan-tema--v212), AC-193–200. Persistensi AC-71 berlaku bila penyimpanan tersedia; kegagalan mengikuti AC-197.

**US-25 → FEAT-25:** As a mobile member, I want a readable light or dark theme so that I can use the site comfortably on my phone.

- **AC-71 → US-25:** Given belum memilih tema, when situs dibuka, then tema gelap hitam–gold menjadi awal; pilihan eksplisit Terang/Gelap/Sesuai perangkat tersimpan setelah muat ulang pada perangkat yang sama, dan pilihan Sesuai perangkat mengikuti preferensi perangkat.
- **AC-72 → US-25:** Given kedua tema dan lebar 360/390/430 px atau desktop, when anggota menjalankan RSVP, voting, unggah bukti atau pengelola membagi tim, then kontrol/state terbaca dan dapat dipakai tanpa luapan horizontal halaman atau drag wajib.
- **AC-73 → US-25:** Given gaya terbaru diterapkan, when layar ditinjau, then hitam dan gold dominan sesuai logo, tema gelap default, tema terang netral dengan header hitam dan gold, judul tebal dan copy akrab/humoris konsisten; pesan pembayaran/error menyebut status dan tindakan jelas, foto contoh tidak diklaim asli.

### FEAT-26 — Peserta antar-komunitas (historis nonaktif sejak v2.9)

**US-26 → FEAT-26:** As an assigned administrator, I want to register a visiting team's consenting players for an Asker FC event so that they can play together without joining a separate tenant.

- **AC-74 → US-26:** Given kegiatan menerima tim tamu, when pengelola berakun mengajukan nama/asal tim dan roster pemain berakun yang menyetujui, then pengelola meninjau dengan batas kuota/keunikan yang sama.
- **AC-75 → US-26:** Given akun tamu diterima pada satu kegiatan, when ia membuka direktori internal, iuran bulanan atau kegiatan lain yang terbatas, then akses ditolak; ia hanya mendapat informasi/tindakan sesuai tugas dan partisipasinya.
- **AC-76 → US-26:** Given tamu selesai atau ditarik dari kegiatan, when akses ditinjau, then riwayat hasilnya tetap sah dan kewenangan aktif mengikuti cakupan terbaru; tidak membuat komunitas penyelenggara baru otomatis.

### FEAT-27 — Toko opsional

**US-27 → FEAT-27:** As a member, I want to view optional club merchandise so that I can express my team identity.

- **AC-77 → US-27:** Given modul belum diaktifkan, when navigasi dibuka, then toko disembunyikan; bila kelak katalog/pemesanan WhatsApp disahkan dan diaktifkan, produk nyata serta cara memesan terlihat tanpa mengasumsikan stok, checkout atau pengiriman terintegrasi.

### FEAT-28 — Penilaian sembilan kategori dan achievement (MVP)

**US-28 → FEAT-28:** As a player, I want position-aware performance categories and sourced achievements so that my contribution is recognized beyond goals alone.

- **AC-78 → US-28:** Given aturan penilaian kegiatan ditetapkan, when pemain membaca sembilan kategori, then poin mentah, nilai relatif event dan profil akumulasi diberi label berbeda, posisi penilaian/sumber terlihat, dan data yang belum lengkap tidak direkayasa; analitik yang memerlukan data tambahan tetap lanjutan.

### Perincian AC pada fitur lama yang dipromosikan/diperluas

- **AC-79 → US-16:** Given penilai diberi kewenangan, when nilai skill pada skala yang disepakati disimpan, then pemain, penilai, nilai dan waktu/versi tercatat; pihak tanpa kewenangan tidak dapat mengubah atau membaca nilai privat.
- **AC-80 → US-16:** Given skill peserta belum lengkap, when pembagian diminta, then pembagian ditahan dengan daftar data kurang; tidak mengisi nilai rekaan atau beralih ke acak murni.
- **AC-81 → US-16:** Given semua skill valid, when sistem mengacak susunan, then kapasitas, keunikan peserta dan metrik keseimbangan diperiksa; acak ulang tetap memakai batas yang sama dan tidak tersedia pemindahan pemain manual.
- **AC-82 → US-15:** Given peserta terkonfirmasi memiliki nomor dan persetujuan yang berlaku, when waktu pengingat sebelum sesi tiba, then satu pengingat berisi sesi, waktu/zona, lokasi dan tautan diproses; RSVP bukan persetujuan kanal secara otomatis.
- **AC-83 → US-15:** Given sesi batal, peserta mundur, preferensi dimatikan atau jadwal direvisi, when pengingat belum dikirim dievaluasi, then pekerjaan lama dibatalkan/diperbarui; tidak mengirim jadwal usang.
- **AC-84 → US-15:** Given pengiriman gagal atau hasil belum diketahui, when petugas meninjau status, then alasan/status tersedia, retry hanya dilakukan sesuai batas dan setelah memeriksa kiriman yang mungkin berhasil; kegagalan tidak membatalkan RSVP.
- **AC-85 → US-15:** Given layanan pulih atau status pengiriman diterima berulang, when pekerjaan dilanjutkan, then tidak membuat pengingat tambahan untuk konteks yang sama; status diproses tanpa mundur dari bukti yang lebih baru.
- **AC-86 → US-15:** Given anggota menolak atau mencabut persetujuan pengingat, when preferensi disimpan, then pengingat berikutnya dihentikan dan jadwal tetap dapat dilihat di situs; publik tidak dapat membaca nomor peserta.
- **AC-87 → US-01:** Given pemilik dengan akun Aktif terhubung mengisi foto, nama panggilan, bio dan preferensi yang diizinkan, when disimpan, then hanya field tersebut diperbarui; posisi resmi dan nomor roster hanya dapat diubah Admin/pengelola berwenang, dengan nomor diperiksa dalam tim terkait dan histori event final tetap.
- **AC-88 → US-01:** Given profil belum lengkap atau foto tidak diizinkan, when direktori dibuka, then hanya informasi yang boleh dilihat dan placeholder berlabel tampil; email/nomor WhatsApp pribadi tidak ikut.
- **AC-89 → US-10:** Given daftar top skor dibuka, when periode dipilih, then urutan memakai gol sah dari hasil final tanpa gol bunuh diri dan cakupan data/seri terlihat.
- **AC-90 → US-10:** Given apresiasi pemain ditampilkan pada direktori/profil, when periode atau laga dipilih, then hasil voting yang sudah diterbitkan ditautkan dengan konteksnya; belum ada pemenang tidak ditampilkan sebagai nol prestasi yang pasti.

## 12. Akses, kualitas dan pengujian perluasan

Publik hanya membaca Beranda, kontak/sponsor, jadwal/hasil/media yang secara eksplisit dipublikasikan. Anggota aktif membaca informasi internal yang diizinkan, RSVP dan tagihannya sendiri. Tamu terbatas pada kegiatan yang diterima. Pengelola mengelola sesi/album/voting tugasnya; kas komunitas dan publikasi kontak/sponsor memerlukan delegasi eksplisit dari superadmin. Nilai skill: pemain terkait dan penilai berhak; suara individual: pemilik dan petugas penanganan berwenang, tidak untuk pengumuman publik. Audit tidak boleh membocorkan pilihan pribadi melalui halaman umum.

NFR-02 diperluas ke foto, pilihan suara, nilai skill dan nomor pengingat. NFR-07 mencakup perubahan nilai, voting, publikasi dan kas beserta koreksi. NFR-08 berlaku juga pada suara, pengingat dan transaksi kas. NFR-03/NFR-04 berlaku pada kedua tema. Tidak ada notification center baru atau kanal tambahan selain yang disepakati.

Skenario penerimaan utama mengikuti tujuh tahap alur; uji juga foto/hasil belum tersedia, kuota terakhir, skill kosong, suara ganda/seri/tanpa suara, jadwal berubah sebelum kirim, berhenti menerima, tagihan terbit ulang, keputusan verifikasi ganda, akses tamu ke kas dan preferensi tema setelah muat ulang. Ini kebutuhan pengujian produk, belum hasil eksekusi.
## 13. Kebutuhan penilaian pemain v2.2

Baseline dokumentasi dari rencana yang disetujui: sembilan kategori Finishing, Playmaking, Defending, Teamwork, Discipline, Commitment, Consistency, Impact dan Achievement. Besaran dan mekanika di Details menjadi acuan yang bisa diuji, bukan klaim validasi lapangan. Nilai skill manual, voting, top skor dan penilaian sembilan kategori tidak disatukan diam-diam. Akses rincian nilai pemain/insiden mengikuti izin, bukan otomatis publik.

### US-29 → FEAT-10 — Statistik event yang dapat dijelaskan

**US-29 → FEAT-10:** As a player, I want event scores to distinguish starting points from relative performance so that I understand my standing in each category.

- **AC-91 → US-29:** Given preset empat tim dipilih, when jadwal dibuat, then enam pasangan unik dan tiga laga per tim tersedia tanpa melanggar benturan/istirahat; preset tidak menghapus konfigurasi kegiatan lain.
- **AC-92 → US-29:** Given pembagian tim disimpan, when penilaian event dibuka, then satu baseline 50 pada sembilan kategori tersedia per pemain; pratinjau, simpan ulang dan pengacakan ulang pada event sama tidak menambah baseline atau menghapus perubahan.
- **AC-93 → US-29:** Given pemain tampil, when petugas mencatat statistik individu, then hanya Gol/Assist nonnegatif diperlukan; nol terkonfirmasi dibedakan dari belum diisi, kebobolan bersumber skor lawan, dan total kontribusi diperiksa terhadap skor/roster.
- **AC-94 → US-29:** Given First Blood/Match Winner/Comeback dievaluasi, when urutan kejadian tidak tersedia, then status belum diketahui terlihat dan bonus tidak dibuat dari total Gol/Assist; konfirmasi khusus dapat ditinjau tanpa meminta seluruh menit gol.
- **AC-95 → US-29:** Given ada partisipasi sah, when pembanding event ditetapkan, then hanya pemain terkonfirmasi tampil masuk maksimum lintas empat tim; pemain tidak tampil tetap memiliki riwayat penalti tetapi tidak memperoleh peringkat relatif.
- **AC-96 → US-29:** Given pembanding berpoin positif, when kategori dibandingkan, then poin tertinggi menjadi 100 dan seri tertinggi bersama; semua sama positif menjadi 100 relatif. Pembanding kosong atau seluruh poin nol mempunyai state penjelasan, tanpa pembagian nol.
- **AC-97 → US-29:** Given poin mentah melebihi 100, when ditampilkan, then poin tetap dapat dibedakan sebelum normalisasi; batas 0–100 hanya berlaku pada nilai relatif dan profil, bukan memotong poin mentah sebelum perbandingan.
- **AC-98 → US-29:** Given nilai event tersedia, when overall/peringkat dibaca, then posisi penilaian dan konteks relatif terlihat, pembulatan tampilan tidak menentukan seri, dan nilai 100 tidak dianggap bukti bebas pelanggaran atau performa absolut sempurna.

### US-30 → FEAT-10 — Profil akumulasi seluruh permainan

**US-30 → FEAT-10:** As a player, I want my profile to accumulate my own game-point changes so that my history is independent of other players' event scores.

- **AC-99 → US-30:** Given belum ada riwayat final, when profil dibuka, then baseline profil 50 satu kali berlabel awal dan tidak mengarang penampilan; event berikutnya mulai mentah 50 tanpa mereset profil.
- **AC-100 → US-30:** Given perubahan Finishing +10, +3 dan 0 dari tiga event final, when profil diperbarui, then Finishing menjadi 63; tidak dirata-ratakan atau ditambah baseline/nilai relatif tiap event.
- **AC-101 → US-30:** Given saldo 50 lalu event +70 dan event berikutnya −3, when akumulasi diproses, then profil menjadi 100 lalu 97; saldo 50 lalu −70 dan +3 menjadi 0 lalu 3, dengan perubahan nominal/efektif tersimpan untuk penjelasan.
- **AC-102 → US-30:** Given event lama dikoreksi, when perubahan disahkan, then seluruh event sesudahnya diproses ulang menurut urutan bermain dan aturan historis; saldo terkini tidak sekadar ditambah selisih yang mengabaikan batas historis.
- **AC-103 → US-30:** Given koreksi pemain A mengubah maksimum event, when nilai relatif pemain B berubah tetapi sumber B sama, then profil B tetap sama.
- **AC-104 → US-30:** Given posisi atau bobot berbeda antar-event, when overall profil dihitung, then perubahan efektif kategori memakai posisi/versi event sumber; overall bukan rerata relatif dan bonus yang tertahan batas kategori tidak menaikkannya.
- **AC-105 → US-30:** Given profil atau rincian poin diminta, when hak baca diperiksa, then pemain membaca miliknya dan petugas cakupan berhak saja; data pribadi/alasan sensitif tidak tampil di direktori publik.

### US-31 → FEAT-28 — Achievement dan perubahan hasil tim

**US-31 → FEAT-28:** As a player, I want individual and team achievements with explicit point effects so that rewards and deductions can be checked consistently.

- **AC-106 → US-31:** Given katalog penilaian berlaku, when penghargaan dievaluasi, then 12 achievement individu, 7 tim dan 2 penyesuaian negatif tim mempunyai syarat/kategori/nominal yang terlihat; tidak ada bonus universal atau poin voting tersembunyi.
- **AC-107 → US-31:** Given pemain mencetak 1/2/≥3 gol dalam satu laga, when bonus dievaluasi, then Finishing mendapat +3/+6/+8 sebelum First Blood; Brace tidak ditumpuk dengan Hat-Trick dan bonus dasar tidak dikali jumlah gol.
- **AC-108 → US-31:** Given pemain mempunyai ≥2 assist atau Gol dan Assist pada laga sama, when achievement dievaluasi, then Assist Maker/Playmaker memberi Playmaking +7 dan Goal Contribution memberi Impact +3 bila sah, tanpa assist diri sendiri.
- **AC-109 → US-31:** Given Defender/Goalkeeper tampil, when kebobolan dan bonus defensif diproses, then Clean Sheet menggantikan Resilience pada nol kebobolan, bonus serta potongan kebobolan bersumber laga tampil saja; pemain tidak tampil tidak menerima poin defensif laga.
- **AC-110 → US-31:** Given pemain hadir dan bermain ketiga laga event, when Perfect Attendance dievaluasi, then Commitment bertambah 4 sekali; terlambat/kartu tidak menghapus fakta tampil tetapi penalti terkait tetap diproses terpisah.
- **AC-111 → US-31:** Given tiga/enam event komitmen berkontribusi berurutan, when streak dievaluasi, then satu/dua bonus Consistency +4 ditempatkan pada event penutup blok; data belum lengkap menahan penetapan dan koreksi lama memperbaiki streak berikutnya.
- **AC-112 → US-31:** Given event selesai dan klasemen sah, when achievement tim diterapkan, then Champion/Runner-Up, Unbeaten/Perfect Victory, Best Defense/Attack mengikuti aturan sekali per event, posisi/partisipasi dan seri; Comeback tetap per laga.
- **AC-113 → US-31:** Given tim terakhir dan tanpa kemenangan, when penyesuaian tim diterapkan, then hanya Teamwork pemain yang benar-benar berpartisipasi dipotong 6+3 sekali; peserta batal sebelum pembagian tidak dihukum dan potongan tidak masuk lagi sebagai pelanggaran individu.
- **AC-114 → US-31:** Given sumber badge diubah atau diproses ulang, when hasil terbaru diterbitkan, then award lama diganti/dibatalkan dengan jejak; retry tidak memberi poin kedua dan voting laga/bulanan tetap badge tanpa bonus katalog ini.

### US-32 → FEAT-09 — Penalti terverifikasi dan hak koreksi

**US-32 → FEAT-09:** As a player, I want verified category-specific penalties and an appeal path so that deductions are fair and correctable.

- **AC-115 → US-32:** Given kartu kuning lalu merah tercatat sah pada laga, when potongan diproses, then Discipline −13 dan Teamwork −3; dua kuning lalu merah menjadi −16/−3 kecuali aturan komunitas berversi menetapkan pengecualian, tanpa menggandakan kartu sama.
- **AC-116 → US-32:** Given outlist, when waktunya dibandingkan pembagian tim dan alasan diperiksa, then sebelum pembagian bebas penalti; sesudah pengacakan tanpa alasan mendesak memberi Discipline −12/Commitment −8 dan tidak otomatis ditambah absen.
- **AC-117 → US-32:** Given waktu hadir dan alasan telah diverifikasi, when keterlambatan diklasifikasikan, then hanya satu tingkat berlaku: 1–10 menit Discipline −2; 11–20 menit Discipline −4 dan Commitment −2; >20 menit Discipline −6 dan Commitment −3. Tepat waktu bebas dan ketiga tingkat tidak dijumlah.
- **AC-118 → US-32:** Given tidak hadir tanpa alasan mendesak telah diverifikasi admin, when penalti disahkan, then Discipline dikurangi 15, Commitment 12 dan Teamwork 5 sekali pada event terkait; bukan Commitment 17, dan tidak ditambah tiga penalti tidak mengikuti laga untuk kejadian yang sama.
- **AC-119 → US-32:** Given pemain diwajibkan mengikuti laga namun menolak tanpa alasan disetujui, when admin memverifikasi kejadian, then Commitment −4 per laga sah; dicadangkan, cedera disetujui, larangan akibat merah atau laga batal tidak otomatis menjadi pelanggaran ini.
- **AC-120 → US-32:** Given satu kejadian menyebabkan outlist/absen/terlambat/laga terlewat, when penalti direkonsiliasi, then fakta yang sama tidak dipotong dua kali; tidak hadir seluruh event tidak ditambah tiga penalti tidak mengikuti laga.
- **AC-121 → US-32:** Given insiden kehadiran dicatat, when admin meninjau status, waktu, tanggung jawab dan alasan, then hanya keputusan disahkan mengubah poin final; alasan diterima membebaskan sesuai aturan, status belum diverifikasi terlihat sementara.
- **AC-122 → US-32:** Given pemain mengajukan koreksi penalti miliknya, when alasan/bukti dikirim, then pengajuan dapat ditinjau petugas berhak dengan keputusan beralasan; pengajuan tidak otomatis menghapus potongan dan data sensitif tidak dibuka ke pemain lain.
- **AC-123 → US-32:** Given koreksi diterima/ditolak atau retry terjadi, when hasil dikonfirmasi, then sumber aktif, riwayat sebelum/sesudah, kategori/overall/streak terkait konsisten; tidak ada permohonan atau pengurangan ganda.

### US-33 → FEAT-07 — Finalisasi penilaian yang konsisten

**US-33 → FEAT-07:** As an organizer, I want versioned point finalization and corrections so that scores, badges and profiles stay consistent.

- **AC-124 → US-33:** Given tim dibentuk, when versi aturan dipasangkan, then baseline, posisi, bobot, katalog/tumpukan dan sumber point memakai versi event; perubahan aturan berikutnya tidak mengubah histori diam-diam dan tidak menutup aturan penalti yang belum ditetapkan.
- **AC-125 → US-33:** Given skor final namun rincian belum lengkap, when penilaian dibuka, then status skor, kelengkapan statistik, metadata, insiden, koreksi dan poin dibedakan; skor final bukan otomatis semua poin final.
- **AC-126 → US-33:** Given sumber wajib diperiksa dan event lengkap, when pengelola memfinalkan poin, then poin mentah, pembanding/maksimum, nilai relatif dan perubahan profil diterbitkan pada satu versi konsisten; retry versi sama tidak menambah poin.
- **AC-127 → US-33:** Given dua pengelola mengubah sumber bersamaan atau simpan tidak diketahui, when simpan dicoba, then versi terbaru/status diperiksa sebelum retry dan hasil lama tidak menimpa diam-diam.
- **AC-128 → US-33:** Given metadata kejadian opsional tidak dapat dibuktikan, when admin menutup dengan alasan “Tidak dapat diverifikasi”, then badge terkait tidak diberikan dan kekurangan bukti tetap terlihat; data wajib Gol/Assist/partisipasi/kehadiran tidak boleh ditutup dengan pengecualian tersebut.
- **AC-129 → US-33:** Given pengacakan ulang, pembatalan atau penarikan roster resmi, when dampak dinilai, then tidak membuat baseline/posting ganda, tidak menghapus penalti sah tanpa audit dan tidak memberi bonus pertandingan administratif; sumber yang dibatalkan ditarik secara konsisten.
- **AC-130 → US-33:** Given contoh sintetis enam laga dan 16 pemain pada Details, when dihitung dengan baseline dokumentasi, then jadwal/klasemen, sembilan maksimum, nilai event serta profil cocok dengan contoh; hasil simulasi bukan klaim validasi keadilan lapangan.

Tidak ada flow atau layar terpisah baru yang wajib: panel/modal memakai SCR-10/12/14/16/18/19/22/24/32/34. Nominal penalti terlambat/absen telah ditetapkan; pengesahan pada event nyata tetap memeriksa status, alasan dan versi aturan, tanpa menambah penalti kejadian yang sama. Contoh dan teks nilai rinci bukan izin membuka profil orang lain ke publik.

## 14. Visualisasi statistik — FEAT-10/FEAT-28

Perluasan US-29/US-30 mempertahankan makna angka, izin dan rumus; jenis grafik hanya penyajian.

- **AC-131 → US-29:** Given pemain membuka statistik, when Event atau Profil ditampilkan, then spider chart/radar adalah satu-satunya jenis grafik dengan sembilan kategori berlabel dan overall terpisah; tidak ada pemilih jenis grafik. Tabel/daftar angka tetap tersedia.
- **AC-132 → US-30:** Given pemain melihat statistik Event/Profil, when pemain beralih tab atau memilih event, then spider chart dan daftar angka menampilkan seri konteks aktif yang sama dengan label sumber/periode jelas. Pilihan event dipertahankan saat kembali dari Profil; filter rincian tidak mengubah akumulasi karier, izin baca atau poin. Profil tidak dinormalisasi ulang sebagai nilai relatif event.
- **AC-133 → US-29:** Given grafik dapat dibaca, when nilai ditinjau, then urutan sembilan kategori dan skala 0–100 tetap sama pada kedua jenis grafik, data numerik tersedia dengan keyboard/pembaca layar, data hilang tidak diisi 0 dan tidak bergantung warna/hover; poin mentah >100 hanya dibaca pada rincian sumber.

## 15. FEAT-29 — Loyalitas dan klaim reward (MVP diperluas)

Sumber: Planning v2.6, GOAL-06/PAIN-06. KPI-06 mengikuti kohort bulanan pada Planning; baseline/target belum ditetapkan. Perilaku operasional berikut merupakan usulan spesifikasi yang perlu disahkan sebelum aktivasi; pemisahan poin merupakan keputusan pengguna.

### US-34 → FEAT-29 — Perolehan poin

**US-34 → FEAT-29:** As a member, I want loyalty points for verified participation so that regular play earns redeemable rewards independently of my performance statistics.

- **AC-134 → US-34:** Given belum ada kredit, when saldo dibuka, then loyalitas mulai 0 dan terpisah dari sembilan kategori, overall, skill, voting dan klasemen; tidak ada konversi antar-sistem.
- **AC-135 → US-34:** Given program berlaku pada event selesai dan anggota aktif saat event hadir serta bermain minimal satu laga terverifikasi, when kelayakan diproses, then nominal versi program event diberikan sekali tanpa syarat gol/assist/kemenangan atau dikali jumlah laga.
- **AC-136 → US-34:** Given hanya RSVP/bayar/roster, verifikasi belum lengkap, event batal/sebelum aktivasi atau peserta tamu, when kelayakan diperiksa, then tidak dikreditkan; kekurangan data berlabel menunggu, bukan otomatis tidak hadir.
- **AC-137 → US-34:** Given kredit telah diproses, when verifikasi diulang atau aturan baru terbit, then tidak terjadi kredit ganda/perubahan histori diam-diam; koreksi memakai versi historis dan jejak sumber.
- **AC-138 → US-34:** Given pemilik membuka riwayat, when saldo dibaca, then total, direservasi, tersedia, kredit/debit/pembalikan, sumber event/klaim, waktu dan alasan terlihat; anggota lain/publik/tamu ditolak.
- **AC-139 → US-34:** Given sumber kehadiran/partisipasi dikoreksi berwenang, when disahkan, then kredit disesuaikan sekali, klaim belum dipenuhi yang kekurangan saldo ditahan, dan saldo negatif setelah pemenuhan ditampilkan sebagai selisih poin tanpa tagihan uang; rumus statistik tidak berubah.

### US-35 → FEAT-29 — Klaim reward

**US-35 → FEAT-29:** As a member, I want to redeem loyalty points and track my claim so that I know which reward I will receive.

- **AC-140 → US-35:** Given katalog dibuka, when hadiah ditinjau, then nama, deskripsi, harga poin positif, stok tersedia, periode/zona, syarat dan cara pemenuhan terlihat; hadiah belum terbit/kedaluwarsa tidak dapat diklaim.
- **AC-141 → US-35:** Given anggota/program aktif, hadiah valid, saldo dan stok cukup, when klaim dikonfirmasi, then satu klaim Menunggu dibuat dengan reservasi poin dan satu stok bersama serta snapshot harga/ketentuan.
- **AC-142 → US-35:** Given klaim bersamaan berebut saldo/stok terakhir, when dikonfirmasi, then hanya yang memenuhi kondisi terkini diterima; lainnya ditolak tanpa reservasi sebagian atau saldo tersedia negatif.
- **AC-143 → US-35:** Given respons klaim belum diketahui atau aksi diulang, when status diperiksa/retry, then klaim semula dipulihkan tanpa klaim/debit/reservasi kedua.
- **AC-144 → US-35:** Given klaim belum dipenuhi, when pemilik membatalkan atau petugas menolak dengan alasan, then status Dibatalkan/Ditolak dan reservasi poin/stok dilepas sekali; klaim Dipenuhi tidak dapat dibatalkan mandiri.
- **AC-145 → US-35:** Given riwayat klaim dibuka, when status ditinjau, then Menunggu/Ditahan/Dipenuhi/Ditolak/Dibatalkan dan alasan/catatan penyerahan yang diizinkan terlihat; perubahan katalog tidak mengganti ketentuan klaim lama.
- **AC-146 → US-35:** Given program dijeda atau akun tidak aktif, when klaim baru dicoba, then ditolak; saldo/riwayat tidak dihapus dan klaim lama tetap ditangani petugas sesuai ketentuan tersimpan.

### US-36 → FEAT-29 — Kelola dan penuhi reward

**US-36 → FEAT-29:** As an authorized rewards administrator, I want to manage and fulfill claims with an audit trail so that rewards are delivered without duplicate spending.

- **AC-147 → US-36:** Given program belum lengkap, when aktivasi dicoba, then nominal, waktu/zona dan kebijakan wajib harus lengkap; hanya superadmin/petugas delegasi reward eksplisit boleh mengelola, bukan otomatis semua pengelola event.
- **AC-148 → US-36:** Given katalog dikelola, when harga/stok/publikasi diubah, then perubahan hanya berlaku bagi klaim baru; stok total tidak boleh di bawah yang telah dipenuhi dan direservasi; histori tetap ada.
- **AC-149 → US-36:** Given klaim Menunggu dengan saldo/sumber sah, when penyerahan dikonfirmasi dengan catatan/bukti dan waktu, then Dipenuhi, poin didebit dan stok dikonsumsi sekali meskipun aksi diulang/bersamaan.
- **AC-150 → US-36:** Given klaim Ditahan, when ditinjau, then petugas hanya dapat melanjutkan ke Menunggu jika saldo/sumber cukup atau menolak dengan alasan; klaim Ditahan tidak dapat dipenuhi.
- **AC-151 → US-36:** Given akses tidak sah, versi usang atau simpan belum diketahui, when perubahan dicoba, then ditolak atau status diperiksa dahulu tanpa menimpa versi terbaru atau efek ganda.
- **AC-152 → US-36:** Given reward gratis main/merchandise, when dipenuhi, then manfaat/penyerahan dicatat; tidak otomatis melunasi tagihan, mencatat kas atau mengaktifkan toko. Koreksi biaya dilakukan petugas kas dengan rujukan klaim.
- **AC-153 → US-36:** Given klaim Dipenuhi perlu dikoreksi, when petugas merekonsiliasi dengan alasan/bukti, then histori asli tetap ada, poin dikembalikan sekali setelah manfaat dibatalkan/dikembalikan dan stok hanya dipulihkan bila dapat digunakan kembali; retry tidak menggandakan pengembalian.

Batas baseline MVP: tanpa transfer/pembelian/pencairan/kedaluwarsa poin, migrasi statistik atau kredit retroaktif otomatis. Nominal, hadiah nyata, harga poin, anggaran dan kebijakan program perlu ditetapkan sebelum aktivasi.

## 16. Profil dan penghargaan tahunan — v2.8

Ketentuan berikut melengkapi FEAT-01/02 dan menambahkan FEAT-30. Batas field merupakan baseline rancangan; basis poin tahunan, nama resmi, zona, kelayakan, aturan seri dan hadiah tambahan belum disahkan. Implementasi/aktivasi mengikuti keputusan tersebut.

### US-37 → FEAT-01/02 — Profil dan izin field

As a member, I want to customize allowed personal fields so that my profile reflects me while official records remain controlled.

- **AC-154 → US-37:** Given Member masuk dengan klaim disetujui dan profil terhubung, when mengubah foto, nama panggilan, bio atau preferensi miliknya, then hanya field dalam daftar izin diperbarui; edit milik anggota lain atau field resmi ditolak di API tanpa perubahan parsial.
- **AC-155 → US-37:** Given Admin/pengelola memiliki penugasan yang sesuai, when memelihara profil klub atau data resmi pemain, then cakupan diperiksa dan perubahan diaudit; pengelola event tanpa delegasi komunitas tidak dapat mengedit profil klub atau peran anggota.
- **AC-156 → US-37:** Given peran Kapten dan UI Roster Admin dihapus, when request undang/ajukan roster atau penempatan pemain manual dicoba, then ditolak; susunan tim berasal dari sistem setelah RSVP anggota.
- **AC-157 → US-37:** Given pengguna termasuk Admin mengirim nilai rating, overall, achievement atau poin secara langsung, when request diproses, then ditolak; koreksi hanya melalui fakta sumber, verifikasi dan hitung ulang sistem berversi.
- **AC-158 → US-37:** Given tagihan tim, when anggota selain penanggung jawab atau petugas tanpa cakupan membuka bukti, then akses ditolak; pergantian penanggung jawab diaudit dan tidak otomatis membagikan bukti historis.

### US-38 → FEAT-30 — Peringkat tahunan

As a member, I want to see annual earned points and award status so that I understand my progress toward yearly recognition.

- **AC-159 → US-38:** Given basis loyalitas disahkan, when periode tahun dipilih, then total berasal dari kredit partisipasi sah pada periode itu dikurangi pembalikan sumber; saldo awal, reservasi dan penukaran reward tidak memengaruhi total tahunan.
- **AC-160 → US-38:** Given aturan belum disahkan atau sumber belum lengkap, when peringkat dibuka, then tampil Belum aktif atau Sementara dengan penjelasan; tidak ada pemenang final rekaan, dan data kosong dibedakan dari gagal muat.
- **AC-161 → US-38:** Given tahun berganti, when membuka tahun baru, then perolehan tahunan mulai dari sumber tahun baru; saldo loyalitas dan riwayat penghargaan tahun lalu tetap. Zona/periode terlihat dan batas waktu tidak mengikuti zona perangkat.
- **AC-162 → US-38:** Given hasil final sudah dipublikasikan, when profil penerima dibuka sesuai izin, then nama status, tahun dan tautan hasil tampil; rating privat tidak ikut dibuka dan badge tidak dapat diedit Member.

### US-39 → FEAT-30 — Finalisasi dan revisi penghargaan

As an authorized administrator, I want to publish system-calculated annual results so that awards remain verifiable and corrections are traceable.

- **AC-163 → US-39:** Given aturan periode lengkap, periode ditutup dan sumber terverifikasi, when petugas komunitas berwenang memfinalisasi, then sistem memilih poin tertinggi sesuai aturan seri tersimpan; Admin tidak memilih penerima manual. Tanpa peserta layak tidak ada penerima.
- **AC-164 → US-39:** Given finalisasi diulang atau dikirim bersamaan, when diproses, then hanya satu versi aktif penghargaan per periode dan penerima; sumber yang berubah membatalkan pratinjau lama dan meminta hitung ulang.
- **AC-165 → US-39:** Given koreksi sumber disahkan setelah publikasi, when dihitung ulang, then revisi dengan alasan, versi dan penerima sebelum/sesudah disimpan; publikasi ulang mengganti badge aktif tanpa menghapus histori.
- **AC-166 → US-39:** Given poin seri, when hasil diproses, then aturan yang ditetapkan sebelum periode berlaku; baseline usulan juara bersama, tanpa pemecah seri ad hoc atau pemilihan manual.

Inventaris v2.8: 30 fitur, 39 user story dan 166 AC; inventaris aktif v2.10 terdapat pada bagian 17. ID sebelumnya dipertahankan; AC-87 serta alur roster/tagihan diperbarui sesuai kewenangan baru.

### Penyelarasan pembagian tim v2.9

UI Roster Admin dihapus dari gambar aktif. Alur berlaku: RSVP individu → pengacakan otomatis berbasis skill → pratinjau keseimbangan → simpan/kunci → lihat susunan. Referensi antartim, undangan tim, acak murni dan penempatan manual dalam baseline lama tidak berlaku untuk alur ini. ID lama dipertahankan untuk ketertelusuran; bagian yang digantikan bukan persyaratan aktif.


## 17. Akses member — profil oleh Admin dan klaim terverifikasi (v2.10)

Sumber: Planning v2.10 bagian 18 dan persetujuan pengguna 15 November 2026. FEAT-01/02/04 melayani GOAL-01/05 dan PAIN-01/05. Metrik onboarding mengikuti definisi kohort tujuh hari, median waktu keputusan dan umur antrean pada Planning bagian 18; baseline belum diukur, target belum ditetapkan. Persetujuan klaim tidak dihitung sebagai RSVP mandiri pada KPI-01.

### US-40 → FEAT-01 — Klaim profil dan status

As a member, I want to claim the profile prepared by an administrator and track its approval so that I can access my own existing records.

- **AC-167 → US-40:** Given akun Aktif belum terhubung dan kode/tautan valid, when profil tujuan dibuka, then hanya nama tampilan, ID member dan avatar berizin tampil; kode invalid/kedaluwarsa/dicabut atau profil sudah terhubung memberi pesan netral tanpa kontak, tagihan atau daftar anggota.
- **AC-168 → US-40:** Given profil tujuan belum terhubung dan akun tidak memiliki klaim Menunggu, when Ini profil saya dipilih, then satu klaim Menunggu tercatat dengan akun, profil dan waktu; pengajuan ulang aksi yang sama mengembalikan klaim semula dan belum membuka akses pribadi.
- **AC-169 → US-40:** Given klaim Menunggu atau Ditolak, when pemohon membuka status atau mencoba data/tindakan member, then hanya status sendiri, alasan yang boleh dibaca, kontak Admin dan informasi publik tersedia; iuran, poin, statistik privat, edit profil, RSVP dan voting tidak tersedia.
- **AC-170 → US-40:** Given klaim Menunggu milik pemohon, when pembatalan dikonfirmasi, then klaim Dibatalkan tanpa mengubah profil; jika persetujuan sudah lebih dahulu tersimpan, tampilkan keputusan terbaru dan jangan melepas tautan secara otomatis.
- **AC-171 → US-40:** Given klaim disetujui, when akun memuat status terbaru, then profil dan histori lama terbuka sesuai izin dengan ID member tetap; tidak ada peserta, tagihan, suara, kredit poin atau penghargaan baru akibat penautan. Tujuan internal dipulihkan tanpa menjalankan RSVP otomatis.
- **AC-172 → US-40:** Given klaim Ditolak/Dibatalkan, when pemohon mengajukan lagi dengan kode valid setelah koreksi, then tercatat pengajuan baru berjejak tanpa menghapus keputusan lama; maksimal satu klaim Menunggu per akun dan tidak ada penggabungan otomatis karena nama/email sama.

### US-41 → FEAT-02/04 — Profil terkelola dan verifikasi

As an authorized administrator, I want to prepare member profiles, review ownership claims and record permitted administration before account linking so that club records remain complete and belong to the right member.

- **AC-173 → US-41:** Given petugas memiliki delegasi administrasi member, when profil minimum valid dibuat, then ID member tetap diterbitkan tanpa akun/password, status keanggotaan dan hubungan akun terpisah, kandidat duplikat dapat ditinjau tanpa merge otomatis; tautan/kode dapat dibuat, dicabut dan dibagikan manual.
- **AC-174 → US-41:** Given klaim Menunggu, petugas berhak bukan pemohon dan bukti kepemilikan telah diperiksa, when Setujui dan hubungkan dikonfirmasi dengan catatan verifikasi, then akun dan profil ditautkan bersama keputusan Disetujui, pelaku/waktu/audit; akun Nonaktif atau salah satu sudah terhubung menolak keputusan tanpa efek parsial.
- **AC-175 → US-41:** Given beberapa klaim menarget profil yang sama atau keputusan dilakukan bersamaan, when persetujuan disimpan, then hanya satu akun terhubung, klaim pesaing Menunggu menjadi Ditolak dengan alasan netral, dan versi usang tidak menimpa hasil. Penolakan manual wajib alasan untuk pemohon; catatan internal tetap privat.
- **AC-176 → US-41:** Given profil member belum terhubung, when petugas yang sesuai mencatat presensi, tagihan, pembayaran atau hasil, then sumber tetap memakai ID member dan aturan validasi/izin biasa; klaim berikutnya tidak menghitung ulang sebagai kontribusi baru. Poin mengikuti kelayakan keanggotaan saat event dan program aktif, bukan kepemilikan akun saat kredit.
- **AC-177 → US-41:** Given anggota layak sudah menyetujui partisipasi dan usia/kebijakan tercatat, when petugas kegiatan mendaftarkan profil tanpa akun, then satu peserta individu dibuat dengan pelaku serta sumber/waktu persetujuan, tunduk kuota/tenggat dan pemeriksaan skill yang sama; tim tetap dibentuk sistem. Tanpa persetujuan ditolak, Admin tidak memberikan suara voting atas nama member.
- **AC-178 → US-41:** Given pengguna tanpa delegasi member, when membuat profil, melihat antrean privat atau memutus klaim, then akses ditolak; petugas berwenang juga tidak dapat memutus klaimnya sendiri; pemberian peran tetap khusus superadmin dan Admin event tidak otomatis memperoleh delegasi komunitas.

### US-42 → FEAT-01/02 — Pemulihan dan koreksi hubungan akun

As an account owner, I want verified recovery and controlled account relinking so that I can regain access without losing my member history.

- **AC-179 → US-42:** Given pemilik tidak memiliki email pemulihan terverifikasi, when petugas member memeriksa kepemilikan melalui prosedur terpisah dan menerbitkan tautan reset, then tautan berumur terbatas/sekali pakai diserahkan melalui kanal yang telah diverifikasi; password ditetapkan pemilik, bukan dibaca Admin. Pemulihan akun petugas hanya oleh superadmin lain; reset berhasil mencabut sesi/token reset lama tanpa mengubah keanggotaan/klaim.
- **AC-180 → US-42:** Given pemilik sudah masuk dan mengautentikasi ulang akun, when menambahkan Google, email pemulihan atau username/password untuk akun Google-only, then kendali metode baru diverifikasi dan ditambahkan pada akun yang sama; kecocokan nama/email tidak menggabungkan akun, metode Google yang sudah dipakai akun lain ditolak, dan metode terakhir tidak dapat dilepas tanpa pengganti terverifikasi.
- **AC-181 → US-42:** Given salah taut/pergantian akun telah diverifikasi, when superadmin mengonfirmasi pelepasan dengan alasan dan dampak, then akses member serta delegasi yang berasal dari hubungan lama dicabut pada permintaan berikutnya, sesi terkait dicabut, ID/histori tetap, dan akun pengganti wajib mengajukan klaim yang ditinjau ulang. Suara/poin tidak dapat diduplikasi; superadmin aktif terakhir tidak boleh terputus tanpa pengganti.
- **AC-182 → US-42:** Given timeout, sesi habis, kode dicabut, izin berubah atau operasi bersamaan pada klaim/reset/penautan, when pengguna mencoba melanjutkan, then izin/status terbaru diperiksa dan hasil semula dipulihkan sebelum retry; tidak ada keputusan, tautan, reset atau perubahan akses sebagian/ganda.

NFR-02 mencakup kode klaim/token reset dan catatan verifikasi; nilai rahasia tidak dicatat pada audit umum. NFR-07 mencakup pembuatan profil, penerbitan/pencabutan kode, pengajuan/putusan, bantuan administrasi, pemulihan dan pelepasan tautan. NFR-08 mencakup semua aksi tersebut. Tidak ada persetujuan klaim massal, pencarian publik berdasarkan kontak, impor/merge massal atau kanal notifikasi baru dalam revisi ini.

Sebelum produksi: pemilik antrean, prosedur verifikasi dan pemulihan, masa berlaku/rate limit kode serta kanal penyerahan reset ditetapkan; parameter domain lama tetap mengikuti keputusan yang belum ditutup. Batas teknis numerik pada Details adalah usulan konfigurasi, bukan keputusan operasional final. Inventaris aktif: 30 fitur, 42 user story, 182 AC; ID historis tidak digunakan ulang.


## 18. Landing page komunitas — v2.11

Sumber: [Planning v2.11 bagian 19](./01-product-planning.md#19-landing-page-sebagai-pintu-masuk-komunitas--v211). FEAT-19 diperluas dengan dependensi FEAT-01/03/20/22/24/30, GOAL-03/04/07. AC-45–47 direvisi langsung; kebutuhan berikut melengkapi US-19.

- **AC-183 → US-19:** Given kegiatan publik Terbit/Berjalan tersedia, when blok Event aktif dimuat, then tampil nama, tanggal/zona, lokasi, status dan tautan detail; kegiatan Selesai/Dibatalkan/Draft tidak masuk, status Aktif tidak berarti pendaftaran masih terbuka.
- **AC-184 → US-19:** Given basis tahunan dan publikasi sudah disahkan, when top 3 dimuat, then nama tampilan/avatar berizin, peringkat, poin, tahun, basis, status serta waktu pembaruan sama dengan papan peringkat pada cakupan/versi yang sama; Admin tidak memilih nama atau mengisi poin manual.
- **AC-185 → US-19:** Given peserta layak kurang dari tiga, seri, atau publikasi belum tersedia, when preview dibuat, then tidak mengisi slot dengan pemain fiktif, seri tetap diberi peringkat sama, dan aturan pemotongan preview tidak mengubah hasil; aturan belum aktif, kosong dan gagal muat memiliki pesan berbeda.
- **AC-186 → US-19:** Given album/media publik tersedia, when galeri landing page dibuka, then hanya thumbnail berizin dengan judul/teks alternatif dan tautan album tampil; penarikan publikasi mencegah akses berikutnya termasuk berkas, dan ketiadaan foto tidak diganti foto anggota sintetis.
- **AC-187 → US-19:** Given sponsor aktif diterbitkan, when sponsorship ditampilkan, then nama/logo berizin mengikuti urutan publikasi, tautan hanya tersedia jika valid; sponsor kosong/nonaktif tidak diisi logo rekaan dan aksi Hubungi Admin mengikuti kontak resmi yang tersedia.
- **AC-188 → US-19:** Given landing page terbuka, when navigasi cepat dipilih, then Daftar pemain membuka direktori pemain, Daftar event membuka daftar kegiatan dan Papan peringkat membuka peringkat pemain dengan konteks tahun/basis yang sama; tidak menjalankan RSVP, membuka klasemen tim, atau meminta login untuk konten yang sudah publik.
- **AC-189 → US-19:** Given salah satu blok gagal dimuat atau izin ditarik, when halaman diperbarui, then blok lain tetap dapat digunakan, blok gagal menawarkan Coba lagi tanpa nilai nol palsu, dan konten yang tidak lagi publik disembunyikan; akun belum terhubung tetap hanya memperoleh informasi publik.
- **AC-190 → US-19:** Given layar sempit atau pengguna memakai keyboard, when menelusuri landing page, then seluruh bagian dan navigasi dapat dicapai dengan urutan logis tanpa konten tertutup navigasi tetap; status/angka dapat dibaca tanpa bergantung warna, foto atau hover.

### US-43 → FEAT-19/24 — Publikasi konten landing page

As an authorized community administrator, I want the landing page to reflect approved club content and calculated summaries so that visitors receive consistent information without duplicated editing.

- **AC-191 → US-43:** Given petugas memiliki delegasi komunitas, when profil/sponsor direvisi dan diterbitkan dengan pratinjau, then landing page memakai versi terbit dan menyimpan audit; draft tidak mengubah tampilan publik, pembatalan tidak menyimpan dan konflik versi meminta muat ulang.
- **AC-192 → US-43:** Given petugas tanpa delegasi atau upaya mengedit angka/top 3 langsung, when tindakan dicoba, then ditolak tanpa perubahan; koreksi statistik, media dan peringkat hanya melalui sumber berwenang masing-masing, timeout diperiksa statusnya sebelum pengulangan publikasi.

**Batas dan asumsi:** basis poin loyalitas tahunan masih usulan, mengikuti FEAT-30; tidak mengesahkan parameter/izin publik yang belum diputuskan. Total pemain adalah agregat member aktif seluruh komunitas yang ditayangkan tanpa data pribadi; daftar publik hanya profil yang diizinkan. Sebelum izin agregat disahkan, tampil Belum dipublikasikan. Event selesai sepanjang waktu dan event aktif saat ini hanya kegiatan publik. Foto/logo sponsor asli belum disediakan. Tidak mengubah rating privat atau alur klaim.

Inventaris v2.11: 30 ID fitur, 43 user story, 192 AC; termasuk ID historis, tanpa penggunaan ulang. Tidak ada layar tambahan.

## 19. Penyempurnaan tema — v2.12

Sumber: [Planning v2.12 bagian 20](./01-product-planning.md#20-keterbacaan-lintas-tema--v212). FEAT-25 / US-25 tetap; AC-71–73 berlaku bersama kriteria berikut. Tujuan: pilihan tampilan yang terbaca dan konsisten bagi semua pembaca tanpa kehilangan pekerjaan.

- **AC-193 → US-25:** Given pembaca publik, akun belum terhubung, anggota atau petugas membuka layar aktif, when mengakses Tema, then tersedia pilihan berlabel Terang/Gelap/Sesuai perangkat tanpa kewajiban login; pilihan terpilih dapat dikenali tanpa warna saja.
- **AC-194 → US-25:** Given kunjungan baru, preferensi hilang/tidak dikenali, atau preferensi sah tersimpan, when halaman pertama dimuat ulang, then kondisi pertama memakai Gelap dan kondisi kedua memakai pilihan tersimpan tanpa kilatan tema yang berlawanan pada tampilan awal dalam lingkungan yang didukung.
- **AC-195 → US-25:** Given Sesuai perangkat dipilih, when preferensi perangkat berubah selama halaman terbuka, then tema aktif mengikuti tanpa reload dan pilihan tetap Sesuai perangkat; Terang/Gelap eksplisit tidak berubah; bila preferensi tidak dapat dideteksi gunakan Gelap.
- **AC-196 → US-25:** Given form terisi, filter/scroll aktif, modal terbuka atau unggahan berjalan, when tema diganti, then nilai, fokus, posisi, dialog dan proses dipertahankan tanpa submit ulang, kehilangan berkas atau perubahan status bisnis.
- **AC-197 → US-25:** Given penyimpanan pilihan ditolak, when memilih tema, then tema tetap diterapkan selama sesi aplikasi aktif dan pesan “Tema diterapkan, tetapi tidak dapat disimpan di browser ini.” muncul nonblokir; reload tidak dijanjikan mempertahankannya dan aksi utama tetap tersedia.
- **AC-198 → US-25:** Given beberapa tab pada browser/situs yang sama, when pilihan berhasil disimpan dari salah satu tab, then tab lain mengikuti pilihan tersimpan terbaru tanpa pengulangan aksi bisnis; penghapusan pilihan kembali Gelap. Login/logout/pergantian peran mempertahankan preferensi browser tanpa mengubah hak akses atau menjanjikan sinkronisasi lintas perangkat.
- **AC-199 → US-25:** Given salah satu tema aktif, when memeriksa seluruh layar aktif, dialog, tabel, grafik, status dan kontrol, then state default/hover/pressed/selected/disabled/loading/error/success/focus tetap dapat dibedakan, aset foto/logo/bukti tidak diubah warnanya, dan label/angka grafik tetap terbaca; target kontras teks normal ≥4,5:1, teks besar ≥3:1 serta indikator kontrol/fokus yang relevan ≥3:1 terhadap warna bersebelahan.
- **AC-200 → US-25:** Given navigasi keyboard/pembaca layar atau preferensi pengurangan gerakan, when membuka pemilih tema, memilih opsi dan menutupnya, then label serta pilihan terbaca, fokus terlihat/tidak terjebak, Escape pada popover mengembalikan fokus ke pemicu, dan pergantian tema tidak memaksakan animasi; lebar 360/390/430 px dan desktop tetap memenuhi NFR-03/04.

**Batas:** seluruh layar aktif sampai SCR-42 tercakup; SCR-36 hanya jika modul aktif. Konten embed pihak ketiga mengikuti kemampuan penyedia, sementara bingkai/label/fallback aplikasi mengikuti tema. Pengaturan tema tidak mengubah akses privat statistik/bukti, alur klaim, rumus rating, transaksi, peringkat atau pengiriman pengingat.

Inventaris v2.12: 30 ID fitur, 43 user story, 200 AC termasuk ID historis; tidak ada penggunaan ulang ID atau layar baru.
