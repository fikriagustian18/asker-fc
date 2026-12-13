# High-Level System Design — Asker FC

**Status:** draf desain berdasarkan [PRD v2.12](./prd.md) dan [Product Planning v2.12](./product-planning.md). Belum merupakan bukti implementasi, pengujian, atau kesiapan produksi.

## 1. Gambaran Umum Arsitektur

Asker FC adalah website satu komunitas untuk menemukan jadwal, mendaftar, bermain, melihat hasil dan membayar iuran. React + TypeScript menyajikan pengalaman publik, member, dan petugas; ASP.NET Core Web API menjalankan aturan bisnis dalam **modular monolith** dengan PostgreSQL. Pilihan ini menjaga operasi seperti perebutan kuota, pengesahan hasil, dan pencatatan kas dalam satu batas konsistensi, tanpa menambah koordinasi lintas layanan. Integrasi eksternal berada di luar batas perubahan data bisnis.

Revisi eksplisit mengalahkan narasi lama: v2.9 menetapkan RSVP individu dan pengacakan berbasis skill; v2.10 memisahkan akun dari profil; v2.11 memperluas landing; v2.12 menetapkan perilaku tema. Tim hasil sistem tetap terbaca, tetapi tidak ada mode acak murni, pemindahan pemain manual, undangan roster antartim atau tagihan tim pada alur aktif.

## 2. Komponen Utama Sistem

| Komponen logis | Data resmi dan tanggung jawab |
|---|---|
| Identitas dan Akses | Akun, profil member ber-ID tetap, persetujuan, klaim, status dan delegasi. Memutus hak akses per permintaan; profil tidak bergantung pada akun. |
| Kegiatan | Draft, publikasi, pembatalan, RSVP, skill privat, roster dan versi jadwal. Salinan baru membawa konfigurasi saja. |
| Hasil dan Statistik | Presensi, partisipasi, hasil resmi berversi, klasemen, statistik dan achievement. Menyediakan fakta sah kepada modul lain. |
| Keuangan | Tagihan kegiatan, iuran bulanan, keputusan bukti bayar, transaksi dan koreksi kas termasuk biaya lapangan. |
| Apresiasi | Voting laga/bulanan, kredit dan saldo loyalitas, reservasi/pemenuhan reward, peringkat dan penghargaan tahunan. Tidak mengubah statistik pertandingan. |
| Publikasi | Profil komunitas, kontak/sponsor, galeri dan highlight terbit. Landing dan kalender membaca data yang diizinkan dari pemiliknya, bukan menyimpan ulang angka manual. |
| Pengingat | Pekerjaan persisten berbasis versi jadwal, penerima yang setuju, status pengiriman dan rekonsiliasi retry. |

| Aktor | Batas akses |
|---|---|
| Publik / akun belum terhubung | Informasi terbit sesuai audiens; akun dapat melihat status klaimnya sendiri, bukan data pribadi profil. |
| Member terhubung | Data sendiri dan informasi yang diizinkan; tindakan member memerlukan status aktif. Akun aktif dengan keanggotaan nonaktif masih dapat membaca riwayat sendiri. |
| Pencatat / pengelola | Pencatat mengajukan hasil laga yang ditugaskan, bukan memfinalkan. Pengelola mengoperasikan kegiatan yang ditugaskan. Admin dengan kewenangan profil menangani klaim dan bantuan; tidak otomatis memiliki izin kas/reward. |
| Petugas kas/reward / Superadmin | Petugas hanya sesuai delegasi. Superadmin mengelola keanggotaan dan penugasan serta membuat/menyalin draft; sistem mencegah pencabutan Superadmin aktif terakhir. |

## 3. Arsitektur dan Diagram

Panah menunjukkan arah permintaan, pengiriman, atau pembacaan oleh pemanggil. Balasan API tidak digambar terpisah. Scheduler adalah peran logis, bukan unit deployment yang sudah dipilih.

```mermaid
flowchart LR
    U["Publik, member, petugas"] --> W
    G["Google"] --> A
    W -->|"Mulai masuk Google"| G
    subgraph S["Asker FC"]
        W["React + TypeScript"] -->|"Baca dan tindakan"| A["ASP.NET Core Web API — modular monolith"]
        A -->|"Baca/tulis data resmi, audit dan pekerjaan"| P[("PostgreSQL")]
        J["Pelaksana pengingat — scheduler terbuka"] -->|"Ambil pekerjaan dan perbarui status"| P
    end
    W -->|"Bagikan tautan secara manual"| WA["WhatsApp"]
    J -->|"Kirim pengingat berizin"| WA
    A -->|"Kirim tautan pemulihan"| E["Email — provider terbuka"]
    A -->|"Unggah/ambil sesuai izin"| F["Penyimpanan berkas — pilihan terbuka"]
```

