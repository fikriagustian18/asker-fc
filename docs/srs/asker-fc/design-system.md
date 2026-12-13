# Design System — Asker FC

## Ruang lingkup dan acuan

Spesifikasi web responsif untuk anggota dan pengelola, dengan tiga alur awal: RSVP, klaim profil, dan verifikasi klaim. Aturan bisnis mengikuti [SRS](./srs.md); pola bahasa, fokus, dan viewport mengikuti [spesifikasi mockup](./mockup-srs.md). Pilot merupakan acuan interaksi, bukan sumber token yang disahkan.

| Kebutuhan | Tujuan | Komponen | Status inventaris |
|---|---|---|---|
| RSVP, PB-11–13 | Pastikan slot benar-benar tercatat | Tombol, status hasil | Pakai kembali istilah dan pesan mockup; bedakan kuota penuh dari hasil tidak diketahui |
| Klaim, PB-05–07 | Ajukan kode dan ketahui apakah klaim menunggu atau ditolak | Field, pesan inline, ringkasan, status | Pakai kembali fokus ke field salah pertama; ringkasan bertaut adalah usulan untuk beberapa galat |
| Verifikasi, PB-05–07 | Tinjau bukti dan ambil keputusan | Panel bukti, dialog, status | Pakai kembali judul yang dapat difokuskan dan area status pilot; spesifikasikan pemulihan konflik |
| Tema, PB-35–37 | Ubah keterbacaan tanpa kehilangan pekerjaan | Pemilih tema berlabel | Lengkapi dua pilihan pilot dengan Sesuai perangkat |

## Token visual

Nilai berikut adalah **usulan**, bukan hasil ekstraksi pilot. Urutan pasangan: Gelap / Terang.

| Token semantik | Nilai | Pemakaian |
|---|---|---|
| surface.page | #101820 / #FFFFFF | Latar halaman |
| surface.panel | #1C2936 / #F1F5F9 | Panel, dialog, status |
| text.primary | #F8FAFC / #17212B | Judul, label, pesan |
| text.error | #FFB4AB / #9B1C1C | Pesan galat, selalu dengan teks |
| border.control | #96A8BA / #55677A | Batas field dan kontrol |
| action.primary / action.on-primary | #A8D3FF / #174A78 dan #101820 / #FFFFFF | Isi dan label tombol utama |
| focus.ring | #FFD166 / #174A78 | Garis luar 2 px dengan offset 2 px |
| type.body / type.heading | system-ui; 1rem/1.5 dan 1.5rem/1.25 | Teks dan judul layar |
| space.stack / space.section | 0.75rem / 1.5rem | Jarak dalam kelompok dan antarbagian |
| radius.control / motion.feedback | 0.5rem / tanpa animasi wajib | Kontrol dan perubahan status |

Gunakan token, bukan nilai lokal. Periksa pasangan aktual: teks normal minimal 4,5:1 dan indikator fokus minimal 3:1 terhadap permukaan di sekelilingnya. Fokus juga harus tetap terlihat pada tombol utama dan dialog.

## Komponen dan pola interaksi

