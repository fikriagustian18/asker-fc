# Software Design Document — Asker FC

**Status:** draf teknis siap direview; bukan bukti implementasi atau hasil uji. Dasar: [HLSD](./hlsd.md), [PRD v2.12](./prd.md), [Product Planning v2.12](./product-planning.md), [SRS](./srs.md), [acceptance criteria PB](./product-backlog.md) dan [Mockup SRS](./mockup-srs.md).

## Ruang lingkup dan batas komponen

**Disepakati:** satu komunitas 18+, kegiatan rutin atau liga satu putaran. React + TypeScript menyajikan antarmuka; ASP.NET Core Web API menjalankan aturan dalam modular monolith; PostgreSQL menyimpan data resmi. Docker adalah pengemasan, bukan pilihan hosting. Multi-komunitas, gateway/tagihan otomatis, format tambahan, anak, undangan roster antartim, dan toko merchandise bukan alur aktif. Katalog penukaran reward bukan toko.

**Asumsi kerja:** 100–500 anggota dan koneksi internet. **Usulan desain:** komponen React mengelola state layar dan memanggil operasi aplikasi; backend memisahkan handler, logika domain dan akses PostgreSQL menurut modul pemilik. Modul tidak menulis tabel modul lain secara langsung; perubahan lintas modul memakai operasi internal pemilik dan satu transaksi bila perubahan resmi lokal harus atomik. Agregasi baca dapat memakai fakta resmi lintas modul tanpa membuat salinan yang diedit manual. Tidak diperlukan broker, cache eksternal atau layanan terpisah berdasarkan kebutuhan sekarang.

### Konvensi implementasi — usulan internal

- Identitas bisnis memakai ID stabil, bukan nama, email atau akun bila objeknya profil. State resmi berversi: perintah memeriksa versi yang ditinjau; histori dan versi aktif dipisahkan. Data relasional di bawah adalah rancangan logis, bukan migrasi atau kontrak publik.
- Dalam transaksi, periksa izin terbaru dan prasyarat, serialkan perubahan pada induk yang menentukan invariant, tulis perubahan, audit dan efek lokal, lalu commit. Gunakan constraint unik sebagai pertahanan terakhir. Operasi konkuren terkait memakai urutan kunci yang konsisten; transaksi gagal tidak meninggalkan efek parsial.
- Untuk perintah yang dapat diulang, usulkan identitas operasi terikat aktor, cakupan dan isi; ulangan yang cocok mengembalikan referensi hasil setelah pemeriksaan izin, bukan menjalankan ulang efek. Pemakaian ulang identitas dengan isi berbeda ditolak. Bila hasil simpan belum diketahui, UI menawarkan pemeriksaan status resmi sebelum mengulang. Konflik versi memuat ulang fakta yang boleh dilihat, bukan menimpa diam-diam.
- Audit terbatas menyimpan pelaku, objek/cakupan, waktu, alasan dan perubahan relevan. Log operasional memakai korelasi permintaan/pekerjaan dan hasil teknis, tanpa token, rahasia, pilihan suara atau isi bukti. Waktu disimpan sebagai instant bila berlaku, dengan zona kegiatan dipertahankan untuk tampilan, kalender dan jadwal; periode bisnis ditentukan dalam zona yang berlaku.
- **Kontrak API terbuka:** spesifikasi method/path, payload, kode respons dan versi HTTP belum ditemukan pada sumber proyek yang diperiksa. Nama operasi di bawah adalah kemampuan bisnis, bukan endpoint. Kontrak perilaku dirujuk ke SRS/PB; setelah spesifikasi tersedia, tautkan operasi dan versinya. Berbagi manual dan tema lokal tidak memerlukan endpoint aplikasi. Kontrak provider tidak disimpulkan dari kontrak bisnis.

## 1. Identitas dan akses