## 4. Alur Sistem dan Data

1. **Masuk dan klaim:** Admin membuat profil dengan data resmi dan mencatat syarat usia/persetujuan. Akun username/password atau Google dibuat tanpa membuat profil baru. Member mengajukan klaim lewat tautan/kode dan Admin memverifikasi kepemilikan. Klaim bersaing tidak boleh menghasilkan dua tautan aktif; keputusan dan pelepasan tautan diaudit tanpa memindahkan riwayat atau membuat ulang peserta, tagihan, dan poin. Reset menggunakan token sekali pakai atau bantuan Admin terverifikasi; respons publik tidak mengungkap keberadaan akun.
2. **Kegiatan dan jadwal:** Pengelola menerbitkan draft yang ditugaskan. RSVP mandiri atau dibantu dengan persetujuan menggunakan identitas member yang sama. Dua permintaan untuk slot terakhir hanya boleh menghasilkan satu peserta tambahan; retry atas RSVP yang sudah berhasil mengembalikan hasil yang sama. Setelah penutupan, sistem menahan pembagian bila skill/kapasitas tidak valid dan hanya menerima pratinjau dengan peserta unik serta selisih jumlah maksimal satu. Penguncian membatasi perubahan; koreksi beralasan memeriksa dampak pada jadwal dan partisipasi. Jadwal liga satu putaran memiliki pasangan unik; slot bentrok atau tidak layak tidak mengganti versi sebelumnya. Laga persahabatan tidak membuat klasemen liga. Pembatalan menutup RSVP dan menjaga riwayat.
3. **Berbagi dan mengingatkan:** Tindakan berbagi membuka WhatsApp dengan tautan; tidak membuat pekerjaan pengiriman dan tidak memberi akses baru. Pengingat otomatis mengambil versi jadwal aktif dan penerima yang masih memenuhi syarat serta belum opt-out. Setelah restart, pekerjaan tertunda dapat dilanjutkan. Bila hasil kirim belum diketahui, rekonsiliasi sesuai kemampuan provider sebelum retry; jangan mengasumsikan pengiriman tepat sekali dari provider yang belum dipilih.
4. **Hasil dan koreksi:** Petugas mencatat presensi/partisipasi serta mengajukan skor dan waktu selesai aktual; Gol/Assist yang belum lengkap ditandai. Finalisasi oleh pengelola menjadikan satu versi resmi. Misalnya, koreksi skor mengganti kontribusi versi sebelumnya ke klasemen, kebobolan, poin mentah dan achievement yang terdampak, tanpa menimpa sejarah atau menjumlahkan ulang efek. Nilai relatif event membandingkan pemain yang tampil; akumulasi profil mengikuti perubahan poin permainan lintas event, bukan penjumlahan nilai relatif. Profil dan event menampilkan radar serta nilai numerik; skill pembagian tetap terpisah.
5. **Pembayaran dan kas:** Tagihan kegiatan hanya untuk event berbiaya; iuran bulanan tetap terpisah dan dapat dibuka tanpa menunggu skor/foto. Pemilik tagihan mengunggah bukti privat, lalu petugas yang berwenang memeriksa. Catat putusan dan dampak kas sah sekali, termasuk saat dua petugas bertindak bersamaan; penolakan memuat alasan. Koreksi berwenang mempertahankan jejak transaksi. Status bayar tidak menentukan status peserta secara implisit.
6. **Voting, loyalitas dan penghargaan:** Voting MVP laga dan Pemain Terbaik Bulan Ini mengikuti eligibility; satu suara per member per pemilihan, tanpa suara wakil dan tanpa bonus statistik. Loyalitas berasal dari partisipasi sah setelah aktivasi, bukan klaim akun atau rating. Reservasi reward mencegah dua klaim memakai saldo/stok yang sama. Koreksi setelah pemenuhan mempertahankan histori dan menyesuaikan saldo; saldo negatif bukan utang uang. Gratis main tidak otomatis menjadi pembayaran. Papan tahunan memakai aturan periode dan versi publikasi sendiri; top 3 membaca sumber dan audiens yang sama, tanpa menganggap peringkat sementara sebagai pemenang.
7. **Landing, kalender dan tema:** Landing membaca jumlah profil aktif unik (termasuk yang belum terhubung), status kegiatan publik, galeri/sponsor terbit serta pratinjau peringkat yang diizinkan. Jumlah profil bukan izin membuka seluruh profil. Kalender menampilkan lokasi dan jadwal berlabel zona; tautan daftar pemain/event/peringkat hanya navigasi, sedangkan RSVP memerlukan tindakan berwenang. Tema Gelap default, Terang dan Sesuai perangkat pilihan eksplisit di browser/origin; kegagalan persistensi tidak menghapus state formulir atau mengubah data akun.

