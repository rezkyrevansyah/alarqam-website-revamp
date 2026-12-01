# Infrastruktur Website Masjid Al-Arqam Bekasi Utara

**Revisi** 1.1 · 1 Desember 2026 WIB  
**Acuan produk** [PRD Website Masjid Al-Arqam](https://chatgpt.com/library?file_id=libfile_07203fbf19208191920f5287a1b90db3&account_id=personal)  
**Cakupan** Website publik, dari beranda sampai halaman program dan laporan transparansi.

## 1. Keputusan teknis

Gunakan **Astro + TypeScript, Neon Postgres Free, Neon Object Storage Free, dan Vercel**. Targetnya Vercel Hobby jika penggunaan memenuhi syarat paket tersebut. Halaman publik dirender menjadi HTML saat build. Neon Postgres dibaca saat build dan saat pengurus memperbarui data. Kunjungan biasa ke halaman publik dilayani dari aset statis. Vercel Functions menangani jadwal salat dan endpoint opsional yang memang membutuhkan respons dinamis.

| Kebutuhan | Pilihan | Peran |
| --- | --- | --- |
| Frontend | Astro + TypeScript | Halaman publik, HTML statis, dan interaksi ringan untuk filter, galeri, dan salin rekening. |
| Database | Neon Postgres Free | Agenda, artikel, program, metadata galeri, konfigurasi publik yang disetujui, dan ringkasan laporan. |
| Akses Postgres | Drizzle ORM + Drizzle Kit + `@neondatabase/serverless` | Skema dan migrasi yang dilacak di Git; query HTTP saat build. Gunakan role hanya-baca terpisah untuk build. |
| Penyimpanan file | Neon Object Storage Free | File foto, thumbnail, pamflet, QRIS, dan media artikel yang sudah disetujui untuk publik. Gunakan endpoint S3 Neon. |
| Hosting | Vercel, dengan target Hobby | Melayani HTML statis lewat CDN. Gunakan `@astrojs/vercel` untuk rute Astro yang diproses saat diminta. |
| Jadwal salat | MyQuran API | Suplai jadwal Kota Bekasi; diakses melalui endpoint satu asal dengan cache. |
| Tanya Al-Arqam | FAQ berbasis data resmi sebagai opsi awal | Pertanyaan umum bisa dijawab dari konten terbit. Chat generatif dapat ditambahkan setelah provider dan kuotanya disetujui. |
| Kode dan deployment | GitHub + GitLab | Satu perintah push ke dua repositori. GitHub terhubung ke Vercel, dan GitLab menerima riwayat commit yang sama. |

Pilih **AWS Asia Pacific (Singapore)** saat membuat proyek Neon baru. Dokumentasi Neon mencantumkan wilayah ini sebagai salah satu region yang mendukung Object Storage. Ambil endpoint, region S3, dan pengaturan path-style dari detail branch proyek.  
[Neon Object Storage](https://neon.com/docs/storage/get-started) · [Akses serverless Neon](https://neon.com/docs/serverless/serverless-driver) · [Deploy Astro ke Vercel](https://docs.astro.build/en/guides/deploy/vercel/)

## 2. Alur build dan alur kunjungan

```mermaid
flowchart TD
  DKM["Pengurus atau maintainer"] --> DB["Neon Postgres"]
  DKM --> Store["Neon Object Storage"]
  DB --> Build["Build Astro"]
  Build --> Vercel["Vercel CDN dan Functions"]
  Vercel -->|"HTML dan aset statis"| Jamaah["Browser jamaah"]
  Jamaah -->|"Jadwal salat"| Vercel
  Vercel -->|"Saat cache kosong"| MyQuran["MyQuran API"]
  Jamaah -->|"Media publik"| Store
```

1. Maintainer mengunggah media yang telah disetujui ke Neon Object Storage dan menyimpan metadata beserta `object_key` di Postgres.
2. Build Astro membaca konten terbit dan media yang terkait. Build menghasilkan HTML, sitemap, dan aset yang siap dipublikasikan. Perubahan konten di Neon tampil setelah build produksi baru berhasil.
3. Vercel mengirim HTML dan aset website ke browser sebagai konten statis. Foto publik diambil dari Neon Object Storage. Jadwal salat diambil dari endpoint Astro pada domain yang sama.
4. Untuk MVP, pengurus menyampaikan perubahan ke maintainer. Maintainer dapat melakukan upload dari Neon Console atau klien S3 dan memperbarui data terstruktur melalui skrip publikasi. Jalankan redeploy dengan build baru di Vercel setelah perubahan data siap, termasuk jika hanya data di Neon yang berubah. Alur editorial dengan panel admin dapat dirancang sebagai proyek terpisah.

### Strategi per fitur

| Rute atau fitur | Implementasi |
| --- | --- |
| `/`, `/kegiatan`, `/agenda` | Prerender. Ambil konten terbit dari Neon saat build. Filter agenda berjalan di browser. Simpan waktu sebagai `timestamptz` dan tampilkan dalam `Asia/Jakarta`. Hitung ulang status dari waktu mulai dan selesai ketika halaman dibuka. |
| `/artikel`, `/galeri` | Prerender daftar. Detail artikel terbit dibuat dari slug ketika tersedia. Filter di browser. Galeri menampilkan thumbnail terlebih dahulu, foto besar dimuat saat dibuka. |
| `/#donasi` | Prerender informasi donasi resmi. Tombol perbesar dan unduh menggunakan objek QRIS versi yang sama. Pastikan unduhan lintas origin bekerja dengan respons unduhan yang benar atau endpoint satu asal yang meneruskan file resmi. |
| `/dashboard` | Prerender ringkasan resmi per periode. Buat dataset grafik dan tabel dari sumber agregat yang sama. Build hanya diberi akses ke proyeksi data yang boleh dipublikasikan. |
| `/qurban`, `/tahun-baru-islam` | Prerender informasi periode, status, dan media. Aksi pendaftaran Qurban hanya muncul ketika status disetujui dan berada dalam rentang pembukaan dan penutupan WIB yang valid. Jika data status tidak lengkap atau periode lewat, arahkan ke informasi periode atau arsip. Jika butuh penutupan instan tanpa build, gunakan pemeriksaan runtime khusus di fase berikutnya. |
| `GET /api/prayer` | Rute on-demand dengan `prerender = false`. Ambil dan normalisasi jadwal hari ini serta besok untuk Kota Bekasi, termasuk setelah Isya. Cache respons valid di Vercel CDN dengan URL yang memuat tanggal WIB dan waktu kedaluwarsa sebelum pergantian hari. |
| Tanya Al-Arqam | Opsi awal memakai FAQ dengan jawaban dan tautan dari konten yang ditinjau DKM. Bila chatbot generatif disetujui, tambahkan `POST /api/ask` yang membaca konteks publik terbatas, mengendalikan panjang permintaan dan respons, serta kembali ke FAQ saat kuota habis. |

### Jadwal salat dan kondisi gagal

- Konfirmasi kode **KOTA BEKASI** melalui daftar lokasi MyQuran sebelum implementasi. Jangan tertukar dengan Kabupaten Bekasi. Pin versi API yang diuji dan validasi bentuk respons sebelum menyimpannya di cache. Gunakan tanggal WIB dan uji pergantian hari serta Subuh besok setelah Isya.
- Gunakan URL tetap per tanggal, misalnya `/api/prayer?date=YYYY-MM-DD`. Hitung dan validasi tanggal dalam `Asia/Jakarta`. Tolak tanggal di luar kebutuhan dan parameter tambahan agar cache tidak terpecah. Untuk respons valid, gunakan `Vercel-CDN-Cache-Control` dengan `s-maxage` paling lama beberapa jam dan sebelum tengah malam WIB. Beri `Cache-Control: no-store` untuk respons gagal. Atur timeout, hormati `Retry-After` pada `429`, dan uji cache hit, pergantian tanggal, serta gangguan upstream.
- Sertakan snapshot jadwal untuk rentang berjalan dan periode berikutnya yang dapat diverifikasi saat proses publikasi. Browser dapat mencoba snapshot statis saat endpoint gagal atau kuota Vercel Functions tercapai. Gunakan snapshot hanya jika tanggal yang diminta tercakup dan sumber serta tanggalnya jelas. Jika data untuk tanggal tersebut memang tidak tersedia, tampilkan pesan yang sesuai dan jalur ke sumber resmi. Pembaruan snapshot dapat dijalankan berkala saat build konten atau sebagai build terjadwal jika alur tersebut dibutuhkan.  
[MyQuran API](https://api.myquran.com/) · [Cache-Control di Vercel](https://vercel.com/docs/caching/cache-control-headers)

## 3. Data dan media

Ini skema awal untuk migrasi data publik. Cocokkan nama dan struktur akhir dengan sumber data yang tersedia di website lama.

| Entitas | Isi dan aturan |
| --- | --- |
| `site_settings` | Identitas, alamat, tautan Maps, kontak, serta konfigurasi donasi umum yang disetujui. Simpan referensi ke aset QRIS aktif. |
| `programs` | Slug, judul, periode, status, dan metadata publik. Informasi pendaftaran Qurban mengikuti status dan tanggal periode. Konfigurasi rekening Qurban terpisah dari donasi umum. |
| `events` | Judul, kategori, lokasi, deskripsi, waktu mulai dan selesai, dan program terkait bila ada. Pisahkan status publikasi dari status waktu acara. |
| `articles` | Slug unik, kategori, ringkasan, isi, waktu terbit, serta status draft atau terbit. |
| `media_assets` | `object_key`, key thumbnail, tipe file, ukuran, teks alternatif, tanggal dokumentasi, program terkait, dan status publikasi. Simpan key objek yang stabil agar URL dapat dibentuk sesuai lingkungan. |
| `transparency_reports`, `report_metrics` | Periode, program, tanggal publikasi, definisi angka, serta nilai agregat yang disetujui. Simpan nominal rupiah sebagai bilangan bulat. |
| `faq_entries` | Topik, pertanyaan, jawaban resmi, dan tautan sumber publik. Dibutuhkan jika fitur Tanya Al-Arqam diaktifkan. |

- Buat bucket `public-media` dengan akses `public_read` khusus file yang boleh dibuka siapa pun. Ambil URL baca anonim dari endpoint Neon untuk branch produksi. Terapkan nama objek berversi saat mengganti file, termasuk QRIS. Uji akses baca tanpa login dan akses tulis hanya untuk kredensial yang diberi izin.
- Simpan file asli berukuran besar sebagai arsip terpisah bila tidak dibutuhkan website. Untuk foto kegiatan, mulai dengan dua varian, thumbnail dan ukuran tampilan, lalu ukur. Contoh kapasitas, 1.000 foto dengan thumbnail 80 KB dan versi tampilan 500 KB memakai sekitar 580 MB sebelum overhead. Pertahankan kualitas QRIS yang sudah diuji pindai.
- Data donor individu, foto anak tanpa izin publikasi, dokumen internal DKM, dan bukti transfer tidak masuk bucket publik atau payload build. Paling sederhana, simpan data internal di sistem DKM yang sudah digunakan. Jika proyek kelak memerlukan file privat, gunakan bucket privat dengan akses terpisah dan izin eksplisit.
- Alur publikasi media adalah **unggah → verifikasi aset → simpan metadata → build**. Ketika mengganti file, simpan versi lama sampai build baru berhasil dan masa rollback berakhir. Siapkan cara menghapus aset yang izinnya dicabut, termasuk menangani salinan yang masih tercache.  
[Neon Object Storage dan konfigurasi bucket](https://neon.com/docs/storage/get-started) · [Kredensial dan scope Object Storage](https://neon.com/docs/storage/authentication)

## 4. Lingkungan, variabel, dan akses

Gunakan environment Production dan Preview di Vercel, dengan proyek atau branch Neon, kredensial, dan bucket terpisah. Untuk contoh desain dan preview, isi dengan data uji serta placeholder QRIS. Jika branch dibuat dari produksi, periksa data dan akses media yang ikut tersalin sebelum membuka preview. Pisahkan role migrasi dari role aplikasi.

| Nama | Tempat dan aturan |
| --- | --- |
| `SITE_URL` | Konfigurasi build. Produksi memakai `https://www.alarqambekasiutara.com` jika domain saat ini dipertahankan. URL ini dipakai untuk canonical dan sitemap. |
| `DATABASE_URL` | Secret build. Role hanya-baca untuk data publik terbit. Halaman statis dan browser tidak menerima connection string. |
| `DATABASE_URL_MIGRATIONS` | Secret maintainer atau job migrasi terpisah. Akses tulis skema. |
| `S3_PUBLIC_BASE_URL` | Konfigurasi build. URL publik bucket yang sesuai lingkungan. |
| `AWS_ENDPOINT_URL_S3`, `AWS_REGION`, `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` | Konfigurasi alat publikasi media. Kredensial tetap di proses upload atau CI yang berwenang. Baca file publik langsung tanpa kredensial. |
| `MYQURAN_CITY_ID` | Konfigurasi runtime. Kode Kota Bekasi yang telah diuji. |

Gunakan `.env.example` berisi nama variabel dan nilai contoh. Simpan secret di penyedia deployment atau penyimpanan secret tim. Konfigurasi produksi membaca data resmi dan gagal build jika input yang wajib tidak valid. Data dummy hanya boleh dipakai di development dan preview. Untuk penerimaan pembayaran, sumber rekening tetap konfigurasi resmi DKM. AI mengarahkan pengguna ke halaman donasi resmi.

## 5. Batas gratis dan biaya

Berdasarkan dokumentasi publik yang diperiksa pada **1 Desember 2026**. Periksa kembali dashboard dan ketentuan tiap penyedia saat membuat proyek.

| Komponen | Kuota atau biaya | Dampak operasional |
| --- | --- | --- |
| Neon Postgres Free | 1 GB penyimpanan per proyek, 100 CU-jam per proyek per bulan, dan 5 GB transfer jaringan publik per proyek per bulan. | Build statis mengurangi query runtime. Jika batas compute atau transfer Postgres bulanan habis, compute dapat ditangguhkan sampai periode berikutnya. Deploy yang sudah berisi HTML statis dapat tetap dilayani. |
| Neon Object Storage Free | 5 GB penyimpanan objek per proyek, dengan kapasitas yang dicantumkan terpisah dari Postgres. | Pantau penggunaan objek dan transfer di dashboard penyedia. Konfirmasi bagaimana traffic media anonim diukur untuk proyek sebelum memublikasikan galeri besar. Kapasitas penyimpanan 5 GB saja tidak menetapkan kuota transfer foto. |
| Vercel Hobby | Jika penggunaan memenuhi syarat. Kuota yang tercantum meliputi 100 GB Fast Data Transfer, 1 juta CDN Requests, dan 1 juta Function Invocations, dengan batas tambahan untuk CPU dan memori. | Pantau Usage di Vercel. Cache jadwal dan uji fallback statis saat endpoint bermasalah. |
| Tanya Al-Arqam | FAQ statis tersedia dalam build Astro. Chat generatif belum masuk estimasi gratis. | Tentukan provider dan batas pemakaian sebelum mengaktifkannya. |
| MyQuran API | API tersedia gratis. Hormati rate limit dan ketentuan penyedia. | Gunakan cache dan snapshot statis untuk mengurangi ketergantungan pada permintaan langsung. |
| Domain dan HTTPS | Target biaya layanan bulanan Rp0 bergantung pada kelayakan penggunaan dan kuota Vercel Hobby. Domain yang sudah dimiliki tetap mengikuti biaya perpanjangan registrar. | Produksi memakai domain masjid yang ada. Preview memakai alamat Vercel dengan proteksi akses atau aturan indeksasi yang sesuai. |

Vercel mendeskripsikan Hobby untuk penggunaan personal nonkomersial. Konfirmasi kelayakan situs resmi DKM yang mempublikasikan informasi donasi dan program Qurban sebelum menetapkan biaya hosting Rp0. Jika Vercel mensyaratkan Pro untuk produksi, biaya langganan perlu disetujui terlebih dahulu.

[Neon Pricing](https://neon.com/pricing) · [Vercel Hobby](https://vercel.com/docs/plans/hobby) · [Vercel Fair Use](https://vercel.com/docs/limits/fair-use-guidelines) · [MyQuran API](https://api.myquran.com/)

## 6. Push GitHub dan GitLab dalam satu perintah

Gunakan GitHub sebagai sumber utama untuk clone, pull, dan review kode. GitLab menerima riwayat commit yang sama. Hubungkan hanya repo GitHub ke proyek Vercel, dengan `main` sebagai branch produksi. Ini membuat publikasi ke dua repo tetap memiliki satu pemicu deploy. Jika merge dilakukan dari antarmuka GitHub, sinkronkan `main` lokal lalu push commit merge yang sama ke kedua tujuan.

Untuk integrasi Git pada Vercel Hobby, dokumentasi Vercel menyebutkan bahwa deploy dari repo privat milik GitHub Organization atau GitLab Group tidak didukung. Commit author juga harus cocok dengan pemilik Hobby yang terhubung. Repo privat di akun GitHub pribadi pemilik Hobby dapat dipertimbangkan jika disetujui DKM. Visibilitas dan kepemilikan kedua repo mengikuti keputusan DKM.

### Konfigurasi per clone

Contoh ini memakai SSH. Ganti URL dengan repositori yang telah disetujui. Jalankan `git remote -v` dulu. Tambahkan `origin` hanya jika belum ada dan pastikan tujuan fetch-nya GitHub. Tambahkan `publish` satu kali pada setiap clone.

```bash
github_repo='git@github.com:OWNER/REPO.git'
gitlab_repo='git@gitlab.com:NAMESPACE/REPO.git'

git remote add origin "$github_repo"
git remote add publish "$github_repo"
git remote set-url --add --push publish "$github_repo"
git remote set-url --add --push publish "$gitlab_repo"

git remote get-url --push --all publish
git push publish main
```

- `git push publish main` mengirim branch `main` ke kedua URL. Gunakan nama branch atau tag yang ingin diterbitkan bila berbeda. Aturan proteksi branch di tiap penyedia tetap berlaku.
- Buat repo tujuan kosong jika baru. Jika sudah punya riwayat, tinjau dan selaraskan riwayat sebelum push. Jaga GitLab tetap sinkron dengan menggabungkan perubahan melalui jalur review utama.
- Satu perintah push bisa berhasil di satu tujuan dan gagal di tujuan yang lain. Periksa output, perbaiki autentikasi atau selisih riwayat, lalu ulangi push biasa. Hindari force push untuk pemulihan rutin.
- Periksa SHA kedua remote dengan `git ls-remote "$github_repo" refs/heads/main` dan `git ls-remote "$gitlab_repo" refs/heads/main`. SHA yang sama membuktikan branch telah sinkron.
- Simpan secret, file `.env` lokal, dan data internal di luar versi Git pada kedua repositori.

[Konfigurasi beberapa push URL di Git](https://git-scm.com/docs/git-config) · [Integrasi repositori Git dengan Vercel](https://vercel.com/docs/git)

## 7. Urutan implementasi dan rilis

1. **Siapkan proyek dan preview.** Buat Astro + TypeScript, pin versi Node, commit lockfile, dan pakai adapter resmi yang kompatibel dengan versi Astro. Buat Neon Free di Singapura, bucket, role build, serta lingkungan preview. Sambungkan repo GitHub ke Vercel. Konfigurasikan remote untuk GitHub dan GitLab dan cek bahwa SHA commit sama di kedua tujuan.
2. **Migrasikan konten publik.** Inventarisasi semua URL, entri, dan file yang masih dipakai. Jalankan migrasi skema dan impor data terbit yang disetujui. Periksa konsistensi periode, QRIS, rekening, angka laporan, dan asset URL sebelum build produksi. Uji kegagalan build saat data wajib hilang.
3. **Aktifkan jadwal dan uji jalur pengguna.** Uji jadwal hari ini, batas tengah malam WIB, setelah Isya, gangguan API dan fallback. Uji galeri, QRIS unduh, Qurban tutup, dan halaman artikel kosong. Pada preview, pastikan foto dan laporan hanya memakai data uji.
4. **Validasi SEO dan potong trafik setelah preview siap.** Pertahankan URL dari PRD, termasuk fragmen yang masih dibagikan. Pakai redirect permanen untuk URL yang benar-benar berubah dan periksa canonical, sitemap, robots, dan status 404. Tahan preview dari indeks lewat proteksi akses atau `noindex` yang dapat dibaca crawler bila preview publik. Setelah siap, tambahkan hostname produksi ke proyek Vercel dan pakai record DNS yang ditampilkan pada pengaturan Domain. Rekam konfigurasi DNS lama dan pertahankan record email saat mengganti record web.
5. **Verifikasi produksi dan siapkan rollback.** Uji semua halaman publik, endpoint, media, serta header metadata di domain resmi. Simpan deployment sebelumnya untuk rollback dan pertahankan aset yang masih dirujuk build tersebut. Untuk migrasi database, jaga kompatibilitas data dengan build sebelumnya dan buat cadangan sebelum perubahan skema besar. Pantau penggunaan Neon dan Vercel dari dashboard masing-masing selama minggu awal. Verifikasi sitemap dan URL utama lewat Search Console sesuai PRD.

[Deploy Astro ke Vercel](https://docs.astro.build/en/guides/deploy/vercel/) · [Domain kustom di Vercel](https://vercel.com/docs/domains/working-with-domains/add-a-domain)
