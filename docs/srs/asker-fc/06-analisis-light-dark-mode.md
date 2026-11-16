# Analisis Penerapan Light Mode dan Dark Mode — Asker FC

- Versi: 1.0 · Tanggal: 17 November 2026
- Status: analisis selesai; rekomendasi belum menjadi revisi baseline atau implementasi aplikasi.
- Otorisasi scope: permintaan pengguna “Gunakan $srs-documentation. analisa untuk menerapkan Light Mode dan Dark Mode”.
- Upstream: [Implementation Plan v2.19](./00-implementation-plan.md), [Product Planning v2.11](./01-product-planning.md), [PRD v2.11](./02-prd.md), [Product Details v2.11](./03-product-details.md), [Mockup SRS v2.11](./04-mockup-srs.md), [Traceability v2.11](./05-traceability.md).
- Batas bukti: workspace yang ditinjau berisi dokumentasi, aset dan contoh statistik; belum ditemukan source aplikasi utama atau manifest dependensinya. Kesiapan runtime, kompatibilitas library dan biaya migrasi kode belum dapat dinilai.

## 1. Kesimpulan

Penerapan layak dan sudah termasuk kebutuhan FEAT-25, bukan fitur bisnis baru. PRD memiliki US-25 dan AC-71–AC-73; Details memiliki FLOW-20; Mockup SRS memiliki palet kedua tema. Pekerjaan berikutnya adalah merinci perilaku dan membangun sistem tema bersama agar seluruh layar konsisten.

Pertahankan default **Gelap**, sesuai identitas hitam–gold yang telah ditetapkan. Light Mode memakai permukaan netral terang, header/sidebar hitam dan aksen gold. Pilihan **Sesuai perangkat** tersedia tetapi bukan default baru. Kebutuhan backend tambahan tidak diperlukan untuk preferensi lokal pada MVP.

## 2. Fakta baseline dan kesenjangan

| Area | Fakta dari dokumen | Kesenjangan atau dampak |
|---|---|---|
| Kebutuhan | FEAT-25 / US-25 / AC-71–73 menetapkan kedua tema dan persistensi perangkat | Perlu skenario terukur untuk inisialisasi, pergantian preferensi OS dan kegagalan penyimpanan |
| Perilaku | FLOW-20 memuat pilihan tersimpan, kontrol berlabel, preservasi form dan fallback sesi | Belum rinci prioritas nilai tidak valid, perubahan antartab dan perilaku saat login/logout |
| Identitas | Default gelap; Light Mode tetap header hitam dan gold | Jangan menerapkan inversi warna otomatis atau mengganti logo |
| Palet | Background, surface, text, secondary, brand/link, CTA, border, focus, error, disabled sudah ada | Hover, pressed, selected, success/warning/info, overlay, skeleton, tooltip dan chart perlu pemetaan lengkap |
| Aksesibilitas | NFR-03/04 berlaku pada kedua tema; ada perhitungan kontras token historis | Perhitungan token bukan bukti kontras semua komponen, foto, gradien atau state aktual |
| Referensi visual | Baseline 12 gambar pada bagian 5 Mockup SRS seluruhnya gelap; revisi landing juga menyebut Light Mode sebagai spesifikasi teks | Belum ada bukti inspeksi visual Light Mode yang setara dalam dokumen yang ditinjau |
| Cakupan layar | Inventaris berkembang sampai SCR-42; SCR-36 kondisional | Tema harus menjangkau tambahan loyalitas, penghargaan dan klaim member; jangan berhenti pada layar baseline |
| Stack | React + TypeScript, ASP.NET Core Web API, PostgreSQL, Docker ditetapkan | UI component library belum dipilih; jangan mengasumsikan Tailwind, Next.js atau library tema tertentu |

## 3. Perilaku yang direkomendasikan

Pisahkan **preferensi** (`light`, `dark`, `system`) dari **tema aktif** (`light`, `dark`). Pemilihan Sesuai perangkat harus tetap tersimpan sebagai `system`, bukan hasil warna saat ini.

