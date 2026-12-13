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

## ERD logis Asker FC

**Status: usulan untuk review.** Berdasarkan [SRS](./srs.md), [kriteria penerimaan PB](./product-backlog.md), dan model logis §1–8 di atas. Ini bukan skema PostgreSQL; `id` adalah calon PK logis. Entitas yang muncul kembali hanya membawa identitas. Garis menunjukkan kardinalitas histori, bukan jumlah versi aktif. Modelkan aturan aktif, transaksi dan akses secara terpisah dari garis ERD.

### Identitas dan akses

**Acuan:** A–B · §1.

```mermaid
erDiagram
    AKUN ||..o{ METODE_MASUK : memiliki
    AKUN ||..o{ TOKEN_PEMULIHAN : meminta
    AKUN ||..o{ DELEGASI : menerima
    AKUN ||..o{ KLAIM_PROFIL : mengajukan
    PROFIL_MEMBER ||..o{ KODE_KLAIM : menjadi_target
    KODE_KLAIM ||..o{ KLAIM_PROFIL : mendasari
    AKUN ||..o{ TAUTAN_PROFIL : memiliki_histori
    PROFIL_MEMBER ||..o{ TAUTAN_PROFIL : memiliki_histori
    KLAIM_PROFIL ||..o| TAUTAN_PROFIL : menghasilkan
    AKUN {
        id id PK
    }
    METODE_MASUK {
        id id PK
        id akun_id FK
    }
    TOKEN_PEMULIHAN {
        id id PK
        id akun_id FK
    }
    DELEGASI {
        id id PK
        id akun_id FK
    }
    KLAIM_PROFIL {
        id id PK
        id pemohon_id FK
        id kode_id FK
    }
    PROFIL_MEMBER {
        id id PK
    }
    KODE_KLAIM {
        id id PK
        id profil_id FK
    }
    TAUTAN_PROFIL {
        id id PK
        id akun_id FK
        id profil_id FK
        id klaim_id FK
    }
```

Tautan aktif unik pada masing-masing sisi; histori boleh banyak. Catat keputusan klaim, aktor dan pencabutan; tautan tidak memindahkan fakta milik profil. Pemeriksaan usia, persetujuan dan lingkup delegasi dirinci setelah kebijakan D-02/D-04.

### Kegiatan dan jadwal

**Acuan:** C, E–F · §2.

```mermaid
erDiagram
    SESI ||..o{ SESI_VERSI : memiliki
    SESI ||..o{ RSVP : menerima
    PROFIL_MEMBER ||..o{ RSVP : memesan
    AKUN ||..o{ RSVP : mengonfirmasi
    RSVP ||..o| PERSETUJUAN_BANTUAN : mencatat
    SESI ||..o{ ROSTER_VERSI : memiliki
    ROSTER_VERSI ||..o{ TIM_ROSTER : memuat
    TIM_ROSTER ||..o{ ANGGOTA_ROSTER : memuat
    PROFIL_MEMBER ||..o{ ANGGOTA_ROSTER : terdaftar
    ROSTER_VERSI ||..o{ JADWAL_VERSI : mendasari
    JADWAL_VERSI ||..o{ LAGA : menjadwalkan
    TIM_ROSTER ||..o{ LAGA : bermain
    TIM_ROSTER ||..o{ LAGA : bermain
    SESI ||..o{ PENUGASAN_PENGELOLA : membatasi
    AKUN ||..o{ PENUGASAN_PENGELOLA : menerima
    SESI {
        id id PK
    }
    SESI_VERSI {
        id id PK
        id sesi_id FK
    }
    RSVP {
        id id PK
        id sesi_id FK
        id profil_id FK
        id konfirmator_id FK
    }
    PROFIL_MEMBER {
        id id PK
    }
    AKUN {
        id id PK
    }
    PERSETUJUAN_BANTUAN {
        id id PK
        id rsvp_id FK
    }
    ROSTER_VERSI {
        id id PK
        id sesi_id FK
    }
    TIM_ROSTER {
        id id PK
        id roster_id FK
    }
    ANGGOTA_ROSTER {
        id id PK
        id tim_id FK
        id profil_id FK
    }
    JADWAL_VERSI {
        id id PK
        id roster_id FK
    }
    LAGA {
        id id PK
        id jadwal_id FK
        id tim_a_id FK
        id tim_b_id FK
    }
    PENUGASAN_PENGELOLA {
        id id PK
        id sesi_id FK
        id pengelola_id FK
    }
```

