# Laporan Analisis Singkat
## Virtual Multimedia Laboratory: Immersive Learning with Generative AI

### 1. Latar Belakang dan Tujuan
Materi Multimedia Komputer mencakup konsep yang memiliki karakteristik visual dan dinamis, seperti representasi gambar, tipografi, gelombang audio, frame video, dan gerak animasi. Penyajian melalui teks atau slide saja dapat membatasi kesempatan mahasiswa untuk mengamati dan memanipulasi representasi objek. Prototipe Virtual Multimedia Laboratory dirancang sebagai media eksplorasi mandiri berbasis objek 3D yang dilengkapi latihan pembelajaran.

Tujuan produk adalah membantu mahasiswa mengeksplorasi lima elemen multimedia, melakukan manipulasi objek 3D, dan menguji pemahaman melalui latihan yang dapat dihasilkan oleh Generative AI.

### 2. Justifikasi Pemilihan Media
**VR/visualisasi 3D.** Ruang 3D dipilih karena objek multimedia dapat diamati dari berbagai sudut dan dimanipulasi melalui rotasi serta perubahan skala. Representasi ini relevan untuk memperjelas konsep bentuk, struktur, dan gerak. Aplikasi menyediakan lima laboratorium: Image Lab, Text Lab, Audio Lab, Video Lab, dan Animation Lab. Tampilan 3D dapat dijelajahi melalui mouse atau layar sentuh. Tombol WebXR disediakan untuk perangkat dan browser yang mendukung immersive VR.

**Generative AI.** GenAI digunakan untuk membuat variasi soal pilihan ganda berdasarkan materi dan tingkat kesulitan yang dipilih. AI juga menghasilkan penjelasan jawaban. Dengan demikian, AI bukan hanya chatbot, melainkan bagian dari aktivitas asesmen formatif. Tanpa API key, aplikasi menampilkan soal contoh lokal untuk demonstrasi; generasi langsung memerlukan Gemini API key.

### 3. Mekanisme Interaksi
1. Pengguna memilih salah satu laboratorium.
2. Pengguna mengeksplorasi objek 3D dengan drag untuk memutar, scroll untuk zoom, dan klik objek untuk memilihnya.
3. Pengguna dapat menekan tombol putar, perbesar, dan reset.
4. Pengguna membaca ringkasan materi serta petunjuk eksplorasi.
5. Pengguna memilih tingkat kesulitan dan meminta latihan.
6. Pengguna menjawab salah satu dari empat pilihan. Aplikasi menampilkan umpan balik benar/salah beserta penjelasan.

Titik interaksi aktif meliputi pemilihan laboratorium, pemilihan objek, manipulasi rotasi/skala, pemilihan tingkat kesulitan, dan menjawab latihan.

### 4. Implementasi Generative AI
Aplikasi mengirim prompt berisi topik, ringkasan materi, dan tingkat kesulitan ke Gemini API. Model diminta menghasilkan satu soal pilihan ganda dalam format JSON yang terdiri atas pertanyaan, empat opsi, indeks jawaban benar, dan penjelasan. Aplikasi memvalidasi struktur respons sebelum menampilkannya. Jika permintaan gagal atau API key tidak tersedia, sistem menggunakan soal contoh lokal agar demonstrasi tetap berjalan.

API key dimasukkan langsung oleh pengguna pada sesi browser dan tidak disimpan oleh aplikasi. Untuk penerapan publik, API key sebaiknya dipindahkan ke backend/proxy yang aman dan diberi pembatasan kuota.

### 5. Durasi Pembelajaran
Skenario penggunaan dirancang sekitar 15–20 menit:
- Orientasi dan memilih laboratorium: 2 menit.
- Eksplorasi objek 3D: 5–7 menit.
- Membaca konsep: 2–3 menit.
- Membuat dan menjawab latihan: 4–6 menit.
- Refleksi hasil: 1–2 menit.

### 6. Ketercapaian Ketentuan Produk
| Ketentuan | Implementasi prototipe |
|---|---|
| AR atau VR/3D | Visualisasi 3D eksploratif dan tombol WebXR VR |
| Integrasi GenAI fungsional | Generasi soal dan penjelasan melalui Gemini API |
| Minimal 3 interaksi | Pemilihan lab/objek, rotasi, zoom/skala, pilihan jawaban |
| Durasi 15–20 menit | Skenario belajar terstruktur |
| Produk clickable dan berfungsi | Aplikasi web interaktif, bukan mock-up statis |

### 7. Batasan dan Pengembangan
Mode VR bergantung pada perangkat, browser, dan hosting HTTPS yang mendukung WebXR. Scene 3D memerlukan koneksi internet untuk memuat pustaka Three.js. Penggunaan GenAI langsung memerlukan API key dan akses internet. Sebelum digunakan dalam pembelajaran, prototipe perlu diuji pada perangkat mahasiswa, diperiksa kesesuaian isi oleh dosen, dan dievaluasi melalui uji fungsi serta umpan balik pengguna.

### 8. Kesimpulan
Virtual Multimedia Laboratory menggabungkan eksplorasi objek 3D, interaksi manipulatif, dan latihan yang dapat dibuat oleh Generative AI. Produk ini dapat menjadi media pendamping pembelajaran Multimedia Komputer untuk membantu mahasiswa mempelajari elemen multimedia secara lebih aktif dan mandiri.
