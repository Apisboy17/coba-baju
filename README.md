# Coba Baju

Web app coba baju virtual dan styling: upload foto atau pilih model contoh, pilih baju dari katalog, lihat pratinjau try-on, simpan outfit favoritmu.

**Demo live:** https://apisboy17.github.io/coba-baju/
**Repo:** https://github.com/Apisboy17/coba-baju

Dibuat untuk hackathon **HackTheFashion Global'26** (Devpost).

## Yang bisa dilakukan

- **Upload foto sendiri** — jadikan fotomu model try-on, atau pilih salah satu dari 2 model contoh (manekin SVG).
- **Katalog 8 baju** — kemeja, kaos, jaket denim, hoodie, dress, jeans, rok, blazer — lengkap dengan harga Rupiah dan filter berdasarkan kategori (Atasan, Bawahan, Dress, Jaket).
- **Coba Pakai** — pilih satu atau beberapa item, lihat pratinjau try-on dan total harga outfit.
- **Saran Outfit** — 3 preset kombinasi satu ketukan: Kasual Sehari-hari, Formal Santai, Hangout Ceria.
- **Simpan Outfit** — simpan kombinasi favorit (tersimpan di browser, localStorage) dan muat lagi kapan saja.
- **Pengaturan API** — kolom URL proxy untuk integrasi API try-on (Clothsy) di masa depan.

## Status: Mode Demo

Aplikasi saat ini berjalan dalam **mode demo**: pratinjau try-on adalah simulasi (model + kartu item yang dipilih). Integrasi AI try-on (Clothsy API) akan diaktifkan setelah kunci API diterima — kuncinya **tidak pernah** disimpan di aplikasi atau repo ini.

## Cara menjalankan

Tidak perlu instalasi apa pun:

1. Buka `index.html` di browser, atau buka demo live di atas.
2. Pilih model (upload foto atau model contoh).
3. Pilih baju dari katalog, tekan "Coba Pakai".
4. Simpan outfit favoritmu dengan "Simpan Outfit".

## Integrasi Clothsy (rencana)

Saat kunci API Clothsy tersedia, integrasi dilakukan lewat **server proxy** (bukan dari browser langsung), supaya kunci tidak pernah terlihat di kode atau repo publik. URL proxy dimasukkan lewat kolom "URL Proxy API" di bagian Pengaturan API aplikasi. Alurnya: aplikasi kirim foto model + item yang dipilih ke proxy → proxy memanggil Clothsy API dengan kunci → hasil try-on ditampilkan di panel pratinjau.

## Teknologi

- HTML + CSS + JavaScript dalam satu file (`index.html`)
- Ilustrasi baju: SVG inline
- Penyimpanan outfit: localStorage (di browser pengguna)
- 100% jalan di browser — tanpa server, tanpa build step, tanpa dependensi, tanpa login

## Lisensi

MIT