Usulan: setiap jadwal menunjuk roster terkunci; kedua tim laga harus berasal dari roster tersebut. Unik aktif (sesi, profil) pada RSVP, unik (versi roster, profil) pada anggota, unik pasangan kanonik per versi jadwal liga. Kuota diperiksa atomik; jeda bukan laga. Referensi aturan penilaian ditetapkan saat pembentukan tim. Nomor roster tidak unik secara global; lingkup tim resmi dan cara mempertahankan nomor historis masih terbuka. Skill privat tidak berasal dari rating (D-01).

### Presensi, hasil dan penilaian

**Acuan:** I–K · §3.

```mermaid
erDiagram
    SESI ||..o{ PRESENSI : mencatat
    PROFIL_MEMBER ||..o{ PRESENSI : diperiksa
    LAGA ||..o{ PARTISIPASI : mencatat
    PROFIL_MEMBER ||..o{ PARTISIPASI : berpartisipasi
    LAGA ||..o{ PENUGASAN_PENCATAT : membatasi
    AKUN ||..o{ PENUGASAN_PENCATAT : menerima
    LAGA ||..o{ HASIL_VERSI : memiliki
    LAGA ||..o{ FAKTA_GOL_ASSIST : mencatat
    PROFIL_MEMBER ||..o{ FAKTA_GOL_ASSIST : berkontribusi
    PROFIL_MEMBER ||..o{ PENALTI : menerima
    PROFIL_MEMBER ||..o{ KEBERATAN : mengajukan
    SESI ||..o{ PENILAIAN_VERSI : dinilai
    PENILAIAN_VERSI ||..o{ KONTRIBUSI_NILAI : menghitung
    PROFIL_MEMBER ||..o{ KONTRIBUSI_NILAI : memperoleh
    SESI {
        id id PK
    }
    PRESENSI {
        id id PK
        id sesi_id FK
        id profil_id FK
    }
    PROFIL_MEMBER {
        id id PK
    }
    LAGA {
        id id PK
    }
    PARTISIPASI {
        id id PK
        id laga_id FK
        id profil_id FK
    }
    PENUGASAN_PENCATAT {
        id id PK
        id laga_id FK
        id pencatat_id FK
    }
    AKUN {
        id id PK
    }
    HASIL_VERSI {
        id id PK
        id laga_id FK
    }
    FAKTA_GOL_ASSIST {
        id id PK
        id laga_id FK
        id profil_id FK
    }
    PENALTI {
        id id PK
        id profil_id FK
    }
    KEBERATAN {
        id id PK
        id profil_id FK
    }
    PENILAIAN_VERSI {
        id id PK
        id sesi_id FK
    }
    KONTRIBUSI_NILAI {
        id id PK
        id versi_id FK
        id profil_id FK
    }
```

Presensi per sesi/profil dan partisipasi per laga/profil adalah fakta terpisah; belum dicatat bukan absen. Pencatat yang ditugaskan dapat mengirim skor tetapi tidak otomatis berhak mengesahkan. Satu versi resmi aktif per laga dan per cakupan penilaian; histori tetap. Kontribusi menyimpan kategori dan asal fakta/versi; target FK lintas jenis fakta serta identitas laga lintas revisi masih terbuka. Klasemen hanya dari hasil resmi liga; sembilan kategori, overall, top skor dan akumulasi dibaca dari fakta/versi yang sah (R-01).

### Keuangan

**Acuan:** H · §4.

