# Pantauan UGC Roblox

Web publik untuk memantau stok UGC limited gratis Roblox secara live.

- Katalog & info misi: dibaca live dari https://nannxyz.pages.dev/ (fallback snapshot `data.json`).
- Stok live: API ekonomi Roblox lewat cermin `economy.roproxy.com`, refresh otomatis tiap 5 menit + tombol Refresh.
- Gambar item: Roblox Thumbnails API (batch 50 asset/request) lewat cermin `thumbnails.roproxy.com`, fallback gambar katalog, lalu placeholder huruf.
- Fitur: pencarian, filter Tersedia/Habis/Hari ini, stok minimum, urutan paling baru/laris/stok tertipis, badge TERSEDIA/MENIPIS/HABIS, bar stok, tombol Main ke map, detail misi klaim, seksi Paling Laris, Semua Game, Panduan Cara Klaim, tanda Sudah Claim tersimpan di browser pengunjung.

Situs statis satu halaman (`index.html` + `data.json`), di-hosting gratis di GitHub Pages. Tidak berafiliasi dengan Roblox Corporation.
