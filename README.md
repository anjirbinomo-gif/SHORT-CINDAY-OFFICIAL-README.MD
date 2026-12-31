# SHORT-CINDAY-OFFICIAL-README.MD
Buat script Python (FFmpeg + Pillow) yang mengedit file di folder input/
menjadi output/final.mp4 dengan spesifikasi berikut.

FORMAT
- 9:16, 720x1280, 25 fps, H.264 + AAC.
- Durasi mengikuti voice.mp3. Jika tidak ada, ikuti video utama.
- Jika footage tidak memenuhi layar, isi area atas/bawah dengan
  footage yang sama, diperbesar dan di-blur.

ELEMEN TETAP
- logo.png kecil, semi transparan, di tengah atas sepanjang video.

HOOK (0-3 detik)
- Footage digelapkan di bagian bawah.
- Judul besar 3 baris, font tebal kapital, di tengah bawah:
  baris 1 kuning, baris 2 putih (paling besar), baris 3 merah,
  semua dengan outline gelap.

SUBTITLE
- Font bulat tebal (misalnya Fredoka Bold), putih, outline hitam tebal.
- Posisi tengah, sekitar 80% dari atas layar.
- Maksimal 2 baris, 3-5 kata per tampilan, sinkron dengan suara.
- Satu kata kunci per tampilan diberi warna kuning.

GERAK DAN POTONGAN
- Ganti shot atau zoom setiap 2-4 detik.
- Zoom in/out halus untuk menegaskan momen.
- Lingkaran kuning gaya coretan tangan untuk menyorot objek penting.

SEBUT AKUN SUMBER
- Saat narasi menyebut akun, tampilkan profil.png sebagai kartu
  berbingkai kuning di atas layar, dengan jumlah pengikut diperbesar.

BAGIAN KOMENTAR
- Tampilkan komentar asli satu per satu sebagai kartu gelap berbingkai
  kuning, di tengah layar, sesuai narasi.
- Komentar sebelumnya bergeser ke atas dan memudar.
- Komentar berupa stiker ditampilkan sebagai gambar di dalam kartu.

REAKSI
- Sisipkan karakter.png sekali atau dua kali: satu layar penuh dengan
  latar kertas kotak-kotak beraksen cipratan hitam-kuning, atau kecil
  di pojok kanan bawah.

PENUTUP (2-3 detik terakhir)
- Footage digelapkan, logo besar di tengah.

ATURAN
- Posisi dan waktu semua elemen diatur lewat config.yaml.
- Jangan membuat komentar atau angka pengikut palsu.
- Jika ada file opsional yang tidak tersedia, lewati elemennya.
