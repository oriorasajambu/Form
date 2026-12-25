# Rencana: form brief desain

Website untuk mengumpulkan kebutuhan klien desain sebelum meeting. Klien mengisi lewat link pribadi, lalu jawabannya menjadi ringkasan, daftar pertanyaan, dan dasar visual untuk menyiapkan contoh serta penawaran.

Mockup: https://claude.ai/artifact/JvsSFrMU8KeJ2VJT4paRz9 (privat, hanya pemilik akun)

## Keputusan hasil interview

| Topik | Keputusan |
|---|---|
| Sumber klien | Link pribadi dikirim setelah chat awal |
| Pengguna internal | Satu admin |
| Layanan | Logo & identitas, konten digital, cetak & kemasan |
| Pertanyaan khusus bidang | Kuliner; bidang lain memakai jalur umum |
| Bentuk form | 7 bagian, HP lebih dulu, bahasa Indonesia santai-sopan |
| Kolom wajib | Kontak, usaha, bidang, layanan, tujuan, deadline, persetujuan contoh |
| Budget | Rentang < 1 jt, 1–3, 3–5, 5–10, > 10 jt, atau "Butuh saran" |
| Arah visual | Kartu gaya, slider kepribadian, referensi beserta alasannya |
| File | Gambar/PDF, maks. 10 file @ 10 MB; file besar lewat link Drive |
| Setelah dikirim | Terkunci; admin bisa membuka kunci, versi lama tersimpan |
| Link | Token acak, berlaku 30 hari, bisa dicabut dan diperpanjang |
| Hasil | Ringkasan satu halaman, serta daftar celah dari aturan tetap (tanpa AI) |
| Notifikasi | Email saat brief masuk; WhatsApp dibuka manual dengan pesan siap kirim |
| Contoh awal | Klien menyetujui bahwa contoh adalah arah kasar milik studio |
| Status | Link dikirim, Sedang diisi, Brief masuk, Meeting, Penawaran, Deal/Batal |
| Klien berulang | Satu klien bisa punya banyak brief |
| Retensi | File lead batal dihapus setelah 6 bulan; brief tetap ada sampai dihapus |
| Stack | Next.js, Supabase, Vercel |

## Alur

1. Admin membuat link dari dashboard: nama, nomor WhatsApp, dan nama usaha.
2. Admin membuka WhatsApp dengan pesan siap kirim.
3. Klien mengisi. Setiap perubahan tersimpan otomatis dan bisa dilanjutkan di perangkat lain.
4. Klien meninjau, melihat apa yang belum terjawab, lalu mengirim.
5. Admin menerima email dan membuka brief beserta daftar pertanyaan.
6. Admin menyiapkan contoh, mencatat meeting, lalu memperbarui status dan tanggal follow up.

## Halaman

| Rute | Isi |
|---|---|
| `/b/[token]` | Sambutan, 7 bagian, tinjau, selesai, dan salinan terkunci |
| `/b/[token]` saat tidak berlaku | Pesan kedaluwarsa/dicabut dan tombol menghubungi studio, tanpa data klien |
| `/masuk` | Login admin |
| `/dashboard` | Daftar brief, filter status, pencarian, pembuatan link |
| `/dashboard/brief/[id]` | Ringkasan, pertanyaan meeting, arah visual, file, catatan, riwayat versi |
| `/dashboard/brief/[id]/cetak` | Tata letak A4; PDF dibuat lewat fitur cetak browser |
| `/dashboard/pengaturan` | Nama studio, nomor WA, rentang budget, isi pesan, masa berlaku link |

## Isi form

Tanda * berarti wajib.

1. **Kamu & usahamu:** nama*, WhatsApp*, nama usaha*, bidang*, siapa yang menyetujui desain.
2. **Tentang produk:** produk andalan, harga rata-rata, pembeli utama. Khusus kuliner: jenis usaha, jalur penjualan, status halal.
3. **Kebutuhan desain:** layanan*. Setiap layanan membuka cabangnya:
   - Logo: kondisi logo, tagline.
   - Konten: platform, jumlah per bulan, kesiapan foto.
   - Cetak: jenis barang, ukuran, bahan, jumlah.
