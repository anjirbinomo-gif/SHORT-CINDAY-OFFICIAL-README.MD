# SHORT-CINDAY-OFFICIAL-README.MD
Buat script Python (FFmpeg + Pillow) yang mengedit file di folder input/
menjadi output/final.mp4 dengan spesifikasi berikut.
VIDEO (KANGGURU BOXING) editan video seperti gaya video referensi 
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

EFEK SUARA LUCU (dari folder sfx/)
- Pasang sesuai momen: boing untuk lompatan, bonk untuk pukulan atau
  tendangan, vine boom untuk kejutan, record scratch untuk jeda hook,
  jangkrik untuk momen hening, ketawa setelah punchline.
- Tambahkan bunyi pop setiap kartu komentar muncul.
- Maksimal 1 efek tiap 3 detik. Volume di bawah suara narasi.

MEME KOCAK (dari folder meme/)
- Sisipkan 3-5 meme di punchline, durasi 0,5-1,5 detik.
- Tampil dengan animasi pop atau zoom cepat, disertai efek suara.
- Jangan menutupi subtitle atau momen utama video.
- Jangan pakai meme atau efek lucu pada momen sedih atau cedera serius.

PENUTUP (2-3 detik terakhir)
- Footage digelapkan, logo besar di tengah.

ATURAN
- Ikuti bagian "Aturan kunci" di README.md. Jangan edit README.md.
- Posisi dan waktu semua elemen diatur lewat config.yaml.
- Jangan membuat komentar atau angka pengikut palsu.
- Jika ada file opsional yang tidak tersedia, lewati elemennya.