| Kondisi | Tema aktif | Penyimpanan dan respons |
|---|---|---|
| Belum ada pilihan atau nilai tersimpan tidak dikenal | Gelap | Gunakan default baseline; jangan mengikuti OS secara otomatis |
| Pilihan Terang tersimpan | Terang | Abaikan perubahan preferensi OS |
| Pilihan Gelap tersimpan | Gelap | Abaikan perubahan preferensi OS |
| Pilihan Sesuai perangkat | Ikuti preferensi warna OS/browser | Jika deteksi tidak tersedia, gunakan Gelap |
| OS berubah ketika Sesuai perangkat aktif | Berubah mengikuti OS tanpa reload | Pertahankan form, posisi scroll, fokus, filter dan dialog terbuka |
| Pengguna memilih opsi baru | Terapkan segera ke seluruh aplikasi | Simpan pada browser/origin yang sama; tidak menunggu API |
| Penyimpanan ditolak atau gagal | Pilihan tetap berlaku selama sesi aplikasi aktif | Beri pesan nonblokir: “Tema diterapkan, tetapi tidak dapat disimpan di browser ini.” Persistensi setelah reload tidak dijanjikan |
| Tab lain mengubah preferensi tersimpan | Ikuti preferensi terbaru melalui sinkronisasi antartab | Jangan membuat loop penulisan; jika nilai dihapus kembali Gelap |
| Login, logout atau berpindah peran | Pertahankan pilihan browser | Tidak mengikat preferensi ke profil member atau akun lain |

Sinkronisasi lintas perangkat tidak termasuk baseline. Penyimpanan browser berarti preferensi dipakai bersama oleh pengguna browser/origin yang sama, bukan jaminan preferensi pribadi per akun. Penyimpanan privat yang dihapus browser mengembalikan default pada kunjungan berikutnya.

Kontrol berada pada header publik dan area pengaturan/profil yang sudah ada, tersedia tanpa login termasuk layar masuk/klaim. Gunakan label **Tema** dengan opsi **Terang**, **Gelap**, **Sesuai perangkat**. Radio group atau select lebih jelas daripada toggle dua posisi. Status pilihan dapat dibaca pembaca layar; bila popover dipakai, Escape menutup dan fokus kembali ke pemicu. Semua kontrol mengubah satu sumber preferensi yang sama.

## 4. Desain visual dan cakupan komponen

Gunakan token baseline berikut sebagai titik awal, bukan palet baru:

| Peran | Terang | Gelap |
|---|---|---|
| Latar halaman | `#F5F5F5` | `#09090B` |
| Kartu/dialog/input | `#FFFFFF` | `#18181B` |
| Teks utama | `#18181B` | `#FAFAFA` |
| Teks sekunder | `#52525B` | `#C4C4CC` |
| Tautan | `#765600` | `#E4B83F` |
| CTA / teks CTA | `#E4B83F` / `#09090B` | `#E4B83F` / `#09090B` |
| Header/sidebar / teks | `#09090B` / `#FAFAFA` | `#09090B` / `#FAFAFA` |

Gold terang tidak dipakai untuk teks kecil di atas putih; gunakan token tautan gelap. Token harus berbasis peran, bukan pencarian/penggantian semua warna hitam. Header hitam pada Light Mode memerlukan token teks, ikon dan fokus kontrasnya sendiri: jangan mewarisi teks gelap dari konten halaman.

Lengkapi peta token untuk tombol sekunder, state interaksi, badge status, tabel zebra, garis pemisah, tooltip, toast, overlay modal, skeleton dan grafik Spider. Setiap status memiliki teks/ikon; identitas tim dan arti sukses/gagal tidak berubah ketika tema berganti. Grafik tetap memiliki angka/label dan pembeda selain warna. Logo, foto anggota, sponsor dan bukti transfer mempertahankan warna aslinya; jangan menggunakan filter invert global.

Fokus CTA perlu diperiksa khusus. Baseline menyebut outline putih di atas CTA gold; pada permukaan putih, ring putih bisa tidak terlihat. Usulan: gunakan ring dua lapis atau ring kontekstual yang tetap terlihat terhadap tombol dan permukaan sekelilingnya. Target pemeriksaan: teks normal ≥4,5:1, teks besar ≥3:1, batas kontrol dan indikator fokus yang relevan ≥3:1 terhadap warna yang bersebelahan. Ini target verifikasi, bukan klaim hasil audit baru.

Komponen portal seperti dialog/dropdown harus menerima tema yang sama. Kontrol native browser perlu `color-scheme` sesuai tema aktif. Embed peta/video pihak ketiga mengikuti dukungan providernya; jangan menjanjikan seluruh konten embed bisa diubah warnanya. Frame, label dan fallback milik aplikasi tetap mengikuti tema.

