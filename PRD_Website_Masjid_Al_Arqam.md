# PRD Website Masjid Al-Arqam Bekasi Utara

**Dokumen untuk Wonder**  
**Versi** 1.1 · 1 Desember 2026  
**Lingkup** Website publik Masjid Al-Arqam, mencakup beranda dan halaman turunannya.

> **Catatan tampilan dari pemilik proyek.** Buat ulang UI dari nol agar terasa fresh, menarik, dan bernuansa Islami yang cocok untuk landing page masjid. Wonder menentukan sendiri arah visual dan cara menyajikan fitur berdasarkan kebutuhan di dokumen ini.

## 1. Latar belakang dan tujuan

Website menjadi pusat informasi publik Masjid Al-Arqam di Harapan Jaya, Bekasi Utara. Jamaah perlu bisa memeriksa waktu salat, mencari kegiatan, menemukan lokasi masjid, menyalurkan infaq atau sedekah, dan melihat laporan program. Situs juga mendokumentasikan kegiatan serta menjadi rujukan untuk program musiman seperti Qurban dan Gema Muharram.

Proyek ini mencakup delapan halaman publik yang ditemukan pada situs saat ini, serta fungsi donasi dan asisten AI yang muncul di dalam situs. Semua informasi utama bisa diakses tanpa akun. Halaman admin, pengelolaan konten internal, pembayaran di dalam website, dan pendaftaran yang diproses website berada di luar lingkup proyek ini.

| Pengguna | Kebutuhan |
| --- | --- |
| Jamaah sekitar | Mengetahui waktu salat hari ini, jadwal kajian, dan kegiatan yang masih bisa diikuti. |
| Pengunjung baru | Memahami profil singkat masjid, menemukan alamat dan petunjuk arah, serta menghubungi pengurus. |
| Donatur | Memperoleh instruksi donasi resmi, memilih transfer atau QRIS, dan membaca laporan program. |
| Peserta dan keluarga | Memeriksa informasi program, menghubungi panitia saat pendaftaran dibuka, atau melihat hasil dan dokumentasi sesudah acara. |

## 2. Inventaris halaman dan fitur publik

| Area | Rute saat ini | Fungsi yang ditemukan |
| --- | --- | --- |
| Beranda | `/` | Identitas masjid, akses agenda dan donasi, jadwal salat harian, ringkasan agenda, galeri pilihan, informasi infaq dan sedekah, alamat, kontak, dan media sosial. |
| Pusat Kegiatan | `/kegiatan` | Pengantar kegiatan dan jalur menuju agenda rutin, program Qurban, serta hasil Gema Muharram. |
| Kalender Agenda | `/agenda` | Daftar agenda dengan status otomatis, filter status, kategori, bulan, dan tahun. |
| Artikel | `/artikel` | Daftar dan filter kategori berita, kajian, serta informasi masjid. Saat ditinjau ada 0 artikel terbit dan menu Artikel masih menuju `/#artikel`. |
| Galeri | `/galeri` | Arsip foto kegiatan, filter tahun, dan perbesaran foto. |
| Dashboard Transparansi | `/dashboard` | Ringkasan pengumpulan dana, laporan per program, grafik, dan rincian data tertentu. |
| Qurban | `/qurban` | Informasi periode, pamflet, rincian biaya, rekening program, dan jalur pendaftaran atau konfirmasi melalui WhatsApp. |
| Gema Muharram | `/tahun-baru-islam` | Informasi acara, status pelaksanaan, hasil lomba, foto, dan tautan dokumentasi. |
| Donasi umum | `/#donasi` | Transfer bank dan QRIS, dengan fungsi salin nomor rekening, perbesar QRIS, dan unduh QRIS. |
| Tanya Al-Arqam AI | Di dalam situs | Asisten tanya jawab dengan saran pertanyaan. Panel, input, tombol kirim dan kontrol hapus riwayat terlihat saat peninjauan. |

