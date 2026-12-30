# Senarin Aja

Alat musik yang dimainkan di udara. Kamera laptop melacak kedua tangan, lalu senar bercahaya di layar berbunyi saat disabet dengan jari.

**Coba langsung:** https://kaikids.github.io/senarin-aja/

> Ganti `USERNAME` dengan username GitHub kamu, dan sesuaikan nama repo kalau berbeda.

## Fitur

- Melacak dua tangan sekaligus, 21 titik per tangan
- Tiga mode: Senar bebas, Gitar, dan Acapella
- Makin cepat sabetannya, makin keras bunyinya
- Senar bergetar, percikan cahaya, dan panel data pelacakan langsung
- Bisa dimainkan pakai mouse kalau tidak ada kamera
- Satu file HTML, tanpa instalasi

## Cara main

1. Buka halamannya di Chrome atau Edge.
2. Tunggu tulisan "Pelacak tangan siap". Unduhan pertama sekitar 17 MB.
3. Pilih **Mode** di kiri bawah.
4. Klik **Nyalakan kamera** dan izinkan, atau klik **Main pakai mouse**.

### Senar bebas

| Gerakan | Hasil |
| --- | --- |
| Cubit jempol dan telunjuk di kedua tangan, tarik, lalu lepas | Membuat senar baru, maksimal 8 |
| Sabet senar dengan telunjuk | Memetik senar |
| Cubit ujung senar, lalu geser | Memindahkan senar |
| Pendekkan senar sampai habis | Menghapus senar |

Senar yang lebih pendek bernada lebih tinggi. Pilihan nada: mirip pelog, pentatonik minor, pentatonik mayor, dan hirajoshi.

### Gitar

Enam senar dengan stem standar (E A D G B E). Tahan telunjuk kiri di kotak chord, lalu genjreng dengan telunjuk kanan. Senar yang redup memang tidak dibunyikan di chord itu.

### Acapella

Empat suara: sopran, alto, tenor, dan bas. Nadanya mengikuti chord yang dipilih. Sabetan pelan berbunyi "uu", sabetan cepat berbunyi "aa".

### Tombol chord

Berlaku di mode Gitar dan Acapella.

| Tombol | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 0 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Chord | C | D | E | F | G | A | Am | Dm | Em | Bm |

## Menjalankan sendiri

**Di laptop:** unduh `index.html`, lalu buka dengan Chrome atau Edge. Perlu internet untuk memuat pelacak tangan.

**Di GitHub Pages:** buka **Settings → Pages**, pilih branch **main** dan folder **/ (root)**, lalu **Save**.

Kalau dipasang di hosting lain, alamatnya harus HTTPS. Browser memblokir kamera di alamat HTTP biasa, kecuali `localhost`.

## Kalau ada masalah

| Masalah | Solusi |
| --- | --- |
| Kamera tidak menyala | Izinkan kamera lewat ikon di kolom alamat, dan tutup aplikasi lain yang memakai kamera |
| Petikan sering tidak terbaca | Naikkan **Sensitivitas** dan cari tempat yang lebih terang |
| Senar berbunyi sendiri | Turunkan **Sensitivitas** |
| Gerakan patah-patah | Tutup tab lain dan pastikan akselerasi perangkat keras di browser aktif |
| Pelacak tangan gagal dimuat | Cek koneksi internet, lalu klik **Nyalakan kamera** lagi |

## Teknologi

- [MediaPipe Hand Landmarker](https://ai.google.dev/edge/mediapipe/solutions/vision/hand_landmarker) untuk melacak tangan
- Web Audio API untuk suara: sintesis Karplus-Strong untuk senar dan gitar, sintesis formant untuk acapella
- Canvas 2D untuk senar dan percikan
- HTML, CSS, dan JavaScript tanpa framework

## Privasi

Gambar kamera diproses di browser dan tidak dikirim ke server mana pun. Halaman ini mengunduh pelacak tangan dari jsDelivr dan Google, serta font dari Google Fonts.

## Lisensi

© 2026 Aziz Prasetyo. Dirilis dengan [lisensi MIT](LICENSE).

Kamu boleh memakai, mengubah, dan menyebarkan proyek ini, termasuk untuk komersial, selama pemberitahuan hak cipta dan teks lisensinya tetap disertakan.

MediaPipe adalah milik Google dengan lisensi Apache 2.0 dan tidak termasuk dalam lisensi di atas.