4. **Tujuan:** tujuan utama*, masalah sekarang, kesan yang diinginkan, kompetitor.
5. **Arah visual:** maksimal 3 gaya, 4 slider, link referensi, apa yang disukai.
6. **Materi & file:** materi yang ada, unggahan, link Drive.
7. **Budget & jadwal:** budget, deadline*, kelenturan tanggal, momen khusus, persetujuan contoh*.

Slider yang tidak disentuh disimpan sebagai kosong, bukan 50, supaya nilai tengah tidak dibaca sebagai jawaban.

## Aturan "Tanyakan saat meeting"

Setiap aturan menghasilkan satu pertanyaan dan alasannya. Admin bisa mencentang, menambah, dan menyembunyikan pertanyaan.

| Kondisi | Pertanyaan |
|---|---|
| Kolom penting kosong, "Belum tahu", atau "Butuh saran" | Tanyakan kolom tersebut |
| Budget ≤ 5 jt dan 3 layanan, atau < 1 jt dan ≥ 2 layanan | Mana yang paling mendesak? Bisa bertahap? |
| Ada cetak dan deadline < 30 hari | Tanggal untuk desain jadi atau barang sudah tercetak? |
| Ada cetak dan halal belum terbit | Kapan sertifikat diperkirakan terbit? |
| ≥ 8 konten per bulan dan foto belum siap | Perlu sesi foto produk? |
| Gaya Tradisional dan slider Modern ≥ 70 | Bagian mana yang tetap tradisional? |
| Minimalis dan Berani/Ceria dipilih bersamaan | Mana yang lebih utama? |
| Pemutus bukan klien sendiri | Bisakah mereka ikut meeting? |
| "Belum ada" materi, tetapi ada file terunggah | File ini untuk apa? |

Angka ambang di atas adalah tebakan awal. Sesuaikan setelah beberapa brief nyata masuk.

## Arsitektur

- Next.js App Router dan TypeScript. Zod memvalidasi di browser dan server dari definisi yang sama.
- **Satu skema form** (`lib/form/schema.ts`) menjadi sumber untuk tampilan, validasi, ringkasan, dan daftar celah. Menambah pertanyaan cukup di satu tempat.
- Jawaban disimpan sebagai JSONB dengan `schema_version`, supaya brief lama tetap terbaca ketika pertanyaan berubah.
- Halaman klien tidak pernah mengakses database langsung. Server memeriksa token, lalu membaca satu brief.
- File diunggah langsung dari browser ke Supabase Storage dengan signed URL, karena batas bawaan isi permintaan Vercel Functions adalah 4,5 MB.
- Email dikirim melalui penyedia seperti Resend. Kegagalan email tidak menggagalkan pengiriman brief; email dicoba ulang dan ditandai di dashboard.

### Data

| Tabel | Kolom utama |
|---|---|
| `clients` | nama, wa, created_at |
| `briefs` | client_id, nama_usaha, status, answers, schema_version, revision, current_step, submitted_at, locked, next_follow_up, notes |
| `brief_links` | brief_id, token, expires_at, revoked_at, started_at |
| `brief_versions` | brief_id, nomor, answers, submitted_at, consent_text, consent_at |
| `brief_files` | brief_id, path, nama_asli, ukuran, mime, deleted_at |
| `brief_questions` | brief_id, rule_key, teks, alasan, selesai, tersembunyi |
| `brief_events` | brief_id, jenis, waktu |
| `settings` | nama studio, WA, rentang budget, template pesan |

### Keamanan

- Token minimal 128 bit acak. Token disimpan agar link bisa disalin ulang; tabelnya hanya bisa dibaca server dan admin.
- RLS aktif di semua tabel, tanpa akses anonim. Pendaftaran akun publik dimatikan.
- Halaman klien memakai `noindex` dan `Referrer-Policy: no-referrer`; token tidak dicatat di analytics.
- Bucket privat; admin membuka file lewat signed URL singkat. Server memeriksa jumlah, ukuran, dan isi file. SVG ditolak karena bisa memuat skrip.
- Pembatasan jumlah permintaan untuk simpan, unggah, dan login.
- Teks privasi menjelaskan tujuan, lama penyimpanan, dan cara meminta penghapusan. Teks privasi dan persetujuan contoh sebaiknya diperiksa orang yang paham hukum.

## Kasus khusus