Delapan halaman tersebut menjadi cakupan yang diusulkan untuk rilis awal. Artikel dapat mulai dengan kondisi koleksi kosong. Program musiman dapat tetap tersedia sebagai arsip ketika periode selesai. Asisten AI merupakan fitur yang sudah tampil di situs dan dapat dirilis bersamaan jika integrasi dan sumber jawabannya siap.

## 3. Persyaratan fungsional

### FR-01 · Beranda, navigasi, dan kontak

- Perkenalkan Masjid Al-Arqam sebagai pusat ibadah, dakwah, dan kegiatan masyarakat di Bekasi Utara. Sertakan identitas serta deskripsi singkat yang disetujui pengurus.
- Sediakan akses dari beranda ke jadwal salat, agenda lengkap, pusat kegiatan, artikel, galeri, donasi, dan dashboard transparansi. Agenda dan dokumentasi pilihan dapat mengarahkan jamaah ke arsip masing-masing.
- Tampilkan alamat masjid, email, tautan Google Maps, Instagram, dan Facebook berdasarkan profil resmi. Pada situs saat ini, lokasi yang disebut ialah Jl. Pesona Anggrek Harapan Blok F.17 No. 1, RT 006/RW 024, Kel. Harapan Jaya, Kec. Bekasi Utara, Kota Bekasi. Email yang tercantum adalah `alarqambekasiutara@gmail.com`.
- Gunakan tujuan yang dapat dibuka langsung dan dibagikan. Arahkan navigasi Artikel ke `/artikel`. Berikan jalur kembali ke beranda dari halaman dalam dan pertahankan URL publik yang sudah beredar, atau alihkan URL lama jika rutenya berubah.

**Selesai ketika** pengunjung tanpa akun dapat membuka setiap tujuan utama dari beranda dan setiap tautan kontak menuju kanal yang tepat.

### FR-02 · Jadwal salat harian

- Tampilkan jadwal Subuh, Zuhur, Asar, Magrib, dan Isya untuk Kota Bekasi. Situs saat ini juga menampilkan Imsak, Terbit, dan Dhuha, tanggal Masehi dan Hijriah, serta menyebut MyQuran sebagai sumber data.
- Tunjukkan waktu salat berikutnya berdasarkan jadwal lokal WIB. Perbarui perhitungan ketika waktu salat berganti dan ketika hari berikutnya dimulai. Setelah Isya, jelaskan tanggal jadwal yang dipakai jika menampilkan Subuh esok hari.
- Gunakan data yang sesuai wilayah dan tanggal yang ditampilkan. Jika sumber sedang gagal, beri keterangan bahwa jadwal belum tersedia atau tampilkan data tersimpan dengan tanggal yang jelas.

**Selesai ketika** hari dan zona waktu tetap benar untuk pengunjung dari perangkat dengan zona waktu berbeda, termasuk pada pergantian hari dan saat jadwal gagal dimuat.

### FR-03 · Pusat kegiatan dan kalender agenda

- `/kegiatan` menjelaskan program unggulan dan kegiatan rutin. Program yang teramati mencakup Qurban, Gema Muharram, serta agenda dan kajian rutin. Setiap program mengarahkan pengunjung ke informasi yang relevan dengan periodenya.
- `/agenda` menampilkan judul kegiatan, kategori, tanggal, jam WIB, lokasi, deskripsi, dan status. Kategori saat ini mencakup Kajian, Sholat, Kegiatan, dan Rapat. Gunakan tanggal serta jam mulai dan selesai yang diterbitkan pengurus untuk menentukan status Akan Datang, Sedang Berlangsung, atau Selesai.
- Pengunjung dapat memfilter berdasarkan status, kategori, bulan, dan tahun, serta mengembalikan filter ke semua hasil. Jika tanggal atau jam selesai belum tersedia, gunakan aturan yang disepakati DKM dan hindari menyimpulkan kegiatan masih berlangsung tanpa data yang cukup.
- Ringkasan agenda terdekat mengutamakan kegiatan berlangsung atau akan datang. Jika keduanya kosong, berikan jalur ke agenda lengkap agar jamaah tetap bisa melihat arsip.
- Jika kegiatan punya halaman program, hubungkan agenda ke halaman yang sesuai. Pada situs sekarang, tautan detail dari pusat kegiatan membuka daftar agenda. Rute detail per acara dapat ditambahkan jika nanti ada kebutuhan dan konten tersendiri.

