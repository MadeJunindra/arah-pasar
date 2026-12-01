# Arah Pasar

Aplikasi analisa pasar: arah bullish/bearish, saran BUY/SELL, level entry, stop loss, dan TP,
ditambah kalender berita Forex Factory.

## Menjalankan

1. Pasang Node.js 18 atau lebih baru dari https://nodejs.org
2. Windows: klik dua kali `start.bat`. Mac/Linux: jalankan `./start.sh`
3. Browser terbuka di http://localhost:3000

## Sumber data

- Kripto (BTC, ETH, SOL, dll): Binance, tanpa API key.
- XAU/USD, forex, saham AS: Twelve Data, butuh API key gratis. Tanpa key, emas memakai PAXG/USDT sebagai pengganti.
- Saham Indonesia (927 emiten bisa dicari): Twelve Data paket Pro (berbayar). Di paket gratis hanya PGAS yang terbuka.
- Berita: kalender mingguan Forex Factory.

Paket gratis Twelve Data dibatasi 8 permintaan per menit dan 800 per hari.
Simbol yang Anda tambahkan disimpan di browser, jadi daftarnya berbeda di tiap perangkat.

## Cara sinyal dihitung

Skor -100 sampai +100 dari lima faktor: tren EMA 20/50/200 (25), tren timeframe lebih besar (25),
struktur puncak-lembah (20), MACD (15), RSI (15). BUY jika skor >= 30 dan timeframe besar searah,
SELL jika <= -30. Stop loss 2 x ATR atau di balik swing terakhir; TP 1/2/3 pada 1x, 2x, 3x jarak stop loss.

Ini alat bantu, bukan nasihat keuangan.

## Memasang online (Vercel, gratis tanpa kartu)

1. Di vercel.com masuk dengan akun GitHub, klik **Add New > Project**, pilih repo ini, lalu **Deploy**.
2. Untuk XAU/USD asli, forex, dan saham: di Settings > Environment Variables tambahkan `TWELVEDATA_KEY`, lalu Redeploy.

Pada versi online, tombol Pengaturan dan tambah simbol dinonaktifkan supaya orang lain tidak bisa mengubahnya.

## Login (opsional)

Isi variabel `USERS` dengan format `nama:katasandi`, dipisah koma, misalnya `budi:Rahasia123,sari:Rahasia456`.
Nama hanya huruf kecil, angka, titik, garis bawah, atau strip. Kata sandi minimal 6 karakter dan tidak boleh berisi koma.

Satu akun hanya aktif di satu perangkat: login baru mengeluarkan sesi di perangkat sebelumnya.
Mengganti kata sandi di `USERS` juga mengeluarkan semua sesi akun itu.

Di Vercel, aturan satu perangkat butuh database sesi:
1. Di proyek Vercel buka **Storage**, pilih **Upstash** (Redis), buat database paket gratis, lalu **Connect** ke proyek ini.
2. Tambah variabel `USERS` di Settings > Environment Variables.
3. Redeploy.

Tanpa `USERS`, aplikasi terbuka untuk siapa saja yang tahu alamatnya.

## Halaman

- **Ringkasan**: arah semua instrumen di timeframe 4 jam, keyakinan, alasan utama, posisi pelaku besar (COT), dan risiko utama.
- **Analisa**: grafik live, sinyal, empat sudut analisa (teknikal, multi-timeframe, posisi pelaku besar, berita), rekam jejak.
- **Berita & reaksi**: kalender minggu ini dan reaksi emas/BTC yang diukur otomatis 15 menit dan 1 jam setelah rilis.
  Riwayat reaksi disimpan di database sesi (Upstash) supaya pola reaksi per jenis berita terkumpul dari minggu ke minggu.

Data COT diambil gratis dari CFTC (publicreporting.cftc.gov), diperbarui mingguan, untuk emas, EUR, GBP, dan JPY.
COT tidak dimasukkan ke skor sinyal: dalam uji pada emas, filter COT tidak menambah ketepatan.

## Strategi portofolio

Tiga strategi jangka panjang diuji dengan harga harian Binance sejak 2018/2021, dibandingkan dengan sekadar membeli lalu menahan.
Hasilnya ditampilkan apa adanya, termasuk strategi yang kalah dari pembandingnya.

## Riwayat reaksi per berita

Klik "Riwayat reaksi" di halaman Berita. Keputusan suku bunga AS (FOMC) punya riwayat sejak 2017 (jadwal resmi The Fed).
Berita lain dicatat otomatis sejak aplikasi dipasang (butuh database Upstash di Vercel agar tersimpan).

## Asisten AI

1. Buat API key di console.anthropic.com (berbayar per pemakaian).
2. Di Vercel: Settings > Environment Variables, tambah `ANTHROPIC_API_KEY`.
3. Opsional: `AI_DAILY_LIMIT` (bawaan 20 pertanyaan per pengguna per hari), `AI_MODEL` (bawaan `claude-opus-5-5`).
4. Redeploy.

Asisten membaca data aplikasi saat itu (sinyal 4 jam, berita besar, suasana pasar, COT emas) sebelum menjawab.
Untuk menjalankan di komputer, `start.bat` / `start.sh` memasang pustaka yang dibutuhkan otomatis (`npm install`).