**Acuan:** [SRS A–B](./srs.md#a-akun-kewenangan-dan-profil), [PB-01–07](./product-backlog.md#ac-pb-01), [PB-49](./product-backlog.md#ac-pb-49). Operasi: masuk/pulih, delegasi, kelola profil, terbitkan kode, ajukan/putuskan klaim, koreksi salah taut. Modul ini menyediakan konteks akun, profil, status dan delegasi untuk semua modul.

| Aktor | Batas keputusan server |
|---|---|
| Publik / akun belum terhubung | Data terbit sesuai audiens; akun melihat status klaim sendiri, bukan histori target. |
| Member terhubung | Baca data sendiri sesuai izin; tindakan member memerlukan aktif. Member nonaktif yang akunnya aktif masih dapat membaca riwayat sendiri. |
| Pencatat / pengelola | Pengajuan hanya pada laga yang ditugaskan; finalisasi oleh pengelola yang berwenang. Penugasan kegiatan tidak memberi izin profil, kas atau reward. |
| Petugas profil, kas, reward / Superadmin | Masing-masing per delegasi dan cakupan. Superadmin mengelola penugasan dan tidak dapat mencabut Superadmin aktif terakhir. |

**Model usulan:** Akun, MetodeMasuk, ProfilMember, Delegasi, KodeKlaim, Klaim, Tautan dan TokenPemulihan. Indeks antrean menurut status/waktu; unik untuk identitas masuk terverifikasi dan masing-masing sisi tautan aktif. Profil dibuat petugas setelah pemeriksaan usia/persetujuan; dugaan duplikat ditinjau tanpa membuat salinan histori. Member mengedit foto, nama panggilan, bio dan preferensi yang diizinkan; petugas mengedit field resmi dengan audit dan pemeriksaan nomor roster dalam tim; nilai turunan hanya berubah melalui fakta sumber.

**Alur:** registrasi/login lokal atau Google tidak menciptakan profil; jangan menggabungkan akun karena identitas terlihat cocok. Kode sah membuka pengajuan menunggu, bukan tautan. Pemohon dapat membatalkan; petugas dapat menolak atau, setelah verifikasi, menautkan dalam transaksi yang memeriksa akun dan profil sama-sama bebas. Dua persetujuan bersaing menghasilkan paling banyak satu tautan; ulangan tidak membuat slot/tagihan/poin. Koreksi salah taut mencabut akses pada permintaan berikutnya, mempertahankan histori pada ID profil, dan membuka klaim ulang. Serialkan perubahan peran Superadmin agar dua pencabutan bersamaan tidak menghilangkan petugas terakhir. Reset email hanya ke kanal terverifikasi dengan token sekali pakai; jalur admin tetap tersedia, respons publik tidak mengungkap keberadaan akun.

**Terbuka:** D-02/D-04, termasuk format dan umur kode, batas percobaan, sesi, detail integrasi Google, email dan verifikasi bantuan.

## 2. Kegiatan

**Acuan:** [SRS C](./srs.md#c-siklus-sesi), [SRS E–F](./srs.md#e-rsvp-dan-pengunduran), [PB-08/09](./product-backlog.md#ac-pb-08), [PB-11–16](./product-backlog.md#ac-pb-11). Modul memiliki sesi, RSVP, skill privat, roster dan jadwal. Operasi: buat/salin, terbitkan/revisi/batalkan, konfirmasi/mundur, pratinjau/kunci tim, terbitkan jadwal.

**Model usulan:** Sesi dan konfigurasi, RSVP menurut sesi/profil, rekaman persetujuan bantuan, Skill, RosterVersi dan anggota roster, JadwalVersi dan Laga. Constraint unik RSVP aktif per sesi/profil dan profil per versi roster. Akses jadwal menurut sesi/versi dan mulai. Laga liga menyimpan pasangan tim dalam urutan kanonik agar pasangan tidak berulang per jadwal.

**Alur:** salin hanya konfigurasi ke draft baru; pengelola yang ditugaskan hanya menerbitkan konfigurasi valid. Kembali dari login/klaim membuka detail, bukan memesan slot. Saat konfirmasi, gunakan ID profil yang sama untuk jalur mandiri dan bantuan; bantuan mencatat aktor dan persetujuan. Kunci baris sesi, cek status pendaftaran, kuota dan RSVP aktif, lalu simpan satu slot; jika satu slot tersisa, hanya satu jalur menang. Pengunduran sebelum kunci melepas slot; setelahnya ditangani pengelola tanpa mutasi roster/hasil otomatis.

Setelah penutupan, validasi kelengkapan skill dan kapasitas sebelum membuat pratinjau. Hasil harus memuat peserta unik dan selisih jumlah maksimal satu serta memenuhi kebijakan keseimbangan yang disahkan. Acak ulang hanya pratinjau; tidak ada fallback acak murni atau pindah manual. Kunci terhadap versi input yang ditinjau. Koreksi beralasan menilai dampak jadwal dan partisipasi. Jadwal liga satu putaran memiliki satu laga per pasangan; periksa bentrok tim/lokasi dan kelayakan slot sebelum mengganti versi terbit. Jadwal tidak valid meninggalkan versi aktif. Pembatalan menutup RSVP, menghentikan pengingat lama, memberi status resmi ke kalender, dan membuka penanganan tagihan terdampak oleh Keuangan; histori tetap.

**Terbuka:** D-01 untuk skala/sumber skill dan toleransi; zona default dicatat pada D-08. Tidak memakai rating sebagai pengganti skill.

## 3. Hasil dan statistik

**Acuan:** [SRS I–K](./srs.md#i-presensi-partisipasi-dan-penalti), [PB-22–29](./product-backlog.md#ac-pb-22), [PB-51](./product-backlog.md#ac-pb-51). Operasi: catat/finalkan fakta peserta, verifikasi penalti dan keberatan, ajukan/finalkan/koreksi skor, finalkan penilaian, baca klasemen dan statistik. Mengonsumsi versi peserta, roster dan laga.

**Model usulan:** Presensi per sesi/profil; Partisipasi per laga/profil; FaktaGolAssist, Penalti dengan kategori/sumber, Keberatan, HasilVersi, PenilaianVersi, kontribusi turunan dengan ID fakta/versi dan kategori. Indeks menurut laga, profil/periode dan liga. Satu versi resmi aktif per objek; penilaian dan skor memiliki siklus sendiri.

**Alur:** RSVP bukan presensi, belum tercatat bukan absen, dan hadir bukan otomatis tampil di setiap laga. Verifikator memeriksa bukti penalti; keberatan pemilik tidak mengubah angka sebelum koreksi beralasan disahkan. Pencatat mengirim selesai aktual/skor untuk laga tugasnya; pengelola mengesahkan versi yang ditinjau. Diajukan, ditunda dan dibatalkan bukan 0–0. Gol/Assist belum lengkap ditandai; statistik/top skor memakai hanya gol sah dan izin/filter periode. Klasemen hanya untuk liga dan fakta final.

**Koreksi:** ganti kontribusi yang terpengaruh menggunakan identitas versi/fakta; pertahankan versi lama untuk audit. Perubahan skor saja mengganti, misalnya, klasemen dan kebobolan tanpa memberi kredit loyalitas baru. Perubahan partisipasi terverifikasi diteruskan ke Apresiasi dengan identitas fakta dan versi; pembalikan konsisten dengan koreksi tanpa pengulangan efek. Penilaian final terpisah dari skor final; ikuti kategori, formula, sumber dan achievement pada [PB-28/29](./product-backlog.md#ac-pb-28), bukan formula lain. Tampilan Event membandingkan yang tampil; Profil mengakumulasi perubahan poin mentah dari versi sah, bukan menjumlahkan nilai relatif event. Radar sembilan kategori dan daftar angka memakai satu data baca, skala 0–100 konsisten, overall terpisah, nilai hilang bukan nol. Pergantian tab mempertahankan pilihan event; filter tidak mengubah akumulasi atau izin.

**Terbuka:** R-01 untuk parameter penalti, sumber tak lengkap, seri klasemen serta parameter penilaian/achievement yang belum disahkan.

## 4. Keuangan

**Acuan:** [SRS H](./srs.md#h-tagihan-sesi-iuran-dan-verifikasi), [PB-19–21](./product-backlog.md#ac-pb-19). Operasi: terbitkan tagihan kegiatan/iuran, unggah bukti, putuskan, baca status privat/buku kas, catat biaya dan koreksi. Iuran tidak menunggu skor/foto; buku kas memerlukan izin tersendiri.

**Model usulan:** Tagihan dengan jenis dan sumber; unik per profil dan kewajiban sesi atau periode iuran. Referensi Bukti bergantung pada tagihan; Putusan dan EntriKas menyimpan sumber, pelaku dan waktu. Indeks tagihan per pemilik/periode dan antrean bukti menurut status. Simpan nilai mata uang secara eksak, bukan floating point.

**Alur:** sesi gratis tidak bertagih; sesi berbiaya memakai aturan, instruksi dan tenggat yang berlaku. Hanya pemilik berhak menyerahkan bukti dan petugas berwenang meninjau. Verifikasi akses juga pada permintaan berkas langsung. Kunci tagihan saat putusan; cek status/versi. Penerimaan mencatat putusan dan satu dampak kas dalam transaksi, dengan unik menurut sumber efek; penolakan menyimpan alasan dan tidak mencatat pemasukan. Bila dua petugas bertindak, putusan kedua tidak membuat efek tambahan. Koreksi/refund karena pembatalan ditangani manual dengan entri merujuk transaksi asal; pembatalan bukan bukti refund. Biaya lapangan tercatat terpisah; status bayar tidak mengubah RSVP.

**Terbuka:** D-04/D-05 untuk penyimpanan, retensi, tarif, periode dan konsekuensi; jangan menganggap reward otomatis membayar tagihan.

## 5. Pengingat dan berbagi

**Acuan:** [SRS G](./srs.md#g-distribusi-jadwal), [PB-17/18](./product-backlog.md#ac-pb-17). Berbagi di browser membuka WhatsApp dengan tautan resmi, tanpa pekerjaan pengiriman dan tanpa memberi izin baru.

**Usulan pengingat:** simpan PekerjaanPengingat menurut versi jadwal, penerima dan jenis pengingat, unik pada kombinasi itu, dengan indeks status/jatuh tempo. Saat jatuh tempo, ambil pekerjaan dengan klaim persisten terbatas waktu; cek versi aktif, sesi tidak batal, kelayakan dan opt-in terbaru sebelum mengirim. Versi usang atau opt-out menutup pekerjaan tanpa kirim. Panggilan provider di luar transaksi; simpan hasil dan referensi provider bila ada. Setelah restart, pekerjaan yang belum memulai kirim bisa dilanjutkan; bila kirim mungkin sudah terjadi, pindah ke status perlu rekonsiliasi, bukan langsung kembali ke antrean. Pengiriman terkonfirmasi tidak diulang. Jika provider tidak bisa memastikan hasil, tahan retry otomatis sampai kebijakannya ditetapkan.

**Terbuka:** D-03 untuk scheduler, provider, persetujuan, template, biaya, waktu kirim dan rekonsiliasi. Tidak menjanjikan pengiriman tepat sekali.

**Pemeriksaan PB-18:** RSVP bukan persetujuan kanal. Kandidat penerima harus masih terkonfirmasi, memiliki nomor, dan menyetujui kanal. Pesan memuat sesi, waktu/zona, lokasi dan tautan resmi; nomor tidak muncul pada data publik. Petugas dapat membaca status/alasan gagal tanpa mengubah RSVP. **Usulan:** simpan status mengirim dan identitas percobaan sebelum panggilan; hanya pemegang klaim yang masih sah dapat memulai percobaan. Terapkan hasil berulang atau terlambat tanpa menurunkan status berdasarkan bukti yang lebih lama. Uji revisi jadwal serta opt-out sebelum kirim; panggilan yang sudah dimulai tidak dijanjikan bisa ditarik kembali.

## 6. Apresiasi

**Acuan:** [SRS L](./srs.md#l-voting-dan-apresiasi), [SRS O–P](./srs.md#o-loyalitas-dan-reward), [PB-30/52](./product-backlog.md#ac-pb-30), [PB-38–42](./product-backlog.md#ac-pb-38), [PB-47/48/50](./product-backlog.md#ac-pb-47). Modul memiliki pemilihan, versi program, saldo/stok dan publikasi tahunan.

- **Voting:** pemilihan MVP per laga dan bulanan per periode. Buka setelah kebijakan eligibility tersedia; periksa pemilih terhubung, calon dan jendela pemilihan; unik pada pemilihan/profil. Tidak ada suara wakil. Tutup dan hitung suara sah; bedakan pemenang, seri dan tanpa suara. Publikasi berizin dan revisi beralasan mempertahankan histori; pilihan individual privat, tidak menjadi bonus rating. Direktori/profil membaca hasil terbit dalam konteks laga/periode.
- **Loyalitas:** versi program lengkap diaktifkan atau dijeda oleh petugas reward berwenang; aturan lama tetap untuk klaim yang telah dibuat. Ledger per profil memiliki referensi fakta partisipasi dan versi aturan/efek unik; profil tanpa akun dapat memperoleh kredit. Pembalikan merujuk entri asal. Baca saldo, cadangan dan histori hanya sesuai izin; jangan konversi skill, rating, voting atau klasemen.
- **Reward:** model Katalog, Stok, Klaim dan Reservasi. Konfirmasi mengunci saldo profil dan stok dalam urutan tetap; cek ulang sumber, program, saldo tersedia dan stok sebelum reservasi atomik. Dua klaim untuk saldo/stok terakhir tidak sama-sama berhasil. Ditahan tidak dapat dipenuhi; pemilik dapat membatalkan sebelum dipenuhi atau petugas menolak dengan alasan, melepas reserve sekali. Konfirmasi penyerahan mengubah reservasi menjadi debit dan konsumsi stok sekali. Klaim dipenuhi tidak dibatalkan mandiri; rekonsiliasi menyimpan histori, membalik poin sekali dan memulihkan stok hanya jika dapat dipakai. Koreksi fakta setelah pemenuhan tidak menghapus penyerahan; jika saldo negatif, itu bukan utang uang. Gratis main bukan efek kas otomatis.
- **Tahunan:** simpan periode, versi sumber, pratinjau dan publikasi resmi. Perubahan sumber membatalkan pratinjau usang. Finalisasi mengecek versi dan aturan seri yang berlaku sebelum periode; revisi menyimpan alasan dan penerima sebelum/sesudah. Publikasi baru mengganti badge aktif tanpa menghapus histori. Publikasi membaca versi resmi berizin, bukan pratinjau.

**Terbuka:** D-05/D-06/D-07 untuk eligibility, nominal, periode/zona, stok dan petugas, basis tahunan, seri, izin dan hadiah.

**Koreksi partisipasi dan klaim berjalan (PB-38/48):** pakai versi program historis dan satu kredit per kegiatan/profil yang memenuhi syarat, bukan per laga. **Usulan transaksi:** ketika fakta sah dikoreksi, kunci saldo profil sebelum membalik kredit dan evaluasi klaim belum dipenuhi. Klaim yang kekurangan saldo menjadi Ditahan; pemenuhan memakai kunci yang sama dan memeriksa ulang status, sumber serta saldo. Petugas hanya mengembalikan klaim ke Menunggu ketika sumber dan saldo cukup, atau menolak dengan alasan. Klaim yang sudah Dipenuhi tetap tercatat; saldo negatif hasil koreksi ditampilkan sebagai selisih poin, bukan tagihan. Verifikasi bahwa ulangan koreksi tidak menahan atau membalik dua kali, dan bahwa pemenuhan tidak bisa lolos setelah klaim ditahan.

## 7. Publikasi, kalender dan tema

**Acuan:** [SRS D](./srs.md#d-penemuan-sesi-dan-informasi-publik), [SRS M–N](./srs.md#m-media-dan-konten-komunitas), [PB-10](./product-backlog.md#ac-pb-10), [PB-31–37](./product-backlog.md#ac-pb-31) dan [Design System](./design-system.md).

| Tampilan | Sumber dan aturan |
|---|---|
| Agenda, kalender, detail | Kegiatan menyediakan versi terbit, lokasi dan zona. Agenda aktif mengecualikan draft/selesai/batal; Aktif tidak berarti RSVP terbuka. Navigasi tidak memesan slot. |
| Direktori dan agregat | Identitas menyediakan proyeksi profil berizin dan hitungan profil aktif unik termasuk belum terhubung; hitungan tidak membuka profil privat. |
| Galeri, highlight, sponsor dan kontak | Publikasi memiliki versi draft/terbit/ditarik. Petugas meninjau izin dan pratinjau; penarikan mencabut akses media langsung, bukan sekadar menyembunyikan kartu. |
| Top 3 | Apresiasi menyediakan penghargaan resmi sesuai versi dan audiens yang sama. Jika kosong/gagal, blok itu menampilkan status sendiri tanpa menghalangi agenda. |

**Usulan:** model KontenVersi dan ReferensiMedia, indeks jenis/status terbit; aplikasi memeriksa akses sebelum membuka media. Mekanisme provider harus mendukung pencabutan sesuai kebutuhan; tautan yang tak bisa dicabut tidak boleh diperlakukan sebagai bukti kontrol tersebut. Peta/highlight mengikuti tautan terbit, bukan sinkronisasi atau impor otomatis.

Tema memakai pilihan lokal per browser/origin tanpa login/API: Gelap jika belum memilih, Terang atau Gelap eksplisit, dan ikuti perangkat hanya saat opsi itu dipilih. Terapkan tema pada elemen akar tanpa memasang ulang form; kegagalan persistensi mempertahankan pilihan dalam sesi, fokus, formulir dan unggahan, tanpa mengulang aksi.

**Terbuka:** D-04/D-05/D-07 untuk media, peta, izin aset dan top 3.

## 8. Kontrol operasional dan verifikasi desain

[HLSD §8](./hlsd.md), [SRS Q](./srs.md#q-pengukuran-kontrol-dan-operasi), [PB-43–46](./product-backlog.md#ac-pb-43). Berikut skenario yang harus diverifikasi saat implementasi, bukan hasil uji.

| Rujukan | Bukti yang diharapkan |
|---|---|
| NFR-01/02 | Ulang akses langsung setelah delegasi dicabut; bukti privat, foto ditarik, skill dan pilihan suara tidak bocor. Periksa pembatasan percobaan dan perlindungan saat transit/penyimpanan sesuai sensitivitas. |
| NFR-03/04 | Dari 360 px hingga desktop, kedua tema: semua layar aktif, keyboard, fokus, label, kontras, status bukan hanya warna, tanpa scroll horizontal halaman; pembaca layar dapat membaca angka radar. Ambang kontras 4,5:1 teks normal dicatat sebagai usulan HLSD. |
| NFR-05 | Uji baca landing/jadwal, perebutan slot dan finalisasi/koreksi. Rekonsiliasi jumlah resmi dan ukur p95 baca/simpan terpisah, di luar unggahan/provider. Usulan HLSD: 500 akun, 50 pengguna bersamaan selama 15 menit, p95 baca ≤2 detik dan simpan ≤3 detik. |
| NFR-06 | Latih pemulihan PostgreSQL dan berkas; cocokkan referensi dan lanjutkan pekerjaan tanpa efek ulang. Catat kehilangan/durasi aktual; backup harian, RPO ≤24 jam, RTO ≤4 jam masih usulan. Gunakan health checks/logging untuk kegagalan backend dan pekerjaan; kepemilikan operasi terbuka. |
| NFR-07/08 | Periksa audit dan status simpan tak diketahui; ulang skenario klaim profil, pembayaran, koreksi hasil dan reservasi yang bersaing. Tidak ada efek sah ganda atau versi lama menimpa versi aktif. |
| NFR-09 | Perangkat dengan zona berbeda melihat label zona kegiatan; perubahan versi menghasilkan waktu benar pada kalender/pengingat. Asia/Jakarta masih usulan default. |

**Pilot:** hitung RSVP mandiri dari peserta konfirmasi unik, menit aktif pengelola tanpa jeda dibanding simulasi manual, proporsi laga final ≤15 menit dari semua laga selesai aktual, presensi eksplisit dari peserta saat ditutup, dan keputusan bayar lengkap dari semua keputusan. Penyebut nol berarti tidak berlaku. Gunakan catatan resmi; target pilot dan instrumentasi tambahan belum disahkan.

## 9. Register keputusan terbuka

| ID | Keputusan dan bagian yang tertahan |
|---|---|
| D-01 | Sumber/skala skill dan toleransi; aturan pembagian produksi. |
| D-02 | Pembuktian kepemilikan, kode dan batas percobaan, antrean/petugas pengganti, reset bantuan, sesi dan detail pengaitan Google; operasional identitas. |
| D-03 | Scheduler/provider, biaya, jadwal kirim, persetujuan, template dan rekonsiliasi; otomasi pengingat, bukan berbagi. |
| D-04 | Hosting, UI/build/render, email/berkas, retensi, penghapusan, pemulihan dan penanggung jawab; platform dan kontrol provider. |
| D-05 | Eligibility voting, tarif/periode/konsekuensi, lokasi/peta, izin media dan aset; parameter komunitas. |
| D-06 | Aktivasi, periode/zona, nominal, stok, petugas dan anggaran; versi program loyalitas. |
| D-07 | Basis, periode, seri, finalisasi, audiens dan hadiah; publikasi tahunan. Basis loyalitas belum disepakati. |
| D-08 | Baseline, target, instrumentasi dan privasi; zona default dan target operasional masih usulan. |
| R-01 | Penalti, sumber tidak lengkap, seri klasemen, parameter penilaian/achievement yang belum disahkan; rinci hanya setelah aturan dikonfirmasi. |
| API-01 | Spesifikasi HTTP aplikasi serta kontrak integrasi yang dapat diperiksa; tidak menahan desain domain, tetapi menahan binding endpoint dan provider. |

## 10. Catatan pelaksanaan rencana

| Langkah yang dikerjakan | Bukti dan batas hasil |
|---|---|
| Petakan kebutuhan dan batas kontrak | Konvensi lintas modul dan tabel di bawah; SRS/PB menjadi kontrak perilaku, bukan HTTP. |
| Tetapkan identitas dan kegiatan, lalu susun konsumen | §1 memuat klaim bersaing dan koreksi salah taut; §2 memuat perebutan slot lintas jalur, kunci dan pembatalan. §3–5 menggunakan fakta sumber yang relevan tanpa membuat kas menunggu skor. |
| Telusuri efek perubahan | §2/§5/§7 menghubungkan jadwal dengan kalender/pengingat; §3/§6 membedakan koreksi skor dan partisipasi; §4 menelusuri putusan ganda dan refund manual. |
| Periksa cakupan dan kelayakan | §8 memetakan NFR; §9 membatasi bagian yang tertahan. R-01 ditambahkan dari kebutuhan SRS/PB agar konfigurasi penilaian/klasemen tidak dianggap lengkap. Tidak ada implementasi, migrasi, kontrak HTTP baru atau pengujian runtime dalam langkah ini. |

### Review pelaksanaan dan koreksi

| Kriteria rencana | Bukti, deviasi dan dampak |
|---|---|
| Perilaku inti dan konkurensi | §1–4 mencakup salah taut, perebutan slot lintas jalur, koreksi skor vs. partisipasi, dan putusan bayar ganda. §7 mencakup agenda, top 3, kegagalan per blok dan tema lokal. Bukti berupa desain, bukan hasil eksekusi skenario. |
| Penelusuran kontrak dan AC | Indeks awal hanya mengelompokkan PB, bukan bukti validasi setiap AC. Dua gap yang ditemukan diperbaiki pada §5 ([PB-18](./product-backlog.md#ac-pb-18): hasil terlambat/berulang tidak menurunkan status) dan §6 ([PB-38](./product-backlog.md#ac-pb-38) / [PB-48](./product-backlog.md#ac-pb-48): kekurangan saldo menahan klaim berjalan sebelum pemenuhan). Pengelompokan tetap sebagai indeks navigasi; tidak diklaim sebagai review AC menyeluruh. |
| Dependensi dan urutan aktual | Dokumen membuktikan hubungan desain antar modul, tetapi tidak merekam waktu setiap tahap; urutan kronologis tidak dapat diverifikasi dari dokumen saja. |
| Pekerjaan tersisa | API-01 dan parameter terbuka tetap dicatat di §9. Validasi implementasi, uji runtime, dan kesiapan produksi tidak dinilai pada review pelaksanaan dokumen ini. |

### Indeks ketertelusuran backlog

Rentang di bawah menunjuk AC asli, bukan menggantikannya; setiap bagian desain menjadi rujukan skenario sukses/konflik untuk kelompok PB terkait.

| PB | Rujukan desain |
|---|---|
| 01–07, 49 | [§1](#1-identitas-dan-akses): login/reset, kewenangan, profil, kode, tautan, koreksi. |
| 08–09, 11–16 | [§2](#2-kegiatan): draft/status, RSVP mandiri/bantuan, pengunduran, skill/roster, jadwal. |
| 17–18 | [§5](#5-pengingat-dan-berbagi): tautan dan pengiriman berversi. |
| 19–21 | [§4](#4-keuangan): bukti, biaya sesi, iuran/kas. |
| 22–29, 51 | [§3](#3-hasil-dan-statistik): fakta peserta, penalti, skor/klasemen, penilaian dan radar. |
| 30, 38–42, 47–48, 50, 52 | [§6](#6-apresiasi): voting dan hasil, program/ledger, klaim/penyerahan, tahunan dan riwayat. |
| 10, 31–37 | [§7](#7-publikasi-kalender-dan-tema): agenda, konten, agregat, top 3 dan tema. |
| 43–46 | [§8](#8-kontrol-operasional-dan-verifikasi-desain): pilot, audit, beban dan pemulihan. |
