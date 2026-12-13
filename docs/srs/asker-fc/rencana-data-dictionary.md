# Rencana penyusunan Data Dictionary Asker FC

**Hasil yang dituju:** bagian Data Dictionary berbahasa Indonesia, siap semat di SDD. Ini rencana dokumentasi model logis MVP satu komunitas, bukan kamus final, spesifikasi SQL, atau rencana migrasi.

## Dasar analisis dan cakupan

[Rencana ERD](./rencana-erd.md) menjelaskan kebutuhan dan skenario penerimaan. Model yang perlu diinventarisasi adalah **tujuh diagram beserta catatan di [ERD logis SDD](./sdd.md#erd-logis-asker-fc)**, bukan daftar objek pada rencana semata. Diagram memuat atribut pembeda dan kunci logis; narasi SDD §1–8 melengkapi makna dan aturan lintas field. Keduanya rancangan, bukan bukti skema terpasang. Belum teridentifikasi DDL yang menetapkan tipe fisik, nullabilitas atau default.

| Kelompok ERD / proses SRS | Detail yang sudah dapat dirujuk | Fokus pelengkap atau pemeriksaan |
|---|---|---|
| [Identitas dan akses](./sdd.md#identitas-dan-akses), A–B | Akun, profil, metode masuk, klaim, kode, tautan dan delegasi; histori milik profil. | Bedakan pemohon, target, pemeriksa dan pemilik. Batas satu tautan aktif berlaku pada tiap sisi, bukan sepanjang histori. |
| [Kegiatan dan jadwal](./sdd.md#kegiatan-dan-jadwal), C, E–F | Sesi, RSVP, konfirmator, roster, tim, jadwal dan laga; jadwal merujuk versi roster. | Catat keunikan pasangan sesi/profil hanya saat RSVP aktif. Pisahkan aktor dari jalur konfirmasi; kedua tim laga harus berasal dari roster jadwal tersebut. |
| [Presensi, hasil dan penilaian](./sdd.md#presensi-hasil-dan-penilaian), I–K | Presensi per sesi berbeda dari partisipasi per laga; hasil dan penilaian punya versi tersendiri. | Telusuri fakta, koreksi dan baseline hingga kontribusi, sembilan kategori dan achievement. Bedakan skill privat dari rating; klasemen hanya untuk liga. |
| [Keuangan](./sdd.md#keuangan), H | Tagihan per profil/sesi berbayar atau per profil/periode; bukti, putusan dan efek kas. | Bedakan keputusan dari mutasi kas; telusuri refund ke transaksi asal. RSVP tidak otomatis berarti ada tagihan. |
| [Pemilihan dan penghargaan](./sdd.md#pemilihan-dan-penghargaan), L, P | Satu suara per profil **per pemilihan**; hasil terbit berbeda dari pilihan privat. | Bedakan laga, periode bulanan dan periode tahunan; catat versi sumber, audiens dan kemungkinan tanpa pemenang tunggal. |
| [Loyalitas dan reward](./sdd.md#loyalitas-dan-reward), O | Versi program, ledger, katalog, stok, klaim reward serta reservasi poin dan stok. | Bedakan klaim reward dari klaim profil. Telusuri kredit per kegiatan/profil ke partisipasi terverifikasi, pembalikan ke entri asal, dan klaim ke ketentuan historis. |
| [Pengingat, publikasi dan audit](./sdd.md#pengingat-publikasi-dan-audit), D, G, M–N, Q | Pekerjaan pengingat terkait versi jadwal; konten/media berversi; audit merujuk aktor dan objek. | Bedakan pekerjaan, percobaan dan hasil kirim. Kalender, direktori dan top 3 adalah tampilan baca; tema lokal dan berbagi manual tidak memerlukan tabel server baru. Telusuri [KPI-01–05](./sdd.md#ketertelusuran-dan-batas-desain) tanpa menciptakan tabel per KPI. |

## Urutan implementasi dokumen

| Langkah | Dependensi | Hasil dan kriteria selesai |
|---|---|---|
| 1. Inventarisasi | Tujuh diagram, catatan modul, [SRS A–Q](./srs.md) dan [indeks backlog](./sdd.md#indeks-ketertelusuran-backlog). | Indeks kerja: proses → modul pemilik → entitas → arti satu rekaman → field/relasi → bagian sumber. Satukan entitas yang muncul di beberapa diagram; tandai fakta tersimpan, turunan baca dan data lokal secara terpisah. |
| 2. Cocokkan bukti per detail | Indeks langkah 1; gunakan [backlog](./product-backlog.md) untuk skenario, [PRD](./prd.md) untuk lingkup dan [HLSD](./hlsd.md) untuk batas komponen. | Untuk tiap detail, identifikasi lapisan dan status sumber. Catat aturan bisnis, desain logis, validasi input dan skema fisik secara terpisah. Bila dua sumber selapis dan seversi berbeda, tampilkan kedua rujukan dan pertanyaannya. |
| 3. Tentukan bentuk entri | Matriks bukti langkah 2 dan [templat skill](../../../.fidelya/skills/data-dictionary/assets/data-dictionary-template.md). | Jika detail lengkap dan konsisten, cukup tautkan bagian sumber beserta konteks/statusnya. Jika parsial, tambahkan hanya detail yang kurang atau berkonflik. Gunakan tabel lengkap hanya untuk detail yang belum terdokumentasi; jangan menduplikasi definisi lintas modul. |
| 4. Susun draf per kelompok | Langkah 3; keputusan terbuka menahan detail terdampak saja. | Mulai dari identitas dan kegiatan sebagai target rujukan, lanjutkan fakta olahraga, keuangan dan apresiasi, lalu publikasi, pengingat dan audit. Pisahkan arti bisnis, tipe penyimpanan, format, kewajiban input, nullabilitas, default, constraint, target referensi dan contoh sintetis. Nyatakan kombinasi field, kondisi aktif dan lingkup versi pada tingkat entitas. |
| 5. Uji baca dan serahkan untuk review | Draf dan register di bawah. | Cocokkan nama/target kunci dengan diagram, lalu catat lintasan field dan sumber atau celah per skenario. Periksa tautan, akses terhadap data privat dan kecocokan contoh dengan aturan yang diketahui. Uji baca bukan bukti transaksi, konkurensi atau kontrol akses berjalan. |

**Contoh cara menilai bukti:** ERD kegiatan menampilkan `sesi_id`, `profil_id` dan `konfirmator_id` pada RSVP. Bagian ERD adalah **sumber aturan**; identitas sesi atau profil yang ditunjuk adalah **referensi data**. Notasi `id` tidak menetapkan UUID, panjang string, atau format API. Field wajib pada formulir juga tidak membuktikan `NOT NULL`; default yang belum diketahui bukan `DEFAULT NULL`.

**Pemeriksaan sumber pada langkah 2:** rujuk konvensi waktu SDD sebagai *usulan*: waktu kejadian berupa instant bila relevan, zona kegiatan tetap diperlukan untuk tampilan, dan batas periode mengikuti zona bisnis. Jangan menyimpulkan tipe kolom PostgreSQL atau zona default dari konvensi ini. Jika tersedia, cocokkan skema atau aturan validasi yang versinya sesuai pada lapisan masing-masing. Jika tidak tersedia, lanjutkan penyusunan logis tanpa mengisi detail fisik dengan tebakan.

## Keputusan terbuka

Status keputusan mengikuti [register SDD §9](./sdd.md#9-register-keputusan-terbuka); pertanyaan struktural mengikuti [batas desain ERD](./sdd.md#ketertelusuran-dan-batas-desain). Semua pertanyaan di bawah berstatus **Perlu konfirmasi**, bukan aturan yang berlaku.

| Sumber | Pertanyaan dan detail kamus yang tertahan |
|---|---|
| D-01, R-01 | Apa sumber/skala skill dan baseline, toleransi, aturan penalti, seri, fakta tidak lengkap, penilaian dan achievement? Jangan kunci domain nilai, rumus atau versi aturan. |
| D-02 | Bukti kepemilikan, masa berlaku kode, batas percobaan dan alur reset apa yang berlaku? Jangan tetapkan format kode, default kedaluwarsa atau batas percobaan. |
| D-03, API-01 | Bagaimana persetujuan kanal dibuktikan, kapan pengingat jatuh tempo dan apa arti hasil provider? Tunda pemetaan status eksternal dan format payload sampai kontrak tersedia; definisi pekerjaan domain tetap dapat disusun. |
| D-04, D-05 | Siapa boleh membaca bukti/media/lokasi, berapa retensinya, apa tarif/periode kewajiban dan siapa pemilih/calon yang layak? Tunda parameter, bukan pemetaan objek. |
| D-06 | Periode, zona, nominal, stok dan petugas mana berlaku untuk versi program saat klaim? Jangan gunakan nilai katalog terkini sebagai nilai historis. |
| D-07 | Apa dasar peringkat, aturan seri, hadiah dan audiens tahunan? Jumlah penerima per posisi dan dasar loyalitas belum dapat dipastikan. |
| D-08 | Apa zona default dan bukti interval aktif, jeda serta pembanding manual KPI-02? Untuk KPI-04, apakah peserta saat penutupan disimpan sebagai snapshot atau direkonstruksi? Jangan mengganti menit aktif dengan durasi kalender. |
| ERD kegiatan; [PB-49](./product-backlog.md#ac-pb-49) | Apakah ID laga tetap saat revisi jadwal? Tim mana membatasi keunikan nomor roster, dan bagaimana nomor historis dipertahankan? Tunda target lintas revisi dan lingkup kunci roster. |
| ERD keuangan | Apakah putusan merujuk satu bukti atau satu pengajuan dengan beberapa berkas? Tunda kardinalitas serta target detail bukti–putusan. |
| ERD hasil dan loyalitas | Bagaimana penalti, keberatan, kontribusi dan kredit menunjuk fakta atau versi asal? Dokumentasikan kebutuhan telusur tanpa menetapkan FK yang belum disepakati. |

Untuk setiap field, gunakan **Belum diketahui** bila bukti tidak tersedia, **Perlu konfirmasi** bila ada keputusan atau konflik spesifik, **Usulan** untuk desain baru, dan **Tidak berlaku** hanya bila detail memang tidak relevan.

## Pemeriksaan akhir

Pada langkah 5, cocokkan inventaris dengan ketujuh diagram **dan** narasi modul dalam dua arah: setiap entitas dan field sumber harus ditemukan sebagai rujukan, pelengkap, atau celah eksplisit; setiap entri tambahan harus memiliki dasar atau label **Usulan**. Cakupan proses A–Q saja belum membuktikan semua field terpetakan. Catat hasil per langkah dan deviasinya di luar bagian siap semat.

Draf siap direview bila seluruh A–Q tercakup atau diberi alasan pengecualian, setiap detail memiliki rujukan atau status, dan setiap keputusan terbuka menunjuk detail yang dapat diperbarui tanpa menulis ulang domain lain. Verifikasi sedikitnya lintasan klaim ulang tanpa pindah histori; RSVP bantuan dan mandiri pada slot terakhir; revisi jadwal terhadap pengingat lama; otorisasi pencatat per laga ([PB-24](./product-backlog.md#ac-pb-24)); putusan ulang tanpa kas ganda; koreksi skor versus koreksi partisipasi; klaim bersaing atas stok terakhir; serta hasil voting publik tanpa membuka pilihan pribadi.

**Penempatan:** utamakan bagian ringkas di SDD dengan tautan ke ERD dan narasi yang sudah lengkap. Buat satu kamus mandiri beserta rujukan siap tempel di SDD hanya bila detail baru memerlukan versi tersendiri, pembaruan lebih sering, atau dipakai beberapa konsumen. Pelaksanaan rencana tidak mencakup DDL, migrasi atau perubahan aplikasi.
