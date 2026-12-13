# Software Requirements Specification — Asker FC

Bagian yang tersedia: Proses. Dasar kebutuhan: [PRD v2.12](./prd.md). ID PB mengacu pada [backlog dan acceptance criteria](./product-backlog.md); spesifikasi layar berada di [Mockup SRS](./mockup-srs.md).

## 1. Ruang lingkup

MVP satu komunitas, termasuk iuran manual dan katalog reward. Multi-komunitas, pembayaran terintegrasi/tagihan otomatis, format tambahan, partisipasi anak, undangan roster antartim, dan toko merchandise bukan proses aktif.

## 2. Proses

Sesi diterbitkan → peserta memperoleh slot → tim dikunci → jadwal diterbitkan → kegiatan dan pencatatan berlangsung → hasil resmi dan turunannya. Pembayaran, iuran, konten, dan tema tidak membentuk tahapan wajib berurutan. Resume dari detail sesi tidak memesan slot; skor final bukan penilaian final dan RSVP bukan presensi.

### A. Akun, kewenangan, dan profil

**Rujukan:** [PB-01](./product-backlog.md#ac-pb-01), [PB-02](./product-backlog.md#ac-pb-02), [PB-03](./product-backlog.md#ac-pb-03), [PB-04](./product-backlog.md#ac-pb-04), [PB-49](./product-backlog.md#ac-pb-49).

Pengguna membuat atau mengakses akun lewat username/password atau Google tanpa membuat profil member. Pemulihan dan perubahan metode masuk menggunakan metode terverifikasi; identitas yang tampak cocok tidak digabung otomatis. Superadmin memberi dan mencabut delegasi sesuai cakupan; pengelola sesi tidak otomatis memperoleh kewenangan komunitas, kas, atau reward.

Petugas berwenang membuat profil ber-ID tetap, mencatat pemeriksaan usia/persetujuan, dan meninjau dugaan duplikat tanpa menggandakan histori. Profil dapat dipakai sebelum ada akun. Pemilik terhubung mengedit hanya foto, nama panggilan, bio, dan preferensi yang diizinkan. Petugas berwenang memelihara field resmi dengan audit dan pemeriksaan nomor roster dalam tim, tanpa mengubah histori event final. Rating, overall, achievement, dan poin dikoreksi melalui fakta sumber, bukan edit langsung.

### B. Klaim dan koreksi tautan

**Rujukan:** [PB-05](./product-backlog.md#ac-pb-05), [PB-06](./product-backlog.md#ac-pb-06), [PB-07](./product-backlog.md#ac-pb-07).

```mermaid
flowchart TD
    A["Petugas menerbitkan kode; pemohon masuk dan mengajukan klaim"] --> B{"Kode dan pengajuan dapat diproses?"}
    B -->|Tidak sah atau dicabut| C["Tidak ada tautan"]
    B -->|Ya| D["Klaim menunggu; pemohon dapat melihat status"]
    D -->|Pemohon membatalkan| E["Klaim batal tanpa tautan"]
    D -->|Petugas memverifikasi| F{"Keputusan dan ketersediaan tautan"}
    F -->|Ditolak| G["Catat keputusan tanpa membuka histori"]
    F -->|Konflik akun atau profil| C
    F -->|Disetujui tanpa konflik| H["Tautkan satu akun ke profil yang sama"]
    H -->|Salah taut dikonfirmasi| I["Cabut akses keliru dengan alasan; histori tetap; klaim ulang tersedia"]
```

Persetujuan berulang atau bersamaan tidak membuat tautan, slot, tagihan, atau poin ganda. **Perlu konfirmasi:** pemilik antrean, prosedur verifikasi/pemulihan, masa berlaku kode, batas percobaan, dan kanal reset.

### C. Siklus sesi

**Rujukan:** [PB-08](./product-backlog.md#ac-pb-08), [PB-09](./product-backlog.md#ac-pb-09).

Petugas membuat atau menyalin draft tanpa transaksi lama dan menugaskan pengelola. Pengelola melengkapi konfigurasi; draft yang tidak valid tidak diterbitkan. Untuk revisi atau pembatalan, pengelola meninjau dampak sebelum konfirmasi. Versi terbit menjadi rujukan resmi; pembatalan menghentikan pendaftaran baru serta memicu penanganan jadwal, pengingat, dan tagihan yang terdampak tanpa menghapus histori.

### D. Penemuan sesi dan informasi publik

**Rujukan:** [PB-10](./product-backlog.md#ac-pb-10), [PB-33](./product-backlog.md#ac-pb-33), [PB-34](./product-backlog.md#ac-pb-34).

Pengunjung membuka landing, kalender, atau daftar event lalu melihat detail publik, termasuk lokasi, zona, dan status. Blok agenda aktif tidak menampilkan Draft, Selesai, atau Dibatalkan. Status Aktif bukan bukti bahwa RSVP terbuka. Direktori dan agregat hanya memakai data yang diizinkan. Galeri memakai media terbit; top 3 mengambil penghargaan resmi yang boleh ditampilkan. Blok kosong atau gagal ditandai sendiri tanpa menghalangi bagian lain. Diagram tidak diperlukan untuk jalur baca ini.

### E. RSVP dan pengunduran

**Rujukan:** [PB-11](./product-backlog.md#ac-pb-11), [PB-12](./product-backlog.md#ac-pb-12), [PB-13](./product-backlog.md#ac-pb-13).

```mermaid
flowchart TD
    A["Permintaan slot untuk sesi terbit"] --> B{"Pendaftaran terbuka?"}
    B -->|Tidak| C["Tidak menambah RSVP"]
    B -->|Ya, dibantu petugas| D["Periksa kewenangan, profil individu, dan persetujuan"]
    B -->|Ya, mandiri| E["Periksa akun dan profil terhubung"]
    D --> F{"Syarat jalur terpenuhi, slot tersedia, dan tidak duplikat?"}
    E --> F
    F -->|Tidak| C
    F -->|Ya| G["Catat satu RSVP dan pelaku konfirmasi"]
    G -->|Ada pengunduran| H{"Roster terkunci?"}
    H -->|Belum| I["Batalkan RSVP dan lepaskan slot"]
    H -->|Sudah| J["Arahkan ke pengelola; jangan ubah roster atau hasil otomatis"]
```

Member dapat kembali dari masuk/klaim ke detail sesi. Kuota diperiksa saat konfirmasi, termasuk ketika dua jalur berebut slot terakhir.

### F. Pembagian tim dan jadwal

**Rujukan:** [PB-14](./product-backlog.md#ac-pb-14), [PB-15](./product-backlog.md#ac-pb-15), [PB-16](./product-backlog.md#ac-pb-16).

```mermaid
flowchart TD
    A["Pengelola menyiapkan peserta, kapasitas, dan skill"] --> B{"Input valid?"}
    B -->|Tidak| C["Tampilkan kendala; jangan gunakan acak murni"]
    B -->|Ya| D["Susun pratinjau dan periksa keunikan, kapasitas, serta keseimbangan"]
    D --> E{"Susunan memenuhi syarat?"}
    E -->|Tidak| C
    E -->|Ya, acak ulang| D
    E -->|Ya, pengelola membatalkan| F["Pertahankan versi tersimpan"]
    E -->|Ya, pengelola mengunci| G["Roster terkunci tersedia untuk jadwal"]
    G --> H["Susun jadwal menurut format dan periksa konflik"]
    H --> I{"Jadwal layak?"}
    I -->|Tidak| J["Tampilkan kendala; jangan timpa jadwal lama"]
    I -->|Ya, pengelola menerbitkan| K["Jadwal resmi dengan zona kegiatan"]
    K -->|Revisi diperlukan| L["Pengelola meninjau dampak revisi"]
    L --> H
```

Tidak ada pemindahan pemain manual pada pratinjau. Koreksi roster terkunci memerlukan alasan dan tinjauan dampak jadwal/partisipasi. Saat tim dibentuk, versi aturan/baseline event menjadi acuan penilaian. Liga satu putaran berisi n(n−1)/2 pasangan unik; tim ganjil mendapat jeda, bukan laga palsu. Persahabatan tidak membuat klasemen liga. Periksa benturan tim/lapangan serta slot, durasi, jeda, dan istirahat minimum.

**Perlu konfirmasi:** sumber/skala skill dan toleransi keseimbangan.

### G. Distribusi jadwal

**Rujukan:** [PB-17](./product-backlog.md#ac-pb-17), [PB-18](./product-backlog.md#ac-pb-18).

Tautan WhatsApp menunjuk halaman resmi tanpa memintas izin baca. Saat pengingat jatuh tempo, sistem memeriksa versi jadwal yang berlaku, status sesi, kelayakan penerima, dan preferensi kanal. Versi lama atau sesi batal tidak dikirim. Pengingat yang sudah dikirim untuk penerima dan versi yang sama tidak dikirim ulang. Catat hasil pengiriman.

**Perlu konfirmasi:** penyedia, waktu kirim, mekanisme persetujuan kanal, dan tindak lanjut jika hasil kirim tidak diketahui.

### H. Tagihan sesi, iuran, dan verifikasi

**Rujukan:** [PB-19](./product-backlog.md#ac-pb-19), [PB-20](./product-backlog.md#ac-pb-20), [PB-21](./product-backlog.md#ac-pb-21).

Sesi gratis tidak menerbitkan tagihan kegiatan. Sesi berbayar menerbitkan tagihan individu sesuai aturan, dengan instruksi, tenggat, dan konsekuensi. Iuran bulanan manual berjalan menurut periodenya sendiri. Status bayar tidak menggantikan RSVP; akses pribadi atas tagihan tidak memberikan akses buku kas.

Untuk tagihan terbit, pihak berhak menyerahkan bukti. Petugas kas meninjau lalu menerima atau menolak dengan alasan. Catat keputusan, verifikator, dan waktu; batasi akses bukti. Refund atau koreksi akibat pembatalan ditangani manual dengan rujukan transaksi; pembatalan bukan bukti refund.

### I. Presensi, partisipasi, dan penalti

**Rujukan:** [PB-22](./product-backlog.md#ac-pb-22), [PB-23](./product-backlog.md#ac-pb-23).

Petugas mencatat hadir/tidak hadir secara eksplisit dan mencatat partisipasi per laga secara terpisah, lalu memfinalkan data. Belum tercatat bukan tidak hadir. Verifikator memeriksa sumber penalti per kategori, termasuk kartu jika relevan. Member terhubung dapat mengajukan keberatan atas data miliknya. Keberatan tidak langsung mengubah nilai; koreksi yang disahkan mencatat alasan, mengubah fakta sumber, dan memicu hitung ulang terdampak.

**Perlu konfirmasi:** aturan penalti dan perlakuan atas sumber yang belum lengkap.

### J. Hasil laga dan klasemen

**Rujukan:** [PB-24](./product-backlog.md#ac-pb-24), [PB-25](./product-backlog.md#ac-pb-25), [PB-26](./product-backlog.md#ac-pb-26).

```mermaid
flowchart TD
    A["Pengelola menugaskan pencatat laga"] --> B["Pencatat merekam selesai aktual dan mengajukan skor"]
    B --> C{"Pengelola berwenang mengesahkan setelah pemeriksaan?"}
    C -->|Tidak| D["Skor tetap bukan hasil resmi"]
    C -->|Ya| E["Tetapkan hasil resmi pertama"]
    E --> F["Perbarui statistik terdampak dan klasemen bila liga"]
    E -->|Perlu koreksi| G["Pengelola meninjau koreksi dan dampaknya"]
    G --> H{"Koreksi dengan alasan dikonfirmasi dan versi masih berlaku?"}
    H -->|Tidak atau versi usang| I["Jangan menimpa versi resmi; periksa status jika respons simpan belum diketahui"]
    H -->|Ya| J["Tetapkan versi resmi baru; simpan histori lama"]
    J --> F
    J -->|Perlu koreksi lagi| G
```

Pencatat tanpa peran pengelola tidak dapat memfinalkan. Hasil diajukan, ditunda, dan dibatalkan tidak dihitung sebagai 0–0. Klasemen liga mengikuti hasil final dan aturan kegiatan; koreksi memperbarui turunan terdampak sekali per versi sah.

### K. Statistik dan penilaian

**Rujukan:** [PB-27](./product-backlog.md#ac-pb-27), [PB-28](./product-backlog.md#ac-pb-28), [PB-29](./product-backlog.md#ac-pb-29), [PB-51](./product-backlog.md#ac-pb-51).

Statistik dasar/top skor memakai gol yang sah, filter periode, izin baca, dan penanda kelengkapan. Dari fakta sumber serta aturan event, sistem menghitung sembilan kategori dan achievement individu/tim dengan jejak asal nilai; hanya achievement tertentu membutuhkan klasemen. Petugas memfinalkan penilaian secara terpisah dari skor. Koreksi fakta memicu hitung ulang terdampak dan pembaruan akumulasi profil lewat versi sah, tanpa menghapus histori.

Tab Event dan Profil menyinkronkan satu radar sembilan kategori dengan daftar angka yang dapat diakses memakai keyboard/pembaca layar; overall terpisah, urutan dan skala 0–100 konsisten, data hilang bukan nol. Pilihan event tetap saat kembali dari Profil. Filter detail tidak mengubah akumulasi karier atau izin. Profil tidak dinormalisasi terhadap event aktif; poin mentah di atas skala dibaca pada rincian sumber.

**Perlu konfirmasi:** parameter penilaian dan achievement yang belum disahkan.

### L. Voting dan apresiasi

**Rujukan:** [PB-30](./product-backlog.md#ac-pb-30), [PB-52](./product-backlog.md#ac-pb-52).

MVP laga dan Pemain Bulanan adalah dua pemilihan terpisah. Setelah pemilihan dibuka, hanya member terhubung yang memenuhi syarat dapat memberikan satu suara sah; petugas tidak memilih atas nama member. Saat ditutup, hitung suara sah dan bedakan pemenang, seri, dan tanpa suara. Petugas menerbitkan hasil berizin atau mengoreksi/membatalkan dengan alasan dan histori revisi. Direktori dan profil menautkan hasil terbit sesuai laga atau periode. Pilihan individu tetap privat; hasil bulanan bukan turunan gol atau jumlah MVP, dan voting tidak menambah rating.

### M. Media dan konten komunitas

**Rujukan:** [PB-31](./product-backlog.md#ac-pb-31), [PB-32](./product-backlog.md#ac-pb-32).

Petugas berwenang meninjau pratinjau dan izin album, highlight, profil klub, kontak, atau sponsor sebelum publikasi. Versi resmi dan perubahan publikasi tercatat. Penarikan media mencabut akses publik ke medianya, termasuk akses langsung yang sebelumnya berfungsi, bukan hanya menyembunyikan kartu.

### N. Tema dan keterbacaan

**Rujukan:** [PB-35](./product-backlog.md#ac-pb-35), [PB-36](./product-backlog.md#ac-pb-36), [PB-37](./product-backlog.md#ac-pb-37).

Default tanpa preferensi adalah Gelap. Pengunjung dapat memilih Terang, Gelap, atau Sesuai perangkat tanpa masuk; browser menyimpan pilihan. Penggantian tema mempertahankan fokus, formulir, dan unggahan serta tidak mengulang aksi. Diagram tidak diperlukan; periksa layar aktif pada tema, keyboard, dan viewport PRD. SCR-36 hanya diperiksa jika aktif.

### O. Loyalitas dan reward

**Rujukan:** [PB-38](./product-backlog.md#ac-pb-38), [PB-39](./product-backlog.md#ac-pb-39), [PB-40](./product-backlog.md#ac-pb-40), [PB-47](./product-backlog.md#ac-pb-47), [PB-48](./product-backlog.md#ac-pb-48), [PB-50](./product-backlog.md#ac-pb-50).

Superadmin atau petugas dengan delegasi reward eksplisit mengelola katalog, mengaktifkan versi program lengkap, atau menjeda program tanpa menghapus histori. Kredit berasal dari kegiatan selesai dan partisipasi terverifikasi menurut versi program; profil tanpa akun tetap dapat menerima kredit. Ulangan peristiwa tidak membuat transaksi kedua. Koreksi membuat pembalikan yang dapat ditelusuri. Pemilik akun terhubung membaca total, tersedia, direservasi, dan histori privat; saldo awal nol dan tidak dikonversi dari rating, skill, voting, atau klasemen.

```mermaid
flowchart TD
    A["Member terhubung mengonfirmasi klaim"] --> B{"Akun dan program aktif, reward valid, saldo dan stok cukup?"}
    B -->|Tidak| C["Tolak tanpa reservasi sebagian"]
    B -->|Ya| D["Menunggu; reservasi poin dan stok serta rekam ketentuan klaim"]
    D -->|Petugas menahan| E["Ditahan; pemenuhan dilarang"]
    E -->|Petugas memastikan sumber dan saldo cukup| D
    D -->|Pemilik membatalkan atau petugas menolak dengan alasan| F["Akhiri klaim dan lepaskan reservasi sekali"]
    E -->|Pemilik membatalkan atau petugas menolak dengan alasan| F
    D -->|Petugas berwenang memverifikasi sumber dan mengonfirmasi penyerahan| G["Dipenuhi; catat penyerahan, debit poin dan konsumsi stok sekali"]
    G -->|Manfaat dibatalkan atau dikembalikan melalui rekonsiliasi| H["Pertahankan histori; kembalikan poin sekali dan stok jika dapat digunakan kembali"]
```

Klaim lama tetap diproses menurut ketentuan tersimpan saat program dijeda atau katalog berubah. Cek status simpan sebelum ulang; klaim yang sudah berhasil tidak direservasi lagi, dan permintaan bersamaan tidak membuat saldo negatif. Klaim Dipenuhi tidak dapat dibatalkan mandiri. Riwayat menampilkan status dan alasan/bukti penyerahan yang diizinkan. Reward gratis main/merchandise tidak otomatis melunasi tagihan atau mencatat kas; koreksi biaya oleh petugas kas merujuk klaim.

**Perlu konfirmasi:** nominal, zona, periode, dan kebijakan program/penukaran.

### P. Peringkat dan penghargaan tahunan

**Rujukan:** [PB-41](./product-backlog.md#ac-pb-41), [PB-42](./product-backlog.md#ac-pb-42).

Pengelola menghitung periode dan basis yang disahkan, lalu meninjau pratinjau. Seri mengikuti aturan sebelum periode, bukan pilihan ad hoc. Perubahan sumber sebelum finalisasi membatalkan pratinjau lama. Finalisasi tidak membuat versi aktif ganda pada periode dan penerima yang sama. Publikasi memerlukan izin; setelah koreksi sumber, revisi mencatat alasan, versi dan penerima sebelum/sesudah. Publikasi ulang mengganti badge aktif dan mempertahankan histori. Landing memakai versi resmi yang boleh ditampilkan.

**Perlu konfirmasi:** basis peringkat, aturan seri (juara bersama masih usulan), nama, hadiah tambahan, dan izin publikasi.

### Q. Pengukuran, kontrol, dan operasi

**Rujukan:** [PB-43](./product-backlog.md#ac-pb-43), [PB-44](./product-backlog.md#ac-pb-44), [PB-45](./product-backlog.md#ac-pb-45), [PB-46](./product-backlog.md#ac-pb-46).

| Indikator | Peristiwa sumber dan penghitungan |
|---|---|
| KPI-01 | E: peserta unik yang mengonfirmasi sendiri dibagi semua peserta unik yang mengonfirmasi, termasuk jalur bantuan. |
| KPI-02 | E–F: menit kerja aktif sejak penutupan peserta sampai publikasi jadwal pertama, di luar jeda; bandingkan dengan simulasi manual setara. |
| KPI-03 | J: laga yang difinalkan dalam ≤15 menit sejak selesai aktual dibagi semua laga selesai aktual, termasuk yang belum final. |
| KPI-04 | I: hadir/tidak hadir eksplisit dibagi peserta terdaftar saat presensi ditutup. |
| KPI-05 | H: keputusan bayar dengan verifikator, waktu, dan alasan bila ditolak dibagi semua keputusan sesi dan iuran. |

Penyebut nol dilaporkan tidak berlaku. Pada setiap proses terbatas, cek kewenangan terbaru sebelum membuka atau mengubah data. Rahasia dan isi bukti tidak masuk log operasional. Audit terbatas mencatat pelaku, waktu, alasan koreksi, dan nilai sebelum/sesudah yang relevan untuk perubahan peran, roster terkunci, jadwal terbit, hasil/presensi final, dan keputusan bayar. Saat status simpan belum diketahui, pengguna memeriksa status sebelum mengirim ulang; versi usang tidak menimpa versi resmi. Waktu kegiatan tetap berlabel sesuai zonanya.

Uji beban baca, daftar, dan hasil; rekonsiliasi kuota dan hasil agar tidak ganda. Ukur p95 baca dan simpan terpisah, tanpa penyedia eksternal atau unggahan. Sebelum pilot produksi, latih pemulihan dan catat durasi, data pulih, serta kehilangan aktual. Tetapkan penanggung jawab retensi, penghapusan, laporan usia/privasi, dukungan dan insiden, serta jalur permintaan lewat kontak pengelola.

**Perlu konfirmasi:** baseline/target pilot, zona default, target beban dan pemulihan, hosting, frekuensi cadangan, retensi, dan penanggung jawab operasi.
