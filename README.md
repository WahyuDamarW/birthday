# Birthday Web - Klik untuk Tiup Lilin

**Cara pakai:**
1. Ekstrak ZIP ini.
2. Buka `index.html` di browser (Chrome/Edge/Firefox).

**Flow:**
- Klik lilin → api mati, musik mulai, confetti keluar.
- Kue fade/zoom → Ucapan muncul di tengah layar.

**Kustomisasi cepat (di `index.html`):**
- Ubah teks ucapan: cari elemen dengan id `message`.
- Ganti warna latar: properti `body { background: ... }` dan perubahan akhir di `document.body.style.background` di JS.
- Ganti musik: ubah `src` pada `<audio id="birthdaySong" ...>` ke file/URL lagu “Happy Birthday”.
- Keamanan autoplay: beberapa browser butuh interaksi. Jika gagal, tombol “Putar Musik” akan muncul otomatis.

**Catatan:**
- Efek confetti memakai CDN `canvas-confetti`. Pastikan internet aktif saat membuka halaman agar efeknya muncul.