## 5. Integrasi Sistem

| Pihak | Data dan arah | Status mekanisme |
|---|---|---|
| Google | Browser memulai masuk; aplikasi memvalidasi identitas Google yang kembali. | Jalur Google disepakati; bukan verifikasi kepemilikan profil. Detail sesi dan pengaitan identitas belum ditetapkan di HLSD. |
| WhatsApp | Browser membagikan tautan; pelaksana pengingat mengirim pesan terjadwal berisi informasi kegiatan kepada penerima berizin. | Dua jalur terpisah; provider otomatis, template, status dan kemampuan rekonsiliasi terbuka. |
| Email | Aplikasi mengirim tautan pemulihan sekali pakai ke email terverifikasi. | Provider terbuka; jalur bantuan Admin tidak bergantung pada email. |
| Berkas | Unggah/media dibaca melalui batas akses aplikasi; bukti transfer tetap privat, foto draft tidak ditayangkan. | Penyimpanan dan mekanisme pengambilan belum dipilih. |
| Peta / highlight | Browser mengikuti lokasi atau tautan media yang diterbitkan. | Provider dan bentuk integrasi belum dipilih; tidak mengasumsikan impor, hosting video atau sinkronisasi. |

## 6. Arsitektur Teknologi Terpilih

React + TypeScript menangani interaksi dan representasi status; ASP.NET Core Web API memeriksa hak per objek serta menjalankan operasi bisnis. Modul berkomunikasi dalam backend melalui batas tanggung jawab; satu perintah yang mengubah data resmi dan efek lokal terkait harus konsisten dalam PostgreSQL. Gunakan pemeriksaan versi untuk mencegah timpa diam-diam serta identitas operasi/batas keunikan bisnis untuk mencegah efek ganda. Panggilan eksternal tidak menjadi bagian dari transaksi database. PostgreSQL juga melayani pencarian dan agregasi; belum ada kebutuhan cache atau broker terpisah. Docker adalah pilihan pengemasan, bukan keputusan tentang hosting, topologi jaringan, atau jumlah replika.

## 7. Asumsi dan Batasan

**Batas disepakati:** satu komunitas, peserta 18+, liga satu putaran atau kegiatan rutin. **Asumsi kerja:** 100–500 anggota dan koneksi internet; pola penggunaan aktual belum dibuktikan.

| Status | ID | Rujukan dan bagian desain |
|---|---|---|
| Aktif | FEAT-01/02 | PRD US-01/02 dan §16–17 → §2 dan §4.1, akses/identitas. |
| Aktif | FEAT-03/04/05/06/16 | PRD US-03–06, keputusan v2.9 dan katalog Planning → §4.2, kegiatan hingga jadwal dan skill. |
| Aktif | FEAT-07/08/09/10/28 | PRD US-07–10/28 dan §13–14 → §4.4, data sah dan statistik. |
| Aktif | FEAT-11/23 | PRD US-11/23 → §4.5, pembayaran dan kas. |
| Aktif | FEAT-12/15 | PRD US-12 dan katalog Planning → §4.3 dan §5, berbagi/pengingat. |
| Aktif | FEAT-19/20/22/24/25 | PRD US-19/20/22/24/25 dan §18–19 → §4.7, publikasi, navigasi dan tema. |
| Aktif | FEAT-21/29/30 | PRD US-21 dan §15–16 → §4.6, apresiasi. |
| Lanjutan/bersyarat | FEAT-13/14/17/18 | PRD §6 → di luar desain aktif: multi-komunitas, gateway/tagihan berkala otomatis, format tambahan, peserta di bawah umur. |
| Historis / opsional | FEAT-26/27 | PRD §11 dan keputusan v2.9 → tim antarkomunitas nonaktif; toko belum diaktifkan. |