```mermaid
erDiagram
    PROFIL_MEMBER ||..o{ TAGIHAN : memiliki
    SESI o|..o{ TAGIHAN : memicu
    TAGIHAN ||..o{ BUKTI : menerima
    TAGIHAN ||..o{ PUTUSAN_BAYAR : ditinjau
    AKUN ||..o{ PUTUSAN_BAYAR : memutuskan
    PUTUSAN_BAYAR o|..o| ENTRI_KAS : menghasilkan
    ENTRI_KAS o|..o{ ENTRI_KAS : dikoreksi
    PROFIL_MEMBER {
        id id PK
    }
    TAGIHAN {
        id id PK
        id profil_id FK
        id sesi_id FK
    }
    SESI {
        id id PK
    }
    BUKTI {
        id id PK
        id tagihan_id FK
    }
    PUTUSAN_BAYAR {
        id id PK
        id tagihan_id FK
        id verifikator_id FK
    }
    AKUN {
        id id PK
    }
    ENTRI_KAS {
        id id PK
        id putusan_id FK
        id asal_id FK
    }
```

Jenis tagihan membedakan kewajiban sesi berbayar dari periode iuran manual: masing-masing unik per profil dan kewajiban. Entri kas boleh berasal dari selain putusan bayar; penerimaan punya maksimal satu efek penerimaan, penolakan tidak punya efek kas. Refund manual merujuk entri asal. Kardinalitas bukti–putusan belum ditetapkan; berkas bukti privat. RSVP, pembatalan, dan reward tidak otomatis mencatat kas.

### Pemilihan dan penghargaan

**Acuan:** L, P · §6.

```mermaid
erDiagram
    LAGA o|..o{ PEMILIHAN : menjadi_konteks
    PEMILIHAN ||..o{ SUARA : menerima
    PROFIL_MEMBER ||..o{ SUARA : memberikan
    PROFIL_MEMBER ||..o{ SUARA : dipilih
    PEMILIHAN ||..o{ HASIL_PEMILIHAN_VERSI : menghasilkan
    PERIODE_TAHUNAN ||..o{ PENGHARGAAN_VERSI : memiliki
    PENGHARGAAN_VERSI ||..o{ PENERIMA_PENGHARGAAN : mencatat
    PROFIL_MEMBER ||..o{ PENERIMA_PENGHARGAAN : menerima
    LAGA {
        id id PK
    }
    PEMILIHAN {
        id id PK
        id laga_id FK
    }
    SUARA {
        id id PK
        id pemilihan_id FK
        id pemilih_id FK
        id calon_id FK
    }
    PROFIL_MEMBER {
        id id PK
    }
    HASIL_PEMILIHAN_VERSI {
        id id PK
        id pemilihan_id FK
    }
    PERIODE_TAHUNAN {
        id id PK
    }
    PENGHARGAAN_VERSI {
        id id PK
        id periode_id FK
    }
    PENERIMA_PENGHARGAAN {
        id id PK
        id versi_id FK
        id profil_id FK
    }
```

Usulan: pemilihan MVP wajib punya laga, pemilihan bulanan wajib punya periode dan tanpa laga. Suara unik per pemilihan/profil; publikasi memakai hasil versi resmi, bukan pilihan individu. Seri dan tanpa suara tidak dipaksa menjadi satu pemenang. Versi penghargaan merujuk sumber yang ditinjau; revisi mengganti badge aktif tanpa menghapus penerima lama (D-05/D-07).

### Loyalitas dan reward

**Acuan:** O · §6.