**Selesai ketika** pengunjung bisa membedakan agenda mendatang, berlangsung, dan selesai, serta bisa pulih dari hasil filter kosong tanpa memuat ulang halaman.

### FR-04 · Artikel

- Sediakan daftar untuk berita masjid, materi kajian, dan informasi yang sudah dipublikasikan. Bila ada isi, tampilkan setidaknya judul, ringkasan, kategori, tanggal terbit, dan tautan menuju bacaan lengkap. Filter kategori menggunakan kategori terbit yang tersedia.
- Situs publik saat peninjauan belum memiliki artikel terbit. Untuk rilis dengan kondisi yang sama, tampilkan pesan bahwa publikasi belum tersedia dan sediakan jalur balik ke beranda atau agenda. Bedakan kondisi ini dari hasil filter yang kosong.
- Jika DKM menyiapkan artikel, kebutuhan lanjutan yang diusulkan adalah halaman bacaan dengan URL yang bisa dibagikan, isi lengkap, dan tanggal publikasi. Struktur halaman detail belum dapat diperiksa dari situs sekarang.

**Selesai ketika** menu Artikel membuka halaman daftar yang benar dan halaman tetap dapat digunakan saat koleksi kosong, saat berisi, dan saat filter tidak menghasilkan artikel.

### FR-05 · Galeri dan dokumentasi

- Beranda dapat menampilkan dokumentasi pilihan. Halaman `/galeri` menyajikan arsip dengan nama atau konteks kegiatan, tanggal, dan foto. Sediakan pilihan semua tahun serta filter tahun yang memiliki dokumentasi.
- Pengunjung dapat memperbesar foto, membuka foto sebelumnya atau berikutnya jika tersedia, dan menutup tampilan foto untuk kembali ke posisi dalam galeri. Tampilkan kondisi ketika filter tidak menemukan foto atau gambar gagal dimuat.
- Gunakan media dengan izin publikasi dan tanggal yang sudah diperiksa. Galeri saat ini memuat empat foto dengan label Idul Adha 1448 H dan tanggal Mei 2026, sementara halaman Qurban memakai 1447 H / 2026. DKM perlu menetapkan label periode yang benar berdasarkan arsip asli.

**Selesai ketika** pengunjung dapat menemukan dokumentasi suatu tahun dan membuka serta menutup foto dengan sentuhan atau keyboard.

### FR-06 · Infaq dan sedekah

- Sediakan satu tujuan utama donasi umum yang dapat diakses dari beranda. Kanal yang teramati adalah transfer Bank Muamalat Indonesia atas nama masjid dan QRIS. Informasi rekening, nama penerima, dan aset QRIS berasal dari data resmi yang sama untuk setiap akses donasi umum.
- Untuk transfer, tampilkan nama bank, nomor rekening, nama penerima, dan fungsi salin. Tampilkan status salin dan izinkan pengguna menyalin secara manual jika clipboard gagal.
- Untuk QRIS, sediakan perbesaran kode dan unduhan sehingga jamaah dapat membayar dari perangkat yang sama. Pratinjau, perbesaran, dan file yang disimpan menggunakan QRIS resmi yang sama. Hubungkan donasi dengan dashboard transparansi.
- Pembayaran dilakukan melalui bank atau aplikasi pembayaran jamaah. Alur di situs memberikan instruksi dan akses ke aset, sementara konfirmasi transaksi mengikuti prosedur DKM jika tersedia. Rekening program Qurban memiliki konfigurasi tersendiri.

**Selesai ketika** rekening yang disalin sama dengan rekening yang ditampilkan, QRIS yang diperbesar dan diunduh berasal dari aset resmi yang sama, serta DKM sudah mencocokkan identitas penerima untuk tiap kanal.