| ID | Keputusan terbuka dan dampak |
|---|---|
| D-01 | **Skill:** PRD v2.9/Planning §14: sumber/skala dan toleransi keseimbangan menahan penetapan aturan produksi, bukan alur pembagian. Jangan memakai rating otomatis sebagai pengganti. |
| D-02 | **Akses:** PRD §17/Planning §18: verifikasi kepemilikan, reset bantuan, petugas pengganti dan penanganan antrean perlu ketentuan operasional. Tidak mengubah persyaratan persetujuan klaim. |
| D-03 | **WhatsApp:** Planning §9/13: scheduler, provider, biaya, jadwal kirim dan template menahan aktivasi otomatis; bukan berbagi tautan. |
| D-04 | **Platform:** Planning §9/20: hosting, email, berkas, UI/build/render belum dipilih; kebijakan retensi dan pemulihan perlu diselaraskan dengan biaya dan privasi. |
| D-05 | **Aturan komunitas:** Planning §6/13/19: eligibility voting, tarif/periode kas, lokasi/peta, izin media dan aset resmi perlu konfirmasi sebelum dipakai. |
| D-06 | **Loyalitas:** PRD §15/Planning §16: nominal, periode aktivasi, stok, petugas dan anggaran menentukan kesiapan program, bukan alur dasar pencatatan. |
| D-07 | **Tahunan/top 3:** Planning §17/19: basis poin, periode, seri, finalisasi, audiens dan hadiah. Poin loyalitas tahunan adalah usulan, bukan keputusan. |
| D-08 | **Target/pengukuran:** PRD §3/7 dan Planning §16–17: baseline pilot, target belum disahkan, instrumentasi dan privasi; tidak mengasumsikan telemetry baru. |

## 8. Pertimbangan Nonfungsional

| Rujukan | Kontrol dan cara verifikasi saat implementasi |
|---|---|
| NFR-01/02 | Otorisasi server pada tiap baca/tulis terbatas; cabut hak pada permintaan berikutnya. Batasi data respons, lindungi data saat transit dan penyimpanan sesuai sensitivitas, dan batasi percobaan login/klaim/reset. Uji tautan langsung, akses setelah pencabutan, bukti privat, foto draft, skill dan pilihan suara. Rahasia dan isi bukti tidak masuk log. |
| NFR-03/04 | Uji tugas inti dari 360 px hingga desktop dalam kedua tema: keyboard, fokus, label, kontras teks normal usulan ≥4,5:1, status tidak hanya warna, dan tanpa scroll horizontal halaman. |
| NFR-05 | Beban dominan berupa baca landing/jadwal dan lonjakan RSVP; cek kontensi slot terakhir, biaya agregasi dan koreksi hasil sebelum menambah kapasitas. Usulan uji: 500 akun, 50 pengguna bersamaan selama 15 menit, p95 baca ≤2 detik/simpan ≤3 detik, di luar provider eksternal/unggah; tanpa kuota atau hasil ganda. |
| NFR-06 | Usulan backup harian, kehilangan data ≤24 jam dan pemulihan ≤4 jam sejak insiden dinyatakan. Uji pemulihan data dan berkas serta lanjutkan pekerjaan persisten tanpa mengulang efek. Pantau kesehatan backend dan kegagalan terjadwal melalui health checks dan logging. |
| NFR-07/08 | Catat pelaku, objek/cakupan, waktu, alasan dan perubahan relevan pada tindakan resmi. Bila hasil simpan tidak diketahui, tampilkan status tersebut, cek keadaan resmi, baru tawarkan retry. Uji klaim bersaing, pembayaran berulang, koreksi skor dan reservasi reward bersamaan: hanya satu efek sah, dengan riwayat yang dapat ditelusuri. |
| NFR-09 | Pertahankan zona event di jadwal, tampilan dan penjadwalan pengingat; Asia/Jakarta adalah usulan default. Uji dari perangkat dengan zona berbeda serta sesudah perubahan jadwal. |

KPI pilot tetap ukuran produk: bedakan RSVP mandiri dari bantuan, waktu kerja pengelola dari jeda, dan hasil final dari laga yang baru selesai. Ukur presensi dan keputusan pembayaran dari catatan sah; observasi klaim, partisipasi berulang dan peringkat sesuai definisi Planning. Skenario di atas adalah kriteria verifikasi, bukan hasil pengujian.
