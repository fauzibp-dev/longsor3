# Smart Landslide Monitoring System — Liquid Glass Edition

Project web monitoring longsor berbasis ESP32, Firebase Realtime Database, dan Supabase-ready. Tampilan sudah dibuat lebih modern dengan gaya liquid glass, dashboard sensor lengkap, grafik realtime, kontrol alarm, panel admin, ekspor CSV, serta schema Supabase.

## Isi folder

- `index.html` — struktur website final.
- `style.css` — desain liquid glass responsive.
- `script.js` — integrasi Firebase, kontrol alarm, admin panel, chart, log, dan Supabase optional.
- `supabase-schema.sql` — tabel dan policy Supabase untuk log sensor dan perintah device.
- `vercel.json` — konfigurasi sederhana untuk deploy static di Vercel.
- `index-original.html`, `style-original.css`, `script-original.js` — backup file awal.

## Fitur yang ditambahkan

1. UI liquid glass dengan aurora background, glass card, hero dashboard, dan visual lereng.
2. Monitoring realtime: soil, tilt, sumbu X/Y/Z, alarm, status koneksi, risk score, dan stabilitas.
3. Grafik realtime untuk tilt, soil, dan risk score.
4. Riwayat monitoring dengan pencarian, penyimpanan lokal browser, clear log, dan export CSV.
5. Tombol kendali ESP32: `Mute Alarm` dan `Aktifkan Alarm` tetap menulis ke Firebase path `mute` agar kompatibel dengan project sebelumnya.
6. Admin panel dengan PIN, pengaturan threshold, nama stasiun, lokasi, mode demo, sirine browser, dan publish config ke Firebase.
7. Supabase-ready untuk backup log, realtime table, dan device command.

## Cara menjalankan lokal

Karena `script.js` menggunakan ES module dari CDN, jalankan dengan server lokal, bukan langsung membuka file HTML.

```bash
python -m http.server 3000
```

Lalu buka:

```text
http://localhost:3000
```

## Admin panel

Klik tombol **Admin** di kanan atas.

Default PIN:

```text
admin123
```

Sebelum deploy publik, ganti nilai ini di `script.js`:

```js
const ADMIN_PIN = "admin123";
```

Catatan: PIN frontend hanya cocok untuk demo/prototype. Untuk produksi, gunakan autentikasi beneran di Supabase/Firebase.

## Firebase

Konfigurasi Firebase dari file awal sudah dipertahankan di `script.js`, termasuk `apiKey`, `databaseURL`, dan path kontrol alarm.

Data yang dibaca bisa berbentuk root sederhana seperti:

```json
{
  "soil": 3127,
  "tilt": 13.61,
  "x": 4.98,
  "y": 8.63,
  "z": -2.31,
  "status": "BAHAYA",
  "mute": false
}
```

Tombol alarm menulis ke:

```text
/mute
/commands/alarmMuted
/commands/updatedAt
```

Jadi ESP32 lama yang membaca `/mute` tetap bisa jalan.

## Supabase setup

1. Buat project Supabase.
2. Buka SQL Editor.
3. Jalankan isi file `supabase-schema.sql`.
4. Supabase sudah dikonfigurasi di `script.js` memakai URL dan publishable key yang diberikan. Kalau ingin mengganti project Supabase lain, ubah bagian ini:

```js
const SUPABASE_URL = "https://PROJECT_ID.supabase.co";
const SUPABASE_ANON_KEY = "ANON_PUBLIC_KEY";
```

5. Pilih mode data:

```js
const DATA_SOURCE = "hybrid";
```

Pilihan mode:

- `firebase` — hanya realtime dari Firebase.
- `supabase` — realtime dari tabel Supabase `sensor_readings`.
- `hybrid` — Firebase tetap jalan, Supabase juga siap untuk realtime/log.

## Deploy ke Vercel

1. Upload folder ini ke repository GitHub.
2. Import repository di Vercel.
3. Framework preset: **Other** atau static.
4. Build command: kosongkan.
5. Output directory: kosongkan / root.
6. Deploy.

## Catatan keamanan penting

- Firebase config dan Supabase anon key memang terlihat di frontend. Itu normal untuk frontend, tapi rules/RLS harus diamankan.
- Policy di `supabase-schema.sql` dibuat longgar agar demo cepat jalan. Untuk produksi, batasi insert/update hanya untuk user/device yang terotorisasi.
- Kalau ESP32 nanti benar-benar pindah dari Firebase ke Supabase, firmware ESP32 perlu diubah agar insert data ke tabel `sensor_readings` atau melalui API/backend bridge.
