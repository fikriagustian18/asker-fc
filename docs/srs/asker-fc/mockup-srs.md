# Mockup SRS — Asker FC

- Versi: 2.12 · Tanggal: 17 November 2026
- Status: selesai — revisi tema v2.12; enam dokumen diselaraskan dan empat PNG Light Mode diperiksa. Batas raster dan keputusan produksi lama dicatat; bukan implementasi atau uji aplikasi.
- Upstream: [Details v2.12](./03-product-details.md), [PRD v2.12](./02-prd.md). Revisi akses member diotorisasi pengguna 15 November 2026. Revisi landing page: instruksi pengguna 15 November 2026; rencana v2.20 bagian 16. Revisi tema: persetujuan pengguna 17 November 2026 atas analisis v1.0; rencana v2.20 bagian 17.
- Seluruh angka/nama pada contoh sintetis. Gambar referensi bukan prototipe atau bukti uji aksesibilitas; teks spesifikasi mengatur perilaku. Default domain usulan mengikuti Details, belum aturan klub yang disahkan.


> **Keputusan berlaku v2.9 — pembagian tim:** Anggota mendaftar kegiatan secara individu; sistem mengacak peserta dengan mempertimbangkan skill agar tim seimbang. Admin mengatur jumlah/kapasitas tim, memeriksa kelengkapan data, memicu pembagian, meninjau hasil dan mengunci susunan; bukan memilih pemain ke tim secara manual. UI Roster Admin, undangan/pengajuan/penerimaan roster antartim dan mode acak murni tidak digunakan pada alur ini. Ketentuan antartim/tagihan tim pada bagian lama menjadi catatan scope sebelumnya, bukan alur aktif; bila dibutuhkan sebagai format terpisah harus ditentukan kembali. Daftar tim hasil sistem tetap dapat dibaca. Rating tetap dihitung sistem; sumber/skala skill dan toleransi keseimbangan harus ditetapkan sebelum implementasi, tanpa otomatis menyamakan skill dengan rating.


> **Keputusan berlaku v2.10 — akses member:** Admin berwenang membuat profil member terlebih dahulu. Member membuat akun username/password atau masuk dengan Google, mengajukan klaim profil, lalu Admin memverifikasi kepemilikannya. Akun, keanggotaan dan klaim memiliki status terpisah; login berhasil tidak otomatis memberi akses pribadi. Administrasi profil member dapat berjalan sebelum akun terhubung. Rincian berlaku pada PRD revisi akses member, Details bagian 16 dan Mockup SRS bagian 13; ketentuan lama yang mewajibkan akun/email terverifikasi untuk seluruh administrasi member digantikan oleh revisi ini. Aturan pembagian tim v2.9 tetap berlaku; bantuan pendaftaran individu oleh petugas tidak memberikan hak memilih pemain ke tim secara manual.

## 1. Sistem visual dan layout bersama

**Kick & Kumpul** tetap santai dan energik dengan **hitam dan gold dominan sesuai logo**, ditetapkan pengguna 10 November 2026, menggantikan hijau–putih–kuning v2.0. [Logo asli](./assets/logo-asker-fc.png) tidak dimodifikasi warna/desain/rasio 1:1; implementasi memakai berkas asli. Tema gelap hitam–gold adalah default, pilihan eksplisit pengguna disimpan. Tema terang tetap tersedia dengan permukaan netral, header hitam dan aksen gold.

| Token | Tema terang | Tema gelap (default) | Pemakaian |
|---|---|---|---|
| Background | #F5F5F5 | #09090B | Latar halaman |
| Surface | #FFFFFF | #18181B | Kartu/dialog/input |
| Text | #18181B | #FAFAFA | Teks utama |
| Secondary | #52525B | #C4C4CC | Helper/status sekunder |
| Brand/link | #765600 | #E4B83F | Tautan bergaris bawah; gold terang bukan teks kecil di putih |
| Header/sidebar | #09090B / teks #FAFAFA | #09090B / teks #FAFAFA | Item terpilih #332A14 dengan teks #E4B83F |
| CTA | #E4B83F / teks #09090B | #E4B83F / teks #09090B | Acuan gold solid; gradien diuji pada titik terlemah |
| Input border | #71717A | #8B8B94 | Batas kontrol |
| Focus | #765600 | #E4B83F | Outline dengan offset; CTA memakai ring dua lapis kontekstual pada bagian 15 |
| Error | #B91C1C | #FCA5A5 | Ikon + teks, bukan warna saja |
| Disabled | #E4E4E7 / teks #52525B | #27272A / teks #A1A1AA | Alasan terlihat, tanpa perlakuan CTA gold aktif |

Gold dipakai pada CTA, ikon penting, nav/tab aktif dan statistik; charcoal membedakan kartu dari latar hitam. Putih/perak menjadi pendukung. Hijau bukan warna brand; identitas jersey Tim Hijau dan status semantik berlabel boleh mempertahankannya. Gold tidak berarti sukses; setiap status memakai label/ikon eksplisit.

Kontras token dihitung pada manifest. Border dekoratif boleh lebih halus tetapi field yang perlu dikenali menggunakan token input border. Status selalu memakai label/ikon. Tombol nonaktif menyertakan alasan; tidak memakai gold aktif tanpa aksi yang dapat dijalankan. Hover/selected harus mempertahankan kontras; pengujian aktual tetap pekerjaan implementasi.

Rekomendasi tipografi: **Poppins Bold 700** untuk judul (mobile 24–32 px, desktop 28–40 px), Poppins 400/500 untuk isi 16 px dengan tinggi baris 1,5; fallback system-ui/sans-serif. Bebas Neue tetap alternatif contoh pengguna, tidak dipakai bersamaan tanpa alasan. Teks kecil minimum usulan 14 px untuk helper, bukan informasi kritis. Label tindakan tidak memakai huruf dekoratif atau seluruh kapital panjang.

Foto aksi asli anggota pada hero/album, dengan izin tayang dan crop responsif yang mempertahankan subjek; overlay teks harus tetap terbaca. Belum ada foto asli di aset proyek: area terkait memakai placeholder berlabel “Foto aksi anggota • menunggu unggahan”. Ini sengaja menandai konten belum tersedia, bukan klaim bahwa foto asli telah diproduksi. Profil kosong memakai inisial. Sponsor tanpa aset tidak diberi logo fiktif. Logo asli 640×640 ditempatkan secara contain di header/brand sidebar, usulan 48–64 CSS px mobile dan 72–88 px desktop, alt “Logo Asker FC”; nama di sebelah tidak perlu dibaca ganda.

Tone: akrab dan humoris pada ajakan/empty state (“Sepatu siap, tinggal kamu!”, “Belum ada laga. Saatnya ajak teman main!”). Sukses RSVP: “Kamu sudah terdaftar. Sampai ketemu di lapangan!” Error: “Kuota baru saja penuh. Pendaftaranmu belum terkonfirmasi.” Pembayaran: “Bukti tersimpan, menunggu verifikasi petugas.” Jangan bercanda tentang tunggakan, kemampuan atau kegagalan pemain. Kata-kata nominal, waktu, status dan langkah pemulihan harus jelas.

Alur utama: **buka link → lihat jadwal → RSVP → terima pengingat → main → lihat skor dan foto → bayar iuran**. Navigasi anggota mobile: Beranda (SCR-04), Jadwal (SCR-23), Tim (SCR-24), Lainnya (panel Hasil SCR-11, Galeri SCR-26, Kas SCR-28, Kontak SCR-29; Toko SCR-36 hanya bila aktif). Profil SCR-12 dan preferensi SCR-33 melalui header/profil. Desktop memakai tautan area utama dan sidebar pengelolaan. Layar masuk/form tugas dapat hanya memiliki Kembali tanpa nav bawah.

Viewport referensi 390×844 mobile dan 1440×900 desktop; raster asli generator disimpan tanpa resize. Semua layar berfungsi pada 360/390/430 px dan desktop. Breakpoint usulan 768 px: sidebar menjadi drawer, form satu kolom, tabel menjadi kartu atau area scroll berlabel. Tidak ada fungsi pengelola yang hilang di HP. Target sentuh usulan ≥44×44 px; ruang bawah konten mencegah nav/CTA sticky menutup isi. Konten panjang membungkus; modal hampir penuh di HP, Escape/Batal menutup dan mengembalikan fokus ke pemicu. Form kotor meminta konfirmasi buang perubahan; memilih batal pada dialog mempertahankan input.

Aksesibilitas: skip link, heading berurutan, label permanen, nama ikon, fokus terlihat, urutan keyboard sesuai hierarki dan pesan diumumkan tanpa warna saja. Fokus ke judul setelah navigasi dan ke error pertama saat validasi; dialog menahan fokus selama terbuka. Pembagian tim tersedia lewat tombol pengacakan/pratinjau tanpa drag atau penempatan pemain manual. Status bisnis terpisah dari loading/error UI. Cakupan publikasi diterapkan juga pada media/tautan, bukan hanya menyembunyikan menu.
## 2. State dan interaksi bersama

| State | Masuk | Respons dan keluar |
|---|---|---|
| Default/active/selected | Data tersedia/filter dipilih | Tampilkan status dan filter aktif dengan teks; tidak menyamakan selected dengan izin |
| Loading | Membuka/memuat ulang | Skeleton sesuai struktur, label Memuat; cegah aksi yang membutuhkan data sampai versi diketahui |
| Saving/disabled | Submit valid dimulai | CTA Sedang menyimpan dan cegah klik ganda; disabled memiliki alasan bila prasyarat belum lengkap |
| Empty | Tidak ada objek atau filter nol hasil | Jelaskan mana penyebabnya, tawarkan Ubah filter/CTA sesuai izin; bukan menampilkan data contoh sebagai data nyata |
| Validation/error | Input salah atau operasi gagal pasti | Field error + ringkasan, pertahankan input nonrahasia, Coba lagi bila aman |
| Unknown save | Koneksi putus setelah submit | Status penyimpanan belum diketahui + Cek status; jangan mengasumsikan gagal dan langsung membuat ulang |
| Unauthorized/session expired | Izin dicabut/sesi habis | Sembunyikan data terbatas, masuk ulang atau kembali SCR-04; cek ulang versi sebelum retry |
| Success | Hasil simpan terkonfirmasi | Pesan ringkas + status baru + tujuan navigasi; tidak menjanjikan kanal eksternal terkirim |
| Focus/hover | Keyboard/pointer | Outline fokus jelas, label dan konten tidak berubah hanya karena hover |

Pesan validasi dan batas input mengikuti bagian 5 Product Details. Kembali/Batal pada form kotor meminta konfirmasi Buang perubahan; membatalkan dialog mempertahankan form. Field rahasia tidak dipulihkan. Perilaku simpan tidak pasti, konflik versi dan presensi parsial mengikuti bagian 6 Product Details.

## 3. Inventaris final layar

Inventaris dasar berikut memuat SCR-01–36; inventaris aktif v2.11 tetap 42 layar termasuk satu toko kondisional. SCR-37–40 tercantum setelah tabel dan SCR-41/42 pada bagian 13. Landing page SCR-04 serta dampak layar tujuan mengikuti bagian 14; akses member mengikuti bagian 13. Semua mempunyai spesifikasi teks; referensi gambar historis dijelaskan per revisi. ID lama tetap.

| ID | Tujuan/aktor | Fitur / flow / AC | Masuk → keluar | Viewport dan state representatif | Gambar |
|---|---|---|---|---|---|
| SCR-01 Masuk | Calon anggota/anggota | FEAT-01 / FLOW-01 / AC-01–04 | Tautan internal atau SCR-04 saat belum masuk → SCR-02, SCR-03, SCR-04 atau tujuan internal semula | Responsif; 390×844; form kosong | Sesuai manifest aktif v7; bila tidak tercantum, spesifikasi teks |
| SCR-02 Buat akun | Calon anggota | FEAT-01 / FLOW-01 / AC-01–03 | SCR-01 atau penyelesaian Google → SCR-41; SCR-03 opsional; kembali SCR-01 | Responsif; 390×844; default terisi | Tidak; spesifikasi teks |
| SCR-03 Pemulihan akun dan email opsional | Pemilik akun | FEAT-01 / FLOW-01 / AC-01,04 | SCR-01/02 atau tautan email → SCR-01 atau tujuan masuk semula | Responsif; 390×844; default terisi | Tidak; spesifikasi teks |
| SCR-04 Landing page komunitas | Publik/anggota; ringkasan publik | FEAT-19/24, FLOW-13/35, AC-45–47/183–192 | Beranda → SCR-05/12/23/24/26/27/29/39/41 | 390×844 / 1440×900 dengan scroll; state per blok | [Papan v2.11](./mockups/landing-page-v2.11.png); spesifikasi bagian 14 |
| SCR-05 Detail kegiatan dan RSVP | Publik pembaca sesi terbit; anggota peserta; pengelola scoped | FEAT-03, FEAT-04, FEAT-12, FEAT-20, FLOW-03, FLOW-04, FLOW-12, FLOW-13, AC-08–AC-15, AC-37–AC-38, AC-48–AC-50 | Tautan langsung/SCR-04/SCR-23 → SCR-06/SCR-07/SCR-09/SCR-27/SCR-28/SCR-33 | Responsif; default/empty/error/success | Lihat manifest; lainnya teks |
| SCR-06 Status pendaftaran individu | Anggota untuk diri sendiri; pengelola untuk tim yang ditugaskan | FEAT-04, FEAT-11, FLOW-04, FLOW-11, AC-12–AC-15, AC-33, AC-36 | SCR-05/undangan → SCR-05/SCR-07/SCR-20/SCR-33 | Responsif; default/empty/error/success | Lihat manifest; lainnya teks |
| SCR-07 Tim dan roster | Anggota pembaca dan pengelola yang ditugaskan | FEAT-04, FEAT-05 / FLOW-04, FLOW-05 / AC-13–18 | SCR-05/06/11 → SCR-06/05/20; pengelola SCR-15/16 | Responsif; 390×844; contoh terisi | Sesuai manifest aktif v7; bila tidak tercantum, spesifikasi teks |
| SCR-08 Jadwal pertandingan | Anggota, pencatat, pengelola | FEAT-06, FEAT-12 / FLOW-06, FLOW-12 / AC-19–21,37–38 | SCR-04/05/17 → SCR-09/10 sesuai peran; kembali SCR-05 | Responsif; 390×844; contoh terisi | Sesuai manifest aktif v7; bila tidak tercantum, spesifikasi teks |
| SCR-09 Detail hasil pertandingan | Pembaca sesuai izin hasil; petugas laga/pengelola | FEAT-07, FEAT-09, FEAT-21, FEAT-22, FEAT-23, FLOW-07, FLOW-09, FLOW-16, FLOW-17, FLOW-18, AC-22–AC-25, AC-29–AC-30, AC-51–AC-56, AC-59, AC-67 | SCR-08/SCR-11/SCR-12 → SCR-10/SCR-18/SCR-25/SCR-27/SCR-28 | Responsif; default/empty/error/success | Lihat manifest; lainnya teks |
| SCR-10 Pencatatan skor dan partisipasi | Pencatat laga/pengelola | FEAT-07, FEAT-09 / FLOW-07, FLOW-09 / AC-22,25,29 | SCR-08/09 → SCR-09; pengelola ke SCR-19 bila presensi kurang | Responsif; 390×844; contoh terisi | Sesuai manifest aktif v7; bila tidak tercantum, spesifikasi teks |
| SCR-11 Hasil & Klasemen | Pembaca sesuai izin publikasi | FEAT-07, FEAT-08, FEAT-22, FEAT-23, FLOW-07, FLOW-08, FLOW-17, FLOW-18, AC-22–AC-27, AC-59, AC-67 | Lainnya/SCR-05 → SCR-09/SCR-07/SCR-25/SCR-27/SCR-28 | Responsif; default/empty/error/success | Lihat manifest; lainnya teks |
| SCR-12 Profil dan statistik anggota | Pemilik profil; pembaca sesuai cakupan foto/roster | FEAT-01, FEAT-09, FEAT-10, FEAT-25, FLOW-01, FLOW-09, FLOW-10, FLOW-20, AC-01–AC-04, AC-28, AC-31–AC-32, AC-71–AC-73, AC-87–AC-90 | Header/SCR-24/SCR-07 → SCR-05/SCR-09/SCR-25/SCR-33 | Responsif; default/empty/error/success | Lihat manifest; lainnya teks |
| SCR-13 Dashboard pengelola dan tugas | Pengelola scoped; pencatat hanya tugas laga; superadmin sesuai delegasi | FEAT-02, FEAT-03, FEAT-07, FEAT-15, FEAT-16, FEAT-21, FEAT-22, FEAT-23, FEAT-24, FLOW-02, FLOW-03, FLOW-07, FLOW-14–FLOW-19, AC-05–AC-11, AC-23, AC-79–AC-86 | SCR-04 Kelola → layar pengelolaan sesuai kewenangan | Responsif; default/empty/error/success | Lihat manifest; lainnya teks |
| SCR-14 Form konfigurasi kegiatan | Superadmin membuat; pengelola mengubah kegiatan tugasnya | FEAT-03, FEAT-15, FEAT-20, FEAT-26, FLOW-03, FLOW-13, FLOW-15, FLOW-21, AC-08–AC-11, AC-48–AC-49, AC-82–AC-83, AC-74 | SCR-13 → SCR-13/SCR-05 | Responsif; default/empty/error/success | Lihat manifest; lainnya teks |
| SCR-15 Peserta individu dan bantuan daftar | Pengelola | FEAT-04 / FLOW-04 / AC-12–15 | SCR-13/05 Kelola peserta → SCR-07/16/13 | Responsif; 390×844; default terisi | Tidak; spesifikasi teks |
| SCR-16 Pembagian otomatis berbasis skill dan penguncian | Pengelola kegiatan | FEAT-05, FEAT-16, FLOW-05, FLOW-14, AC-16–AC-18, AC-42, AC-79–AC-81 | SCR-13/SCR-15 → SCR-32/SCR-17/SCR-22 | Responsif; default/empty/error/success | Lihat manifest; lainnya teks |
| SCR-17 Penyusunan jadwal | Pengelola | FEAT-06 / FLOW-06 / AC-19–21 | SCR-13/16 → SCR-08/13 | Responsif; 390×844; default terisi | Tidak; spesifikasi teks |
| SCR-18 Validasi dan koreksi hasil | Pengelola | FEAT-07 / FLOW-07 / AC-23–25 | SCR-13/09 → SCR-09/11/22 | Responsif; 390×844; default terisi | Tidak; spesifikasi teks |
| SCR-19 Presensi kegiatan | Pengelola | FEAT-09 / FLOW-09 / AC-28–30 | SCR-13 atau konflik partisipasi SCR-10 → SCR-13/10/12 | Responsif; 390×844; default terisi | Tidak; spesifikasi teks |
| SCR-20 Tagihan dan verifikasi pembayaran | Pemilik tagihan; verifikator sesuai biaya kegiatan atau delegasi kas | FEAT-11, FEAT-23, FLOW-11, FLOW-18, AC-33–AC-36, AC-62–AC-67 | SCR-28/SCR-05/SCR-06/SCR-07 atau petugas SCR-13/SCR-31 → asal/SCR-22 | Responsif; default/empty/error/success | Lihat manifest; lainnya teks |
| SCR-21 Administrasi anggota, tamu dan akses | Superadmin/delegasi member; peran hanya superadmin | FEAT-02, FEAT-26, FLOW-02, FLOW-21, AC-05–AC-07, AC-74–AC-76 | SCR-13 → SCR-13/SCR-22 | Responsif; default/empty/error/success | Lihat manifest; lainnya teks |
| SCR-22 Riwayat perubahan operasional | Petugas sesuai cakupan objek/delegasi | FEAT-02, FEAT-05, FEAT-06, FEAT-07, FEAT-09, FEAT-11, FEAT-15, FEAT-16, FEAT-21–FEAT-24, FLOW-02, FLOW-05–FLOW-07, FLOW-09, FLOW-11, FLOW-14–FLOW-19, AC-05, AC-18, AC-21, AC-24, AC-30, AC-35, AC-56, AC-61, AC-66 | Layar petugas → objek asal yang masih berhak | Responsif; default/empty/error/success | Lihat manifest; lainnya teks |
| SCR-23 Jadwal & Daftar | Publik/anggota | FEAT-20, FLOW-13, AC-48–AC-50 | SCR-04/nav Jadwal → SCR-05 | Responsif 390×844/1440×900; default/empty/error | Sesuai manifest; lainnya teks |
| SCR-24 Tim & Pemain | Anggota; publik hanya profil terbit | FEAT-01, FEAT-10, FEAT-21, FLOW-01, FLOW-10, FLOW-16, AC-87–AC-90, AC-55 | Nav Tim/SCR-04 → SCR-07/SCR-12/SCR-25 | Responsif 390×844/1440×900; default/empty/error | Sesuai manifest; lainnya teks |
| SCR-25 Voting dan hasil apresiasi | Pemilih berhak/pembaca hasil berizin | FEAT-21, FLOW-16, AC-51–AC-56 | SCR-09/SCR-24 → SCR-09/SCR-24 | Responsif 390×844/1440×900; default/empty/error | Sesuai manifest; lainnya teks |
| SCR-26 Galeri pertandingan | Pembaca sesuai cakupan | FEAT-22, FLOW-17, AC-58–AC-60 | Lainnya/SCR-04 → SCR-27 | Responsif 390×844/1440×900; default/empty/error | Sesuai manifest; lainnya teks |
| SCR-27 Album dan detail media | Pembaca sesuai cakupan | FEAT-22, FLOW-17, AC-58–AC-61 | SCR-26/SCR-09/SCR-05 → SCR-09/SCR-28 | Responsif 390×844/1440×900; default/empty/error | Sesuai manifest; lainnya teks |
| SCR-28 Kas & Iuran anggota | Anggota; tamu hanya tagihan kegiatan sendiri | FEAT-23, FLOW-18, AC-62–AC-67 | Lainnya/SCR-27/SCR-05 → SCR-20 | Responsif 390×844/1440×900; default/empty/error | Sesuai manifest; lainnya teks |
| SCR-29 Kontak & Sponsor | Publik | FEAT-24, FLOW-19, AC-68–AC-70 | Lainnya/SCR-04 → WhatsApp/tujuan luar | Responsif 390×844/1440×900; default/empty/error | Sesuai manifest; lainnya teks |
| SCR-30 Kelola galeri | Pengelola sesi/petugas media berhak | FEAT-22, FLOW-17, AC-57–AC-61 | SCR-13 → SCR-26/SCR-27/SCR-22 | Responsif 390×844/1440×900; default/empty/error | Sesuai manifest; lainnya teks |
| SCR-31 Kelola kas, tagihan dan verifikasi | Petugas kas komunitas; biaya kegiatan sesuai penugasan | FEAT-23, FEAT-11, FLOW-18, FLOW-11, AC-62–AC-67, AC-33–AC-36 | SCR-13 → SCR-20/SCR-22/SCR-28 | Responsif 390×844/1440×900; default/empty/error | Sesuai manifest; lainnya teks |
| SCR-32 Penilaian skill privat | Penilai ditugaskan; pemain baca nilai diri | FEAT-16, FLOW-14, AC-42, AC-79–AC-81 | SCR-16/SCR-12 → SCR-16/SCR-22 | Responsif 390×844/1440×900; default/empty/error | Sesuai manifest; lainnya teks |
| SCR-33 Preferensi dan pemantauan pengingat | Anggota untuk diri; pengelola untuk sesi tugasnya | FEAT-15, FLOW-15, AC-41, AC-82–AC-86 | SCR-05/SCR-12/SCR-13 → asal/SCR-22 | Responsif 390×844/1440×900; default/empty/error | Sesuai manifest; lainnya teks |
| SCR-34 Kelola voting | Petugas voting laga atau delegasi bulanan | FEAT-21, FLOW-16, AC-51–AC-56 | SCR-13/SCR-25 → SCR-25/SCR-22 | Responsif 390×844/1440×900; default/empty/error | Sesuai manifest; lainnya teks |
| SCR-35 Kelola kontak dan sponsor | Delegasi publikasi komunitas | FEAT-24, FLOW-19, AC-68–AC-70 | SCR-13 → SCR-29/SCR-22 | Responsif 390×844/1440×900; default/empty/error | Sesuai manifest; lainnya teks |
| SCR-36 Toko/Merchandise kondisional | Anggota/publik bila modul disahkan aktif | FEAT-27, AC-77 | Lainnya hanya jika aktif → WhatsApp/kembali | Responsif 390×844/1440×900; default/empty/error | Sesuai manifest; lainnya teks |