### FR-07 · Dashboard transparansi

- `/dashboard` menampilkan jumlah program yang dipublikasikan, ringkasan dana yang terkumpul, dan laporan per program. Jelaskan periode, tanggal pembaruan, arti setiap angka, dan perbedaan antara penerimaan, pengeluaran, serta saldo. Jika ada total lintas program, gunakan metrik yang sebanding.
- Laporan yang teramati mencakup Infaq Kotak Keliling Ramadhan 1447 H, Santunan Anak Yatim & Dhuafa, serta Zakat, Infaq & Shodaqoh 1447 H. Pertahankan konteks masing-masing, seperti grafik infaq masuk dan pengeluaran per malam, ringkasan paket santunan, dan rincian per jenis dana seperti zakat fitrah, zakat maal, fidyah, serta infaq atau sedekah.
- Dashboard saat ini memiliki kontrol fullscreen dan tabel santunan dengan nama donatur, RT, paket, nominal, pencarian nama, filter RT, serta paginasi. Cakupan publik yang diusulkan untuk rilis awal adalah agregat dan ringkasan yang telah diverifikasi. Jika DKM menyetujui rincian yang aman untuk publik, tampilkan hanya kolom yang disetujui dan pertahankan filter serta paginasi yang masih relevan.
- Sediakan ringkasan angka yang tetap dapat dibaca tanpa menggunakan grafik. Jika laporan belum tersedia atau angkanya masih direkonsiliasi, nyatakan statusnya dengan jelas dan gunakan hanya data yang siap diterbitkan.

**Selesai ketika** angka ringkasan dapat ditelusuri ke laporan resmi pada periode yang sama, metrik mudah dipahami, dan data yang ditampilkan sesuai batas publikasi DKM.

### FR-08 · Program Qurban

- `/qurban` memuat periode Hijriah dan Masehi, status program, pamflet yang bisa diperbesar, pilihan biaya, informasi panitia, serta instruksi pembayaran bila program aktif.
- Jenis biaya yang terlihat pada periode 1447 H / 2026 adalah patungan sapi, operasional sapi milik peserta, dan operasional kambing atau domba. Nama paket, harga, batas pendaftaran, dan rekening program mengikuti data periode resmi.
- Saat pendaftaran resmi dibuka, jamaah dapat membuka WhatsApp panitia untuk mendaftar atau melakukan konfirmasi, dengan pesan awal yang mengacu pada periode yang benar. Halaman di situs sekarang tidak memperlihatkan formulir pendaftaran internal.
- Untuk periode yang akan dibuka, tutup, atau sudah diarsipkan, tampilkan status yang sesuai. Instruksi transfer dan ajakan daftar berlaku hanya saat periode aktif. Pada 1 Desember 2026, halaman masih menampilkan ajakan mendaftar untuk periode 1447 H / 2026. Status resminya perlu dikonfirmasi kepada panitia.

**Selesai ketika** status dan tindakan pada pusat kegiatan, halaman Qurban, dan pesan awal WhatsApp konsisten untuk periode yang sama.

### FR-09 · Gema Muharram

- `/tahun-baru-islam` memuat nama dan periode acara, status pelaksanaan, penyelenggara, informasi rangkaian kegiatan, serta pamflet yang dapat diperbesar. Situs saat ini menandai Gema Muharram 1448 H selesai, termasuk rangkaian lomba dan pawai obor.
- Saat hasil sudah disahkan, terbitkan peringkat per kategori. Kategori yang teramati ialah Mewarnai, Hafalan Surat Pendek, Hafalan Huruf Hijaiyah, Adzan, dan Tilawatil Qur’an. Foto hasil dapat diperbesar jika media publik tersedia.
- Sediakan tautan dokumentasi lengkap yang dapat dibuka oleh jamaah tanpa akses khusus apabila folder memang ditujukan untuk publik. Jika dokumentasi belum lengkap, tampilkan status yang sesuai. Gunakan keputusan DKM tentang izin publikasi nama dan foto peserta, terutama anak.

