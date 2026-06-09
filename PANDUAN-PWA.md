# Misi Sifir — Panduan PWA (pasang ke telefon)

Bundle ini ada **6 fail**. Semua mesti diletak dalam **folder yang sama** di GitHub Pages.

```
index.html              ← app utama (jangan tukar nama)
manifest.webmanifest    ← identiti app
sw.js                   ← service worker (offline + auto-kemaskini)
icon-192.png            ← ikon kecil
icon-512.png            ← ikon besar
apple-touch-icon.png    ← ikon iPhone
```

## Langkah pantas

1. **Muat naik** keenam-enam fail ke repo GitHub anda (folder akar repo, atau satu subfolder — asalkan semua bersama).
2. Aktifkan **Settings → Pages → Deploy from branch → main → /(root)**.
3. Tunggu pautan keluar, contoh: `https://namaanda.github.io/repo/index.html`
4. **Buka pautan itu di telefon** (Chrome di Android / Safari di iPhone).
5. **Android:** butang biru *"Pasang app ke telefon"* muncul sendiri di skrin utama app — tekan sahaja.
   **iPhone:** tekan butang *"Pasang ke skrin utama (iPhone)"* dalam app untuk panduan langkah Safari.

## Penting

- **Mesti HTTPS.** GitHub Pages memang HTTPS, jadi OK. PWA **tidak boleh** dipasang kalau fail dibuka terus (`file://`).
- **Offline:** selepas dibuka sekali (online), app berfungsi penuh tanpa internet.
- **Simpanan kekal:** rekod, bintang & peta galaksi tersimpan per peranti melalui penyimpanan pelayar.
- **Kemaskini app nanti:** bila anda tukar `index.html`, **naikkan nombor versi** dalam `sw.js` (tukar `misi-sifir-v1` → `v2`). Peranti pengguna akan refresh sendiri.

— by Cikgu Shahril