## 5. Pendekatan teknis sesuai stack

Rekomendasi implementasi, belum keputusan library:

1. Definisikan tipe preferensi dan resolver murni di TypeScript; validasi nilai tersimpan dengan whitelist.
2. Gunakan CSS custom properties semantik dan atribut tema pada elemen root. Sediakan default gelap langsung pada CSS dasar.
3. Baca preferensi dan tentukan tema sebelum render awal untuk menghindari kilatan tema yang salah. Bila script bootstrap digunakan, sesuaikan CSP dengan nonce/hash. Strategi hydration hanya diperlukan jika kelak arsitektur memilih SSR; SSR belum ditetapkan.
4. Gunakan satu pengelola tema React untuk kontrol UI, listener `prefers-color-scheme`, perubahan storage antartab dan pembersihan listener. Hindari remount pohon aplikasi saat tema berubah agar state form/unggahan tidak hilang.
5. Simpan preferensi lokal, misalnya dengan key berversi `asker-fc.theme.v1`; bungkus operasi baca/tulis dalam penanganan kegagalan. Jangan menyimpan informasi akun dalam key tersebut.
6. Hubungkan token ke seluruh komponen, termasuk portal dan grafik yang mungkin membutuhkan pembaruan opsi warna atau redraw. Pergantian tema tidak memicu request bisnis, pengiriman form atau pengulangan RSVP/pembayaran.
7. Hormati `prefers-reduced-motion`; hindari animasi perubahan warna yang mengganggu. Tanpa JavaScript, CSS dasar tetap menyediakan tampilan gelap yang terbaca.

Tidak perlu migrasi PostgreSQL atau endpoint ASP.NET untuk scope ini. Preferensi per akun/lintas perangkat memerlukan rancangan prioritas dan API tersendiri bila kelak diminta. Estimasi hari kerja belum dapat dipertanggungjawabkan tanpa kode aplikasi, inventaris komponen dan pilihan UI library.

## 6. Dampak dokumentasi dan urutan penerapan

| Dokumen | Pembaruan yang direkomendasikan saat penerapan disepakati |
|---|---|
| Implementation Plan | Catat cakupan penyempurnaan FEAT-25, tahapan teknis, target verifikasi dan subset mockup Light Mode |
| Product Planning | Pertahankan prioritas FEAT-25; alasan keterbacaan dan konsistensi, tanpa mengarang KPI adopsi |
| PRD | Perinci AC-71–73 atau tambah AC baru dengan ID berikutnya yang tersedia; masukkan initial load, OS change, preservasi state dan persistensi gagal |
| Product Details | Perluas FLOW-20 dengan tabel resolusi tema, antartab, login/logout, fallback dan akses kontrol publik |
| Mockup SRS | Lengkapi token/state, kontrol bersama, cakupan SCR-01–42 yang aktif dan referensi Light Mode representatif |
| Traceability | Hubungkan tambahan kriteria dengan FLOW-20, komponen bersama, layar dan bukti uji kedua tema |

Urutan yang disarankan: perincian kontrak perilaku → token dan pengelola tema → komponen bersama → layar anggota/publik → layar admin dan grafik → verifikasi. Seluruh layar aktif tetap termasuk cakupan; subset gambar hanya mengurangi jumlah ilustrasi, bukan pengujian fungsi.

Subset visual yang disarankan untuk tahap berikutnya: SCR-04 Beranda dan SCR-05 Detail kegiatan pada 390×844, SCR-24 grafik Spider pada 390×844, serta SCR-31 Kas Admin pada 1440×900. Buat referensi Light Mode untuk layout yang sama dan bandingkan dengan Dark Mode. Tambahkan inspeksi state error/fokus/modal pada komponen bersama. Gambar belum dibuat karena permintaan saat ini berupa analisis.

## 7. Matriks verifikasi yang disarankan

ID A-THEME di bawah adalah skenario analisis, bukan pengganti ID acceptance criteria baseline.