**Selesai ketika** pengunjung memahami apakah acara sudah terlaksana, dapat menemukan hasil yang disetujui, dan dapat membuka dokumentasi publik.

### FR-10 · Tanya Al-Arqam AI

- Situs saat ini menyediakan panel tanya jawab dengan saran topik yang mencakup jadwal salat dan rekening donasi. Panel menerima pertanyaan ketikan serta menampilkan kontrol untuk menghapus riwayat.
- Jika integrasi dipakai dalam rilis, arahkan jawaban pada informasi resmi masjid, seperti jadwal salat, agenda, dan donasi. Saat jawaban aktual belum dapat dipastikan, arahkan jamaah ke halaman resmi yang sesuai atau kontak DKM.
- Tangani pertanyaan kosong, respons sedang diproses, gangguan layanan, dan penghapusan riwayat. Definisikan cara penyimpanan riwayat serta hasil ketika pengguna menghapusnya. Pada peninjauan, percakapan dan fungsi hapus belum diuji.

**Selesai ketika** asisten menjawab dari sumber yang sudah disetujui, kondisi gagal memberi jalur ke informasi resmi, dan jamaah tetap dapat menyelesaikan kebutuhan utama tanpa asisten.

## 4. Alur jamaah yang harus tersedia

| Tujuan | Alur publik | Hasil |
| --- | --- | --- |
| Cek waktu salat | Beranda → Jadwal salat | Jamaah mengetahui waktu berikutnya dan memastikan jadwal berlaku untuk Kota Bekasi pada tanggal yang benar. |
| Cari kegiatan | Beranda atau Pusat Kegiatan → Kalender Agenda → Filter | Jamaah mengetahui waktu, lokasi, dan status kegiatan yang relevan atau bisa membuka arsip. |
| Berdonasi | Beranda → Donasi → Salin rekening atau perbesar/unduh QRIS → Aplikasi pembayaran | Jamaah memperoleh instruksi dari kanal resmi dan dapat membuka laporan transparansi. |
| Ikut Qurban | Pusat Kegiatan → Qurban → Cek periode dan paket → WhatsApp panitia jika dibuka | Jamaah menggunakan kontak serta instruksi periode yang benar. |
| Cek hasil lomba | Pusat Kegiatan → Gema Muharram → Hasil atau dokumentasi | Peserta dan keluarga menemukan pengumuman serta dokumentasi yang dipublikasikan. |
| Kunjungi masjid | Beranda → Alamat dan kontak → Google Maps | Pengunjung mendapat petunjuk arah ke lokasi resmi masjid. |

## 5. Kebutuhan lintas halaman

- Informasi publik utama tersedia di ponsel dan desktop. Navigasi, filter, perbesaran media, dan aksi utama bisa dioperasikan dengan keyboard dan sentuhan. Foto informatif mempunyai teks alternatif yang sesuai.
- Gunakan bahasa Indonesia, zona waktu `Asia/Jakarta` untuk jadwal, dan format rupiah untuk nominal. Ejaan nama masjid untuk konten publik mengikuti keputusan DKM. Nama penerima pembayaran mengikuti nama yang tercatat pada kanal resmi.
- Halaman publik yang siap dicari memiliki URL stabil, judul dan deskripsi yang sesuai, serta tujuan berbagi yang benar. Tautan lama yang dipertahankan, termasuk `/#agenda`, `/#galeri`, dan `/#donasi`, tetap membawa pengunjung ke konten yang relevan.
- Uji kondisi data tersedia, kosong, dan gagal dimuat pada fitur yang bergantung pada data. Media besar dan integrasi tambahan dijalankan dengan tetap menjaga akses ke jadwal, lokasi, agenda, dan donasi.
- Untuk prototipe, gunakan angka laporan dan identitas peserta fiktif yang diberi label, serta placeholder untuk rekening dan QRIS. Publikasi menggunakan aset dan data yang telah disetujui pengurus.

## 6. Data dan keputusan yang perlu dikonfirmasi DKM