| Kasus | Penanganan |
|---|---|
| WhatsApp mengambil pratinjau link | Tidak dihitung sebagai "dibuka". Status berubah setelah klien menekan "Mulai isi brief" |
| Partner mengisi di perangkat lain | Setiap simpan membawa nomor `revision`. Jika sudah berubah, tampilkan pilihan, jangan menimpa |
| Internet putus | Simpan salinan di browser, tampilkan "Belum tersimpan", lalu coba lagi |
| Tombol kirim ditekan dua kali | Pengiriman hanya diproses sekali |
| Link kedaluwarsa saat mengisi | Draft tetap aman; admin memperpanjang link yang sama |
| Layanan dibatalkan setelah detailnya diisi | Detail disimpan di draft, tetapi tidak ikut dikirim |
| Unggahan gagal | Coba ulang per file; bagian lain tetap bisa diisi |
| Foto HEIC dari iPhone | Ubah ke JPEG di browser; jika gagal, minta JPG |
| Link Drive masih privat | Tampilkan pengingat akses; admin mengecek manual |
| Deadline sudah lewat | Tolak dengan pesan yang jelas |
| Admin membuka kunci | Versi terkirim disimpan dan perubahan ditandai pada kiriman berikutnya |
| Klien lama | Salin info usaha ke brief baru dan minta klien memeriksa ulang |
| Klien minta data dihapus | Hapus jawaban, versi, dan file sekaligus |

## Tradeoff dan biaya

- **Vercel:** paket Hobby ditujukan untuk penggunaan non-komersial, jadi siapkan paket Pro untuk studio. Periksa ketentuan dan harga saat deploy. Alternatif hemat adalah Cloudflare.
- **Supabase gratis:** 500 MB database, 1 GB file, dan proyek dijeda setelah seminggu tanpa aktivitas. Jeda berarti link klien mati. Paket Pro mulai US$25/bulan, tidak dijeda, dan memiliki backup harian 7 hari. Disarankan sejak klien nyata mulai masuk.
- **Tanpa akun klien:** pengisian lebih mudah, tetapi siapa pun yang memegang link dapat membuka brief sampai masa berlakunya habis.
- **Aturan tetap:** gratis dan mudah diperiksa, tetapi tidak memahami jawaban bebas. AI bisa ditambahkan nanti sebagai pilihan.
- **PDF lewat browser:** tanpa layanan tambahan, dengan hasil sedikit berbeda antar browser.

## Tahap pengerjaan

1. **Fondasi:** proyek, database, RLS, login, skema form, token desain dari mockup.
   Selesai jika pengguna anonim terbukti tidak bisa membaca tabel apa pun.
2. **Form klien:** 7 bagian, cabang, simpan otomatis, tinjau, kirim, kunci.
   Selesai jika draft bisa dilanjutkan di perangkat kedua tanpa kehilangan data.
3. **File:** unggah, hapus, coba ulang, pemeriksaan server.
   Selesai jika foto dari HP dan PDF 10 MB berhasil masuk.
4. **Dashboard:** pembuatan link, WhatsApp, daftar, status, follow up, detail brief, aturan celah.
   Selesai jika brief siap dibaca tanpa membuka database.
5. **Pelengkap:** email, cetak PDF, buka kunci, riwayat, retensi, pengaturan.
6. **Uji dan rilis:** 2–3 klien nyata, perbaiki pertanyaan yang sering dilewati, lalu deploy.

### Pengujian

- Unit: cabang form, validasi, dan setiap aturan celah.
- Integrasi: token salah, kedaluwarsa, dicabut; RLS; konflik revisi; kirim ganda.
- End-to-end di ukuran HP: membuat link sampai brief terbaca di dashboard.
- Aksesibilitas: keyboard, pembaca layar, kontras, dan target sentuh 44 px.

## Belum masuk versi pertama

Penawaran harga otomatis, WhatsApp API, ringkasan AI, banyak admin, form publik, dwibahasa, dan pertanyaan khusus untuk bidang selain kuliner.

## Yang masih dibutuhkan dari pemilik

- Nama studio, logo, dan nomor WhatsApp.
- Domain dan email penerima notifikasi.
- Konfirmasi rentang budget.
- Contoh karya sendiri jika kartu gaya ingin diganti.

## Sumber

- [Harga Supabase](https://supabase.com/pricing)
- [Batas Vercel Functions](https://vercel.com/docs/functions/limitations)
- [Paket Hobby Vercel](https://vercel.com/docs/plans/hobby)