```mermaid
erDiagram
    PROGRAM_VERSI ||..o{ LEDGER_POIN : mendasari
    PROFIL_MEMBER ||..o{ LEDGER_POIN : memiliki
    SESI o|..o{ LEDGER_POIN : menjadi_sumber
    LEDGER_POIN o|..o{ LEDGER_POIN : dibalik
    PROGRAM_VERSI ||..o{ KLAIM_REWARD : mengatur
    PROFIL_MEMBER ||..o{ KLAIM_REWARD : mengajukan
    KATALOG_REWARD ||..o{ KLAIM_REWARD : dipilih
    KATALOG_REWARD ||..o{ STOK_REWARD : memiliki
    KLAIM_REWARD ||..o| RESERVASI_REWARD : mengikat
    STOK_REWARD ||..o{ RESERVASI_REWARD : dicadangkan
    KLAIM_REWARD o|..o{ LEDGER_POIN : menghasilkan
    KLAIM_REWARD o|..o{ ENTRI_KAS : dirujuk
    PROGRAM_VERSI {
        id id PK
    }
    LEDGER_POIN {
        id id PK
        id program_id FK
        id profil_id FK
        id sesi_id FK
        id asal_id FK
        id klaim_id FK
    }
    PROFIL_MEMBER {
        id id PK
    }
    SESI {
        id id PK
    }
    KLAIM_REWARD {
        id id PK
        id program_id FK
        id profil_id FK
        id reward_id FK
    }
    KATALOG_REWARD {
        id id PK
    }
    STOK_REWARD {
        id id PK
        id reward_id FK
    }
    RESERVASI_REWARD {
        id id PK
        id klaim_id FK
        id stok_id FK
    }
    ENTRI_KAS {
        id klaim_id FK
    }
```

Usulan reservasi mengikat poin dan kuantitas stok sekaligus; klaim tersimpan membawa ketentuan historis. Kredit unik per kegiatan/profil yang layak memakai fakta partisipasi terverifikasi dan versi aturan historis, bukan per laga. Debit, pelepasan dan pembalikan direkam sekali per efek sah. Koreksi kekurangan saldo menahan klaim belum dipenuhi; tidak menghapus penyerahan. Koreksi biaya kas boleh merujuk klaim, tetapi pemenuhan tidak membuat entri kas otomatis (D-06).

### Pengingat, publikasi dan audit

**Acuan:** D, G, M–N, Q · §5, §7–8.

```mermaid
erDiagram
    JADWAL_VERSI ||..o{ PEKERJAAN_PENGINGAT : menargetkan
    PROFIL_MEMBER ||..o{ PEKERJAAN_PENGINGAT : dituju
    PEKERJAAN_PENGINGAT ||..o{ PERCOBAAN_KIRIM : dicoba
    KONTEN ||..o{ KONTEN_VERSI : memiliki
    KONTEN_VERSI ||..o{ REFERENSI_MEDIA : merujuk
    AKUN o|..o{ AUDIT_PERUBAHAN : tercatat
    JADWAL_VERSI {
        id id PK
    }
    PEKERJAAN_PENGINGAT {
        id id PK
        id versi_id FK
        id penerima_id FK
    }
    PROFIL_MEMBER {
        id id PK
    }
    PERCOBAAN_KIRIM {
        id id PK
        id pekerjaan_id FK
    }
    KONTEN {
        id id PK
    }
    KONTEN_VERSI {
        id id PK
        id konten_id FK
    }
    REFERENSI_MEDIA {
        id id PK
        id versi_id FK
    }
    AKUN {
        id id PK
    }
    AUDIT_PERUBAHAN {
        id id PK
        id pelaku_id FK
    }
```

Satu pekerjaan per versi jadwal/penerima/jenis; hasil tidak diketahui perlu rekonsiliasi, bukan retry buta. Persetujuan kanal diperiksa terpisah dari RSVP. Versi konten menyimpan status/audiens; pencabutan harus berlaku juga pada akses langsung. Agenda, direktori, galeri dan top 3 menggunakan proyeksi resmi; tema di browser. Audit menyimpan objek/versi, waktu, alasan dan perubahan relevan; bentuk referensi lintas modul masih terbuka. Jangan masukkan isi bukti atau pilihan suara ke log operasional.

### Ketertelusuran dan batas desain

| Kebutuhan | Lintasan fakta |
|---|---|
| KPI-01 | RSVP aktif/riwayat konfirmasi → profil unik dan jalur konfirmasi; pelaku saja tidak menentukan jalur. |
| KPI-02 | Penutupan peserta → publikasi jadwal pertama; interval aktif, jeda dan simulasi manual belum memiliki model yang disepakati (D-08). |
| KPI-03 | Laga selesai aktual → finalisasi hasil resmi pertama, termasuk laga selesai yang belum final pada penyebut. |
| KPI-04 | Peserta terdaftar ketika presensi ditutup → presensi eksplisit; snapshot atau rekonstruksi versi penutupan masih usulan. |
| KPI-05 | Semua putusan bayar → verifikator, waktu dan alasan jika ditolak. |