| Komponen | Anatomi dan penggunaan | Status, aksesibilitas, dan token |
|---|---|---|
| Field | Label permanen, kontrol, petunjuk opsional, pesan inline. Untuk isian yang bisa diperbaiki, bukan konflik kuota. | Normal: text.primary dan border.control. Galat: text.error, aria-invalid, dan aria-describedby yang merujuk pesan serta petunjuk bila ada. Fokus: focus.ring. |
| Ringkasan galat | Judul dan tautan ke masing-masing field; gunakan bila beberapa isian gagal. Bukan pengganti pesan inline. | Letakkan di awal form. Tautan memfokuskan kontrol, bukan hanya menggulir. Gunakan surface.panel dan text.error. |
| Tombol aksi | Label dengan kata kerja. Aksi utama untuk melanjutkan; Batal sebagai alternatif. Jangan gunakan tombol untuk navigasi biasa. | Saat mengirim, beri label proses dan cegah aktivasi ulang tanpa menjatuhkan fokus. Jika memakai aria-disabled, blokir aktivasi di handler. Gunakan token action dan focus.ring. |
| Status hasil | Pesan persisten di sekitar aksi, diikuti langkah pemulihan jika relevan. Bukan toast sesaat. | Gunakan surface.panel dan text.primary; text.error hanya untuk galat. Gunakan role="status" untuk perubahan yang tidak menerima fokus. Jangan umumkan pesan identik dua kali. |
| Panel bukti dan dialog | Bukti punya judul sendiri. Gunakan dialog berjudul hanya jika keputusan perlu dikonfirmasi; beri konsekuensi, Batal dan aksi konfirmasi. | Gunakan surface.panel, text.primary, focus.ring. Fokus masuk ke dialog; utamakan Batal untuk aksi sulit dibatalkan. Tab tetap di dialog; Escape/Batal kembali ke pemicu dan menjaga isian. |
| Pemilih tema | Kontrol berlabel Tema: Gelap, Terang, Sesuai perangkat. | Default Gelap; simpan preferensi di browser tanpa login. Sesuai perangkat mengikuti perubahan preferensi sistem. Ubah token tanpa membangun ulang form, memindahkan fokus, membuang unggahan, atau mengulang aksi. |

## Pesan dan tujuan fokus per hasil

| Pemicu atau hasil | Pesan dan langkah berikutnya | Fokus |
|---|---|---|
| Submit dengan satu atau beberapa field salah | Contoh: “Masukkan kode klaim.” Tampilkan pada field terkait; pertahankan isian lain. Jika beberapa galat, tampilkan juga ringkasan. | Setelah pesan tersedia, fokuskan field salah pertama menurut urutan form. Validasi saat mengetik atau blur tidak memindahkan fokus. |
| Kode tidak sah/dicabut | “Kode klaim tidak dapat digunakan.” Arahkan pengguna memeriksa kode atau meminta bantuan petugas; jangan menjanjikan masa berlaku tertentu. | Fokus ke kode jika masih dapat diperbaiki. |
| Klaim diterima | “Klaim menunggu verifikasi.” Tampilkan akses ke status klaim, bukan pesan bahwa profil sudah tertaut. | Pertahankan fokus jika kontrol masih relevan; jika form diganti, fokuskan judul hasil. |
| Slot RSVP habis | “Kuota baru saja penuh. Pendaftaranmu belum terkonfirmasi.” Perbarui kuota; tawarkan Lihat sesi lain. | Jika tombol dihapus, fokuskan judul hasil sebelum aksi lanjutan. Jangan tandai field sebagai salah. |
| Pendaftaran tutup atau RSVP sudah ada | Jika tutup, tampilkan “Pendaftaran sesi ini sudah ditutup.” Jika RSVP sudah ada, tampilkan status RSVP yang tercatat, bukan konfirmasi baru. | Pertahankan fokus bila kontrol masih relevan; jika diganti, fokuskan judul hasil. Jangan tandai field sebagai salah. |
| RSVP berhasil | “Kamu sudah terdaftar. Sampai ketemu di lapangan!” Hanya setelah slot tercatat. Kembali dari login/klaim tidak melakukan RSVP. | Status diumumkan tanpa perpindahan fokus bila kontrol masih relevan; jika diganti, fokuskan hasil. |
| Verifikasi disetujui, ditolak, atau konflik | Nyatakan keputusan aktual. Pada konflik, muat ulang status agar petugas dapat meninjau kondisi terbaru; jangan membuat tautan ganda atau membuka histori kepada pemohon yang ditolak. | Jika tombol hilang, fokuskan judul hasil; jika kembali ke antrean, fokuskan judul layar tujuan. |
| Koneksi putus setelah aksi dikirim | “Hasil pengiriman belum dapat dipastikan.” Pertahankan isian. Tawarkan Periksa status bila aplikasi dapat membaca hasil dari sumber resmi. Jika belum tersedia, jangan tampilkan tombol yang tidak berfungsi atau menyuruh pengguna mengirim ulang tanpa mengetahui hasilnya. | Jika kontrol aktif tetap tersedia, jangan rebut fokus; jika diganti, fokuskan hasil atau aksi pemulihan. |

