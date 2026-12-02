# HistoriLens (three.js + WebXR Hit Test)

## Alur halaman
index.html → direktori.html → detail.html?id=… → ar.html?id=…
index.html → audio-list.html → audio.html?id=… → ar.html?id=…

## Isi aset
- `models/<id>.glb`: model fosil dari Blender (File → Export → glTF 2.0, format .glb). Usahakan < 10 MB.
- `img/<id>.jpg`: gambar 2D
- `audio/<id>.mp3`: narasi
- Tambah/ubah data fosil di `js/data.js` (`panjang` = panjang asli dalam meter, buat Skala Asli 100%)

Kalau .glb belum ada, AR bakal nampilin kotak placeholder.

## Menjalankan
- WebXR wajib HTTPS. Upload ke GitHub Pages (Settings → Pages → branch main).
- Buka di Chrome Android yang sudah ada Google Play Services for AR.
- Tes lokal: `npx http-server -p 3000` lalu `ngrok http 3000`
- Debug: colok HP, buka `chrome://inspect` di laptop.