Penyebut nol berarti tidak berlaku. Selain register §9, keputusan struktural yang masih terbuka ialah identitas laga lintas revisi jadwal, cakupan tim untuk nomor roster, relasi bukti–putusan bayar, dan struktur asal fakta untuk penalti, keberatan, kontribusi nilai dan kredit poin. Laga pada diagram kegiatan mewakili rekaman penjadwalan; keterkaitan hasil/partisipasi ke ID tersebut adalah **usulan**, bukan keputusan bahwa revisi membuat laga bisnis baru. Rujukan audit dan data KPI tidak mengharuskan tabel terpisah untuk tiap indikator.

### Catatan pelaksanaan rencana ERD

| Langkah [rencana ERD](./rencana-erd.md) | Hasil dan batas pemeriksaan |
|---|---|
| 1–2 · Cakupan dan identitas | Tujuh kelompok di atas memetakan A–Q ke modul pemilik. Kalender dan statistik baca memakai sumber resmi; tema lokal dan berbagi manual tidak menambah entitas. |
| 3–4 · Relasi dan diagram | Setiap garis mencantumkan min–maks kedua ujung. Kunci penghubung ditampilkan; aturan keunikan bersyarat dan referensi yang belum diputuskan dijelaskan di luar diagram. Matriks dipadatkan ke diagram dan catatan modul agar tidak ada dua definisi relasi yang perlu dipelihara. |
| 5 · Uji baca | Klaim ulang tetap menuju ID profil; RSVP dua jalur berbagi kunci sesi/profil; pengingat terikat versi jadwal; efek kas terikat putusan; versi skor bukan sumber kredit; koreksi partisipasi memakai referensi entri asal; stok dan poin terhubung lewat reservasi; suara dipisah dari hasil publik; versi media dan penghargaan mempertahankan histori. Ini pemeriksaan desain, bukan uji transaksi, akses berkas, atau konkurensi. |
| 6 · Integrasi | ERD disematkan sebelum register keputusan agar bagian desain dan keputusan terbuka dapat dibaca bersama. Render visual bukan bukti bahwa relasi benar. |

## Data Dictionary

**Status:** draf logis untuk review, bukan skema fisik. Untuk nama field, calon PK/FK dan kardinalitas histori, gunakan indeks rujukan di bawah. Kemunculan ulang yang hanya memuat identitas bukan definisi tambahan. Bila diagram menampilkan relasi tanpa atribut FK, rujuk relasi logisnya saja: nama kolom dan pemetaan fisik **Belum diketahui**. Bila targetnya masih diperdebatkan, ikuti catatan pelengkap, bukan kemiripan nama field.

