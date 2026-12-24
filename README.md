# Lei Editor

Aplikasi Windows untuk memotong momen kill dari rekaman game dan mengubahnya jadi video vertikal (TikTok, Reels, Shorts).

## Fitur
- Auto cut momen kill berdasarkan killfeed
- Nama in-game bisa diisi manual
- Layout vertikal: scoreboard, killfeed, list pemain, dan HP bar
- Posisi, ukuran, dan crop elemen bisa diatur
- Gabung klip jadi satu video
- Musik latar dengan pengatur volume
- Preset per server
- Export mp4/mkv, pakai GPU atau CPU
- Cek update otomatis

## Download
Ambil `LeiEditor.exe` dari halaman [Releases](https://github.com/fisco731/lei-editor/releases/latest).

Taruh di folder yang bisa ditulis (misalnya Documents), karena pengaturan disimpan di `settings.json` di folder yang sama.

## Cara pakai
1. Pilih ukuran canvas.
2. Klik **Pilih video** (mp4, mkv, atau mov).
3. Isi nama in-game (boleh dikosongkan), lalu klik **START**.
4. Centang klip yang mau dipakai, atur durasi dan tampilannya.
5. Kalau mau, centang **Gabung jadi 1 video** atau pilih musik.
6. Klik **EXPORT**.

## Kalau kill tidak terdeteksi
Cek nama in-game. Kalau masih gagal, pilih **Killfeed** di "Elemen yang diatur", klik **Pilih area dari video asli**, tandai areanya, lalu klik START lagi.

## Menjalankan dari source
Butuh Windows, Python 3.9 ke atas, dan FFmpeg.

```
pip install opencv-python numpy pillow rapidocr onnxruntime-directml
python lei_editor.py
```

## Copyright
Copyright © 2026 by @lei_fisco