Pertahankan tautan Lewati ke konten dan urutan heading. Pada navigasi antarlayar, fokuskan judul tujuan. Judul hasil dapat memakai tabindex="-1" agar dapat difokuskan tanpa menjadi pemberhentian Tab tambahan.

## Responsivitas dan penerimaan

Ponsel: susun konteks → bukti/isian → keputusan. Desktop: panel dapat berdampingan tanpa mengubah urutan DOM atau Tab. Gunakan kartu untuk tugas per anggota dan tabel dengan area gulir berlabel untuk perbandingan. Jangan sembunyikan fungsi admin atau bergantung pada hover. Pesan panjang membungkus; keyboard layar dan navigasi/CTA tetap tidak boleh menutup field aktif atau pesan galat. Breakpoint 768 px dan target sentuh 44×44 px tetap usulan.

| Skenario uji UI | Hasil yang diharapkan |
|---|---|
| Submit form dengan beberapa galat | Pembaca layar mengumumkan label dan galat field pertama; tautan ringkasan memfokuskan field terkait; isian lain tetap ada. Gunakan formulir dengan beberapa field agar jalur ini benar-benar diuji. |
| Kuota habis atau koneksi putus ketika mengirim | Pesan dan langkah berikutnya berbeda; tidak ada field palsu yang invalid; aktivasi berulang tidak membuat dua hasil. |
| Buka, batalkan, lalu konfirmasi dialog dengan keyboard | Fokus masuk dan tertahan; batal kembali ke pemicu; konfirmasi yang menghapus tombol mengarahkan fokus ke judul hasil. |
| Tekan Tab saat permintaan sedang berjalan, lalu terima respons | Jika pengguna sudah berpindah ke kontrol lain yang masih terlihat dan relevan, respons tidak merebut fokus. Jika elemen yang sedang aktif dihapus, fokus pindah ke hasil atau aksi pemulihan. |
| Ganti tema di tengah pengisian; ubah preferensi sistem | Fokus, input, dan unggahan tetap; tidak mengulang aksi. Kontras diperiksa pada kedua tema efektif. |
| Ulangi alur dengan sentuhan, keyboard, dan pembaca layar | Periksa 360/390/430 px dan desktop 1440×900; tidak ada aksi hilang atau fokus tertutup. Rekam hasil aktual, tujuan fokus, dan pesan yang diumumkan. |

Penerimaan dokumen berdasarkan keterlacakan kebutuhan, komponen, token, dan perilaku. Penerimaan UI terpisah dan belum dinyatakan lulus. Setelah pola pilot terbukti, gunakan kembali untuk pembayaran, presensi, dan koreksi hasil.

Urutan penerapan: (1) cocokkan token dan pola dengan sumber UI yang tersedia; (2) terapkan field, tombol, status, dan kontrak fokus pada tiga alur; (3) uji dengan hasil simulasi untuk memeriksa tampilan dan interaksi; (4) ulangi kasus konkurensi dan koneksi putus pada integrasi. Pencegahan klik ganda di UI bukan bukti bahwa slot atau tautan tidak tercatat ganda: di integrasi, uji dua permintaan untuk slot terakhir dan persetujuan klaim yang berulang, lalu cocokkan status UI dengan hasil yang tercatat.

## Keputusan terbuka

| Keputusan | Dampak |
|---|---|
| Pemilik antrean, masa berlaku kode, batas percobaan, prosedur verifikasi/pemulihan dan kanal reset | Menentukan pesan dan aksi lanjutan yang boleh ditawarkan; tidak mengubah aturan fokus dasar. |
| Pemetaan token ke gaya pilot serta pilihan breakpoint | Konfirmasi dengan inventaris sumber UI dan hasil uji sebelum menetapkan nilai final. |
| Sumber status RSVP dan klaim setelah respons terputus | Tentukan cara membaca kembali hasil sebelum menawarkan aksi Periksa status pada integrasi. |