| ID | Skenario | Hasil yang diharapkan | Relasi |
|---|---|---|---|
| A-THEME-01 | Kunjungan baru dengan OS terang maupun gelap | Selalu Gelap sampai pengguna memilih | AC-71; FLOW-20 |
| A-THEME-02 | Pilih setiap opsi, navigasi lalu reload | Preferensi dipertahankan; tidak ada kilatan tema yang berlawanan pada initial paint | AC-71; FLOW-20 |
| A-THEME-03 | Ubah OS pada opsi system dan opsi eksplisit | Hanya system mengikuti OS; pilihan eksplisit tetap | AC-71 |
| A-THEME-04 | Nilai storage tidak valid, storage ditolak, atau dihapus | Fallback sesuai tabel; aplikasi tetap berjalan; kegagalan simpan tidak disamarkan | FLOW-20 |
| A-THEME-05 | Ubah tema saat form terisi, dialog terbuka atau unggahan berlangsung | Nilai, fokus, scroll dan proses tidak ter-reset; tidak ada submit ganda | AC-72; FLOW-20 |
| A-THEME-06 | Login/logout, pindah peran dan ubah tema di tab lain | Preferensi lokal konsisten; hak akses/data tetap mengikuti aturan semula | AC-71; FLOW-20 |
| A-THEME-07 | Publik, member belum terhubung, member aktif dan petugas | Kontrol tema tersedia sesuai shell halaman tanpa memerlukan hak admin | FLOW-20; SCR-01/04/13/41/42 |
| A-THEME-08 | Keyboard, pembaca layar, reduced motion, zoom | Pilihan berlabel, terpilih terumumkan, fokus terlihat, tanpa jebakan fokus atau konten terpotong | NFR-03/04 |
| A-THEME-09 | RSVP, voting, bukti pembayaran dan pembagian tim di kedua tema | Kontrol default/hover/focus/selected/disabled/error/loading terbaca dan berfungsi | AC-72/73 |
| A-THEME-10 | 360/390/430 px dan desktop 1440 px | Tidak ada luapan horizontal halaman; tabel lebar memiliki area scroll berlabel | AC-72; NFR-03 |
| A-THEME-11 | Portal, tabel kas, grafik Spider, badge, foto dan logo | Warna semantik/label terbaca; aset asli tidak terinversi; grafik merespons tema | AC-73; NFR-04 |

Unit test difokuskan pada resolver/prioritas dan fallback. Integration test mencakup storage/OS/listener. Uji browser mencakup initial paint, state form dan alur kritis. Audit visual/aksesibilitas dilakukan pada kedua tema; screenshot saja tidak membuktikan kontras dan akses keyboard.

## 8. Status hasil dan batas analisis

- Selesai: pencocokan kebutuhan tema dengan FEAT-25, US-25, AC-71–73, FLOW-20, NFR-03/04; pemetaan kesenjangan, rekomendasi perilaku/teknis, dampak dokumen dan skenario verifikasi.
- Diperiksa pada analisis ini: sumber teks baseline, keberadaan palet dan inventaris layar, serta status referensi visual yang tercatat. Tidak dilakukan inspeksi ulang seluruh PNG atau perhitungan ulang rasio kontras.
- Belum dilakukan: perubahan baseline SRS, implementasi React, produksi gambar Light Mode, pengujian runtime dan audit aksesibilitas aktual. Tidak ada hasil uji aplikasi yang diklaim lulus.
- Keputusan terbuka yang memengaruhi implementasi: UI component library dan arsitektur build/render aplikasi. Keduanya tidak menghalangi kesimpulan analisis atau mempertahankan default Gelap.

Rekomendasi akhir: lanjutkan sebagai penyempurnaan FEAT-25 dengan tiga pilihan tema dan satu sistem token global, mempertahankan identitas hitam–gold serta prioritas default yang sudah ditetapkan.

## 9. Tindak lanjut persetujuan — 17 November 2026

Pengguna menyatakan: “Saya menyetujui rencana terbaru. Lanjutkan seluruh dokumen dan gambar sesuai scope yang disepakati.” Rekomendasi analisis v1.0 di atas dipertahankan sebagai riwayat pada saat analisis; pernyataan “belum dilakukan” pada bagian 8 merujuk tahap sebelum persetujuan.

Tindak lanjut tersedia pada [rencana v2.20 bagian 17](./00-implementation-plan.md#17-light-mode-dan-dark-mode--rencana-v220--paket-v212), paket SRS v2.12 dan [empat gambar serta inspeksi](./04-mockup-srs.md#15-sistem-tema-lengkap-dan-referensi-light-mode--v212). AC-193–200 dan perincian FLOW-20 menjadi baseline dokumentasi terbaru. Implementasi aplikasi dan uji runtime tetap belum dilakukan.