| Area | Yang perlu dikonfirmasi |
| --- | --- |
| Identitas dan kontak | Bentuk resmi nama masjid, logo, deskripsi, alamat dan pin Maps, serta kanal kontak dan media sosial. |
| Jadwal dan agenda | Wilayah jadwal, penanggung jawab pembaruan, tanggal dan jam aktual, serta aturan status untuk kegiatan dengan data tidak lengkap. |
| Donasi umum | Nama bank, penerima, nomor rekening, file QRIS resmi, dan identitas merchant QRIS. |
| Laporan | Angka final, periode, definisi total, tanggal pembaruan, serta rincian yang boleh dipublikasikan. Snapshot situs memperlihatkan selisih antarangka pada beberapa bagian laporan. |
| Qurban | Periode aktif, status pendaftaran, paket dan biaya, nomor WhatsApp panitia, pamflet, serta instruksi pembayaran resmi untuk periode itu. |
| Artikel dan dokumentasi | Artikel yang siap terbit, tanggal kegiatan, izin publikasi foto dan nama peserta, serta akses folder dokumentasi. |
| Tanya Al-Arqam AI | Kesiapan integrasi, sumber jawaban, dan kebijakan penyimpanan serta penghapusan riwayat. |

## 7. Persyaratan SEO dan kriteria rilis

Tujuannya agar jamaah bisa menemukan Masjid Al-Arqam, lokasi di Harapan Jaya, dan informasi seperti jadwal salat dan kajian melalui pencarian. Persyaratan ini berlaku pada website yang diterbitkan. Audit situs saat ini menemukan tujuh halaman dalam yang mengarahkan canonical ke beranda dan dua halaman publik yang belum tercantum dalam sitemap.

| Area | Persyaratan | Kriteria penerimaan |
| --- | --- | --- |
| Metadata dan pratinjau tautan | Sediakan judul dan deskripsi unik sesuai isi tiap halaman. Pakai satu topik utama dan judul halaman yang jelas. Isi `og:title`, `og:description`, `og:url`, dan gambar berbagi yang relevan. | Buka beranda, agenda, galeri, serta halaman program secara langsung. Metadata setiap URL menjelaskan kontennya dan pratinjau tautan membawa pengguna ke halaman yang benar. |
| URL dan canonical | Pertahankan rute publik yang sudah diketahui. Jika rute berubah, buat redirect permanen 301 atau 308 ke padanan yang relevan. Halaman yang siap diindeks memiliki satu canonical absolut yang menunjuk ke URL utama halaman itu sendiri. Gunakan URL HTTPS utama secara konsisten pada tautan internal, metadata, dan sitemap. | Canonical `/agenda` dan halaman dalam lain menunjuk ke URL masing-masing. Variasi domain dan rute lama mencapai tujuan yang benar. Halaman yang memang tidak tersedia memberi status 404. |
| Sitemap dan indeksasi | Terbitkan `/sitemap.xml` berisi URL canonical yang siap diindeks dan mengembalikan 200. Cantumkan URL sitemap di `/robots.txt`. Gunakan `lastmod` hanya jika dapat mencerminkan perubahan konten yang signifikan. Halaman publik yang sengaja dikecualikan memakai `noindex` yang dapat dibaca crawler dan dikeluarkan dari sitemap. | Cek semua entri sitemap dan pastikan halaman rilis dapat dirayapi. Untuk kondisi situs saat peninjauan, usulan awal adalah mengeluarkan `/artikel` dari sitemap dan memasang `noindex` sampai ada artikel terbit. Tentukan indeksasi dashboard dan arsip program berdasarkan isi yang disetujui untuk publik. |
| Konten dan tautan internal | Gunakan tautan HTML yang dapat ditelusuri ke halaman utama, termasuk menu Artikel ke `/artikel`. Sajikan nama dan alamat masjid, informasi kegiatan, serta tanggal atau lokasi penting sebagai teks. Saat artikel sudah terbit, hubungkan setiap judul ke URL bacaan tetap. | Konten inti dan jalur navigasi dapat terbaca pada hasil render. Poster memiliki informasi inti yang juga ditulis pada halaman. Arsip program mencantumkan periode dan status yang jelas. |
| SEO lokal | Tampilkan nama resmi masjid, alamat lengkap di Harapan Jaya, Bekasi Utara, dan tautan Maps yang sesuai. Cocokkan dengan profil Google Maps yang dikelola DKM jika tersedia. Gunakan frasa seperti “Masjid Al-Arqam Bekasi Utara” dan “Jadwal Salat Kota Bekasi” pada halaman yang relevan dan dalam kalimat alami. | Nama, alamat, dan pin konsisten pada beranda, informasi kontak, dan profil Maps yang bisa diverifikasi. |
| Data terstruktur | Gunakan JSON-LD untuk identitas situs dan masjid berdasarkan informasi yang tampil. Pertimbangkan markup `Article` untuk artikel yang sudah terbit dan `Event` untuk halaman acara yang memenuhi panduan serta memuat data acara yang lengkap. | Jalankan validasi markup yang diterapkan. Nama, URL, tanggal, lokasi, dan status di markup cocok dengan konten publik terkait. |
| Performa ponsel | Sediakan gambar berukuran sesuai perangkat, terutama pada beranda dan galeri. Tetapkan dimensi gambar dan muat media di luar tampilan awal ketika dibutuhkan. Target Core Web Vitals dari data pengguna nyata pada persentil ke-75 ialah LCP ≤ 2,5 detik, INP ≤ 200 ms, dan CLS ≤ 0,1. | Ukur versi yang akan dirilis memakai Lighthouse untuk diagnosis awal. Setelah data pengguna tersedia, pantau metrik lapangan dan tandai saat data belum cukup. |