Tipe fisik, format serialisasi, nullabilitas fisik dan default kolom **Belum diketahui** bila tidak ada skema yang mendukungnya. Notasi `id` bukan tipe penyimpanan; kewajiban input dan kardinalitas logis bukan bukti `NOT NULL`. Untuk waktu, rujuk [konvensi usulan](#konvensi-implementasi--usulan-internal): bedakan instant, zona kegiatan dan batas periode bisnis; zona default **Perlu konfirmasi** (D-08). Tidak ada contoh nilai fisik yang ditetapkan tanpa format yang disepakati.

### Rujukan entitas dan field

- [Identitas dan akses](#identitas-dan-akses): `AKUN`, `METODE_MASUK`, `TOKEN_PEMULIHAN`, `DELEGASI`, `KLAIM_PROFIL`, `PROFIL_MEMBER`, `KODE_KLAIM`, `TAUTAN_PROFIL`.
- [Kegiatan dan jadwal](#kegiatan-dan-jadwal): `SESI`, `SESI_VERSI`, `RSVP`, `PERSETUJUAN_BANTUAN`, `ROSTER_VERSI`, `TIM_ROSTER`, `ANGGOTA_ROSTER`, `JADWAL_VERSI`, `LAGA`, `PENUGASAN_PENGELOLA`.
- [Presensi, hasil dan penilaian](#presensi-hasil-dan-penilaian): `PRESENSI`, `PARTISIPASI`, `PENUGASAN_PENCATAT`, `HASIL_VERSI`, `FAKTA_GOL_ASSIST`, `PENALTI`, `KEBERATAN`, `PENILAIAN_VERSI`, `KONTRIBUSI_NILAI`.
- [Keuangan](#keuangan): `TAGIHAN`, `BUKTI`, `PUTUSAN_BAYAR`, `ENTRI_KAS`.
- [Pemilihan dan penghargaan](#pemilihan-dan-penghargaan): `PEMILIHAN`, `SUARA`, `HASIL_PEMILIHAN_VERSI`, `PERIODE_TAHUNAN`, `PENGHARGAAN_VERSI`, `PENERIMA_PENGHARGAAN`.
- [Loyalitas dan reward](#loyalitas-dan-reward): `PROGRAM_VERSI`, `LEDGER_POIN`, `KLAIM_REWARD`, `KATALOG_REWARD`, `STOK_REWARD`, `RESERVASI_REWARD`.
- [Pengingat, publikasi dan audit](#pengingat-publikasi-dan-audit): `PEKERJAAN_PENGINGAT`, `PERCOBAAN_KIRIM`, `KONTEN`, `KONTEN_VERSI`, `REFERENSI_MEDIA`, `AUDIT_PERUBAHAN`.

Untuk detail yang tidak memiliki blok entitas sendiri, rujuk [§2 kegiatan](#2-kegiatan) untuk skill privat dan konfirmasi, [§3 hasil dan statistik](#3-hasil-dan-statistik) untuk baseline dan klasemen, serta [§8 kontrol operasional](#8-kontrol-operasional-dan-verifikasi-desain) dan [lintasan KPI-01–05](#ketertelusuran-dan-batas-desain) untuk pengukuran. Kalender, direktori dan top 3 membaca sumber resmi; tema browser dan berbagi manual tidak menambah entitas server.

### Pelengkap dan keputusan terbuka

Aturan yang sudah cukup terinci tetap di bagian rujukan. Pertanyaan berikut melengkapi rujukan tanpa menetapkan nama kolom baru. Status keputusan mengikuti [register §9](#9-register-keputusan-terbuka).

| Entitas atau detail | Definisi, batas atau konfirmasi yang diperlukan |
|---|---|
| Klaim profil, kode dan tautan | **Perlu konfirmasi** (D-02/D-04): bukti kepemilikan, usia, persetujuan, lingkup delegasi, masa berlaku dan batas percobaan. Riwayat akun–profil tidak menggantikan identitas pemilik fakta. |
| RSVP — jalur konfirmasi | Jalur mandiri/bantuan tidak dapat diturunkan dari identitas konfirmator saja. Kombinasi sesi/profil unik hanya untuk RSVP aktif; nama dan representasi field jalur di penyimpanan **Belum diketahui**. |
| Tim, anggota roster, laga | **Perlu konfirmasi**: tim mana yang menjadi lingkup nomor roster dan bagaimana nomor saat event final dipertahankan ([PB-49](./product-backlog.md#ac-pb-49))? Apakah laga memiliki identitas tetap lintas revisi? Target hasil/partisipasi ke rekaman penjadwalan masih **Usulan**. |
| Presensi, partisipasi, fakta dan kontribusi | **Perlu konfirmasi** (D-01/R-01): sumber/skala skill dan baseline, versi parameter termasuk seri/penalti/achievement, serta target asal penalti, keberatan dan kontribusi. Presensi sesi tidak menggantikan bukti partisipasi laga. |
| Tagihan, bukti, putusan dan kas | **Perlu konfirmasi** (D-04/D-05): satu bukti atau pengajuan berisi beberapa berkas sebagai target putusan? Apa tarif/periode/konsekuensi dan retensi bukti? Audit putusan tidak identik dengan efek kas; refund menelusuri transaksi asal. |
| Pemilihan, suara dan penghargaan | **Perlu konfirmasi** (D-05/D-07): kelayakan pemilih/calon, basis peringkat dan periode, seri, hadiah serta audiens. Pilihan individu privat; publikasi hasil tidak bergantung pada akses pembaca ke suara individu. |
| Ledger, klaim dan reservasi reward | **Perlu konfirmasi** (D-06): parameter versi program dan cara kredit menunjuk partisipasi terverifikasi. Pembalikan menunjuk entri asal; tautkan klaim ke ketentuan saat klaim, bukan nilai katalog terkini. |
| Pekerjaan, percobaan, konten dan media | **Perlu konfirmasi** (D-03/D-04/D-05/API-01): bukti persetujuan kanal, jatuh tempo, hasil provider, izin media/lokasi, retensi dan format kontrak. Tidak ada pemetaan status provider atau payload tanpa kontrak yang dapat diperiksa. |
| Audit dan KPI-02/KPI-04 | **Perlu konfirmasi** (D-08): instrumentasi interval aktif, jeda dan pembanding manual; snapshot peserta pada penutupan atau rekonstruksi versi. Waktu kalender bukan menit kerja aktif. |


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

### Catatan pelaksanaan Data Dictionary

Acuan: [rencana penyusunan](./rencana-data-dictionary.md). Catatan ini berada di luar bagian Data Dictionary.

| Langkah | Hasil pemeriksaan |
|---|---|
| 1 · Inventarisasi | Ketujuh blok Mermaid dijadikan indeks definisi acuan; pengulangan identitas disisihkan. A–Q dipetakan melalui kelompok ERD dan narasi §1–8, termasuk tampilan baca dan tema lokal. |
| 2 · Bukti | Diagram dan narasi dirujuk sebagai desain logis; SRS/PB sebagai bukti perilaku; skema fisik dan format provider tidak disimpulkan. |
| 3 · Bentuk | Rujukan dipakai untuk definisi yang sudah tersedia dan pelengkap hanya untuk detail yang belum jelas. Tidak ada kamus mandiri karena sumber dan konsumen saat ini dapat memakai SDD. |
| 4 · Penyusunan | Bagian disematkan setelah ERD; keputusan tetap di register. Detail penyimpanan belum dapat diverifikasi tanpa skema. |
| 5 · Uji baca | Lintasan di bawah diperiksa pada desain, bukan pada transaksi atau kontrol akses yang berjalan. |

- Klaim ulang: klaim → tautan → profil; perubahan tautan tidak memindahkan histori.
- Slot terakhir: konfirmasi mandiri/bantuan bertemu pada pasangan sesi/profil RSVP aktif; penguncian kuota bukan jaminan garis ERD.
- Jadwal direvisi: telusuri versi jadwal → pekerjaan → percobaan di [ERD pengingat](#pengingat-publikasi-dan-audit). [§5](#5-pengingat-dan-berbagi) menjadi acuan penghentian pekerjaan versi lama; FK versi saja tidak membuktikan pengiriman lama dibatalkan. Hasil/partisipasi lintas revisi masih menunggu keputusan identitas laga.
- [PB-24](./product-backlog.md#ac-pb-24): penugasan pencatat menunjuk laga dan akun, berbeda dari kewenangan pengelola mengesahkan.
- Pengulangan putusan bayar: [§4](#4-keuangan) dan [ERD keuangan](#keuangan) menelusuri tagihan → putusan → entri kas. Pengulangan keputusan yang sama tidak boleh menciptakan efek kas baru; relasi logis bukan bukti deduplikasi berjalan. Hubungan bukti–putusan belum difinalkan.
- Skor vs partisipasi: hasil berversi bukan dasar kredit; lintasan peserta terverifikasi ke kredit masih terbuka, pembalikan menunjuk entri asal.
- Stok terakhir: klaim, reservasi dan stok terpisah; atomisitas belum dibuktikan oleh dokumen.
- Voting: pasangan pemilihan/profil membatasi suara; hasil versi terpisah dari pilihan privat.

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