Inventaris sampai v2.9 berjumlah 40 layar; v2.10 menambah SCR-41/42 pada bagian 13: SCR-37/SCR-38 pada [bagian 10](#10-loyalitas-dan-reward--perluasan-v26), serta SCR-39/SCR-40 pada bagian 12. Navigasi Lainnya dan profil diri menautkan Reward Saya; dashboard pengelola menautkan Kelola Reward sesuai delegasi. Peringkat dan finalisasi tahunan menggunakan referensi gambar v2.8.

| Layar tambahan v2.8 | Aktor | Relasi | Navigasi | Referensi |
|---|---|---|---|---|
| SCR-39 Penghargaan tahunan | Anggota; publik hanya jika diizinkan | FEAT-30, US-38, AC-159–162, FLOW-30, STATE-26 | SCR-12/24/37 → SCR-39 → profil penerima/kembali | gambar statis; bagian 12 |
| SCR-40 Kelola penghargaan tahunan | Delegasi penghargaan komunitas | FEAT-30, US-39, AC-163–166, FLOW-31, STATE-26 | SCR-13/38 → SCR-40 → SCR-39/22 | gambar statis; bagian 12 |

## 4. Spesifikasi screen-by-screen

### SCR-01 — Masuk

**Konteks:** FEAT-01, FLOW-01, AC-01–04. Masuk dari tautan kegiatan/klaim atau Beranda; tujuan internal dipertahankan. Keluar SCR-02/03/41 atau tujuan yang berhak.

**Layout:** Logo asli → Kick & Kumpul → Masuk → Username → Password dengan Tampilkan/sembunyikan → Masuk → Lanjutkan dengan Google → Buat akun / Lupa password. Helper: “Profilmu sudah disiapkan Admin. Masuk lalu klaim profilmu.” Email bukan label login password.

**Interaksi:** Masuk berhasil tetapi belum terhubung → SCR-41, termasuk klaim Menunggu/Ditolak; sudah terhubung → tujuan internal setelah cek izin. Google dibatalkan → form tetap; autentikasi gagal → pesan netral dan sandi dikosongkan. Jangan otomatis menjalankan RSVP setelah login/approval. Google pertama kali → persetujuan usia/kebijakan SCR-02 bila belum ada, lalu SCR-41.

**State/aksesibilitas:** Default, loading, error kredensial, sesi berakhir, akun Nonaktif dan sukses. Label permanen, autocomplete username/current-password, password dapat ditempel, tombol minimum 44 px. Form satu kolom; ketentuan state bersama bagian 2 berlaku.

### SCR-02 — Buat akun

**Konteks:** FEAT-01, FLOW-01, AC-01/02/03. Masuk dari SCR-01; keluar SCR-41, SCR-03 untuk verifikasi email opsional, atau Kembali.

**Layout mode username:** Kembali → Buat akun → Username → Password/konfirmasi → Email pemulihan (opsional) → deklarasi 18+ dan persetujuan kebijakan (tidak tercentang awal) → Buat akun. Helper: “Data member tidak perlu diisi ulang.” Mode penyelesaian Google hanya menampilkan persetujuan yang belum tercatat; tidak meminta username, password atau data profil resmi.

**Interaksi:** Submit valid membuat akun login satu kali, lalu SCR-41 dengan kode/tujuan semula. Email opsional mengirim verifikasi untuk pemulihan saja; member dapat lanjut klaim tanpa menunggu email. Username tidak tersedia menyorot field; usia tidak memenuhi menolak pendaftaran; Google dibatalkan kembali SCR-01. Kembali dengan input berubah menawarkan buang perubahan. Password tidak dipulihkan.

**State/aksesibilitas:** Default, validasi, saving, simpan tidak diketahui/Cek status, error jaringan, sukses. Jangan menyebut akun sudah terhubung pada sukses register. Label/helper permanen; keyboard berurutan; ringkasan error menuju field pertama; autocomplete new-password.

### SCR-03 — Pemulihan akun dan verifikasi email opsional

**Konteks:** FEAT-01, FLOW-01/34, AC-04/179/182. Masuk SCR-01/02/12 atau tautan reset/verifikasi; keluar SCR-01 atau pengaturan akun.

**Layout:** Pulihkan akun → Email pemulihan → Kirim instruksi → “Tidak punya email pemulihan?” → Minta bantuan Admin. Tautan reset sah menampilkan Password baru/konfirmasi → Simpan password. Halaman bantuan menjelaskan username/ID member dapat disampaikan melalui kontak klub, tidak meminta password atau kode Google; tidak menyatakan pemulihan disetujui otomatis.

**Interaksi:** Permintaan memberi pesan netral, terlepas dari keberadaan akun. Tautan valid hanya sekali; expired/dicabut/sudah dipakai memberi Minta ulang. Sukses reset → Masuk, sesi lama dicabut. Verifikasi email sukses berbunyi “Email pemulihan terverifikasi”; tidak mengubah status klaim atau keanggotaan. Jeda kirim ulang mengikuti Details.

**State/aksesibilitas:** Menunggu email, gagal kirim, valid, kedaluwarsa, dicabut, terpakai, sukses; status terbaca tanpa warna. Batal tidak mengganti password. State bersama termasuk timeout/Cek status berlaku; bantuan manual bukan janji pengiriman pesan otomatis.

### SCR-04 — Beranda komunitas

**Spesifikasi aktif:** lihat [landing page v2.11 bagian 14](#14-landing-page-komunitas--v211). FEAT-19/24, FLOW-13/35, AC-45–47/183–192. Bagian ringkas ini merujuk spesifikasi lengkap tersebut; layout/gambar Beranda v3 kini historis.

**Hierarki dan konten:** Header → profil/hero → Total pemain, Event selesai, Event aktif → Daftar pemain, Daftar event, Papan peringkat → event aktif → top 3 → galeri → sponsorship → footer/nav mobile.

**State khusus:** Tidak ada sesi memberi ajakan dan Lihat jadwal; konten draft tidak tampil dan angka belum tersedia tidak dibuat nol; tanpa foto memakai placeholder berlabel. Default/loading/selected/saving/empty/error/success/focus mengikuti bagian 2; status UI tidak mengubah status bisnis. Saat hasil simpan belum diketahui, Cek status mendahului retry.

**Interaksi:** Gabung Main ke SCR-05; Daftar pemain ke SCR-24; Daftar event ke SCR-23; Papan peringkat ke SCR-39. Galeri/sponsor ke SCR-26/27/29. Data contoh baru 128 pemain/24 event selesai/3 event aktif bukan data riil. Administrasi konten di SCR-35 sesuai delegasi; seluruh tujuan dan state mengikuti bagian 14.

**Constraints/responsive:** Referensi 390×844 atau 1440×900, uji 360/390/430 px dan desktop. Form bertumpuk, toolbar membungkus; tabel menjadi kartu atau scroll di area berlabel, bukan halaman. Konten panjang dapat dibaca; ruang bawah mencegah CTA/nav sticky menutupi isi. Sidebar admin menjadi drawer; dialog hampir penuh di HP.

**Aksesibilitas:** Label permanen, nama ikon, heading berurutan, urutan fokus sesuai hierarki, pesan tanpa warna saja dan target sentuh usulan ≥44 px. Fokus ke field salah pertama; dialog menahan fokus dan kembali ke pemicu saat tutup. Pemilih menggantikan drag wajib. Kedua tema mengikuti token bagian 1.

**Referensi gambar:** [Landing page v2.11](./mockups/landing-page-v2.11.png); [prompt dan manifest](./mockups/landing-page-prompts-v2.11.json). SCR-04 v3 pada manifest lama hanya riwayat.

### SCR-05 — Detail kegiatan dan RSVP

**Konteks/izin:** Publik pembaca sesi terbit; anggota peserta; pengelola scoped. FEAT-03, FEAT-04, FEAT-12, FEAT-20, FLOW-03, FLOW-04, FLOW-12, FLOW-13, AC-08–AC-15, AC-37–AC-38, AC-48–AC-50. Masuk/keluar: Tautan langsung/SCR-04/SCR-23 → SCR-06/SCR-07/SCR-09/SCR-27/SCR-28/SCR-33. Hak terbaru diperiksa pada tiap aksi.

**Hierarki dan konten:** Kembali, nama/status sesi, tanggal/zona, lokasi/alamat/peta dan Petunjuk arah, kuota/biaya/kebijakan, tim/jadwal/hasil/foto/kas, Bagikan, Gabung Main/status RSVP.

**State khusus:** Penuh/tertutup/batal/terdaftar menyesuaikan label dan CTA; gagal peta tetap alamat; skor/foto kosong tidak mengunci kas; gratis sesi bukan gratis iuran. Default/loading/selected/saving/empty/error/success/focus mengikuti bagian 2; status UI tidak mengubah status bisnis. Saat hasil simpan belum diketahui, Cek status mendahului retry.

**Interaksi:** Gabung Main satu aksi bagi anggota aktif, tanpa formulir konfirmasi kedua; publik ke SCR-01 lalu kembali sebelum RSVP sadar. Jika kuota habis saat permintaan diproses, tetap di SCR-05, tampilkan kuota terkini dan alasan “Sesi penuh”, tanpa status terdaftar. Jika peserta yang sama sudah tercatat, tampilkan status terdaftar dan tautan ke SCR-06 yang ada. Jika hasil simpan tidak diketahui, gunakan Cek status sebelum menawarkan kirim ulang. Opsi pengingat awal tidak dicentang dan membuka SCR-33 untuk nomor/izin. Tim ke SCR-07, jadwal laga ke SCR-08, Hasil ke SCR-09/SCR-11, Foto ke SCR-27, Kas ke SCR-28. Batal/Tutup tidak melakukan commit; form kotor meminta konfirmasi Buang perubahan, membatalkan dialog mempertahankan input dan mengembalikan fokus. Data tersimpan tetap saat kembali/masuk ulang; data lokal belum tersimpan tidak dijanjikan lintas perangkat.

**Constraints/responsive:** Referensi 390×844 atau 1440×900, uji 360/390/430 px dan desktop. Form bertumpuk, toolbar membungkus; tabel menjadi kartu atau scroll di area berlabel, bukan halaman. Konten panjang dapat dibaca; ruang bawah mencegah CTA/nav sticky menutupi isi. Sidebar admin menjadi drawer; dialog hampir penuh di HP.

**Aksesibilitas:** Label permanen, nama ikon, heading berurutan, urutan fokus sesuai hierarki, pesan tanpa warna saja dan target sentuh usulan ≥44 px. Fokus ke field salah pertama; dialog menahan fokus dan kembali ke pemicu saat tutup. Pemilih menggantikan drag wajib. Kedua tema mengikuti token bagian 1.

**Referensi gambar:** Lihat manifest bagian 5; cakupan gambar terbaru dijelaskan pada bagian 11–13, layar lainnya tetap spesifikasi teks.

### SCR-06 — Status pendaftaran individu

FEAT-04/11, FLOW-04/11, AC-12–15/33/36/177. Masuk SCR-05 atau daftar peserta petugas; kembali SCR-05 atau tagihan SCR-20. Pemilik akun terhubung melihat peserta dengan ID member yang sama, termasuk pendaftaran dibantu petugas sebelum klaim. Tampilkan sesi, status, kuota/biaya, cara pendaftaran Mandiri/Dibantu petugas dan informasi persetujuan yang boleh dilihat. Bukan layar konfirmasi wajib kedua setelah RSVP.

Batal daftar sebelum penguncian memerlukan dialog dampak kuota/biaya, tanpa refund otomatis. Sesudah terkunci, Hubungi pengelola; histori tetap. Tidak ada undangan tim, Terima/Tolak roster atau pengajuan antartim. State penuh, ditutup, dibatalkan, loading, error, unknown-save dan izin mengikuti Details. Akun Menunggu klaim menuju SCR-41, tidak membuka data peserta privat. Kartu satu kolom di HP, fokus kembali ke pemicu setelah dialog, status dengan teks dan tombol berlabel; target sentuh mengikuti bagian 1.

### SCR-07 — Susunan tim hasil sistem

Pembaca: peserta dan petugas sesuai izin. FLOW-05; AC-13/18/81/156. Daftar tim dan pemain hanya baca, dengan label Pratinjau/Tersimpan/Terkunci dan versi pembagian. Tidak ada Undang anggota, Ajukan roster, Tarik tim atau Pindahkan pemain. Admin menuju SCR-16 untuk menjalankan pembagian otomatis berbasis skill; Member melihat hasil untuk kegiatan yang diikuti. Data belum dibagi menampilkan “Tim belum dibentuk”; gagal muat tidak menampilkan daftar kosong palsu. Privasi skill mengikuti izin, bukan otomatis terlihat oleh seluruh peserta. Layout kartu bertumpuk di HP dan kolom tim di desktop; status teks dan fokus keyboard mengikuti aturan bersama.

### SCR-08 — Jadwal pertandingan

**Konteks:** Anggota, pencatat, pengelola; izin mengikuti matriks Details. FEAT-06, FEAT-12, FLOW-06, FLOW-12, AC-19–21,37–38. Masuk: SCR-04/05/17. Keluar: SCR-09/10 sesuai peran; kembali SCR-05.

**Hierarki layout:** Header kegiatan → zona/waktu pembaruan → filter hari/tim/lapangan → kartu laga dikelompokkan waktu → status terjadwal/ditunda/final → Bagikan.

**Konten/komponen:** Contoh 07.00 WIB, Tim Biru vs Tim Putih, Lapangan A. Setiap kartu menyebut status. Hanya tugas pencatat menampilkan Catat skor.

**State khusus:** Belum terbit, kosong karena filter, ditunda, versi terbaru dan error muat dibedakan. Draft hanya dapat dilihat pengelola pada SCR-17. State bersama pada bagian 2 tetap berlaku, termasuk fokus, loading, error dan sukses.

| Aksi | Kondisi | Respons/tujuan dan hasil |
|---|---|---|
| Buka laga | Berhak membaca | SCR-09 |
| Catat skor | Petugas laga/pengelola | SCR-10 |
| Ubah filter / Bagikan | Jadwal terbit | Filter mempertahankan kegiatan; berbagi FLOW-12 tanpa status terkirim |

**Constraints dan aksesibilitas:** Form/kartu bertumpuk di HP; desktop memakai lebar konten terkontrol tanpa menyembunyikan field. Header dan CTA sticky hanya bila tidak menutup konten; bagian tengah scroll. Urutan keyboard mengikuti hierarki di atas; pesan error memindahkan fokus ke input terkait. Label status dapat dipahami tanpa warna. Modal/panel mengikuti aturan fokus bersama.




### SCR-09 — Detail hasil pertandingan

**Konteks/izin:** Pembaca sesuai izin hasil; petugas laga/pengelola. FEAT-07, FEAT-09, FEAT-21, FEAT-22, FEAT-23, FLOW-07, FLOW-09, FLOW-16, FLOW-17, FLOW-18, AC-22–AC-25, AC-29–AC-30, AC-51–AC-56, AC-59, AC-67. Masuk/keluar: SCR-08/SCR-11/SCR-12 → SCR-10/SCR-18/SCR-25/SCR-27/SCR-28. Hak terbaru diperiksa pada tiap aksi.

**Hierarki dan konten:** Tim/skor, status/versi, waktu/lokasi, rincian gol/partisipasi/kelengkapan, voting MVP, Foto, Kas & Iuran, aksi petugas.

**State khusus:** Belum ada skor memakai — bukan 0–0; diajukan belum resmi; administratif dilabel, foto belum terbit tidak mengunci iuran. Default/loading/selected/saving/empty/error/success/focus mengikuti bagian 2; status UI tidak mengubah status bisnis. Saat hasil simpan belum diketahui, Cek status mendahului retry.

**Interaksi:** Pencatat ditugaskan ke SCR-10; pengelola ke SCR-18; Voting ke SCR-25 sesuai eligibility; Foto ke SCR-27; Kas ke SCR-28 tanpa menunggu hasil/foto. Batal/Tutup tidak melakukan commit; form kotor meminta konfirmasi Buang perubahan, membatalkan dialog mempertahankan input dan mengembalikan fokus. Data tersimpan tetap saat kembali/masuk ulang; data lokal belum tersimpan tidak dijanjikan lintas perangkat.

**Constraints/responsive:** Referensi 390×844 atau 1440×900, uji 360/390/430 px dan desktop. Form bertumpuk, toolbar membungkus; tabel menjadi kartu atau scroll di area berlabel, bukan halaman. Konten panjang dapat dibaca; ruang bawah mencegah CTA/nav sticky menutupi isi. Sidebar admin menjadi drawer; dialog hampir penuh di HP.

**Aksesibilitas:** Label permanen, nama ikon, heading berurutan, urutan fokus sesuai hierarki, pesan tanpa warna saja dan target sentuh usulan ≥44 px. Fokus ke field salah pertama; dialog menahan fokus dan kembali ke pemicu saat tutup. Pemilih menggantikan drag wajib. Kedua tema mengikuti token bagian 1.

**Referensi gambar:** Lihat manifest bagian 5; cakupan gambar terbaru dijelaskan pada bagian 11–13, layar lainnya tetap spesifikasi teks.

### SCR-10 — Pencatatan skor dan partisipasi

**Konteks:** Pencatat laga/pengelola; izin mengikuti matriks Details. FEAT-07, FEAT-09, FLOW-07, FLOW-09, AC-22,25,29. Masuk: SCR-08/09. Keluar: SCR-09; pengelola ke SCR-19 bila presensi kurang.

**Hierarki layout:** Header laga → status/versi → input skor dua tim → waktu selesai aktual → pemain tampil → rincian gol dan gol bunuh diri → label kelengkapan → ringkasan → Kirim hasil.

**Konten/komponen:** Contoh skor 2–1; tombol tambah pencetak gol dari roster tampil; helper Rincian gol boleh dilengkapi kemudian. CTA Kirim hasil, bukan Finalkan bagi pencatat.

**State khusus:** Saving menahan submit; konflik meminta muat versi terbaru; timeout tampil status belum diketahui dengan Cek status. Pemain belum hadir tidak bisa dipilih tampil tanpa koreksi presensi. State bersama pada bagian 2 tetap berlaku, termasuk fokus, loading, error dan sukses.

| Aksi | Kondisi | Respons/tujuan dan hasil |
|---|---|---|
| Tambah gol/pemain | Pemain roster hadir | Ubah form, validasi jumlah gol ≤ skor |
| Kirim hasil | Skor/waktu valid, versi terkini | Konfirmasi → Diajukan → SCR-09 |
| Kembali / Cek status | Perubahan belum kirim / timeout | Dialog buang perubahan / muat hasil operasi sebelum kirim ulang |

**Constraints dan aksesibilitas:** Form/kartu bertumpuk di HP; desktop memakai lebar konten terkontrol tanpa menyembunyikan field. Header dan CTA sticky hanya bila tidak menutup konten; bagian tengah scroll. Urutan keyboard mengikuti hierarki di atas; pesan error memindahkan fokus ke input terkait. Label status dapat dipahami tanpa warna. Modal/panel mengikuti aturan fokus bersama.

**Perluasan penilaian v2.2 — FEAT-07/09/10/28, FLOW-22/FLOW-24/FLOW-25, AC-93–AC-94, AC-107–AC-109, AC-115:** urutan form aktif: skor dua tim → waktu selesai → pemain tampil → dua kolom **Gol** dan **Assist** pada setiap baris roster dua tim → penyesuaian gol bunuh diri tim → kartu → kelengkapan → panel Kejadian khusus → Kirim hasil. Gol/Assist kosong bukan nol; tombol Konfirmasi nol hanya setelah petugas memeriksa. Helper “Kebobolan dihitung dari skor lawan”. Validasi kontribusi terhadap skor/pemain tampil, tanpa input save/tackle/menit.

Panel Kejadian khusus memiliki pemilih pencetak gol pertama, pemilih pencetak gol penentu dan Ya/Tidak/Belum diketahui untuk comeback; opsi gol bunuh diri/Tidak berlaku mengikuti hasil. Field belum diketahui menahan badge, bukan skor. Kartu ditambah per kejadian dengan label kuning/merah dan nomor sumber, bukan warna saja. Submit hanya mengajukan skor; tidak otomatis mengesahkan penalti atau memfinalkan poin. Konflik dan simpan tidak pasti mengikuti Cek status, input dipertahankan. Uji keyboard pemilih dan fokus error pertama. Pratinjau pengaruh poin membuka SCR-18 bagi pengelola, tanpa memberi hak baru kepada pencatat.

### SCR-11 — Hasil & Klasemen

**Konteks/izin:** Pembaca sesuai izin publikasi. FEAT-07, FEAT-08, FEAT-22, FEAT-23, FLOW-07, FLOW-08, FLOW-17, FLOW-18, AC-22–AC-27, AC-59, AC-67. Masuk/keluar: Lainnya/SCR-05 → SCR-09/SCR-07/SCR-25/SCR-27/SCR-28. Hak terbaru diperiksa pada tiap aksi.

**Hierarki dan konten:** Header/filter sesi, tab Hasil/Klasemen, kartu status hasil dan detail, tabel peringkat jika liga, aturan seri, Lihat foto/Voting MVP/Kas & Iuran.

**State khusus:** Rutin hanya Hasil; belum final tidak masuk klasemen; seri peringkat bersama, rincian gol kurang diberi label. Gambar contoh dua tim dari liga dua tim; skenario Biru/Putih pada layar lain terpisah. Default/loading/selected/saving/empty/error/success/focus mengikuti bagian 2; status UI tidak mengubah status bisnis. Saat hasil simpan belum diketahui, Cek status mendahului retry.

**Interaksi:** Hasil ke SCR-09, tim ke SCR-07, voting ke SCR-25, foto ke SCR-27, iuran ke SCR-28. Tabel berheader M/Mn/S/K/GM/GK/SG/P, ringkasan boleh hanya M/SG/P dengan akses detail; aturan ke panel read-only. Batal/Tutup tidak melakukan commit; form kotor meminta konfirmasi Buang perubahan, membatalkan dialog mempertahankan input dan mengembalikan fokus. Data tersimpan tetap saat kembali/masuk ulang; data lokal belum tersimpan tidak dijanjikan lintas perangkat.

**Constraints/responsive:** Referensi 390×844 atau 1440×900, uji 360/390/430 px dan desktop. Form bertumpuk, toolbar membungkus; tabel menjadi kartu atau scroll di area berlabel, bukan halaman. Konten panjang dapat dibaca; ruang bawah mencegah CTA/nav sticky menutupi isi. Sidebar admin menjadi drawer; dialog hampir penuh di HP.

**Aksesibilitas:** Label permanen, nama ikon, heading berurutan, urutan fokus sesuai hierarki, pesan tanpa warna saja dan target sentuh usulan ≥44 px. Fokus ke field salah pertama; dialog menahan fokus dan kembali ke pemicu saat tutup. Pemilih menggantikan drag wajib. Kedua tema mengikuti token bagian 1.

**Referensi gambar:** Lihat manifest bagian 5; cakupan gambar terbaru dijelaskan pada bagian 11–13, layar lainnya tetap spesifikasi teks.

**Perluasan v2.2 — FLOW-08/FLOW-24/FLOW-26, AC-112–AC-113, AC-125–AC-126:** pisahkan badge **Skor final**, **Klasemen final** dan **Poin pemain sementara/final**. Tautan penilaian event membuka SCR-12 dalam konteks event bagi pemilik/petugas berhak; tidak menampilkan nilai privat semua pemain ke pembaca hasil publik. Peringkat resmi 1/2/4 yang ambigu menahan penyesuaian kategori, tanpa mengarang Champion. Keputusan tim hanya sekali setelah event selesai; hasil administratif berlabel dan tidak memberi bonus bermain. Rincian pribadi tetap lewat cek izin meskipun skor dipublikasikan.

### SCR-12 — Profil dan statistik anggota

**Konteks/izin:** Pemilik profil; pembaca sesuai cakupan foto/roster. FEAT-01, FEAT-09, FEAT-10, FEAT-25, FLOW-01, FLOW-09, FLOW-10, FLOW-20, AC-01–AC-04, AC-28, AC-31–AC-32, AC-71–AC-73, AC-87–AC-90. Masuk/keluar: Header/SCR-24/SCR-07 → SCR-05/SCR-09/SCR-25/SCR-33. Hak terbaru diperiksa pada tiap aksi.

**Hierarki dan konten:** Foto/inisial, nama/posisi/nomor roster terkait, edit diri, filter periode, kehadiran/penampilan/gol/kelengkapan, top skor dan apresiasi terbit, preferensi.

**State khusus:** Kontak pribadi hanya diri/petugas yang perlu; skill diri privat terpisah, nilai anggota lain tidak tampil. Foto kosong berlabel; nol beda belum dicatat. Default/loading/selected/saving/empty/error/success/focus mengikuti bagian 2; status UI tidak mengubah status bisnis. Saat hasil simpan belum diketahui, Cek status mendahului retry.

**Interaksi:** Edit profil Member hanya memvalidasi foto, nama panggilan, bio dan preferensi; posisi/nomor resmi hanya baca dengan aksi Ajukan koreksi. Admin/pengelola berwenang memvalidasi posisi/nomor 1–99 dalam tim terkait; apresiasi ke SCR-25; pengingat ke SCR-33; ubah tema tanpa kehilangan form. Nomor bukan unik seluruh klub. Batal/Tutup tidak melakukan commit; form kotor meminta konfirmasi Buang perubahan, membatalkan dialog mempertahankan input dan mengembalikan fokus. Data tersimpan tetap saat kembali/masuk ulang; data lokal belum tersimpan tidak dijanjikan lintas perangkat.

**Constraints/responsive:** Referensi 390×844 atau 1440×900, uji 360/390/430 px dan desktop. Form bertumpuk, toolbar membungkus; tabel menjadi kartu atau scroll di area berlabel, bukan halaman. Konten panjang dapat dibaca; ruang bawah mencegah CTA/nav sticky menutupi isi. Sidebar admin menjadi drawer; dialog hampir penuh di HP.

**Aksesibilitas:** Label permanen, nama ikon, heading berurutan, urutan fokus sesuai hierarki, pesan tanpa warna saja dan target sentuh usulan ≥44 px. Fokus ke field salah pertama; dialog menahan fokus dan kembali ke pemicu saat tutup. Pemilih menggantikan drag wajib. Kedua tema mengikuti token bagian 1.

**Referensi gambar:** Lihat manifest bagian 5; cakupan gambar terbaru dijelaskan pada bagian 11–13, layar lainnya tetap spesifikasi teks.

**Spesifikasi aktif statistik v2.2 — FEAT-10/28, FLOW-22/FLOW-23/FLOW-24/FLOW-25, AC-92, AC-95–AC-114, AC-122–AC-123:** hierarki subview privat: Kembali → nama/inisial/posisi → “Privat • hanya Anda dan petugas berwenang” → tab **Event / Profil** → konteks/versi/kelengkapan → sembilan kategori → overall → sumber poin → achievement/penalti → tindakan koreksi. Profil orang lain yang boleh dibaca untuk foto/roster tidak otomatis membuka kategori privatnya.

Tab Event memuat pemilih event, jumlah laga, **Nilai event relatif** dan helper “Tertinggi tiap kategori = 100”; tampilkan **spider chart** sembilan sumbu tanpa pemilih jenis grafik, dan tabel/daftar numerik tetap tersedia sebagai pendamping aksesibel. Rincian tiap baris: Awal event 50, delta per sumber, poin mentah, maksimum pembanding dan nilai relatif. Poin mentah dapat >100. Sebelum main tampilkan 50 mentah dan status relatif belum final; tidak tampil = — dengan penjelasan. Q kosong/semua nol memakai state khusus. Angka 100 tidak berarti bebas penalti. Overall memakai presisi penuh, ditampilkan dua desimal.

Tab Profil memuat “Akumulasi seluruh permainan”, Spider sebagai satu-satunya jenis grafik, sembilan kategori 0–100, event/penampilan, baseline 50 satu kali dan riwayat nominal/efektif. Filter event hanya mengubah rincian yang dilihat, tidak menghapus histori karier. +10/+3/0 memberi Finishing 63; 50 +70 lalu −3 memberi 100 lalu 97. Event baru tidak memakai modal profil. Overall profil dijelaskan menurut posisi/versi historis, bukan rerata relatif.

Contoh Tim A-Striker: Event F100/P79,37/D79,37/TW100/Disc100/Com100/Cons100/I100/Ach100, overall 94,84. Event pertama Profil F66/P50/D50/TW54/Disc50/Com54/Cons50/I62/Ach56. Angka contoh bukan nilai nyata anggota. Lihat rincian poin membuka panel SCR-22 yang memfilter sumber miliknya; hasil sumber ke SCR-09, Ajukan koreksi ke panel penalti SCR-19. Status replay menampilkan versi lama berlabel hingga versi baru konsisten, bukan campuran nilai. Spider/radar menjadi satu-satunya grafik; tabel numerik mendampingi untuk aksesibilitas, tidak hanya warna/hover.

### SCR-13 — Dashboard pengelola dan tugas

**Konteks/izin:** Pengelola scoped; pencatat hanya tugas laga; superadmin sesuai delegasi. FEAT-02, FEAT-03, FEAT-07, FEAT-15, FEAT-16, FEAT-21, FEAT-22, FEAT-23, FEAT-24, FLOW-02, FLOW-03, FLOW-07, FLOW-14–FLOW-19, AC-05–AC-11, AC-23, AC-79–AC-86. Masuk/keluar: SCR-04 Kelola → layar pengelolaan sesuai kewenangan. Hak terbaru diperiksa pada tiap aksi.

**Hierarki dan konten:** Sidebar, filter kegiatan, ringkasan peserta/hasil/bukti/pengingat, tabel sesi, tugas, Pembagian/Voting/Galeri/Kas, Buat kegiatan.

**State khusus:** Dashboard tidak memberi izin baru; kas komunitas/publikasi/bulanan perlu delegasi. Pencatat tidak melihat bukti. Skenario gambar 32/32,2 hasil,3 bukti,1 pengingat perlu diperiksa adalah contoh terpisah. Default/loading/selected/saving/empty/error/success/focus mengikuti bagian 2; status UI tidak mengubah status bisnis. Saat hasil simpan belum diketahui, Cek status mendahului retry.

**Interaksi:** Buat/Salin hanya superadmin ke SCR-14, admin membuka draft tugasnya; tugas ke SCR-15/SCR-16/SCR-17/SCR-18/SCR-19/SCR-20; akses baru ke SCR-30/SCR-31/SCR-32/SCR-33/SCR-34/SCR-35 bila berhak; riwayat SCR-22. Batal/Tutup tidak melakukan commit; form kotor meminta konfirmasi Buang perubahan, membatalkan dialog mempertahankan input dan mengembalikan fokus. Data tersimpan tetap saat kembali/masuk ulang; data lokal belum tersimpan tidak dijanjikan lintas perangkat.

**Constraints/responsive:** Referensi 390×844 atau 1440×900, uji 360/390/430 px dan desktop. Form bertumpuk, toolbar membungkus; tabel menjadi kartu atau scroll di area berlabel, bukan halaman. Konten panjang dapat dibaca; ruang bawah mencegah CTA/nav sticky menutupi isi. Sidebar admin menjadi drawer; dialog hampir penuh di HP.

**Aksesibilitas:** Label permanen, nama ikon, heading berurutan, urutan fokus sesuai hierarki, pesan tanpa warna saja dan target sentuh usulan ≥44 px. Fokus ke field salah pertama; dialog menahan fokus dan kembali ke pemicu saat tutup. Pemilih menggantikan drag wajib. Kedua tema mengikuti token bagian 1.

**Referensi gambar:** Lihat manifest bagian 5; cakupan gambar terbaru dijelaskan pada bagian 11–13, layar lainnya tetap spesifikasi teks.

### SCR-14 — Form konfigurasi kegiatan

**Konteks/izin:** Superadmin membuat; pengelola mengubah kegiatan tugasnya. FEAT-03, FEAT-15, FEAT-20, FEAT-26, FLOW-03, FLOW-13, FLOW-15, FLOW-21, AC-08–AC-11, AC-48–AC-49, AC-82–AC-83, AC-74. Masuk/keluar: SCR-13 → SCR-13/SCR-05. Hak terbaru diperiksa pada tiap aksi.

**Hierarki dan konten:** Informasi liga/rutin, mode, tanggal/zona, alamat/pin/lapangan/slot, kapasitas/roster, biaya/aturan, cakupan audiens, terima tamu bila antartim, waktu pengingat, Simpan draft/Publikasikan.

**State khusus:** Mode tidak diubah setelah peserta; kapasitas tidak di bawah terdaftar. Provider belum siap jelas belum aktif; draft boleh tersimpan, publikasi menolak field domain wajib kurang. Gratis hanya biaya sesi. Default/loading/selected/saving/empty/error/success/focus mengikuti bagian 2; status UI tidak mengubah status bisnis. Saat hasil simpan belum diketahui, Cek status mendahului retry.

**Interaksi:** Simpan draft tetap SCR-14; Publikasikan dialog audiens/aturan ke SCR-05; perubahan waktu/lokasi memutakhirkan pekerjaan belum kirim. Batalkan alasan dan dampak; biaya di muka hanya bila diumumkan. Batal/Tutup tidak melakukan commit; form kotor meminta konfirmasi Buang perubahan, membatalkan dialog mempertahankan input dan mengembalikan fokus. Data tersimpan tetap saat kembali/masuk ulang; data lokal belum tersimpan tidak dijanjikan lintas perangkat.

**Constraints/responsive:** Referensi 390×844 atau 1440×900, uji 360/390/430 px dan desktop. Form bertumpuk, toolbar membungkus; tabel menjadi kartu atau scroll di area berlabel, bukan halaman. Konten panjang dapat dibaca; ruang bawah mencegah CTA/nav sticky menutupi isi. Sidebar admin menjadi drawer; dialog hampir penuh di HP.

**Aksesibilitas:** Label permanen, nama ikon, heading berurutan, urutan fokus sesuai hierarki, pesan tanpa warna saja dan target sentuh usulan ≥44 px. Fokus ke field salah pertama; dialog menahan fokus dan kembali ke pemicu saat tutup. Pemilih menggantikan drag wajib. Kedua tema mengikuti token bagian 1.

**Referensi gambar:** Lihat manifest bagian 5; cakupan gambar terbaru dijelaskan pada bagian 11–13, layar lainnya tetap spesifikasi teks.

**Perluasan v2.2 — FLOW-22/FLOW-26, AC-91, AC-124:** panel Penilaian menawarkan preset empat tim/enam laga/tiga laga per tim, empat posisi, versi aturan, baseline mentah 50 dan ringkasan bobot. Parameter rencana dipakai sebagai baseline dokumentasi; tiga baris terlambat/absen memuat angka yang dikonfirmasi pengguna 12 November; versi aturan ditampilkan dan perubahan pada event final memerlukan koreksi beralasan. Mode rutin tanpa klasemen tidak memperoleh Champion otomatis. Menyalin event membawa konfigurasi sebagai draft, bukan delta/profil/riwayat. Perubahan versi setelah pembagian memerlukan tinjauan dampak; histori memakai versi sumber.

### SCR-15 — Peserta individu dan bantuan daftar

FEAT-04, US-04/41, FLOW-04/32, AC-12–15/176–178. Petugas kegiatan masuk SCR-13/05, keluar SCR-16 atau kembali. Header kuota → pencarian/filter → peserta individu → Tambah peserta → ringkasan persetujuan/kelayakan → Simpan. Kolom/kartu memuat nama/ID, status peserta, sumber Mandiri/Dibantu, serta Hubungan akun; tidak membuka bukti bayar bagi petugas tanpa delegasi.

Tambah peserta mencari profil existing dalam cakupan kegiatan, bukan membuat akun. Profil belum ada diarahkan ke SCR-21 hanya jika petugas punya delegasi member; lainnya meminta petugas berhak. Catat sumber/waktu persetujuan, usia/kebijakan, lalu ringkasan biaya/kuota. CTA Daftarkan member hanya aktif setelah syarat lengkap; kondisi terbaru tetap dicek saat simpan. Profil Belum lengkap/Nonaktif, penuh, duplikat, periode tertutup atau tanpa persetujuan ditolak dengan pesan terarah. Tidak ada pilihan tim manual.

Sukses menampilkan peserta tunggal dan kuota terbaru. Jika slot terakhir sudah diambil ketika pendaftaran dikirim, tampilkan kuota terkini dan pesan sesi penuh; jangan menampilkan peserta baru sebagai berhasil. Sudah terdaftar memulihkan peserta lama; tidak menambah slot setelah member mengklaim profil. Sesi habis, timeout atau data berubah menggunakan Cek status/muat ulang; form nonrahasia dipertahankan. Batal dialog tidak menyimpan. Lanjut pembagian membawa ke SCR-16 setelah daftar ditutup, skill/kapasitas diperiksa di sana. Desktop tabel, HP kartu; fokus ke error pertama, status tidak hanya warna, semua aksi dapat memakai keyboard.

### SCR-16 — Pembagian otomatis berdasarkan skill

Admin kegiatan membuka dari SCR-13/15. Tampilkan jumlah peserta sah, kelengkapan skill, jumlah/kapasitas tim, tombol “Acak tim berdasarkan skill”, pratinjau jumlah dan metrik keseimbangan per tim, Acak ulang, Simpan dan Kunci. Tidak ada pilihan Acak murni/Skill, drag pemain, atau pemilih anggota tim manual. Skill tidak lengkap → daftar kekurangan dan pembagian disabled; konfigurasi tidak layak → alasan; hasil di luar toleransi → belum dapat disimpan. Simpan/Kunci memeriksa versi peserta dan skill terbaru; pratinjau usang meminta hitung ulang. Acak ulang dicatat dan tetap memakai batas keseimbangan yang sama. Mobile menumpuk kartu tim, desktop berkolom; informasi skill hanya untuk petugas berhak.

Baseline sembilan kategori event 50 dibentuk sekali saat susunan pertama disimpan, bukan nilai skill; acak ulang pada event sama tidak meresetnya. Roster terkunci dan histori pemain yang sudah tampil dilindungi. Referensi PNG lama yang menampilkan mode Acak/Skill atau pemindahan manual menjadi riwayat, bukan acuan perilaku aktif.

### SCR-17 — Penyusunan jadwal

**Konteks:** Pengelola; izin mengikuti matriks Details. FEAT-06, FLOW-06, AC-19–21. Masuk: SCR-13/16. Keluar: SCR-08/13.

**Hierarki layout:** Konfigurasi slot/durasi/istirahat → daftar pasangan → pratinjau waktu/lapangan → panel konflik → edit manual → Terbitkan.

**Konten/komponen:** Tampilkan n(n−1)/2 laga liga dan jumlah terjadwal. Baris ditunda menyebut alasan. Jadwal rutin memiliki Tambah laga tanpa memaksakan round robin.

**State khusus:** Jadwal tidak layak memberi daftar belum terjadwal; Terbitkan ditahan. Versi terbit lama tetap dapat dibaca sampai revisi disimpan. State bersama pada bagian 2 tetap berlaku, termasuk fokus, loading, error dan sukses.

| Aksi | Kondisi | Respons/tujuan dan hasil |
|---|---|---|
| Susun jadwal | Roster terkunci dan slot valid | Draft lengkap atau panel kendala |
| Ubah waktu/lapangan | Laga belum final | Validasi benturan dan istirahat |
| Terbitkan | Pasangan lengkap, konflik nol | Dialog ringkasan → SCR-08 versi resmi |

**Constraints dan aksesibilitas:** Tabel/list mempunyai header, filter berlabel dan alternatif kartu di HP; scroll horizontal dibatasi pada area tabel, bukan halaman. Header dan CTA sticky hanya bila tidak menutup konten; bagian tengah scroll. Urutan keyboard mengikuti hierarki di atas; pesan error memindahkan fokus ke input terkait. Label status dapat dipahami tanpa warna. Modal/panel mengikuti aturan fokus bersama.


### SCR-18 — Validasi dan koreksi hasil

**Konteks:** Pengelola; izin mengikuti matriks Details. FEAT-07, FLOW-07, AC-23–25. Masuk: SCR-13/09. Keluar: SCR-09/11/22.

**Hierarki layout:** Antrean hasil diajukan → ringkasan laga → skor/waktu/partisipasi dan kelengkapan → riwayat versi → alasan → Kembalikan/Finalkan atau Koreksi final.

**Konten/komponen:** Konfirmasi menyebut efek klasemen/statistik. Koreksi menampilkan nilai sebelum/sesudah dan alasan 10–500 karakter. Diajukan tidak disebut final.

**State khusus:** Finalisasi busy; jika versi berubah hentikan simpan dan tawarkan muat terbaru. Hasil administratif memiliki tipe dan kebijakan yang dipakai. State bersama pada bagian 2 tetap berlaku, termasuk fokus, loading, error dan sukses.

| Aksi | Kondisi | Respons/tujuan dan hasil |
|---|---|---|
| Finalkan | Hasil diajukan valid | Dialog → hasil final, tautan SCR-11 |
| Kembalikan | Alasan valid | Perlu perbaikan, pencatat kembali SCR-10 |
| Koreksi | Hasil final, alasan dan versi terkini | Pratinjau dampak → final versi baru, SCR-22 |

**Constraints dan aksesibilitas:** Form/kartu bertumpuk di HP; desktop memakai lebar konten terkontrol tanpa menyembunyikan field. Header dan CTA sticky hanya bila tidak menutup konten; bagian tengah scroll. Urutan keyboard mengikuti hierarki di atas; pesan error memindahkan fokus ke input terkait. Label status dapat dipahami tanpa warna. Modal/panel mengikuti aturan fokus bersama.

**Perluasan v2.2 — FLOW-26, AC-124–AC-130:** tambahkan tab **Hasil laga / Penilaian event** pada layar yang sama. Penilaian event menampilkan versi aturan/sumber, enam hasil, kelengkapan Gol/Assist/partisipasi, metadata, insiden dan klasemen. Pratinjau menampilkan delta kategori, Q/maksimum/relatif dan pengaruh profil/overall/event selanjutnya. CTA “Finalkan poin” berbeda dari Finalkan skor; disabled dengan daftar sumber wajib kurang atau status/alasan insiden belum diverifikasi. Metadata opsional dapat ditutup admin “Tidak dapat diverifikasi” dengan alasan, tanpa menutup data wajib secara palsu.

Konfirmasi memuat versi dan dampak, Batal menjaga versi lama. Jika data berubah, tampilkan “Data telah berubah. Tinjau versi terbaru.” dan jangan menimpa. Finalisasi sama yang diulang tidak memberi poin lagi. Koreksi hasil lama menampilkan cakupan replay sampai event terakhir; selama proses pertahankan versi lama berlabel. Berhasil membuka SCR-12 diri atau audit SCR-22 sesuai izin, tanpa mengalihkan ke nilai privat anggota yang tidak berhak dibaca.

### SCR-19 — Presensi kegiatan

**Konteks:** Pengelola; izin mengikuti matriks Details. FEAT-09, FLOW-09, AC-28–30. Masuk: SCR-13 atau konflik partisipasi SCR-10. Keluar: SCR-13/10/12.

**Hierarki layout:** Header kegiatan → filter tim/status → ringkasan hadir/tidak/belum → daftar peserta → pilihan eksplisit per baris → Simpan perubahan → penutupan presensi.

**Konten/komponen:** Tiga status: Belum dicatat, Hadir, Tidak hadir; tidak memilih Tidak hadir otomatis. Detail koreksi setelah selesai meminta alasan.

**State khusus:** Simpan sebagian gagal menyebut baris yang belum berubah. Pemain sudah tampil tidak dapat diubah tidak hadir tanpa koreksi partisipasi terkait. State bersama pada bagian 2 tetap berlaku, termasuk fokus, loading, error dan sukses.

| Aksi | Kondisi | Respons/tujuan dan hasil |
|---|---|---|
| Tandai status | Peserta terdaftar | Perubahan lokal per baris |
| Simpan | Pengelola, data terbaru | Jumlah berhasil/gagal; baris gagal tetap bisa diperiksa |
| Kembali ke laga | Dari SCR-10 | SCR-10 dengan data presensi terbaru, bukan otomatis memilih partisipasi |

**Constraints dan aksesibilitas:** Tabel/list mempunyai header, filter berlabel dan alternatif kartu di HP; scroll horizontal dibatasi pada area tabel, bukan halaman. Header dan CTA sticky hanya bila tidak menutup konten; bagian tengah scroll. Urutan keyboard mengikuti hierarki di atas; pesan error memindahkan fokus ke input terkait. Label status dapat dipahami tanpa warna. Modal/panel mengikuti aturan fokus bersama.

**Perluasan v2.2 — FLOW-25, AC-115–AC-123:** tab Presensi / Insiden & Koreksi. Form insiden memuat pemain, event/laga, jenis, batas hadir/waktu aktual, tanggung jawab tampil, alasan, bukti/catatan dan keputusan admin. Jenis terlambat dipilih dari selisih waktu terverifikasi, satu tingkat saja. Pratinjau menampilkan nominal final: terlambat 11–20 Discipline −4/Commitment −2; >20 Discipline −6/Commitment −3; absen Discipline −15/Commitment −12/Teamwork −5. Tombol Sahkan aktif hanya setelah status/alasan/bukti dan kewenangan valid, bukan ditahan karena nominal ambigu. Hanya admin cakupan mengesahkan; pencatat hanya mengajukan.

Panel pemilik dibuka dari SCR-12: detail penalti, kategori/angka/sumber, status, Ajukan koreksi, alasan/bukti, Kirim/Batal. Bukan akses ke daftar presensi orang lain. Panel admin menampilkan antrean Diajukan/Ditinjau serta Putuskan diterima/ditolak dengan alasan; admin yang menjadi subjek diarahkan ke admin lain/superadmin. Pengajuan tidak menghapus penalti sah. Cek status sebelum retry, nomor permohonan/status dipertahankan; sukses mengembalikan fokus ke ringkasan insiden. Bukti/alasan pribadi tidak ditampilkan pada direktori/peringkat.

### SCR-20 — Tagihan dan verifikasi pembayaran

**Konteks/izin:** Pemilik tagihan; verifikator sesuai biaya kegiatan atau delegasi kas. FEAT-11, FEAT-23, FLOW-11, FLOW-18, AC-33–AC-36, AC-62–AC-67. Masuk/keluar: SCR-28/SCR-05/SCR-06/SCR-07 atau petugas SCR-13/SCR-31 → asal/SCR-22. Hak terbaru diperiksa pada tiap aksi.

**Hierarki dan konten:** Jenis/periode/nominal/tenggat/instruksi, status, unggah/pratinjau bukti, riwayat; mode petugas antrean/detail/alasan/Terima/Tolak.

**State khusus:** Gratis biaya sesi tanpa unggah tagihan kegiatan; iuran tetap terpisah. Menunggu bukan lunas; Terverifikasi ditampilkan Lunas. Bukti ditolak bisa diganti, lunas tidak bisa ditimpa pengirim; bukti privat. Default/loading/selected/saving/empty/error/success/focus mengikuti bagian 2; status UI tidak mengubah status bisnis. Saat hasil simpan belum diketahui, Cek status mendahului retry.

**Interaksi:** Unggah JPG/PNG/PDF ≤5 MB → Menunggu verifikasi. Petugas cek mutasi manual; tolak alasan wajib; terima menautkan pemasukan sekali. Koreksi/refund berjejak tanpa transaksi bank otomatis; Cek status jika timeout. Batal/Tutup tidak melakukan commit; form kotor meminta konfirmasi Buang perubahan, membatalkan dialog mempertahankan input dan mengembalikan fokus. Data tersimpan tetap saat kembali/masuk ulang; data lokal belum tersimpan tidak dijanjikan lintas perangkat.

**Constraints/responsive:** Referensi 390×844 atau 1440×900, uji 360/390/430 px dan desktop. Form bertumpuk, toolbar membungkus; tabel menjadi kartu atau scroll di area berlabel, bukan halaman. Konten panjang dapat dibaca; ruang bawah mencegah CTA/nav sticky menutupi isi. Sidebar admin menjadi drawer; dialog hampir penuh di HP.

**Aksesibilitas:** Label permanen, nama ikon, heading berurutan, urutan fokus sesuai hierarki, pesan tanpa warna saja dan target sentuh usulan ≥44 px. Fokus ke field salah pertama; dialog menahan fokus dan kembali ke pemicu saat tutup. Pemilih menggantikan drag wajib. Kedua tema mengikuti token bagian 1.

**Referensi gambar:** Lihat manifest bagian 5; cakupan gambar terbaru dijelaskan pada bagian 11–13, layar lainnya tetap spesifikasi teks.

### SCR-21 — Administrasi anggota, tamu dan akses

**Konteks/izin:** Superadmin atau delegasi administrasi member; pengelolaan peran hanya superadmin. FEAT-01/02/26, FLOW-02/21/32/34, AC-05–07, AC-74–76, AC-173–181. Masuk/keluar: SCR-13 → SCR-13/42/22. Hak terbaru diperiksa pada tiap aksi; perluasan layout pada bagian 13.

**Hierarki dan konten:** Cari/filter anggota/tamu, identitas minimum, status, peran dan cakupan sesi/tim/laga, delegasi kas/penilai/media/publikasi/voting, alasan.

**State khusus:** Superadmin terakhir terlindungi; akun tamu bukan anggota aktif otomatis. Field tidak lengkap menahan simpan, konflik meminta data terbaru; kontak hanya seperlunya. Default/loading/selected/saving/empty/error/success/focus mengikuti bagian 2; status UI tidak mengubah status bisnis. Saat hasil simpan belum diketahui, Cek status mendahului retry.

**Interaksi:** Simpan peran/delegasi berlaku permintaan berikutnya; Nonaktifkan dialog dampak beralasan dengan label jelas Akun atau Keanggotaan; Riwayat ke SCR-22. Admin dapat membuat profil dari data klub tanpa membuat akun/password member; persetujuan partisipasi dan publikasi tetap dicatat terpisah. Batal/Tutup tidak melakukan commit; form kotor meminta konfirmasi Buang perubahan, membatalkan dialog mempertahankan input dan mengembalikan fokus. Data tersimpan tetap saat kembali/masuk ulang; data lokal belum tersimpan tidak dijanjikan lintas perangkat.

**Constraints/responsive:** Referensi 390×844 atau 1440×900, uji 360/390/430 px dan desktop. Form bertumpuk, toolbar membungkus; tabel menjadi kartu atau scroll di area berlabel, bukan halaman. Konten panjang dapat dibaca; ruang bawah mencegah CTA/nav sticky menutupi isi. Sidebar admin menjadi drawer; dialog hampir penuh di HP.

**Aksesibilitas:** Label permanen, nama ikon, heading berurutan, urutan fokus sesuai hierarki, pesan tanpa warna saja dan target sentuh usulan ≥44 px. Fokus ke field salah pertama; dialog menahan fokus dan kembali ke pemicu saat tutup. Pemilih menggantikan drag wajib. Kedua tema mengikuti token bagian 1.

**Referensi gambar:** Lihat manifest bagian 5; cakupan gambar terbaru dijelaskan pada bagian 11–13, layar lainnya tetap spesifikasi teks.

### SCR-22 — Riwayat perubahan operasional

**Konteks/izin:** Petugas sesuai cakupan objek/delegasi. FEAT-02, FEAT-05, FEAT-06, FEAT-07, FEAT-09, FEAT-11, FEAT-15, FEAT-16, FEAT-21–FEAT-24, FLOW-02, FLOW-05–FLOW-07, FLOW-09, FLOW-11, FLOW-14–FLOW-19, AC-05, AC-18, AC-21, AC-24, AC-30, AC-35, AC-56, AC-61, AC-66. Masuk/keluar: Layar petugas → objek asal yang masih berhak. Hak terbaru diperiksa pada tiap aksi.

**Hierarki dan konten:** Cakupan, filter waktu/jenis/pelaku, daftar perubahan, versi sebelum/sesudah/alasan, detail read-only, tautan objek.

**State khusus:** Tanpa hak tidak membaca lintas objek. Sandi/token/isi bukti/nomor privat/pilihan suara tidak tampil di audit umum. Objek nonaktif tetap berjejak, kosong memberi pesan. Default/loading/selected/saving/empty/error/success/focus mengikuti bagian 2; status UI tidak mengubah status bisnis. Saat hasil simpan belum diketahui, Cek status mendahului retry.

**Interaksi:** Filter dalam cakupan; detail membuka panel tanpa edit/hapus; tutup kembali fokus; objek asal sesuai ID dan izin saat ini. Batal/Tutup tidak melakukan commit; form kotor meminta konfirmasi Buang perubahan, membatalkan dialog mempertahankan input dan mengembalikan fokus. Data tersimpan tetap saat kembali/masuk ulang; data lokal belum tersimpan tidak dijanjikan lintas perangkat.

**Constraints/responsive:** Referensi 390×844 atau 1440×900, uji 360/390/430 px dan desktop. Form bertumpuk, toolbar membungkus; tabel menjadi kartu atau scroll di area berlabel, bukan halaman. Konten panjang dapat dibaca; ruang bawah mencegah CTA/nav sticky menutupi isi. Sidebar admin menjadi drawer; dialog hampir penuh di HP.

**Aksesibilitas:** Label permanen, nama ikon, heading berurutan, urutan fokus sesuai hierarki, pesan tanpa warna saja dan target sentuh usulan ≥44 px. Fokus ke field salah pertama; dialog menahan fokus dan kembali ke pemicu saat tutup. Pemilih menggantikan drag wajib. Kedua tema mengikuti token bagian 1.

**Referensi gambar:** Lihat manifest bagian 5; cakupan gambar terbaru dijelaskan pada bagian 11–13, layar lainnya tetap spesifikasi teks.

**Perluasan v2.2 — FLOW-23–FLOW-26, AC-102–AC-104, AC-114, AC-123–AC-127:** mode Rincian poin dibatasi pada pemilik dan petugas berhak. Tampilkan sumber unik, event/laga, versi aturan, kategori, delta nominal, perubahan efektif profil, saldo sebelum/sesudah dan status sumber. Bedakan Poin mentah / Nilai relatif / Profil, serta jelaskan koreksi maksimum pemain lain dapat mengubah relatif tetapi tidak delta profil. Replay historis menampilkan rentang event dan versi aktif, tidak menghapus ledger lama. Insiden sensitif disamarkan untuk pembaca audit yang tidak punya izin bukti. Kembali mempertahankan tab/filter layar asal; loading/error tidak melakukan posting.

### SCR-23 — Jadwal & Daftar

**Konteks dan izin:** Publik/anggota. FEAT-20, FLOW-13, AC-48–AC-50. Masuk/keluar: SCR-04/nav Jadwal → SCR-05. Periksa hak terbaru pada tiap aksi.

**Hierarki dan konten:** Judul, zona, filter tanggal, kalender desktop/agenda HP, kartu waktu/lokasi/kuota/biaya, Lihat sesi. Semua nilai/nama yang belum diberikan memakai label Data contoh; aturan domain mengikuti Details v2.5.

**State khusus:** Kosong filter memberi Reset; gagal peta tidak memblokir agenda; draft tidak tampil. Default, loading, selected, saving, sukses, error, kosong, tanpa izin dan fokus mengikuti bagian 2. Tombol berulang dicegah selama simpan; status tidak diketahui memakai Cek status.

**Interaksi:** Pilih hari memfilter; Lihat sesi membuka SCR-05 dengan konteks; reset mempertahankan akun/tema. Tombol Batal/Tutup menutup panel tanpa commit dan mengembalikan fokus; form kotor meminta konfirmasi buang perubahan. Data tersimpan tetap setelah kembali/masuk ulang, data lokal belum tersimpan tidak dijanjikan lintas perangkat.

**Layout/responsive:** Referensi mobile 390×844, desktop 1440×900; pemeriksaan 360/390/430 px. Form bertumpuk di HP, tabel menjadi kartu/scroll area berlabel, toolbar membungkus dan teks panjang tetap dapat dibaca. Header/nav/CTA sticky tidak menutup konten. Modal hampir penuh di HP dan drawer admin memiliki tutup.

**Aksesibilitas:** Heading dan tab berlabel, urutan fokus mengikuti hierarki, pesan tidak hanya warna, tombol target usulan ≥44 px, label permanen; setelah error fokus field pertama salah. Viewer/dialog memiliki fokus terkurung lalu kembali ke pemicu; aksi tersedia dengan keyboard tanpa drag wajib. Tema terang/gelap memakai token bagian 1.

**Referensi gambar:** Hanya SCR yang tercantum manifest mendapat gambar; lainnya spesifikasi teks sesuai anggaran.

### SCR-24 — Tim & Pemain

**Konteks dan izin:** Anggota; publik hanya profil terbit. FEAT-01, FEAT-10, FEAT-21, FLOW-01, FLOW-10, FLOW-16, AC-87–AC-90, AC-55. Masuk/keluar: Nav Tim/SCR-04 → SCR-07/SCR-12/SCR-25. Periksa hak terbaru pada tiap aksi.

**Hierarki dan konten:** Cari pemain, tab Tim/Pemain, kartu foto/inisial/posisi/nomor, top skor, apresiasi bulanan berperiode. Semua nilai/nama yang belum diberikan memakai label Data contoh; aturan domain mengikuti Details v2.5.

**State khusus:** Tidak ada hasil pencarian beda dengan data privat; belum ada pemenang tidak memalsukan prestasi; nilai/kontak orang lain tersembunyi. Default, loading, selected, saving, sukses, error, kosong, tanpa izin dan fokus mengikuti bagian 2. Tombol berulang dicegah selama simpan; status tidak diketahui memakai Cek status.

**Interaksi:** Pilih pemain ke SCR-12; tim ke SCR-07; voting/hasil apresiasi ke SCR-25, filter periode dipertahankan. Tombol Batal/Tutup menutup panel tanpa commit dan mengembalikan fokus; form kotor meminta konfirmasi buang perubahan. Data tersimpan tetap setelah kembali/masuk ulang, data lokal belum tersimpan tidak dijanjikan lintas perangkat.

**Layout/responsive:** Referensi mobile 390×844, desktop 1440×900; pemeriksaan 360/390/430 px. Form bertumpuk di HP, tabel menjadi kartu/scroll area berlabel, toolbar membungkus dan teks panjang tetap dapat dibaca. Header/nav/CTA sticky tidak menutup konten. Modal hampir penuh di HP dan drawer admin memiliki tutup.

**Aksesibilitas:** Heading dan tab berlabel, urutan fokus mengikuti hierarki, pesan tidak hanya warna, tombol target usulan ≥44 px, label permanen; setelah error fokus field pertama salah. Viewer/dialog memiliki fokus terkurung lalu kembali ke pemicu; aksi tersedia dengan keyboard tanpa drag wajib. Tema terang/gelap memakai token bagian 1.

**Referensi gambar:** Hanya SCR yang tercantum manifest mendapat gambar; lainnya spesifikasi teks sesuai anggaran.

**Perluasan v2.2 — FLOW-10/FLOW-22/FLOW-23, AC-95–AC-105:** direktori/top skor publikasi tetap tersedia. Tambahkan aksi **Statistik Saya** bagi pengguna masuk, membuka subview privat yang secara perilaku memakai SCR-12 di konteks Tim. Inilah varian referensi v6 dalam slot gambar SCR-24; bukan halaman/ID layar baru. Tab Event/Profil, sembilan angka dan rincian poin mengikuti spesifikasi SCR-12. Nilai milik anggota lain tidak tampil dalam daftar pemain; publik tidak melihat subview privat. Kembali mengembalikan pencarian/filter direktori. Skill manual 1–5 tidak digabung dalam kartu statistik.

**Referensi v6 aktif:** [Statistik Saya — Spider](./mockups/scr-24-390x844-v6-spider-only.png), target 390×844, raster 852×1846. Spider tanpa pemilih jenis grafik, sembilan sumbu dan legenda angka Event contoh A-Striker, overall 94,84, profil ringkas Finishing 66/Achievement 56, ledger 50+16=66, 4 Gol/0 Assist pribadi/3 Penampilan. Semua data contoh dan privat. Bentuk raster ilustratif, implementasi memakai nilai presisi penuh dan skala tetap; tabel/legenda numerik tetap acuan aksesibel. Referensi v4 tersimpan sebagai riwayat.

### SCR-25 — Voting dan hasil apresiasi

**Konteks dan izin:** Pemilih berhak/pembaca hasil berizin. FEAT-21, FLOW-16, AC-51–AC-56. Masuk/keluar: SCR-09/SCR-24 → SCR-09/SCR-24. Periksa hak terbaru pada tiap aksi.

**Hierarki dan konten:** Jenis Laga/Bulanan, konteks/periode, aturan dan waktu, kandidat radio, pilihan tersimpan, Konfirmasi/Ganti suara; hasil setelah terbit. Semua nilai/nama yang belum diberikan memakai label Data contoh; aturan domain mengikuti Details v2.5.

**State khusus:** Tidak berhak/tertutup menonaktifkan kirim dengan alasan; seri/tanpa suara eksplisit; timeout Cek status. Default, loading, selected, saving, sukses, error, kosong, tanpa izin dan fokus mengikuti bagian 2. Tombol berulang dicegah selama simpan; status tidak diketahui memakai Cek status.

**Interaksi:** Pilih kandidat mengubah lokal; Konfirmasi dialog lalu satu suara; Batal dialog mempertahankan pilihan lokal; hasil ditutup menunggu publikasi. Tombol Batal/Tutup menutup panel tanpa commit dan mengembalikan fokus; form kotor meminta konfirmasi buang perubahan. Data tersimpan tetap setelah kembali/masuk ulang, data lokal belum tersimpan tidak dijanjikan lintas perangkat.

**Layout/responsive:** Referensi mobile 390×844, desktop 1440×900; pemeriksaan 360/390/430 px. Form bertumpuk di HP, tabel menjadi kartu/scroll area berlabel, toolbar membungkus dan teks panjang tetap dapat dibaca. Header/nav/CTA sticky tidak menutup konten. Modal hampir penuh di HP dan drawer admin memiliki tutup.

**Aksesibilitas:** Heading dan tab berlabel, urutan fokus mengikuti hierarki, pesan tidak hanya warna, tombol target usulan ≥44 px, label permanen; setelah error fokus field pertama salah. Viewer/dialog memiliki fokus terkurung lalu kembali ke pemicu; aksi tersedia dengan keyboard tanpa drag wajib. Tema terang/gelap memakai token bagian 1.

**Referensi gambar:** Hanya SCR yang tercantum manifest mendapat gambar; lainnya spesifikasi teks sesuai anggaran.

### SCR-26 — Galeri pertandingan

**Konteks dan izin:** Pembaca sesuai cakupan. FEAT-22, FLOW-17, AC-58–AC-60. Masuk/keluar: Lainnya/SCR-04 → SCR-27. Periksa hak terbaru pada tiap aksi.

**Hierarki dan konten:** Judul Momen di lapangan, filter sesi, grid album, tanggal dan cakupan, thumbnail/foto berlabel. Semua nilai/nama yang belum diberikan memakai label Data contoh; aturan domain mengikuti Details v2.5.

**State khusus:** Belum ada album memberi pesan; foto belum tersedia berlabel; konten draft tidak muncul. Default, loading, selected, saving, sukses, error, kosong, tanpa izin dan fokus mengikuti bagian 2. Tombol berulang dicegah selama simpan; status tidak diketahui memakai Cek status.

**Interaksi:** Pilih album ke SCR-27; ubah filter tidak mengubah data; kembali lewat Lainnya/SCR-04. Tombol Batal/Tutup menutup panel tanpa commit dan mengembalikan fokus; form kotor meminta konfirmasi buang perubahan. Data tersimpan tetap setelah kembali/masuk ulang, data lokal belum tersimpan tidak dijanjikan lintas perangkat.

**Layout/responsive:** Referensi mobile 390×844, desktop 1440×900; pemeriksaan 360/390/430 px. Form bertumpuk di HP, tabel menjadi kartu/scroll area berlabel, toolbar membungkus dan teks panjang tetap dapat dibaca. Header/nav/CTA sticky tidak menutup konten. Modal hampir penuh di HP dan drawer admin memiliki tutup.

**Aksesibilitas:** Heading dan tab berlabel, urutan fokus mengikuti hierarki, pesan tidak hanya warna, tombol target usulan ≥44 px, label permanen; setelah error fokus field pertama salah. Viewer/dialog memiliki fokus terkurung lalu kembali ke pemicu; aksi tersedia dengan keyboard tanpa drag wajib. Tema terang/gelap memakai token bagian 1.

**Referensi gambar:** Hanya SCR yang tercantum manifest mendapat gambar; lainnya spesifikasi teks sesuai anggaran.

### SCR-27 — Album dan detail media

**Konteks dan izin:** Pembaca sesuai cakupan. FEAT-22, FLOW-17, AC-58–AC-61. Masuk/keluar: SCR-26/SCR-09/SCR-05 → SCR-09/SCR-28. Periksa hak terbaru pada tiap aksi.

**Hierarki dan konten:** Kembali, nama sesi/laga, grid foto/caption, viewer, highlight/link sumber, Kas & Iuran. Semua nilai/nama yang belum diberikan memakai label Data contoh; aturan domain mengikuti Details v2.5.

**State khusus:** Foto kosong/gagal dan video gagal punya pesan/fallback; konten ditarik tidak ditampilkan dari akses baru. Default, loading, selected, saving, sukses, error, kosong, tanpa izin dan fokus mengikuti bagian 2. Tombol berulang dicegah selama simpan; status tidak diketahui memakai Cek status.

**Interaksi:** Buka foto ke viewer dengan Prev/Next/tutup keyboard; video ke sumber sah; Kas ke SCR-28 tanpa menunggu foto. Tombol Batal/Tutup menutup panel tanpa commit dan mengembalikan fokus; form kotor meminta konfirmasi buang perubahan. Data tersimpan tetap setelah kembali/masuk ulang, data lokal belum tersimpan tidak dijanjikan lintas perangkat.

**Layout/responsive:** Referensi mobile 390×844, desktop 1440×900; pemeriksaan 360/390/430 px. Form bertumpuk di HP, tabel menjadi kartu/scroll area berlabel, toolbar membungkus dan teks panjang tetap dapat dibaca. Header/nav/CTA sticky tidak menutup konten. Modal hampir penuh di HP dan drawer admin memiliki tutup.

**Aksesibilitas:** Heading dan tab berlabel, urutan fokus mengikuti hierarki, pesan tidak hanya warna, tombol target usulan ≥44 px, label permanen; setelah error fokus field pertama salah. Viewer/dialog memiliki fokus terkurung lalu kembali ke pemicu; aksi tersedia dengan keyboard tanpa drag wajib. Tema terang/gelap memakai token bagian 1.

**Referensi gambar:** Hanya SCR yang tercantum manifest mendapat gambar; lainnya spesifikasi teks sesuai anggaran.

### SCR-28 — Kas & Iuran anggota

**Konteks dan izin:** Anggota; tamu hanya tagihan kegiatan sendiri. FEAT-23, FLOW-18, AC-62–AC-67. Masuk/keluar: Lainnya/SCR-27/SCR-05 → SCR-20. Periksa hak terbaru pada tiap aksi.

**Hierarki dan konten:** Periode, saldo awal/pemasukan/pengeluaran/saldo, tagihan saya bulanan/kegiatan dipisah, Bayar iuran, riwayat diri. Semua nilai/nama yang belum diberikan memakai label Data contoh; aturan domain mengikuti Details v2.5.

**State khusus:** Tidak ada tagihan bukan tagihan nol rekaan; menunggu/ditolak/lunas berlabel; tamu tidak membaca ringkasan kas klub. Default, loading, selected, saving, sukses, error, kosong, tanpa izin dan fokus mengikuti bagian 2. Tombol berulang dicegah selama simpan; status tidak diketahui memakai Cek status.

**Interaksi:** Bayar tagihan aktif ke SCR-20; ganti periode mempertahankan konteks; bukan membuat tagihan baru setelah laga. Tombol Batal/Tutup menutup panel tanpa commit dan mengembalikan fokus; form kotor meminta konfirmasi buang perubahan. Data tersimpan tetap setelah kembali/masuk ulang, data lokal belum tersimpan tidak dijanjikan lintas perangkat.

**Layout/responsive:** Referensi mobile 390×844, desktop 1440×900; pemeriksaan 360/390/430 px. Form bertumpuk di HP, tabel menjadi kartu/scroll area berlabel, toolbar membungkus dan teks panjang tetap dapat dibaca. Header/nav/CTA sticky tidak menutup konten. Modal hampir penuh di HP dan drawer admin memiliki tutup.

**Aksesibilitas:** Heading dan tab berlabel, urutan fokus mengikuti hierarki, pesan tidak hanya warna, tombol target usulan ≥44 px, label permanen; setelah error fokus field pertama salah. Viewer/dialog memiliki fokus terkurung lalu kembali ke pemicu; aksi tersedia dengan keyboard tanpa drag wajib. Tema terang/gelap memakai token bagian 1.

**Referensi gambar:** Hanya SCR yang tercantum manifest mendapat gambar; lainnya spesifikasi teks sesuai anggaran.

### SCR-29 — Kontak & Sponsor

**Konteks dan izin:** Publik. FEAT-24, FLOW-19, AC-68–AC-70. Masuk/keluar: Lainnya/SCR-04 → WhatsApp/tujuan luar. Periksa hak terbaru pada tiap aksi.

**Hierarki dan konten:** Judul ajakan akrab, WhatsApp admin publik, media sosial, sponsor nama/logo/tautan opsional. Semua nilai/nama yang belum diberikan memakai label Data contoh; aturan domain mengikuti Details v2.5.

**State khusus:** Kontak belum diisi tampil belum tersedia; sponsor kosong tidak diisi logo rekaan. Default, loading, selected, saving, sukses, error, kosong, tanpa izin dan fokus mengikuti bagian 2. Tombol berulang dicegah selama simpan; status tidak diketahui memakai Cek status.

**Interaksi:** Klik kontak membuka kanal hanya setelah aksi; salin nomor publik sebagai fallback; sponsor ke tautan HTTPS berlabel. Tombol Batal/Tutup menutup panel tanpa commit dan mengembalikan fokus; form kotor meminta konfirmasi buang perubahan. Data tersimpan tetap setelah kembali/masuk ulang, data lokal belum tersimpan tidak dijanjikan lintas perangkat.

**Layout/responsive:** Referensi mobile 390×844, desktop 1440×900; pemeriksaan 360/390/430 px. Form bertumpuk di HP, tabel menjadi kartu/scroll area berlabel, toolbar membungkus dan teks panjang tetap dapat dibaca. Header/nav/CTA sticky tidak menutup konten. Modal hampir penuh di HP dan drawer admin memiliki tutup.

**Aksesibilitas:** Heading dan tab berlabel, urutan fokus mengikuti hierarki, pesan tidak hanya warna, tombol target usulan ≥44 px, label permanen; setelah error fokus field pertama salah. Viewer/dialog memiliki fokus terkurung lalu kembali ke pemicu; aksi tersedia dengan keyboard tanpa drag wajib. Tema terang/gelap memakai token bagian 1.

**Referensi gambar:** Hanya SCR yang tercantum manifest mendapat gambar; lainnya spesifikasi teks sesuai anggaran.

### SCR-30 — Kelola galeri

**Konteks dan izin:** Pengelola sesi/petugas media berhak. FEAT-22, FLOW-17, AC-57–AC-61. Masuk/keluar: SCR-13 → SCR-26/SCR-27/SCR-22. Periksa hak terbaru pada tiap aksi.

**Hierarki dan konten:** Pilih laga, album draft, unggah per item, caption/alt/izin, tautan highlight, audiens, pratinjau, Simpan/Terbitkan/Tarik. Semua nilai/nama yang belum diberikan memakai label Data contoh; aturan domain mengikuti Details v2.5.

**State khusus:** Unggah parsial menjelaskan item berhasil/gagal; izin kurang menahan terbit; konten lama tetap sampai perubahan sah. Default, loading, selected, saving, sukses, error, kosong, tanpa izin dan fokus mengikuti bagian 2. Tombol berulang dicegah selama simpan; status tidak diketahui memakai Cek status.

**Interaksi:** Simpan draft tidak publik; Terbitkan dialog audiens; Tarik alasan wajib; Batal mempertahankan versi tersimpan. Tombol Batal/Tutup menutup panel tanpa commit dan mengembalikan fokus; form kotor meminta konfirmasi buang perubahan. Data tersimpan tetap setelah kembali/masuk ulang, data lokal belum tersimpan tidak dijanjikan lintas perangkat.

**Layout/responsive:** Referensi mobile 390×844, desktop 1440×900; pemeriksaan 360/390/430 px. Form bertumpuk di HP, tabel menjadi kartu/scroll area berlabel, toolbar membungkus dan teks panjang tetap dapat dibaca. Header/nav/CTA sticky tidak menutup konten. Modal hampir penuh di HP dan drawer admin memiliki tutup.

**Aksesibilitas:** Heading dan tab berlabel, urutan fokus mengikuti hierarki, pesan tidak hanya warna, tombol target usulan ≥44 px, label permanen; setelah error fokus field pertama salah. Viewer/dialog memiliki fokus terkurung lalu kembali ke pemicu; aksi tersedia dengan keyboard tanpa drag wajib. Tema terang/gelap memakai token bagian 1.

**Referensi gambar:** Hanya SCR yang tercantum manifest mendapat gambar; lainnya spesifikasi teks sesuai anggaran.

### SCR-31 — Kelola kas, tagihan dan verifikasi

**Konteks dan izin:** Petugas kas komunitas; biaya kegiatan sesuai penugasan. FEAT-23, FEAT-11, FLOW-18, FLOW-11, AC-62–AC-67, AC-33–AC-36. Masuk/keluar: SCR-13 → SCR-20/SCR-22/SCR-28. Periksa hak terbaru pada tiap aksi.

**Hierarki dan konten:** Ringkasan periode, daftar transaksi, Terbitkan iuran, Catat pengeluaran, saldo awal, antrean bukti, detail/alasan, Terima/Tolak. Semua nilai/nama yang belum diberikan memakai label Data contoh; aturan domain mengikuti Details v2.5.

**State khusus:** Duplikat terbit membuka tagihan lama; bukti bukan pembayaran otomatis; konflik muat versi; akses tanpa delegasi ditolak. Default, loading, selected, saving, sukses, error, kosong, tanpa izin dan fokus mengikuti bagian 2. Tombol berulang dicegah selama simpan; status tidak diketahui memakai Cek status.

**Interaksi:** Pratinjau iuran lalu Terbitkan; transaksi draft lalu konfirmasi; keputusan bukti menambah pemasukan sekali; koreksi membuka ringkasan dampak beralasan. Tombol Batal/Tutup menutup panel tanpa commit dan mengembalikan fokus; form kotor meminta konfirmasi buang perubahan. Data tersimpan tetap setelah kembali/masuk ulang, data lokal belum tersimpan tidak dijanjikan lintas perangkat.

**Layout/responsive:** Referensi mobile 390×844, desktop 1440×900; pemeriksaan 360/390/430 px. Form bertumpuk di HP, tabel menjadi kartu/scroll area berlabel, toolbar membungkus dan teks panjang tetap dapat dibaca. Header/nav/CTA sticky tidak menutup konten. Modal hampir penuh di HP dan drawer admin memiliki tutup.

**Aksesibilitas:** Heading dan tab berlabel, urutan fokus mengikuti hierarki, pesan tidak hanya warna, tombol target usulan ≥44 px, label permanen; setelah error fokus field pertama salah. Viewer/dialog memiliki fokus terkurung lalu kembali ke pemicu; aksi tersedia dengan keyboard tanpa drag wajib. Tema terang/gelap memakai token bagian 1.

**Referensi gambar:** Hanya SCR yang tercantum manifest mendapat gambar; lainnya spesifikasi teks sesuai anggaran.

### SCR-32 — Penilaian skill privat

**Konteks dan izin:** Penilai ditugaskan; pemain baca nilai diri. FEAT-16, FLOW-14, AC-42, AC-79–AC-81. Masuk/keluar: SCR-16/SCR-12 → SCR-16/SCR-22. Periksa hak terbaru pada tiap aksi.

**Hierarki dan konten:** Daftar peserta tugasnya, nilai1–5, penilai/waktu, kelengkapan, alasan perubahan, Simpan. Semua nilai/nama yang belum diberikan memakai label Data contoh; aturan domain mengikuti Details v2.5.

**State khusus:** Data kurang bukan nol; nilai berubah bersamaan meminta muat ulang; tanpa izin read/write ditolak. Default, loading, selected, saving, sukses, error, kosong, tanpa izin dan fokus mengikuti bagian 2. Tombol berulang dicegah selama simpan; status tidak diketahui memakai Cek status.

**Interaksi:** Simpan memvalidasi skala dan cakupan; kembali ke pembagian meminta pratinjau ulang jika nilai berubah; batal edit tidak menimpa snapshot. Tombol Batal/Tutup menutup panel tanpa commit dan mengembalikan fokus; form kotor meminta konfirmasi buang perubahan. Data tersimpan tetap setelah kembali/masuk ulang, data lokal belum tersimpan tidak dijanjikan lintas perangkat.

**Layout/responsive:** Referensi mobile 390×844, desktop 1440×900; pemeriksaan 360/390/430 px. Form bertumpuk di HP, tabel menjadi kartu/scroll area berlabel, toolbar membungkus dan teks panjang tetap dapat dibaca. Header/nav/CTA sticky tidak menutup konten. Modal hampir penuh di HP dan drawer admin memiliki tutup.

**Aksesibilitas:** Heading dan tab berlabel, urutan fokus mengikuti hierarki, pesan tidak hanya warna, tombol target usulan ≥44 px, label permanen; setelah error fokus field pertama salah. Viewer/dialog memiliki fokus terkurung lalu kembali ke pemicu; aksi tersedia dengan keyboard tanpa drag wajib. Tema terang/gelap memakai token bagian 1.

**Referensi gambar:** Hanya SCR yang tercantum manifest mendapat gambar; lainnya spesifikasi teks sesuai anggaran.

**Perluasan v2.2 — FLOW-14/FLOW-23, AC-79–AC-81, AC-105:** label tetap **Skill manual 1–5 (privat)**. Poin mentah awal 50, normalisasi event dan profil tidak otomatis mengisi atau mengganti skill; skill kosong tidak dipalsukan dari baseline. Tautan Profil hanya untuk subjek/petugas berhak. Mengubah skill tidak memberi poin performa atau mengacak ulang roster terkunci.

### SCR-33 — Preferensi dan pemantauan pengingat

**Konteks dan izin:** Anggota untuk diri; pengelola untuk sesi tugasnya. FEAT-15, FLOW-15, AC-41, AC-82–AC-86. Masuk/keluar: SCR-05/SCR-12/SCR-13 → asal/SCR-22. Periksa hak terbaru pada tiap aksi.

**Hierarki dan konten:** Mode anggota: nomor privat/persetujuan/opt-out; mode petugas: sesi/waktu/status/referensi dimask, alasan gagal, Periksa status/Retry sah. Semua nilai/nama yang belum diberikan memakai label Data contoh; aturan domain mengikuti Details v2.5.

**State khusus:** Provider belum aktif berbeda dengan terjadwal; gagal pasti beda timeout; status baca hanya bila provider membuktikan. Default, loading, selected, saving, sukses, error, kosong, tanpa izin dan fokus mengikuti bagian 2. Tombol berulang dicegah selama simpan; status tidak diketahui memakai Cek status.

**Interaksi:** Simpan preferensi tidak mengubah RSVP; matikan membatalkan pekerjaan belum kirim; retry hanya gagal pasti beralasan; tidak ada kirim massal bebas. Tombol Batal/Tutup menutup panel tanpa commit dan mengembalikan fokus; form kotor meminta konfirmasi buang perubahan. Data tersimpan tetap setelah kembali/masuk ulang, data lokal belum tersimpan tidak dijanjikan lintas perangkat.

**Layout/responsive:** Referensi mobile 390×844, desktop 1440×900; pemeriksaan 360/390/430 px. Form bertumpuk di HP, tabel menjadi kartu/scroll area berlabel, toolbar membungkus dan teks panjang tetap dapat dibaca. Header/nav/CTA sticky tidak menutup konten. Modal hampir penuh di HP dan drawer admin memiliki tutup.

**Aksesibilitas:** Heading dan tab berlabel, urutan fokus mengikuti hierarki, pesan tidak hanya warna, tombol target usulan ≥44 px, label permanen; setelah error fokus field pertama salah. Viewer/dialog memiliki fokus terkurung lalu kembali ke pemicu; aksi tersedia dengan keyboard tanpa drag wajib. Tema terang/gelap memakai token bagian 1.

**Referensi gambar:** Hanya SCR yang tercantum manifest mendapat gambar; lainnya spesifikasi teks sesuai anggaran.

### SCR-34 — Kelola voting

**Konteks dan izin:** Petugas voting laga atau delegasi bulanan. FEAT-21, FLOW-16, AC-51–AC-56. Masuk/keluar: SCR-13/SCR-25 → SCR-25/SCR-22. Periksa hak terbaru pada tiap aksi.

**Hierarki dan konten:** Jenis/konteks/periode, kandidat/pemilih, zona/buka/tutup, aturan, pratinjau, Buka/Terbitkan/Batalkan. Semua nilai/nama yang belum diberikan memakai label Data contoh; aturan domain mengikuti Details v2.5.

**State khusus:** Data partisipasi kurang menahan buka; snapshot aktif tidak diedit diam-diam; seri/tanpa suara memiliki hasil sah. Default, loading, selected, saving, sukses, error, kosong, tanpa izin dan fokus mengikuti bagian 2. Tombol berulang dicegah selama simpan; status tidak diketahui memakai Cek status.

**Interaksi:** Buka dengan konfirmasi snapshot; Terbitkan hanya setelah tutup; koreksi/pembatalan alasan wajib dan riwayat versi. Tombol Batal/Tutup menutup panel tanpa commit dan mengembalikan fokus; form kotor meminta konfirmasi buang perubahan. Data tersimpan tetap setelah kembali/masuk ulang, data lokal belum tersimpan tidak dijanjikan lintas perangkat.

**Layout/responsive:** Referensi mobile 390×844, desktop 1440×900; pemeriksaan 360/390/430 px. Form bertumpuk di HP, tabel menjadi kartu/scroll area berlabel, toolbar membungkus dan teks panjang tetap dapat dibaca. Header/nav/CTA sticky tidak menutup konten. Modal hampir penuh di HP dan drawer admin memiliki tutup.

**Aksesibilitas:** Heading dan tab berlabel, urutan fokus mengikuti hierarki, pesan tidak hanya warna, tombol target usulan ≥44 px, label permanen; setelah error fokus field pertama salah. Viewer/dialog memiliki fokus terkurung lalu kembali ke pemicu; aksi tersedia dengan keyboard tanpa drag wajib. Tema terang/gelap memakai token bagian 1.

**Referensi gambar:** Hanya SCR yang tercantum manifest mendapat gambar; lainnya spesifikasi teks sesuai anggaran.

**Perluasan v2.2 — FLOW-16/FLOW-24, AC-114:** helper “Voting adalah apresiasi terpisah; tidak menambah poin statistik pada katalog ini”. Koreksi/penerbitan pemenang memperbarui badge voting saja; tidak memberi bonus lama +1 MVP per laga atau poin bulanan tersembunyi. Snapshot kandidat/pemilih dan aturan seri tetap berlaku.

### SCR-35 — Kelola kontak dan sponsor

**Konteks dan izin:** Delegasi publikasi komunitas. FEAT-24, FLOW-19, AC-68–AC-70. Masuk/keluar: SCR-13 → SCR-29/SCR-22. Periksa hak terbaru pada tiap aksi.

**Hierarki dan konten:** Nomor admin publik, URL sosial, unggah logo/nama/alt/sponsor, urutan, aktif, pratinjau, Simpan/Terbitkan. Semua nilai/nama yang belum diberikan memakai label Data contoh; aturan domain mengikuti Details v2.5.

**State khusus:** URL/logo salah diberi pesan; tanpa aset jangan isi fiktif; pengelola sesi tanpa delegasi ditolak. Default, loading, selected, saving, sukses, error, kosong, tanpa izin dan fokus mengikuti bagian 2. Tombol berulang dicegah selama simpan; status tidak diketahui memakai Cek status.

**Interaksi:** Simpan draft; Terbitkan panel pratinjau; Nonaktifkan menghilangkan dari publik dan menyimpan jejak. Tombol Batal/Tutup menutup panel tanpa commit dan mengembalikan fokus; form kotor meminta konfirmasi buang perubahan. Data tersimpan tetap setelah kembali/masuk ulang, data lokal belum tersimpan tidak dijanjikan lintas perangkat.

**Layout/responsive:** Referensi mobile 390×844, desktop 1440×900; pemeriksaan 360/390/430 px. Form bertumpuk di HP, tabel menjadi kartu/scroll area berlabel, toolbar membungkus dan teks panjang tetap dapat dibaca. Header/nav/CTA sticky tidak menutup konten. Modal hampir penuh di HP dan drawer admin memiliki tutup.

**Aksesibilitas:** Heading dan tab berlabel, urutan fokus mengikuti hierarki, pesan tidak hanya warna, tombol target usulan ≥44 px, label permanen; setelah error fokus field pertama salah. Viewer/dialog memiliki fokus terkurung lalu kembali ke pemicu; aksi tersedia dengan keyboard tanpa drag wajib. Tema terang/gelap memakai token bagian 1.

**Referensi gambar:** Hanya SCR yang tercantum manifest mendapat gambar; lainnya spesifikasi teks sesuai anggaran.

### SCR-36 — Toko/Merchandise kondisional

**Konteks dan izin:** Anggota/publik bila modul disahkan aktif. FEAT-27, AC-77. Masuk/keluar: Lainnya hanya jika aktif → WhatsApp/kembali. Periksa hak terbaru pada tiap aksi.

**Hierarki dan konten:** Batas usulan katalog jersey/atribut asli, deskripsi/harga yang diberikan, kontak pemesanan. Semua nilai/nama yang belum diberikan memakai label Data contoh; aturan domain mengikuti Details v2.5.

**State khusus:** Modul tidak aktif berarti menu/route tidak dipublikasikan; tanpa produk bukan toko siap transaksi. Default, loading, selected, saving, sukses, error, kosong, tanpa izin dan fokus mengikuti bagian 2. Tombol berulang dicegah selama simpan; status tidak diketahui memakai Cek status.

**Interaksi:** Pilih produk lalu pesan lewat WhatsApp hanya setelah scope disahkan; tidak menganggap stok, checkout atau pengiriman tersedia. Tombol Batal/Tutup menutup panel tanpa commit dan mengembalikan fokus; form kotor meminta konfirmasi buang perubahan. Data tersimpan tetap setelah kembali/masuk ulang, data lokal belum tersimpan tidak dijanjikan lintas perangkat.

**Layout/responsive:** Referensi mobile 390×844, desktop 1440×900; pemeriksaan 360/390/430 px. Form bertumpuk di HP, tabel menjadi kartu/scroll area berlabel, toolbar membungkus dan teks panjang tetap dapat dibaca. Header/nav/CTA sticky tidak menutup konten. Modal hampir penuh di HP dan drawer admin memiliki tutup.

**Aksesibilitas:** Heading dan tab berlabel, urutan fokus mengikuti hierarki, pesan tidak hanya warna, tombol target usulan ≥44 px, label permanen; setelah error fokus field pertama salah. Viewer/dialog memiliki fokus terkurung lalu kembali ke pemicu; aksi tersedia dengan keyboard tanpa drag wajib. Tema terang/gelap memakai token bagian 1.

**Referensi gambar:** Hanya SCR yang tercantum manifest mendapat gambar; lainnya spesifikasi teks sesuai anggaran.

## 5. Manifest gambar dan pemeriksaan

Dua belas gambar aktif revisi v2.5 terdiri dari **11 referensi v3 hitam–gold dan satu SCR-24 v6 Spider**; semuanya tema gelap. Setiap hasil built-in imagegen diperiksa visual. Format PNG asli dipertahankan, nama file menyatakan target viewport, bukan ukuran raster aktual. Pada baseline v2.5 tema terang hanya memiliki spesifikasi token; empat gambar tema terang ditambahkan pada v2.12 bagian 15.

| Layar/tema | Target | Raster aktual | Gambar aktif | Inspeksi dan batas |
|---|---|---|---|---|
| SCR-04 / landing page v2.11 | 390×844 dan 1440×900, halaman scroll | Papan 1024×1536 | [landing-page-v2.11.png](./mockups/landing-page-v2.11.png) | Referensi aktif; [SCR-04 v3](./mockups/scr-04-390x844-v3-black-gold.png) hanya riwayat. Inspeksi dan batas pada bagian 14. |
| SCR-23 / hitam–gold | 390x844 | 852×1846 | [scr-23-390x844-v3-black-gold.png](./mockups/scr-23-390x844-v3-black-gold.png) | Tanggal 14, dua agenda, kuota/gratis dan status belum buka terbaca; Jadwal aktif. |
| SCR-05 / hitam–gold | 390x844 | 852×1846 | [scr-05-390x844-v3-black-gold.png](./mockups/scr-05-390x844-v3-black-gold.png) | Waktu/zona, peta skematis, iuran terpisah, opt-in tidak dicentang, CTA dan helper RSVP sesuai. Ikon Tim masih hijau kecil; implementasi memakai gold. |
| SCR-24 / hitam–gold, Statistik Saya | 390x844 | 852×1846 | [scr-24-390x844-v6-spider-only.png](./mockups/scr-24-390x844-v6-spider-only.png) | Spider tanpa pemilih jenis grafik, sembilan sumbu dan legenda angka, overall 94,84, profil 66/56, ledger 50+16=66; data contoh dan privat. |
| SCR-11 / hitam–gold | 390x844 | 852×1846 | [scr-11-390x844-v3-black-gold.png](./mockups/scr-11-390x844-v3-black-gold.png) | Skor final 2–1, gol Dimas/Arif 1 dan Fajar 1, SG +1/−1 dan poin 3/0 konsisten; jersey Hijau tetap identitas tim. |
| SCR-26 / hitam–gold | 390x844 | 852×1846 | [scr-26-390x844-v3-black-gold.png](./mockups/scr-26-390x844-v3-black-gold.png) | Dua album, filter dan Lihat album; foto asli tetap menunggu unggahan. |
| SCR-28 / hitam–gold | 390x844 | 853×1844 | [scr-28-390x844-v3-black-gold.png](./mockups/scr-28-390x844-v3-black-gold.png) | Saldo 0+2.000.000−750.000=1.250.000; tagihan 50.000 belum bayar dan instruksi verifikasi tetap terlihat. |
| SCR-29 / hitam–gold | 390x844 | 852×1846 | [scr-29-390x844-v3-black-gold.png](./mockups/scr-29-390x844-v3-black-gold.png) | Kontak/sosial/sponsor belum tersedia. Tombol kontak masih gold; implementasi wajib disabled abu-abu tanpa tautan sampai data resmi diisi. |
| SCR-13 / hitam–gold | 1440x900 | 1487×1058 | [scr-13-1440x900-v3-black-gold.png](./mockups/scr-13-1440x900-v3-black-gold.png) | 32/32 peserta, 2 hasil, 3 bukti dan 1 pengingat; akses skill/voting/media/kas dipertahankan. Badge Berjalan hijau semantik. |
| SCR-14 / hitam–gold | 1440x900 | 1487×1058 | [scr-14-1440x900-v3-black-gold.png](./mockups/scr-14-1440x900-v3-black-gold.png) | Draft Rutin/Individu, 32 peserta/4 tim/min-maks8, biaya gratis, provider belum dikonfigurasi dan Publikasikan disabled beralasan. |
| SCR-30 / hitam–gold | 1440x900 | 1487×1058 | [scr-30-1440x900-v3-black-gold.png](./mockups/scr-30-1440x900-v3-black-gold.png) | Album Draft, unggah/alt/caption/HTTPS; izin belum dicentang, Terbitkan disabled dengan alasan. |
| SCR-31 / hitam–gold | 1440x900 | 1487×1058 | [scr-31-1440x900-v3-black-gold.png](./mockups/scr-31-1440x900-v3-black-gold.png) | Saldo konsisten; pemasukan sekali; bukti dummy menunggu verifikasi, alasan penolakan dan cek mutasi manual; hijau/merah semantik. |

Manifest aktif [v6](./mockups/manifest-v6.json) mencatat prompt/target edit, dimensi dan inspeksi SCR-24 Spider serta 11 referensi v3 yang digunakan kembali. [Manifest v5](./mockups/manifest-v5.json) dan [gambar v5](./mockups/archive/v2.4/scr-24-390x844-v5-spider.png) menjadi riwayat sebelum penghapusan pemilih jenis grafik. [Manifest v4](./mockups/manifest-v4.json) tetap riwayat visual sebelum Spider default; [gambar SCR-24 v4](./mockups/archive/v2.2/scr-24-390x844-v4-statistics.png) dipindahkan ke archive/v2.2 karena sudah digantikan v5. [Manifest v3](./mockups/manifest-v3.json) dan gambar SCR-24 v3 tetap riwayat, bukan dihapus. [Manifest v2](./mockups/archive/v2.0/manifest-v2.json) dan gambar v2 tetap dipertahankan sebagai riwayat; arsip [v1.1](./mockups/archive/v1.1/) dan [v1.0](./mockups/archive/v1.0/) bukan acuan aktif. Tidak menghidupkan kembali navigasi tiga menu dari gambar lama: navigasi mobile tetap Beranda, Jadwal, Tim, Lainnya.

Logo generatif dapat menyederhanakan detail; implementasi memakai [logo asli](./assets/logo-asker-fc.png). Angka/tanggal antargambar adalah skenario sintetis terpisah. Desktop mempunyai rasio lebih tinggi daripada target; seluruh gambar adalah referensi, bukan screenshot aplikasi atau bukti uji aksesibilitas. Status opt-in, disabled dan publikasi mengikuti teks, termasuk catatan SCR-05 dan SCR-29 pada tabel. Foto asli, nomor kontak, sosial dan sponsor tetap menunggu komunitas.

### Pemeriksaan kontras token solid — 10 November 2026

Rasio dihitung dari luminansi relatif sRGB, bukan sampling piksel raster. Teks normal ditargetkan ≥4,5:1, batas kontrol ≥3:1. Gradien, overlay, focus/hover dan komponen aktual tetap perlu diuji saat implementasi.

| Pasangan token | Rasio |
|---|---|
| Teks/surface terang (#18181B / #FFFFFF) | 17.72:1 |
| Sekunder/surface terang (#52525B / #FFFFFF) | 7.73:1 |
| Link/surface terang (#765600 / #FFFFFF) | 6.77:1 |
| Border/surface terang (#71717A / #FFFFFF) | 4.83:1 |
| Teks/surface gelap (#FAFAFA / #18181B) | 16.97:1 |
| Sekunder/surface gelap (#C4C4CC / #18181B) | 10.22:1 |
| Gold/surface gelap (#E4B83F / #18181B) | 9.47:1 |
| Border/surface gelap (#8B8B94 / #18181B) | 5.25:1 |
| Teks/CTA gold (#09090B / #E4B83F) | 10.64:1 |
| Gold/nav terpilih (#E4B83F / #332A14) | 7.58:1 |
| Putih/header hitam (#FAFAFA / #09090B) | 19.06:1 |


## 6. Batas fase dan penggunaan

FEAT-13, FEAT-14, FEAT-17 dan FEAT-18 hanya US/AC konseptual; belum dijadwalkan detail layar. FEAT-27/SCR-36 opsional dan belum diaktifkan. FEAT-15/FEAT-16 tetap MVP; FEAT-28 kini MVP penilaian dengan FLOW-22–26 pada layar/panel lama. Analitik yang membutuhkan data tambahan tetap lanjutan. Gambar hanya subset representatif, bukan kewajiban satu gambar per layar. Implementasi aplikasi, deployment dan pengiriman pesan tidak termasuk tugas ini.

## 7. Riwayat dan sumber prompt

Baseline v1.3 memiliki 22 spesifikasi dan 12 gambar hitam–emas; revisi v2.0 mempertahankan ID lama, menambah 14 layar termasuk toko kondisional, mengganti palet UI, memperjelas foto asli dan menghubungkan tujuh tahap perjalanan. Prompt aktual per aset dan hasil inspeksi dicatat pada manifest pendamping; provider built-in imagegen, satu permintaan per aset. Pada v2.0 logo dipakai untuk identitas. Instruksi 10 November 2026 menetapkan hitam–gold sesuai logo sebagai palet aktif v2.1; gambar v2 menjadi riwayat.
Revisi v2.1 — 10 November 2026: pengguna mengotorisasi hitam–gold; sistem visual, AC-73 dan 12 referensi diselaraskan. Teks mengatur state dan batas implementasi; foto asli dan keputusan produksi tetap terbuka.
## 8. Relasi penilaian v2.2 dan batas visual

Inventaris tetap 36 layar (35 MVP dan satu toko kondisional); lima flow baru memakai panel/tab pada layar lama. Tidak menambah notification center atau halaman khusus baru. Anggaran aktif tetap 12 gambar; SCR-24 v6 menggantikan satu slot statistik, bukan gambar ke-13. Sebelas gambar lama dipertahankan sebagai referensi layout, belum menggambarkan setiap panel penilaian; spesifikasi teks berikut mengatur perluasannya.

| Layar/panel | Relasi baru | State yang wajib dispesifikasi |
|---|---|---|
| SCR-10 | FLOW-22/FLOW-24/FLOW-25; AC-93–AC-94, AC-107–AC-109, AC-115 | Gol/Assist parsial, kartu, metadata belum diketahui, simpan tidak pasti |
| SCR-12/SCR-24 | FLOW-22/FLOW-23/FLOW-24; AC-91–AC-114 | Event relatif vs Profil, no participation/Q kosong/nol, sumber tertunda, replay, privat |
| SCR-14/SCR-16 | FLOW-22/FLOW-26; AC-91–AC-92, AC-124, AC-129 | Preset empat tim, posisi, baseline sekali, aturan belum ditetapkan |
| SCR-18/SCR-22 | FLOW-26/FLOW-23; AC-102–AC-104, AC-124–AC-130 | Kelengkapan, pratinjau dampak, konflik, final idempoten, ledger nominal/efektif |
| SCR-19 | FLOW-25; AC-115–AC-123 | Verifikasi, potongan kategori terkonfirmasi, pengajuan koreksi, keputusan ditinjau/diterima/ditolak |
| SCR-11/SCR-34/SCR-32 | FLOW-24/FLOW-14/FLOW-16; AC-112–AC-114, AC-79–AC-81 | Klasemen vs poin final, voting terpisah, skill tidak dikonversi |

Riwayat referensi v4: dibuat dengan built-in imagegen melalui edit target SCR-24 v3, disimpan PNG asli dan dilihat langsung. Kesembilan label/angka, pembeda Event/Profil, privasi, ledger dan navigasi diperiksa; tidak mengklaim screenshot aplikasi atau uji kontras raster. Aset foto asli, kontak/sponsor, provider dan validasi produksi tidak diselesaikan oleh produksi gambar. Rincian penalti telah ditutup lewat klarifikasi pengguna 12 November 2026. Prompt persis dan inspeksi versi historis ada pada manifest v4.

## 9. Visualisasi statistik v2.5 — hanya Spider

SCR-12/SCR-24 · FLOW-22/FLOW-23 · AC-131–AC-133. Urutan layout: identitas/privasi → Event/Profil → konteks → spider chart → legenda/tabel angka → overall → rincian sumber. Tidak ada pemilih jenis grafik. Tab Event/Profil tetap tersedia; event yang dipilih dipertahankan saat kembali dari Profil. Label konteks, periode dan sumber diperbarui bersama seri aktif agar angka Event tidak tertukar dengan Profil.

Spider: tepat sembilan sumbu, searah jarum jam dari Finishing di atas; Playmaking, Defending, Teamwork, Discipline, Commitment, Consistency, Impact, Achievement mengikuti. Grid 0–100 dengan cincin 25/50/75/100; poligon gold transparan, outline/titik dan label kategori. Event contoh A-Striker = 100/79,37/79,37/100/100/100/100/100/100. Profil contoh = 66/50/50/54/50/54/50/62/56. Jangan membuat profil memenuhi cincin 100 dengan rescale; overall 94,84 event bukan sumbu kesepuluh.

Angka dan nama lengkap tersedia melalui legenda/tabel, tidak wajib hover. Pada 360/390/430 px label dapat ditempatkan lewat legenda agar tidak terpotong; plot tidak membuat halaman melebar. Keyboard mengakses tab/filter/rincian dan pembaca layar mendapat judul grafik, konteks serta sembilan nilai. Data hilang — menampilkan state, tidak digambar sebagai nol atau poligon lengkap palsu; data nol sah tetap nol. Tabel tetap bisa dibaca jika grafik gagal atau tidak cukup data.

Tidak ada overlay Event/Profil yang menggabungkan dua makna atau membuka data privat pemain lain. Poin mentah hanya di rincian. Referensi v6 menggantikan v5 dalam satu slot statistik; v5 dipindahkan ke archive/v2.4 dan v4 tetap archive/v2.2. Prompt asli historis tetap disimpan, bukan ditulis ulang seolah gambar lama tidak pernah memuat pilihan jenis grafik.

Inspeksi referensi v6: PNG asli 852×1846 dilihat langsung; pemilih jenis grafik sudah tidak ada, sembilan sumbu/legenda, skala, overall 94,84, 4 Gol/0 Assist/3 Penampilan, profil ringkas, ledger dan konteks privat tetap sesuai. Sebelas referensi v3 dipakai ulang. Referensi raster bukan pengujian grafik aplikasi atau bukti presisi geometri.

## 10. Loyalitas dan reward — perluasan v2.6

Sumber: Details v2.6 bagian 14; FEAT-29, US-34–US-36, AC-134–AC-153, FLOW-27–FLOW-29. Angka contoh berlabel sintetis. Pemisahan loyalitas dari statistik wajib; parameter program masih usulan sampai disahkan. Dua layar berikut dilengkapi gambar referensi berdasarkan instruksi kelanjutan pengguna. Total 14 referensi aktif pada manifest-v7; 12 referensi lama dipakai ulang.

| Layar | Aktor/tujuan | Relasi | Masuk/keluar | Viewport/state | Gambar |
|---|---|---|---|---|---|
| SCR-37 Reward Saya | Anggota; saldo, katalog dan klaim pribadi | FLOW-27/FLOW-28; AC-134–AC-146; STATE-24/STATE-25 | Lainnya/SCR-12 → rincian/dialog dalam layar; kembali asal | 390x844/1440x900; kosong, terisi, ditahan, error | Gambar v1 tersedia; lihat bagian 11 |
| SCR-38 Kelola Reward | Superadmin/petugas delegasi reward | FLOW-29; AC-147–AC-153; STATE-23/STATE-25 | SCR-13 → detail klaim/form inline → SCR-22 audit; kembali antrean | 390x844/1440x900; draft, aktif, konflik, antrean | Gambar v1 tersedia; lihat bagian 11 |

### SCR-37 — Reward Saya

**Konteks/izin:** hanya data pemilik, login mempertahankan tujuan. Tautan Reward Saya ditambahkan pada Lainnya dan profil SCR-12 untuk diri sendiri; tidak muncul pada profil orang lain. Statistik SCR-12/SCR-24 tetap sembilan sumbu tanpa saldo loyalitas, konversi atau sumbu kesepuluh.

**Hierarki:** Kembali → Reward Saya → status program/ketentuan → kartu "Poin loyalitas" (total, direservasi, tersedia) → helper "Untuk klaim reward; terpisah dari statistik pemain" → tab Katalog / Riwayat poin / Klaim saya → daftar dan detail. Nominal negatif/defisit memiliki teks "Koreksi poin" dan alasan, bukan tagihan uang. Riwayat sumber memuat event/klaim, nominal, versi, waktu dan alasan tanpa bukti sensitif. Kartu reward memuat manfaat, harga poin, stok, periode/zona dan cara menerima; tidak memakai harga rupiah untuk saldo poin.

**Interaksi:** Klaim membuka dialog manfaat/harga/sisa saldo; Batal/Escape tidak berefek. Konfirmasi → loading → sukses nomor klaim dan tab Klaim saya. Harga berubah → dialog perlu ditinjau ulang; stok/saldo kurang, termasuk saat konfirmasi bersamaan → tampilkan sebab dan ketersediaan terkini tanpa membuat klaim atau reservasi sebagian. Respons tidak diketahui → Cek status, bukan CTA klaim baru. Detail klaim Menunggu/Ditahan menyediakan Batalkan dengan konfirmasi; Dipenuhi tidak menyediakan batal mandiri. Kembali/detail ditutup mempertahankan tab, filter dan posisi daftar; keluar tidak membatalkan klaim.

**State:** kosong saldo 0 hanya setelah pembacaan sukses; loading skeleton tanpa 0 palsu; katalog kosong "Belum ada reward tersedia"; program Belum aktif/Dijeda menjelaskan bahwa klaim baru belum tersedia. CTA disabled mempunyai alasan untuk saldo kurang, stok habis atau periode lewat. Ditahan menampilkan alasan koreksi dan reservasi yang belum dilepas. Sukses/error/status tidak mengandalkan warna. Akun nonaktif mengikuti penolakan akses, riwayat dipertahankan untuk petugas.

**Responsif/aksesibilitas:** satu kolom HP, kartu lebih lebar di desktop; teks panjang membungkus, tanpa scroll horizontal halaman. Nav bawah Lainnya aktif, konten berjarak dari nav sticky. Tombol/angka berlabel poin; urutan keyboard mengikuti visual. Fokus ke judul saat masuk, ke dialog saat dibuka, kembali pemicu saat ditutup, dan ke hasil setelah submit. Status diumumkan pembaca layar; dialog menjebak fokus dan memiliki Batal.

### SCR-38 — Kelola Reward

**Konteks/izin:** masuk dari SCR-13 dengan delegasi reward; menebak tautan tidak memberi akses. Pengelola event tetap memverifikasi sumber di SCR-19, bukan mendapat izin hadiah global. SCR-19 menambahkan ringkasan dampak kredit setelah koreksi fakta; data hadiah privat tidak dibuka ke petugas event tanpa izin reward.

**Hierarki:** Kembali dashboard → Kelola Reward → status program → tab Program / Katalog / Klaim → filter/status → daftar → panel detail/form → audit SCR-22. Program berisi nominal per event, versi, tanggal/zona dan kebijakan, CTA Aktifkan/Jeda dengan konfirmasi. Katalog berisi nama/manfaat, harga, stok total/terpakai/reservasi/tersedia, periode dan cara pemenuhan. Klaim berisi anggota, nomor, snapshot manfaat/harga, sumber, reservasi, status, waktu dan catatan.

| Aksi | Kondisi | Respons/tujuan |
|---|---|---|
| Aktifkan/Terbitkan | Konfigurasi lengkap dan izin sah | Konfirmasi versi/waktu; sukses pada SCR-38, error fokus field pertama |
| Ubah harga/stok/Jeda | Versi terbaru dan stok mencukupi reservasi/terpakai | Tampilkan dampak hanya ke klaim baru; klaim lama tetap tersimpan |
| Penuhi | Menunggu, sumber/saldo sah | Dialog penyerahan dengan waktu/catatan; sukses Dipenuhi, debit sekali |
| Lanjutkan | Ditahan, total menutup semua reservasi | Menunggu setelah tinjau sumber; jika kurang tetap Ditahan |
| Tolak | Menunggu/Ditahan | Alasan wajib; lepas reservasi sekali |
| Rekonsiliasi | Dipenuhi, manfaat dibatalkan/dikembalikan | Bukti/alasan, pratinjau pengembalian poin dan stok kondisional; label koreksi tanpa hapus histori |
| Audit | Izin objek terkait | SCR-22 terfilter klaim/sumber loyalitas, terpisah dari ledger statistik; kembali mempertahankan filter |

**State/pemulihan:** draft belum lengkap menonaktifkan aktivasi dengan daftar kekurangan; antrean kosong berbeda dari filter kosong; saving mencegah submit ulang. Konflik versi menampilkan data terbaru tanpa menimpa; timeout memakai Cek status dan tidak meminta penyerahan ulang. Batal form kotor meminta konfirmasi buang perubahan. Tidak ada tombol penuhi untuk Ditahan atau penuhi ulang klaim terkoreksi. Bukti internal terpisah dari ringkasan yang boleh dibaca anggota.

**Layout/aksesibilitas:** tabel desktop menjadi kartu di HP; panel detail full-width pada HP, scroll konten tanpa CTA menutupi field. Label permanen, pesan field/ringkasan, keyboard dan fokus dialog mengikuti sistem visual bersama. Tombol destructive memiliki teks jelas dan konfirmasi dampak; status punya ikon/teks, bukan gold sebagai tanda sukses. Gambar dan prompt aktual tersedia pada bagian 11; state alternatif tetap mengikuti spesifikasi teks.

## 11. Referensi visual loyalitas dan inspeksi v2.7

Instruksi pengguna melanjutkan sampai mockup SRS mengotorisasi dua gambar tambahan. Dibuat melalui built-in imagegen, disimpan dalam format PNG asli tanpa resize. Prompt persis: [reward-prompts-v1.json](./mockups/reward-prompts-v1.json). Inventaris raster baseline: [manifest-v7.json](./mockups/manifest-v7.json); manifest-v6 tetap riwayat.

| Layar/state | Target viewport | Referensi |
|---|---|---|
| SCR-37 / Katalog aktif, saldo cukup dan kurang | 390x844 mobile | [Reward Saya](./mockups/scr-37-390x844-v1-loyalty.png) |
| SCR-38 / Antrean dan detail Menunggu | 1440x900 desktop | [Kelola Reward](./mockups/scr-38-1440x900-v1-rewards.png) |

![SCR-37 Reward Saya - data contoh](./mockups/scr-37-390x844-v1-loyalty.png)

![SCR-38 Kelola Reward - data contoh](./mockups/scr-38-1440x900-v1-rewards.png)

Inspeksi langsung SCR-37: total 50 dikurangi reservasi 20 menghasilkan tersedia 30. Gratis main 30 poin dapat diklaim; jersey 80 poin disabled dengan kekurangan 50 poin. Katalog, periode/stok, privasi, pemisahan statistik dan navigasi Lainnya terlihat. SCR-38: tiga status dibedakan teks, detail Menunggu memakai 50/30/20, catatan/waktu serta konfirmasi pemenuhan terlihat; klaim Ditahan harus ditinjau. Kedua contoh adalah akun/kondisi independen, bukan snapshot anggota yang sama.

Batas visual: wordmark ASKER FC dipakai pada referensi agar tidak membuat crest rekaan; implementasi tetap menggunakan aset logo asli pada bagian 1. Contoh periode tanggal adalah ringkasan; layar aktual menampilkan jam mulai/akhir dan zona sesuai ketentuan, akhir eksklusif. Catatan penyerahan pada SCR-38 adalah draft sebelum konfirmasi, bukan bukti transaksi nyata. Raster bukan jaminan ukuran CSS, aksesibilitas, kontras atau implementasi aplikasi. Modal konfirmasi, program/katalog admin dan state koreksi mengikuti teks SCR-37/SCR-38; tidak seluruh state memiliki gambar terpisah.

Dimensi raster aktual: SCR-37 852x1846; SCR-38 1586x992. Target 390x844/1440x900 merupakan viewport acuan, bukan dimensi file.

## 12. Mockup akses profil dan penghargaan tahunan — v2.8

Sumber: rencana v2.16, PRD US-37–US-39 dan Details bagian 15. Peran Kapten tidak tersedia pada pemilih peran, label roster atau aksi. Sistem membentuk susunan dari RSVP individu melalui pengacakan berbasis skill. SCR-20 membedakan pemilik tagihan tim dari petugas pengelola tanpa membuat peran baru.

### Pembaruan layar yang ada

| Layar | Perubahan UI dan akses | Relasi |
|---|---|---|
| SCR-07, SCR-15 | SCR-07 membaca hasil sistem; SCR-15 menampilkan peserta RSVP; tidak ada undang/ajukan/tarik roster manual | FLOW-04/05; AC-13/18/156 |
| SCR-12 | Edit foto, nama panggilan, bio dan preferensi; data resmi hanya baca + Ajukan koreksi. Status tahunan bertahun menaut SCR-39. Nilai sistem tidak menjadi input | FLOW-01/30; AC-154/157/162 |
| SCR-21 | Form data resmi pemain sesuai delegasi; tidak ada pilihan Kapten; revisi beralasan dan konflik versi | FLOW-02; AC-155/156 |
| SCR-35 | Form profil klub: nama, deskripsi, logo dan kontak/sponsor; hanya delegasi komunitas. Pratinjau dan simpan/publikasi terpisah | FLOW-19; AC-155 |
| SCR-20 | Label Penanggung jawab tagihan; bukti hanya pemilik/petugas sesuai cakupan; pergantian pemilik tidak membuka histori otomatis | FLOW-11; AC-158 |
| SCR-24, SCR-37 | Tautan Penghargaan tahunan; saldo penukaran tetap terpisah dari perolehan tahun | FLOW-30; AC-159–162 |
| SCR-13, SCR-38 | Tautan Kelola penghargaan hanya dengan delegasi tahunan | FLOW-31; AC-163–166 |

SCR-12: urutan identitas → status tahunan → data resmi → Kustomisasi profil → statistik privat yang sudah ada. Aksi Ajukan koreksi meminta field/alasan dan menampilkan status permohonan; tidak langsung mengubah data resmi. Simpan profil memeriksa daftar izin dan versi. Foto kosong memakai inisial, tanpa foto rekaan. Badge penghargaan bukan kontrol editable. Form klub dan pemain menampilkan alasan perubahan; kehilangan izin saat simpan menolak perubahan dengan penjelasan. Ketentuan validasi, error, fokus dan responsif bersama tetap berlaku.

### SCR-39 — Penghargaan tahunan

**Konteks:** Anggota masuk, publik hanya jika diizinkan. FEAT-30, US-38, FLOW-30, STATE-26, AC-159–162. Masuk SCR-12/24/37; pilih penerima → SCR-12, kembali ke layar asal dan tahun terpilih.

**Hierarki:** Kembali → judul → pemilih tahun → status + periode/zona → basis poin → kartu poin tahunan sendiri → daftar peringkat → penerima final/riwayat. Helper: “Penukaran reward tidak mengurangi poin tahunan.” Nama kerja penghargaan dan basis loyalitas ditandai Usulan selama parameter belum disahkan. Poin tahunan tidak menggantikan kartu saldo SCR-37 atau Spider statistik SCR-12.

**State:** Belum aktif (jelaskan parameter belum disahkan), loading, Sementara (bukan pemenang), kosong (belum ada sumber sah), error dengan Coba lagi, Final, Dalam peninjauan dan Revisi terbit. Seri menampilkan peringkat sama dan teks Juara bersama hanya jika aturan itu disahkan. Tanpa peserta layak tampil “Tidak ada penerima tahun ini”. Perubahan tahun membatalkan respons lama agar hasil tahun sebelumnya tidak menimpa pilihan baru. Angka contoh diberi label Data contoh.

**Responsif/aksesibilitas:** 390×844 dan 1440×900; daftar menjadi kartu di HP, angka rata kanan, tahun berlabel, status teks, fokus terlihat. Nama panjang membungkus tanpa membuka kontak. Pengumuman loading/error memakai live region; heading dan label memberi konteks tahun. Tabel/daftar dapat dibaca tanpa warna dan tanpa grafik tambahan.

### SCR-40 — Kelola penghargaan tahunan

**Konteks:** Superadmin/petugas delegasi tahunan; pemeriksaan API pada tiap aksi. FEAT-30, US-39, FLOW-31, STATE-26, AC-163–166. SCR-13/38 → SCR-40 → SCR-39 atau audit SCR-22.

**Hierarki:** Tahun + status → ringkasan aturan/versi → kelengkapan sumber → pratinjau hasil sistem → perubahan terhadap versi sebelumnya → alasan revisi → aksi Hitung ulang, Finalisasi, Publikasikan. Penerima hanya baca. Halaman awal parameter belum lengkap menampilkan daftar yang perlu disahkan dan Finalisasi disabled dengan alasan teks. Nama kerja, kelayakan, basis, zona dan seri terlihat dalam pratinjau aturan; perubahan berlaku menurut versi, tidak mengubah histori diam-diam.

**Interaksi/state:** Konfirmasi finalisasi menyebut tahun, kandidat, aturan seri dan versi; konfirmasi publikasi menyebut cakupan tayang. Pratinjau usang meminta Hitung ulang. Tidak ada peserta layak memfinalisasi tanpa penerima. Revisi memerlukan alasan, menampilkan sebelum/sesudah, mempertahankan versi lama berlabel sampai publikasi baru. Retry tidak menggandakan penghargaan. Error mempertahankan input, status tidak diketahui menawarkan Cek status; akses dicabut menutup aksi. Dialog mengikuti fokus bersama dan kembali ke pemicu. Mobile bertumpuk; desktop dua kolom aturan dan hasil.

### Referensi visual gambar

[Buka mockup gambar v2.9](./mockups/profile-awards-v2.9.png) menyajikan empat tampilan: profil Member (SCR-12), profil klub (SCR-35), peringkat tahunan (SCR-39), dan finalisasi (SCR-40). Satu papan gambar menampilkan empat panel dengan data sintetis; bukan aplikasi atau bukti otorisasi backend. Badge 2025 adalah contoh hasil periode final; peringkat 2026 masih Sementara dan finalisasi Belum aktif. Interaksi serta variasi state tetap dijelaskan dalam spesifikasi teks.

Inventaris menjadi 40 layar berspesifikasi, dengan 14 PNG baseline tetap sebagai referensi historis visual dan satu referensi gambar revisi. Gambar lama tidak diklaim menggambarkan batas edit profil atau penghargaan baru; spesifikasi v2.8 dan gambar menjadi acuan untuk area yang direvisi. Satu PNG baru diproduksi dengan built-in imagegen dan diinspeksi: empat panel terbaca, batas edit profil dan status usulan terlihat, serta finalisasi nonaktif. Total 15 berkas gambar referensi, termasuk 14 PNG baseline. Gambar gabungan bukan bukti layout responsif per viewport.

![Mockup profil, klub dan penghargaan tahunan — data contoh](./mockups/profile-awards-v2.9.png)

Prompt produksi tersimpan pada [profile-awards-prompts-v2.9.json](./mockups/profile-awards-prompts-v2.9.json). Metode: built-in imagegen; gambar disimpan asli tanpa resize.

### Penyelarasan pembagian tim v2.9

UI Roster Admin dihapus dari gambar aktif. Alur berlaku: RSVP individu → pengacakan otomatis berbasis skill → pratinjau keseimbangan → simpan/kunci → lihat susunan. Referensi antartim, undangan tim, acak murni dan penempatan manual dalam baseline lama tidak berlaku untuk alur ini. ID lama dipertahankan untuk ketertelusuran; bagian yang digantikan bukan persyaratan aktif.


## 13. Mockup akses member — v2.10

Referensi: [papan alur member](./mockups/member-claim-v2.10.png) dan [papan administrasi member](./mockups/member-admin-v2.10.png). Dua PNG berisi enam panel: SCR-01, SCR-02, SCR-41 konfirmasi, SCR-41 Menunggu, SCR-21 dan SCR-42. Teks ini menentukan semua state termasuk yang tidak digambar. Bukan aplikasi/prototipe klik; seluruh identitas contoh sintetis. Referensi gambar login lama yang memakai email tidak berlaku untuk autentikasi v2.10; gambar fitur lain tetap sesuai spesifikasi masing-masing. Logo implementasi tetap menggunakan aset asli; board memakai wordmark untuk penanda klub.

| Layar | Aktor | Relasi | Masuk → keluar |
|---|---|---|---|
| SCR-41 Klaim profil dan status | Akun aktif; hanya pengajuan sendiri | FEAT-01, US-40, AC-167–172/182, FLOW-01/33, STATE-27/28 | SCR-01/02 atau tautan → konfirmasi/status → SCR-12/tujuan berhak; konten publik/kontak |
| SCR-42 Verifikasi klaim profil | Superadmin/delegasi administrasi member | FEAT-02, US-41/42, AC-174/175/178/182, FLOW-33/34, STATE-27/28 | SCR-13/21 → antrean/detail → keputusan/SCR-21/22 |

### SCR-21 — Perluasan administrasi member

Perluasan ini melengkapi spesifikasi SCR-21 sebelumnya. Relasi FLOW-32/34, US-41/42, AC-173/176–179/181. Aktor superadmin/delegasi member; pemberian peran dan pelepasan tautan hanya superadmin.

**Layout:** judul Member → Tambah member → tab Semua / Belum terhubung / Terhubung → pencarian nama/ID → filter keanggotaan → daftar kartu/tabel. Kolom: ID, nama, keanggotaan, status akun terhubung, jumlah pengajuan Menunggu, tindakan. Jangan menggabungkan label Aktif dengan status klaim. Header memiliki “Klaim menunggu (n)” menuju SCR-42.

**Tambah/edit:** nama resmi, nama tampilan, keanggotaan; posisi/nomor/kontak bila diperlukan; status usia/persetujuan Belum tercatat atau bukti operasional. Keanggotaan baru Belum lengkap; Aktif hanya setelah prasyarat tercatat, terpisah dari hubungan akun. Kandidat duplikat muncul sebelum simpan; buka profil lama atau lanjut membuat orang berbeda dengan catatan. Tidak ada input password. Sukses tetap di detail profil baru dengan ID member.

**Detail:** data resmi → status hubungan akun → Salin tautan klaim / Buat ulang / Cabut → riwayat administrasi sesuai izin → pengajuan terkait. Kedaluwarsa kode terlihat. Satu kode aktif per profil; Buat ulang mencabut yang lama. Kode dicabut/kedaluwarsa menghentikan pengajuan baru, bukan otomatis membatalkan pengajuan Menunggu yang telah tercatat. Belum ada kode: Buat tautan. Salin berhasil berbunyi “Tautan disalin”, bukan “Undangan terkirim”. Profil Terhubung tidak menawarkan klaim baru. Aksi lepas tautan khusus superadmin memperlihatkan akun, profil, dampak akses dan alasan; dialog Batal tidak mengubah apa pun.

**Bantuan reset:** panel akun terkait menampilkan dasar verifikasi, catatan dan Terbitkan tautan reset setelah pemeriksaan; tidak menampilkan password. Username/ID bukan bukti kepemilikan; kanal penyerahan harus diverifikasi. Akun petugas hanya dapat dipulihkan superadmin lain. Jika reset tidak diketahui hasilnya, Cek status sebelum menerbitkan ulang; penerbitan ulang mencabut token sebelumnya.

**State:** daftar kosong, filter kosong, profil duplikat potensial, kode expired/dicabut, simpan gagal, versi berubah, izin dicabut, sukses. Kontak dan catatan internal hanya untuk delegasi yang berhak. Tabel menjadi kartu di HP; semua tindakan tersedia tanpa drag/hover wajib.

### SCR-41 — Klaim profil dan status

**Layout tanpa kode:** Kembali → Hubungkan profilmu → input Kode dari Admin → Cari profil → “Belum punya kode? Hubungi Admin”. Tidak ada pencarian nama massal. Tautan valid melewati input kode setelah login.

**Layout konfirmasi:** step “1. Akun siap · 2. Klaim profil · 3. Konfirmasi Admin” → kartu inisial/avatar berizin, nama tampilan dan ID member → “Pastikan ini profilmu” → Ini profil saya → Bukan profil saya. Tidak menampilkan telepon, email, iuran, poin atau statistik. Bukan profil saya kembali input kode, tidak membuat pengajuan.

**Layout Menunggu:** judul Menunggu konfirmasi Admin → nomor pengajuan/waktu → ringkasan minimum → penjelasan akses pribadi terbuka setelah disetujui → Cek status → Batalkan pengajuan → Hubungi Admin / Lihat jadwal publik. Setelah disetujui, bila profil sudah didaftarkan petugas, arahkan ke status pendaftaran yang sama (SCR-06), bukan konfirmasi RSVP kedua; tagihan yang sudah ada tetap dapat dibuka sesuai izin (SCR-20). Tidak ada janji waktu keputusan. Batalkan memakai dialog; pembatalan yang kalah cepat dari persetujuan menampilkan keputusan terbaru.

| State | Pesan/tindakan |
|---|---|
| Kode invalid/expired/dicabut/profil tidak tersedia | “Tautan atau kode ini tidak dapat digunakan. Minta kode baru kepada Admin.”; jangan ungkap pemilik profil |
| Menunggu | Cek status, Batalkan, Hubungi Admin; submit lain tidak membuat klaim kedua |
| Disetujui | “Profilmu sudah terhubung”; Buka profil atau Lanjut ke kegiatan (tanpa auto RSVP) |
| Disetujui, keanggotaan Nonaktif/Belum lengkap | Buka riwayat pribadi; tampil alasan dan Hubungi Admin, tanpa tindakan anggota aktif |
| Disetujui historis, tautan dilepas | “Tautan telah dilepas”; tanpa akses profil lama; minta kode dan ajukan klaim baru |
| Ditolak | Alasan untuk pemohon; Minta kode lain/Hubungi Admin; catatan internal tidak ditampilkan |
| Dibatalkan | Pengajuan dibatalkan; Masukkan kode untuk pengajuan baru |
| Saving/timeout | CTA Mengajukan; bila hasil belum diketahui tampil Cek status, bukan otomatis mengulang |
| Sesi habis/akun nonaktif | Sembunyikan data; Masuk atau Hubungi Admin sesuai alasan |

Loading, kosong, error koneksi, sukses dan focus mengikuti bagian 2. Muat gagal tidak ditampilkan sebagai pengajuan kosong. Konten scroll, CTA tidak menutupi kartu/keyboard mobile; pesan keputusan diumumkan sebagai status aksesibel. Teks nonrahasia dipertahankan saat validasi gagal, password tidak disimpan.

### SCR-42 — Antrean dan keputusan klaim

**Layout:** Klaim profil → tab Menunggu / Selesai → filter status dan pencarian ID/nama yang dibatasi izin → urut tertua → tabel/kartu ID klaim, akun pemohon, profil target, waktu dan konflik → Tinjau. Badge jumlah hanya pengajuan Menunggu. Keadaan kosong berbunyi “Tidak ada klaim menunggu”; gagal muat memberi Coba lagi tanpa mengosongkan hitungan seolah sah.

**Panel tinjau:** akun pemohon (username atau identitas Google seperlunya, metode login), profil target (nama/ID), keanggotaan, informasi verifikasi internal yang diperlukan, pengajuan pesaing → Dasar verifikasi/catatan internal → Setujui dan hubungkan / Tolak. Label “Google terverifikasi” dijelaskan sebagai identitas login, bukan kepemilikan profil. Tidak menampilkan token/password.

**Setuju:** dialog mengulang akun dan profil serta akibat akses; catatan verifikasi wajib. Konfirmasi → tautan dan keputusan tersimpan bersama → Disetujui, tautan ke profil dan audit; pesaing Menunggu menjadi Ditolak dengan alasan netral tanpa identitas pemilik baru. **Tolak:** alasan untuk pemohon wajib, terpisah dari catatan internal; konfirmasi → Ditolak. Batal menutup tanpa simpan dan mengembalikan fokus. Admin yang mengklaim profil ini tidak dapat menyetujui sendiri; tampil “Perlu diperiksa Admin lain”.

**Konflik:** profil sudah terhubung, klaim dibatalkan/diputus, akun nonaktif atau versi berubah menonaktifkan tindakan usang, menjelaskan status terkini dan menawarkan Muat ulang. Timeout → Cek status. Retry tidak membuat keputusan kedua. Jika izin dicabut, panel data privat ditutup dan tindakan server ditolak.

**Responsif/aksesibilitas:** desktop tabel dengan panel detail; HP kartu dan detail layar penuh, tombol bertumpuk minimal 44 px. Urutan baca ringkasan → bukti → keputusan; dialog menahan fokus dan Escape setara Batal; error menunjukkan field catatan/alasan. Hindari tombol Setujui massal agar pemeriksaan kepemilikan tetap individual.

### Penyesuaian layar terkait dan skenario review

- SCR-04/12: akun belum terhubung mendapat CTA Klaim profil/status, bukan ringkasan iuran atau statistik rekaan. Profil terhubung menampilkan ID member yang sama.
- SCR-13: kartu Klaim menunggu hanya untuk delegasi member, menuju SCR-42.
- SCR-15: Tambah peserta individu dari profil existing, catat sumber/waktu persetujuan dan usia/kebijakan; peserta tanpa akun diberi label “Akses belum terhubung”. Tidak menyediakan pemilihan tim manual.
- SCR-19/20/31/37/39: catatan tetap berdasarkan profil member; klaim tidak membuat presensi, tagihan, kredit atau penghargaan baru. Pemohon Menunggu tidak dapat membuka data pribadi ini.
- SCR-12: pengaturan akun menambahkan Google/email pemulihan melalui autentikasi ulang; email opsional dan verifikasinya tidak mengesahkan klaim. Akun Google-only dapat menambah username/password setelah autentikasi ulang. Metode terakhir tidak dapat dilepas tanpa pengganti terverifikasi.
- SCR-20/31: petugas kas/kegiatan sesuai izin mencatat bukti/referensi pembayaran yang diterima untuk profil tanpa akun, menandai sumber Dibantu petugas. Verifikasi mutasi tetap wajib; tidak ada pelunasan otomatis karena klaim.
- SCR-25: hanya pemilik akun Aktif terhubung yang layak dapat memilih, satu suara per ID member; Admin tidak memberi suara wakil.
- SCR-33: preferensi kanal membutuhkan persetujuan terpisah; bantuan daftar/claim tidak otomatis mencentang opt-in.
- Semua layar operasional: periksa akun, hubungan, keanggotaan dan delegasi terkini; keanggotaan aktif tidak otomatis berarti login sudah memiliki profil.

Review implementasi: register username tanpa email → kode → Menunggu → Setuju → histori sama; Google baru/batal; kode expired; klaim ditolak lalu ajukan ulang; dua pemohon satu profil; Admin setujui diri; pembatalan melawan persetujuan; izin dicabut; reset tanpa email; penautan ulang tanpa suara/poin ganda. Review keyboard/360/390/430 px dan desktop diperlukan pada aplikasi; gambar statis tidak membuktikan hasil pengujian tersebut.

Inventaris aktif v2.10: 42 layar (41 MVP dan satu toko kondisional). Dua papan PNG baru mewakili enam panel; prompt/dimensi/inspeksi pada [manifest akses member](./mockups/member-access-prompts-v2.10.json). Manifest raster lama tetap riwayat dan tidak diklaim memvisualisasikan alur baru.


### Referensi produksi dan batas visual v2.10

Papan member memakai empat panel dengan target acuan tiap panel 390×844; papan Admin memakai dua panel dengan target acuan tiap panel 1440×900. Ukuran raster aktual dicatat terpisah dalam manifest, tanpa resize atau klaim pixel-perfect. Wordmark dipakai dalam referensi; implementasi tetap memakai logo asli. Form register digambar dengan persetujuan belum dicentang dan CTA nonaktif. State sukses/ditolak/kode tidak valid/pemulihan dijelaskan dalam teks, tidak semuanya dirender.

![Alur member — login, register, klaim dan menunggu](./mockups/member-claim-v2.10.png)

![Administrasi member dan verifikasi klaim — data contoh](./mockups/member-admin-v2.10.png)

Hasil inspeksi final tercatat pada [Traceability bagian 13](./05-traceability.md#13-revisi-akses-member--v210).


Hasil inspeksi: papan member 1774×887 px memperlihatkan empat panel lengkap, register tanpa isi profil ulang, email opsional, checkbox belum dicentang/CTA nonaktif, klaim minimum dan Menunggu tanpa data privat. Papan Admin 1199×1312 px memperlihatkan dua panel lengkap, keanggotaan terpisah dari hubungan akun, masa berlaku/aksi kode, antrean dan catatan verifikasi dengan Setujui/Tolak. Keduanya bertanda Data contoh. Target viewport adalah acuan desain; rasio panel hasil generator tidak persis target dan keterbacaan/kontras responsif perlu diuji saat implementasi. Total referensi paket: 14 PNG baseline, satu papan profil/penghargaan dan dua papan akses member; 17 berkas PNG, dengan konteks versi masing-masing.


## 14. Landing page komunitas — v2.11

Sumber: [Details v2.11 bagian 17](./03-product-details.md#17-landing-page-komunitas--v211); FEAT-19/24, US-19/43, AC-45–47/183–192, FLOW-35. SCR-04 menggantikan layout Beranda lama; SCR-23/24/39/35 mendapat penyesuaian di bawah tanpa menambah ID layar.

### SCR-04 — Spesifikasi landing page aktif

**Konteks:** publik dan anggota melihat konten publik yang sama. Masuk tautan utama/nav Beranda; keluar SCR-05/12/23/24/26/27/29/39/41 sesuai aksi. Tidak memerlukan login untuk membaca profil komunitas, ringkasan yang dipublikasikan, album publik atau pesan peringkat belum aktif.

**Hierarki atas ke bawah:**

1. Header logo asli/nama klub, navigasi, tema, Masuk atau Profil/Klaim profil sesuai status. Skip link menuju konten utama.
2. Hero/profil komunitas: Asker FC, Kick & Kumpul, deskripsi komunitas versi terbit, foto aksi asli atau bidang berlabel “Foto aksi anggota • menunggu unggahan”, CTA Gabung Main bila sesi layak ada, selain itu Lihat event.
3. Tiga kartu **Total pemain / Event selesai / Event aktif**, helper cakupan dan waktu pembaruan berzona. Data visual sintetis: 128 / 24 / 3; 24 berarti event selesai, bukan laga. Label “Data contoh” wajib pada gambar.
4. Navigasi cepat yang terlihat tanpa membuka menu Lainnya: **Daftar pemain / Daftar event / Papan peringkat**. Nama ini berarti membuka daftar, bukan form registrasi.
5. **Event aktif**: maksimal tiga kartu usulan, nama/tanggal/zona/lokasi/status, Lihat event; tautan Lihat semua event. Pendaftaran dibuka/ditutup tampil terpisah dari Terbit/Berjalan.
6. **Top 3 pemain**: basis “Poin loyalitas tahunan • usulan”, tahun, cakupan Peringkat publik, status Sementara/Final/Belum aktif/Dalam peninjauan, waktu pembaruan; tiga baris bernomor, avatar/inisial, nama tampilan dan poin. Hanya contoh desain menampilkan Pemain A/B/C dengan 120/100/80 poin dan “Simulasi setelah aktivasi”; aplikasi belum aktif tidak menampilkan angka tersebut. Footer “Bukan saldo reward” dan Lihat papan peringkat.
7. **Galeri komunitas**: grid sampul album dengan judul/teks alternatif, Lihat galeri; tanpa foto, gunakan pesan kosong bukan foto sintetis yang menyerupai dokumentasi asli.
8. **Sponsorship**: nama/logo sponsor aktif dalam urutan terbit; aset belum ada menampilkan “Sponsor belum diumumkan”. CTA Jadi sponsor → Kontak & Sponsor; tidak memakai merek fiktif.
9. Footer nama komunitas, kontak publik jika tersedia dan tautan kembali ke atas. Mobile memakai nav tetap Beranda/Jadwal/Tim/Lainnya dengan ruang bawah; semua section tetap scroll vertikal.

**Responsive:** desktop lebar acuan 1440 px memakai hero dua kolom, statistik/navigasi tiga kolom, event/top 3 berdampingan, galeri grid. Mobile acuan 390 px memakai satu kolom; tiga statistik dapat sejajar hanya bila label/angka tetap muat, selain itu membungkus. Navigasi cepat bertumpuk, top 3 daftar vertikal, galeri dua kolom atau satu bila judul panjang. Target viewport 390×844 dan 1440×900, konten memanjang ke bawah; jangan mengecilkan seluruh halaman agar muat satu layar. Periksa 360/390/430 px saat implementasi. Header/nav sticky tidak menutup isi/fokus; tanpa scroll horizontal halaman atau carousel otomatis.

| Aksi | Kondisi/respons | Tujuan dan pemulihan |
|---|---|---|
| Daftar pemain / Total pemain | Buka tab Pemain publik; helper total anggota berbeda dari jumlah profil publik | SCR-24; Kembali memulihkan scroll |
| Daftar event / angka event | Semua event / filter Selesai atau Aktif sesuai pemicu | SCR-23; filter terlihat dan dapat direset |
| Papan peringkat / Lihat papan peringkat | Tahun/basis/cakupan sama dengan preview; state belum aktif tetap terbaca publik | SCR-39; bukan SCR-11 klasemen tim |
| Gabung Main / kartu event | Buka sesi sesuai konteks, tanpa daftar otomatis | SCR-05; login/klaim bila RSVP memerlukan |
| Nama top 3 | Hanya tautkan jika profil publik tersedia | SCR-12 bagian publik; statistik privat tidak terbuka |
| Sampul album / Lihat galeri | Periksa publikasi terbaru | SCR-27 / SCR-26; konten ditarik memberi Kembali |
| Jadi sponsor | Buka informasi kontak resmi, tanpa pesan otomatis | SCR-29; kontak belum tersedia memberi alasan |
| Klaim profil/status | Akun belum terhubung | SCR-41; tidak mengubah blok publik menjadi data pribadi |
| Kelola konten | Hanya delegasi komunitas | SCR-35; jangan tampil input manual angka/top 3 |

**State:** skeleton per blok; nol hanya hasil valid; kosong/Belum aktif/Belum dipublikasikan/error berbeda. Seri menggunakan peringkat sama dan pemberitahuan peserta seri tambahan jika melampaui tiga kartu. Kegagalan satu blok tidak memblokir navigasi lainnya. Retry hanya memuat bagian itu; fokus tetap pada pemicu dan hasil diumumkan. Sponsor tanpa URL bukan tombol disabled palsu; gambar gagal tetap menyajikan nama/alt. Konten ditarik disembunyikan pada muat berikutnya termasuk akses berkas.

**Aksesibilitas:** satu h1, h2 per section, daftar peringkat semantik dengan angka/poin tertulis; urutan keyboard mengikuti hierarki, target sentuh usulan ≥44 px, fokus kontras, alt gambar informatif dan logo dekoratif tidak dibaca ganda. Tautan eksternal diberi penjelasan. Tidak memakai podium berurutan 2–1–3 yang mengacaukan urutan baca. Tema terang mengikuti token yang sama dan diuji terpisah. Tidak ada modal baru pada landing page.

### Dampak layar tujuan dan administrasi

| Layar | Perubahan aktif |
|---|---|
| SCR-23 | Titik masuk baru tiga statistik/navigasi/event preview. Filter Aktif = Terbit/Berjalan; Selesai = Selesai; default Daftar event mencakup seluruh kegiatan publik dengan filter terlihat. Publik tidak melihat draft/event privat |
| SCR-24 | Daftar pemain membuka tab Pemain publik; hitungan hasil daftar mengikuti profil terbit, helper menjelaskan Total pemain di Beranda adalah agregat member aktif komunitas |
| SCR-39 | Masuk dari SCR-04, tahun dan basis dipertahankan. Mode publik hanya cohort berizin dan label Peringkat publik; tanpa kartu poin diri. Jika mode anggota berbeda, label cakupan berbeda secara eksplisit. Seri tampil lengkap; kembali ke landing page menjaga scroll |
| SCR-12 | Profil publik dari top 3 hanya identitas berizin; tidak membuka Spider/ledger/penalti privat |
| SCR-26/27/29 | Tambah asal SCR-04 untuk kembali; publikasi diperiksa ulang saat buka |
| SCR-35 | Profil klub/sponsor yang sudah ada menjadi satu sumber landing page. Pratinjau publik menunjukkan blok belum tersedia dengan benar; angka/top 3 read-only dari sistem. Simpan draft/Terbitkan, konflik/timeout/batal mengikuti FLOW-19/35 |

### Referensi visual dan produksi

Satu PNG menggantikan referensi aktif SCR-04 v3; gambar v3 tetap riwayat. Papan memuat desktop dan mobile memanjang, data sintetis, top 3 sebagai simulasi setelah aktivasi; state produksi belum aktif tetap ditentukan teks. Prompt, ukuran asli, inspeksi serta batas gambar dicatat setelah produksi. Tidak menambah foto dokumentasi anggota atau sponsor fiktif.

Inventaris v2.11 tetap 42 layar, termasuk satu toko kondisional. Gambar adalah referensi desain, bukan aplikasi/prototipe klik atau bukti uji aksesibilitas/responsif.

![Landing page Asker FC — desktop dan mobile, data contoh](./mockups/landing-page-v2.11.png)

**Hasil inspeksi:** PNG asli 1024×1536 memuat delapan kelompok konten yang diminta, tiga navigasi cepat terbaca, statistik berlabel benar dan top 3 berurutan 1/2/3 dengan inisial serta penanda simulasi setelah aktivasi. Galeri/sponsorship memakai state belum tersedia. [Prompt dan manifest produksi](./mockups/landing-page-prompts-v2.11.json) menyimpan instruksi aktual, hash dan batas pemeriksaan. Dibuat melalui built-in imagegen; tidak memakai CLI/API alternatif.

**Batas gambar:** papan gabungan tidak mewakili viewport pixel-perfect. Mobile memadatkan hero tanpa bidang foto terpisah/footer teks dan generator menambahkan titik pagination dekoratif galeri; titik tersebut bukan persyaratan carousel, implementasi mengikuti grid/empty state teks. Lokasi kartu event kedua tidak tergambar, tetapi wajib tampil sesuai spesifikasi. Wordmark hanya untuk referensi; implementasi memakai logo asli. State gagal/seri/belum aktif dan tema terang tetap dijelaskan teks. Referensi aktif SCR-04 v3 diganti satu papan ini, sedangkan berkas lama dipertahankan sebagai histori.

## 15. Sistem tema lengkap dan referensi Light Mode — v2.12

Sumber: [Details v2.12 bagian 18](./03-product-details.md#18-flow-20--perincian-tema-v212), [PRD v2.12 bagian 19](./02-prd.md#19-penyempurnaan-tema--v212); FEAT-25 / US-25 / FLOW-20 / AC-71–73 dan AC-193–200. Semua SCR-01–42 aktif memakai kontrak bersama; SCR-36 kondisional. Tidak menambah layar.

### Kontrol dan interaksi bersama

Header publik/anggota/admin/auth memuat tombol **Tema: [pilihan]**. Tombol membuka popover berlabel Tema dengan radio **Terang / Gelap / Sesuai perangkat**; pada ruang sempit gunakan drawer atau select berlabel. SCR-04 memperlihatkan contoh radio terbuka; profil diri SCR-12 memakai sumber yang sama. Kontrol tidak disembunyikan sampai login.

Urutan keyboard: pemicu → pilihan aktif (panah memindahkan opsi radio) → kontrol berikutnya; Escape menutup popover dan mengembalikan fokus. Pembaca layar mendapat nama grup dan status checked. Pilihan menerapkan tema segera, tanpa tombol Simpan. Batal/tutup pemilih tidak membatalkan pilihan yang sudah diterapkan. Perubahan OS/antartab tidak merebut fokus. Memilih tema tidak membuka layar lain atau submit form.

Header/sidebar hitam memiliki teks/ikon/fokus tersendiri, termasuk saat konten terang. Tooltip, toast, dropdown, date picker, drawer dan dialog portal memakai tema root yang sama. Kontrol native mengikuti tema aktif. Modal menahan fokus dan mengembalikannya ke pemicu; ganti tema tidak menutupnya. Komponen disabled tetap menjelaskan alasan, bukan hanya memudar.

### Token semantik pelengkap

Palet dasar bagian 1 tetap. Tabel berikut melengkapi state yang belum rinci; token ini acuan implementasi, bukan klaim nilai pixel raster.

| Token/peran | Terang | Gelap | Aturan |
|---|---|---|---|
| Secondary button | putih / teks #18181B / border #71717A | #18181B / #FAFAFA / #8B8B94 | Hover memakai surface-hover |
| Surface-hover / zebra | #F4F4F5 / teks #18181B | #27272A / teks #FAFAFA | Zebra dekoratif; tidak menyatakan selected |
| Surface-pressed | #E4E4E7 / #18181B | #3F3F46 / #FAFAFA | Klik bukan sukses transaksi |
| Selected | #FEF3C7 / #765600 | #332A14 / #E4B83F | Tambahkan centang/underline/label terpilih |
| CTA hover / pressed | #D6A72E / #C89A20; teks #09090B | sama | Disabled kembali token disabled bagian 1 |
| Success | #166534 / #F0FDF4 | #86EFAC / #052E16 | Teks + ikon sukses |
| Warning | #854D0E / #FFFBEB | #FDE68A / #422006 | Teks + ikon perhatian |
| Info | #1E40AF / #EFF6FF | #BFDBFE / #172554 | Informasi, bukan brand biru baru |
| Error | #B91C1C / #FEF2F2 | #FCA5A5 / #450A0A | Label field/pesan dan ikon |
| Divider dekoratif | #D4D4D8 | #3F3F46 | Field memakai input-border bagian 1 |
| Tooltip | #18181B / teks #FAFAFA | #FAFAFA / teks #18181B | Muncul juga saat fokus, bukan hover saja |
| Toast | Surface + border status + teks status | Surface + border status + teks status | Pesan dibaca; sukses hanya bila terkonfirmasi |
| Overlay modal | #09090B pada 55% opacity | #09090B pada 70% opacity | Isi dialog opaque; hasil komposit diuji aktual |
| Skeleton | #E4E4E7 pada #F5F5F5 | #27272A pada #09090B | Memuat; hentikan shimmer untuk reduced motion |
| Spider line/markers | #765600 | #E4B83F | Marker dan legenda angka, bukan warna saja |
| Spider grid/label | #71717A / #18181B | #8B8B94 / #FAFAFA | Skala tetap 0/25/50/75/100 |
| Spider fill | #E4B83F pada 16% opacity | #E4B83F pada 18% opacity | Fill dekoratif; garis/angka membawa makna |
| Focus konten | #765600 | #E4B83F | Outline 2 px, offset 2 px sebagai acuan |
| Focus CTA | ring luar #18181B, gap putih | ring luar #FAFAFA, gap #18181B | Ring dua lapis terlihat pada tombol dan permukaan |
| Focus header hitam | #E4B83F | #E4B83F | Tidak mewarisi focus konten terang |

Kontras teks normal ditargetkan ≥4,5:1, teks besar ≥3:1; kontrol/fokus/grafik bermakna ≥3:1 terhadap warna bersebelahan. Disabled dan dekorasi tidak diperlakukan sebagai kontrol aktif, tetapi helper alasan tetap terbaca. Dasar [W3C non-text contrast](https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html), diperiksa 17 November 2026. Hasil hitung pasangan solid tercatat pada manifest tema; overlay, foto, gradien dan focus komposit memerlukan audit aplikasi. Tidak menyatakan kepatuhan WCAG menyeluruh.

### Dampak seluruh kelompok layar

| Layar | Penerapan dan state penting |
|---|---|
| SCR-01–03, SCR-41–42 | Kontrol sebelum login; input/error/pesan klaim tidak kehilangan isi atau akses |
| SCR-04–11, SCR-23 | Hero, agenda, RSVP, roster, hasil dan klasemen; status tidak bergantung warna |
| SCR-12, SCR-24–25, SCR-32/34 | Direktori/profil/Spider/voting; privasi, angka, event/profil dan state suara tetap |
| SCR-13–19, SCR-21–22 | Sidebar/drawer, tabel admin, pembagian, jadwal, presensi, audit; perubahan tema tidak mengulang operasi |
| SCR-20, SCR-28/31 | Nominal, bukti asli, status verifikasi, error alasan, konfirmasi dan unknown-save |
| SCR-26–27/30 | Foto asli tidak diinversi; viewer/overlay ikut tema; izin media tetap |
| SCR-29/35 | Logo sponsor asli, kontak, draft/terbit dan link kosong tetap jelas |
| SCR-33 | Preferensi pengingat terpisah dari tema; opt-in tidak otomatis berubah |
| SCR-36 | Tema berlaku hanya saat modul toko diaktifkan |
| SCR-37–40 | Ledger/reward/peringkat tahunan, periode, badge, modal klaim/finalisasi ikut tema |

Target mobile 360/390/430 px; acuan gambar 390×844, desktop 1440×900. Konten panjang scroll vertikal, label tema dapat membungkus, grafik/legenda jangan diperkecil sampai tidak terbaca; tabel memiliki area scroll berlabel. Nav tetap menyisakan ruang isi/fokus. Tidak memaksakan seluruh full-page ke tinggi viewport.

### Referensi gambar dan inspeksi

Empat PNG Light Mode tambahan dibuat memakai built-in imagegen. [Manifest tema v2.12](./mockups/theme-prompts-v2.12.json) memuat prompt aktual, sumber edit, ukuran raster, SHA-256, hasil inspeksi dan pasangan kontras. Manifest ini melengkapi manifest v7 serta manifest revisi profil/member/landing; tidak menggantikan referensi gelap.

| Layar | Light Mode | Pembanding Dark Mode | State dan batas hasil inspeksi |
|---|---|---|---|
| SCR-04 | [Beranda terang](./mockups/scr-04-390x844-v2.12-light.png) | [Landing v2.11](./mockups/landing-page-v2.11.png) | Ketiga opsi tema, statistik 128/24/3, navigasi cepat, dua lokasi event, simulasi top 3, galeri/sponsor kosong terlihat. Hero masih dua kolom dan teks padat; implementasi 390 px wajib stack/membungkus. Header gambar tidak menampilkan Masuk; header aktual tetap wajib mengikuti bagian 14 |
| SCR-05 | [Detail kegiatan terang](./mockups/scr-05-390x844-v2.12-light.png) | [Detail gelap](./mockups/scr-05-390x844-v3-black-gold.png) | 24/32, gratis sesi, iuran terpisah, opt-in kosong, helper login dan fokus CTA terlihat. Badge pendaftaran/nav masih gradien; implementasi memakai token solid/kontras yang diuji |
| SCR-24 | [Spider terang](./mockups/scr-24-390x844-v2.12-light.png) | [Spider gelap](./mockups/scr-24-390x844-v6-spider-only.png) | Sembilan sumbu/angka, overall 94,84, Event/Profil, privasi dan 50+16=66 dipertahankan; tanpa pemilih Bar. Grid raster lebih halus dari token; implementasi memakai grid yang ditetapkan |
| SCR-31 | [Kas terang dan state modal](./mockups/scr-31-1440x900-v2.12-light.png) | [Kas gelap](./mockups/scr-31-1440x900-v3-black-gold.png) | Saldo/transaksi konsisten, error alasan dan fokus Tolak terlihat. Strip bawah memuat dialog konfirmasi alternatif Terang/Gelap dan fokus Batal. Bukan tampilan dua modal bersamaan; thumbnail bukti sintetis dirender ulang, bukti asli aplikasi tidak boleh diubah |

Crest generatif pada referensi bukan aset logo produksi; implementasi memakai [logo asli](./assets/logo-asker-fc.png). Gambar adalah ilustrasi, bukan screenshot aplikasi atau bukti responsif/aksesibilitas. Keterbatasan komposisi di atas ditangani oleh spesifikasi teks yang mengikat. Perbandingan visual dilakukan terhadap empat sumber Dark Mode; inspeksi tidak mengklaim kesamaan pixel atau hasil pengujian keyboard.

![Beranda Light Mode](./mockups/scr-04-390x844-v2.12-light.png)

![Detail kegiatan Light Mode](./mockups/scr-05-390x844-v2.12-light.png)

![Spider Light Mode](./mockups/scr-24-390x844-v2.12-light.png)

![Kas Admin Light Mode dan dialog alternatif](./mockups/scr-31-1440x900-v2.12-light.png)

## 16. Keterlacakan backlog dan walkthrough antarlayar

Acuan aturan: [PRD](./prd.md); cabang proses: [SRS §2](./srs.md#2-proses); komponen: [Design System](./design-system.md). Gunakan uraian SCR pada §4 dan perluasannya pada §9–15 bersama indeks ini. Nomor tanpa awalan pada kolom Tujuan adalah ID SCR, bukan nomor langkah. Tautan PB membuka kriteria sumber; kolom terakhir menunjukkan cabang yang perlu ditemukan pada tujuan tersebut. Hasil simpan belum diketahui selalu mengikuti pola **Cek status** pada §2.

| Backlog / AC sumber | Tujuan | Perilaku yang diperiksa |
|---|---|---|
| [PB-01](./product-backlog.md#ac-pb-01) | 01–03,41 | Pendaftaran tanpa profil; Google batal; akses member belum sah |
| [PB-02](./product-backlog.md#ac-pb-02) | 13,21,22,42 | Delegasi scoped, cabut hak, superadmin terakhir, larangan putus klaim sendiri |
| [PB-03](./product-backlog.md#ac-pb-03) | 21,41 | Profil tanpa akun, persetujuan usia, tinjau kandidat duplikat |
| [PB-04](./product-backlog.md#ac-pb-04) | 03,12,21 | Verifikasi kanal, metode masuk, konflik identitas tanpa merge |
| [PB-05](./product-backlog.md#ac-pb-05) | 21,41 | Kode terbit/dicabut; ajukan, cek, batal |
| [PB-06](./product-backlog.md#ac-pb-06) | 41,42,12 | Setujui/tolak; tautan konflik; histori sama |
| [PB-07](./product-backlog.md#ac-pb-07) | 21,22,41,42 | Koreksi salah taut, cabut akses, klaim ulang |
| [PB-08](./product-backlog.md#ac-pb-08) | 13,14 | Draft baru/salin tanpa transaksi lama; penugasan |
| [PB-09](./product-backlog.md#ac-pb-09) | 14,05,23 | Terbit, ubah atau batal; dampak ke pembaca |
| [PB-10](./product-backlog.md#ac-pb-10) | 04,05,23 | Sesi terbit, lokasi, zona, detail |
| [PB-11](./product-backlog.md#ac-pb-11) | 15,06 | Daftar berbantuan, persetujuan, kuota, duplikat |
| [PB-12](./product-backlog.md#ac-pb-12) | 05,06,41 | RSVP mandiri, lanjut setelah klaim, slot diperebutkan |
| [PB-13](./product-backlog.md#ac-pb-13) | 06,07,15 | Batal sebelum kunci; setelah kunci hubungi pengelola |
| [PB-14](./product-backlog.md#ac-pb-14) | 16,32 | Skill kurang, kapasitas dan keseimbangan |
| [PB-15](./product-backlog.md#ac-pb-15) | 07,16,17 | Pratinjau, acak ulang, kunci dan konflik roster |
| [PB-16](./product-backlog.md#ac-pb-16) | 08,17,33 | Konflik, zona, versi terbit dan revisi |
| [PB-17](./product-backlog.md#ac-pb-17) | 05,08,23 | Bagikan tautan resmi sesuai cakupan baca |
| [PB-18](./product-backlog.md#ac-pb-18) | 08,17,33 | Preferensi, revisi jadwal, status kirim; deduplikasi internal |
| [PB-19](./product-backlog.md#ac-pb-19) | 20,28,31 | Unggah, verifikasi, tolak dengan alasan, audit |
| [PB-20](./product-backlog.md#ac-pb-20) | 05,06,20,31 | Gratis tanpa tagihan; biaya, tenggat, pembatalan dan refund manual |
| [PB-21](./product-backlog.md#ac-pb-21) | 20,28,31 | Iuran manual, buku kas sesuai izin, akses pribadi |
| [PB-22](./product-backlog.md#ac-pb-22) | 10,19 | Hadir/tidak hadir dan bermain terpisah; finalisasi |
| [PB-23](./product-backlog.md#ac-pb-23) | 12,18,19 | Penalti per kategori, keberatan dan koreksi |
| [PB-24](./product-backlog.md#ac-pb-24) | 10,13,17 | Pencatat ditugaskan, waktu aktual, skor diajukan |
| [PB-25](./product-backlog.md#ac-pb-25) | 09,11,18,22 | Finalisasi terpisah, koreksi berversi, hasil resmi |
| [PB-26](./product-backlog.md#ac-pb-26) | 11 | Klasemen liga dari hasil final, diperbarui setelah koreksi |
| [PB-27](./product-backlog.md#ac-pb-27) | 11,12,24 | Top skor/gol sah, filter dan kelengkapan sesuai izin |
| [PB-28](./product-backlog.md#ac-pb-28) | 09,12,18,19 | Sembilan kategori dan achievement dari sumber terverifikasi |
| [PB-29](./product-backlog.md#ac-pb-29) | 09,12,18,22 | Poin final terpisah dari skor final; hitung ulang dan histori |
| [PB-30](./product-backlog.md#ac-pb-30) | 25,34 | Kelayakan, periode, satu suara, tanpa proxy petugas |
| [PB-31](./product-backlog.md#ac-pb-31) | 26,27,30 | Izin media, publikasi dan tarik akses |
| [PB-32](./product-backlog.md#ac-pb-32) | 04,29,35 | Pratinjau, publikasi dan audit profil/kontak/sponsor |
| [PB-33](./product-backlog.md#ac-pb-33) | 04,23,24 | Agregat dan direktori sesuai izin |
| [PB-34](./product-backlog.md#ac-pb-34) | 04,26,39 | Galeri dan top 3 dari sumber resmi, kosong/gagal per blok |
| [PB-35](./product-backlog.md#ac-pb-35) | Semua aktif | Tema tanpa login, default Gelap, preferensi browser |
| [PB-36](./product-backlog.md#ac-pb-36) | Semua aktif | Ganti tema tanpa kehilangan pekerjaan atau mengulang aksi |
| [PB-37](./product-backlog.md#ac-pb-37) | Semua aktif | Tema, fokus dan viewport; verifikasi UI saat tersedia |
| [PB-38](./product-backlog.md#ac-pb-38) | 22,38,37 | Kredit/koreksi dari partisipasi; saldo tanpa menunggu klaim profil |
| [PB-39](./product-backlog.md#ac-pb-39) | 38,37 | Katalog, ketersediaan, otorisasi |
| [PB-40](./product-backlog.md#ac-pb-40) | 37,38 | Reservasi, konflik stok, cek status, batal dan histori |
| [PB-41](./product-backlog.md#ac-pb-41) | 39,40 | Basis, zona, periode, seri, sementara, kosong/gagal |
| [PB-42](./product-backlog.md#ac-pb-42) | 40,39,04,12 | Finalisasi, revisi, tayang berizin dan tautan profil |
| [PB-43](./product-backlog.md#ac-pb-43) | 06,15,17,19,31,10,18 | Titik input/pencatatan; kalkulasi KPI tidak memerlukan dashboard baru |
| [PB-44](./product-backlog.md#ac-pb-44) | Semua aktif; 22 untuk audit | Privasi, cabut izin, cek status, versi dan zona |
| [PB-45](./product-backlog.md#ac-pb-45) | 05,06,09,18 sebagai skenario | Non-UI: target beban dan rekonsiliasi hasil uji |
| [PB-46](./product-backlog.md#ac-pb-46) | 29 untuk kontak | Non-UI: backup, retensi, penanggung jawab dan latihan pemulihan |
| [PB-47](./product-backlog.md#ac-pb-47) | 38,37 | Aktivasi hanya bila lengkap; jeda menahan klaim baru |
| [PB-48](./product-backlog.md#ac-pb-48) | 38,37,22 | Tahan, lanjut, tolak, penuhi, koreksi; tidak melunasi tagihan |
| [PB-49](./product-backlog.md#ac-pb-49) | 12,21,22 | Edit mandiri terbatas, data resmi scoped dan audit |
| [PB-50](./product-backlog.md#ac-pb-50) | 37 | Total, tersedia, reservasi, kredit/debit/pembalikan privat |
| [PB-51](./product-backlog.md#ac-pb-51) | 12,24 | Radar dan angka sinkron, overall terpisah, data hilang bukan nol |
| [PB-52](./product-backlog.md#ac-pb-52) | 25,34,24,12 | Hasil terbit, seri/tanpa suara, profil berizin tanpa pilihan individu |

### Perjalanan dan pemeriksaan dokumen

| Kondisi awal dan aksi | Hasil yang harus terlihat | Rujukan layar |
|---|---|---|
| Member aktif terhubung membuka sesi terbit dari daftar publik dan mengonfirmasi | Satu pendaftaran, status individu, kuota mutakhir. Jika slot habis saat konfirmasi, tampilkan penuh, bukan sukses. | SCR-23 → SCR-05 → SCR-06 |
| Petugas mendaftarkan profil tanpa akun; pemilik login lalu klaim; petugas lain yang berhak menyetujui | Sebelum disetujui pemohon hanya melihat pengajuannya. Sesudahnya ia dapat melihat pendaftaran dan tagihan yang sama jika ada, tanpa RSVP otomatis. | SCR-15 → SCR-01/02 → SCR-41; keputusan SCR-42; baca SCR-06/20 |
| Kedua jalur meminta slot terakhir atau respons simpan terputus | Hanya satu pendaftaran mengisi slot terakhir. Jangan menyatakan gagal saat hasil belum diketahui; Cek status mengembalikan hasil asli sebelum menawarkan kirim ulang. | SCR-05/06/15 dan §2 |
| Roster terkunci atau izin dicabut setelah panel dibuka | Member diarahkan ke pengelola untuk pengunduran. Petugas dengan izin dicabut tidak dapat meneruskan aksi atau membaca kembali data privat. | SCR-06/07/15/42 dan §2 |
| Hasil resmi dikoreksi | Detail menunjukkan versi resmi terbaru; klasemen liga mengikuti hasil sah. Jika penilaian terdampak belum final kembali, jangan tampilkan versi lama sebagai hasil baru. | SCR-18 → SCR-09/11/12; audit SCR-22 |
| Bukti bayar ditolak atau tema diganti saat unggah | Pemilik melihat alasan yang diizinkan. Ganti tema tidak mengganti fokus, membuang berkas, atau mengirim ulang; keyboard tetap dapat mencapai aksi dan membaca status. | SCR-20/28/31 dan §15 |
| Dua klaim berebut stok terakhir, atau klaim ditahan setelah koreksi | Yang gagal melihat sebab tanpa reservasi sebagian; Ditahan tidak dapat dipenuhi. Jika respons pemenuhan tak diketahui, petugas memeriksa status sebelum bertindak lagi. | SCR-37/38 |
| Album ditarik, galeri gagal, atau top 3 belum terbit | Detail media yang ditarik tidak tersedia; galeri dan top 3 memberi status masing-masing; penemuan sesi tetap berfungsi. | SCR-30 → SCR-26/27/04 → SCR-23 |

### Keputusan yang perlu konfirmasi

| Jenis | Keputusan | Bagian yang menunggu |
|---|---|---|
| Produk | Pemilik antrean, prosedur verifikasi/pemulihan, masa berlaku kode, batas percobaan, dan kanal reset | SCR-03/21/41/42: durasi, batas, kanal dan instruksi; pembagian layar sudah ditetapkan. |
| Produk | Sumber/skala skill dan toleransi; penyedia, waktu dan persetujuan pengingat; zona default | SCR-14/16/32/33: nilai dan waktu spesifik. Publikasi sesi dan berbagi tautan tidak menunggu pengingat. |
| Produk | Parameter penilaian atau pengecualian penalti yang belum disahkan; versi awal loyalitas dan kebijakan penukaran | SCR-12/18/19/37/38: jangan mengisi parameter yang belum ada. Pertahankan aturan penalti eksplisit pada PRD AC-115–AC-121; contoh visual loyalitas bukan konfigurasi aktif. |
| Produk | Basis, zona, kelayakan, seri dan izin tayang penghargaan | SCR-04/12/39/40: isi peringkat dan blok publik; tanpa keputusan, jangan menerbitkan pemenang rekaan. |
| UI — usulan | Setelah menutup detail tagihan yang dibuka dari daftar, kembali ke daftar asal dan pulihkan fokus ke pemicu bila masih tersedia. | Tujuan SCR-28 → SCR-20 sudah ditetapkan; SCR-31 tetap jalur petugas. Yang diusulkan hanya pemulihan konteks daftar, bukan perubahan tujuan atau kewenangan. |

### Bukti review pelaksanaan

| Langkah rencana | Bukti yang tersedia | Batas hasil |
|---|---|---|
| 1. Rekonsiliasi cakupan | Indeks PB-01–52 di atas memberi tujuan layar/state dan tautan ke kriteria sumber. | Lengkap pada tingkat item. Baris PB bukan bukti semua cabang AC telah diverifikasi. |
| 2. Telusuri perjalanan | Tabel walkthrough dan uraian SCR-05/06/15/41/42 membedakan RSVP mandiri, bantuan petugas, dan klaim setelah terdaftar. | Cakupan pemeriksaan adalah perilaku tertulis. |
| 3. Revisi yang terdampak | Cabang slot terakhir dan pendaftaran yang sudah ada dijelaskan di SCR-05/15; hasil setelah klaim di SCR-41; konflik stok di SCR-37. | Bagian yang sudah memadai dipertahankan; tidak menambah layar. |
| 4. Periksa lintas layar | Pemeriksaan terfokus di bawah dan register keputusan di atas. | Walkthrough lainnya tetap skenario acuan; tidak ada klaim pengujian aplikasi, kontras hasil render, atau KPI pilot. |

| Cabang yang diperiksa | Bukti spesifikasi dan hasil review |
|---|---|
| [PB-11/12](./product-backlog.md#ac-pb-12): slot terakhir atau peserta sudah ada | SCR-05/15 menjelaskan penolakan karena penuh atau pemulihan peserta lama; SCR-06 membaca satu pendaftaran. §2 membedakan kegagalan pasti dari hasil belum diketahui. |
| [PB-06](./product-backlog.md#ac-pb-06): persetujuan setelah pendaftaran berbantuan | SCR-41 membuka jalur baca SCR-06/20 hanya setelah klaim sah; SCR-42 menjelaskan keputusan dan konflik tanpa membuka antrean pada pemohon. |
| [PB-40](./product-backlog.md#ac-pb-40), AC-141–AC-145 | SCR-37 memisahkan sukses dengan nomor klaim, konflik saldo/stok tanpa reservasi sebagian, Cek status, dan pembatalan klaim yang belum dipenuhi. SCR-38 menjelaskan pelepasan reservasi oleh petugas dan larangan memenuhi klaim Ditahan. |