**Verifikasi setelah publikasi.** Tim pengembang mengirim sitemap di Google Search Console, menjalankan URL Inspection untuk beranda dan halaman utama, lalu mencatat status indeks serta canonical yang dipilih Google ketika data sudah tersedia. Gunakan laporan Performance untuk memantau impresi dan klik pencarian lokal seperti nama masjid, jadwal salat, dan agenda. Pemeriksaan Search Console memerlukan akses ke properti situs.

Rujukan [Google Search Central untuk pengembang](https://developers.google.com/search/docs/fundamentals/get-started-developers), [canonical](https://developers.google.com/search/docs/crawling-indexing/consolidate-duplicate-urls), [redirect](https://developers.google.com/search/docs/crawling-indexing/301-redirects), [sitemap](https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap), [Google Business Profile](https://support.google.com/business/answer/7091), dan [Core Web Vitals](https://web.dev/articles/vitals).

## 8. Sumber dan batas peninjauan

Inventaris didasarkan pada halaman publik yang ditinjau pada 1 Desember 2026 WIB. Pemeriksaan mencakup informasi, navigasi, dan kontrol yang terlihat. Konfirmasi pembayaran, pengiriman WhatsApp, jawaban AI, izin folder eksternal, dan data internal DKM belum diverifikasi.

- [Beranda](https://www.alarqambekasiutara.com/) dan [Donasi](https://www.alarqambekasiutara.com/#donasi)
- [Pusat Kegiatan](https://www.alarqambekasiutara.com/kegiatan) dan [Kalender Agenda](https://www.alarqambekasiutara.com/agenda)
- [Artikel](https://www.alarqambekasiutara.com/artikel) dan [Galeri](https://www.alarqambekasiutara.com/galeri)
- [Dashboard Transparansi](https://www.alarqambekasiutara.com/dashboard)
- [Qurban](https://www.alarqambekasiutara.com/qurban) dan [Gema Muharram](https://www.alarqambekasiutara.com/tahun-baru-islam)
- [Google Maps](https://share.google/vf6NPkvQF7CoH1NI4), [Instagram](https://www.instagram.com/alarqambekasiutara/), dan [Facebook](https://web.facebook.com/profile.php?id=61587454262704), sesuai tautan yang tampil di beranda.
- Referensi pembanding internal · Audit Website Masjid Al-Arqam, 1 Desember 2026.
