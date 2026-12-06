# Virtual Multimedia Laboratory

Prototipe media pembelajaran 3D interaktif untuk mata kuliah Multimedia Komputer.

## Menjalankan
1. Ekstrak ZIP.
2. Jalankan server lokal dari folder ini, misalnya `python -m http.server 8000`.
3. Buka `http://localhost:8000` pada browser modern.
4. Pilih Image, Text, Audio, Video, atau Animation Lab. Drag untuk memutar tampilan, scroll untuk zoom, klik objek, lalu gunakan kontrol.
5. Untuk mode VR, gunakan browser/perangkat WebXR yang kompatibel dan hosting HTTPS (atau localhost bila didukung).

## Generative AI
- Tombol latihan menyediakan soal contoh lokal tanpa API key agar demo tetap dapat digunakan.
- Untuk generasi soal langsung, masukkan Gemini API key pada kolom AI Learning Coach. Key hanya berada di memori halaman dan tidak disimpan.
- Untuk penggunaan publik/produksi, jangan menanam API key pribadi di file frontend. Gunakan backend/proxy dengan autentikasi dan pembatasan kuota.

## Catatan
- Scene 3D menggunakan Three.js dari CDN sehingga membutuhkan koneksi internet.
- Mode VR memerlukan dukungan WebXR dari browser dan perangkat. Pada perangkat yang tidak mendukung VR, eksplorasi 3D tetap berfungsi dengan mouse/touch.
- Prototipe ini merupakan demonstrator pembelajaran, bukan pengganti evaluasi ahli atau pengujian pengguna.
