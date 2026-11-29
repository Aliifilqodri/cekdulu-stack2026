# cekdulu 📍

> cek dulu, baru berangkat.

pernah ke kelurahan terus ternyata blanko e-ktp habis? atau ke rumah pak rt malem-malem buat minta tanda tangan, eh orangnya lagi pergi?

cekdulu itu peta kondisi layanan di sekitar kita **saat ini**, dari rt sampai kelurahan. datanya dari laporan sesama warga, bisa lewat web atau cukup chat whatsapp.

dibikin buat **stack 2026** (case 2: stronger communities and everyday services) sama tim **bakmi bangka pedas 2**.

**english tl;dr:** cekdulu is a live, resident-verified map of local public services (rt offices and kelurahan) in jakarta. residents check status before they go, and report what they see, through a web app or a whatsapp bot.

---

## fitur yang udah jalan

- **peta live**: lokasi rt, kelurahan, dll. dengan status (buka, antre, tutup, belum dicek), filter kategori, update realtime lewat websocket
- **detail lokasi**: jam layanan, kondisi sekarang, syarat dokumen, tanya jawab warga (pengurus rt bisa jawab resmi)
- **lapor kondisi**: login pakai nomor whatsapp (otp), pilih kondisi + perkiraan antrean + catatan
- **verifikasi berlapis**: 1 nomor = 1 akun, bobot laporan (warga 1, pelapor terpercaya 2, pengurus 3), status terkonfirmasi kalau bobot ≥ 3, laporan kedaluwarsa otomatis 2 jam (redis ttl)
- **riwayat & profil**: riwayat laporan, progres pelapor terpercaya, lokasi favorit, notifikasi wa
- **panel pengurus rt** (role `pengurus_rt`): atur jam tanda tangan, jawab pertanyaan warga
- **bot whatsapp**: cek status, lapor, menu pengurus rt, tahan salah ketik, bisa nyambung ke nomor wa asli (mode `baileys`)

## struktur

```
apps/web         web next.js 14 + leaflet (peta, detail, lapor, profil, panel rt)
apps/api         rest api express + socket.io (dokumentasi swagger di /api/docs)
apps/bot         bot whatsapp (simulation, cloud_api, baileys)
packages/db      mikro-orm + postgresql: skema, entity, data demo
packages/shared  tipe & logika yang dipake bareng
docs/            kontrak api, cara kerja tim, daftar tugas
```

## cara jalanin

butuh node 20+, postgresql, sama redis (bisa lokal atau cloud kayak neon + upstash).

```bash
npm install
cp .env.example .env      # isi DATABASE_URL, REDIS_URL, dll
npm run db:sql            # bikin tabel
npm run db:seed           # isi data demo kebon jeruk

npm run dev:api           # http://localhost:4000 (cek: /api/v1/health)
npm run dev:bot           # http://localhost:4001
npm run dev:web           # http://localhost:3000
```

di mode development, kode otp juga ditampilin di layar (`devOtp`) biar gampang dites tanpa wa. buat nyambung bot ke whatsapp asli, liat [`apps/bot/README.md`](apps/bot/README.md).

## akses demo

- web: https://cekdulu.rafiikhwan.my.id (server demo sementara, bisa offline kalau servernya lagi mati)
- data yang tampil itu data demo di sekitar kebon jeruk, jakarta barat

## yang belum beres

- hosting permanen (api sekarang masih jalan di server sementara)
- otp di web masih ditampilin di layar (mode dev); pengiriman lewat wa udah ada di kode, tinggal dinyalain di production
- upload foto bukti laporan (baru ada di desain figma)
- uji coba lapangan bareng 1 rw di jakarta

## referensi & bantuan ai

library utama: next.js, react-leaflet + openstreetmap, express, socket.io, mikro-orm, postgresql, redis (ioredis), baileys.

bantuan ai (sesuai aturan handbook stack 2026): kami pakai claude (anthropic) buat bantu bikin mockup ui awal, kerangka repo, adapter bot whatsapp mode baileys, balasan bot, debug koneksi database, dan sebagian editing video demo. alur aplikasi, fitur, arah desain, sama keputusan teknis kami yang nentuin, dan semua hasil ai kami cek dan revisi sendiri.

## tim

| siapa | ngapain |
|---|---|
| moh. aliiffil qodri vanoza araby (alip) | ketua tim, fullstack developer, ui/ux |
| rafi ikhwan purnama | backend & whatsapp bot engineer |
| jordan steven | riset, validasi pengguna, proposal |
| inggriani sudirman | video demo, administrasi |
