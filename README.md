# Lei Editor 🎮

App Windows buat ngubah rekaman PvP FiveM jadi video vertikal (9:16) yang siap diupload ke TikTok. Tinggal masukin video, dia cariin momen kill kamu, terus dipotongin otomatis.

## Bisa ngapain aja?

- Auto cut momen kill kamu (lobby dan kematian di-skip)
- Ubah video 16:9 jadi vertikal, lengkap sama scoreboard, killfeed, list pemain, dan HP bar
- Geser, resize, dan crop tiap elemen sesukamu
- Preview langsung ada suaranya
- Tambah atau kurangi durasi klip
- Gabungin beberapa klip jadi satu video
- Simpan preset buat tiap server
- Update langsung dari dalam app

## Cara pasang

1. Download **LeiEditor.exe** dari [halaman rilis](https://github.com/fisco731/lei-editor/releases/latest).
2. Taruh di folder biasa, misalnya `D:\LeiEditor`. Jangan di Program Files.
3. Dobel klik. Udah, nggak perlu install apa-apa lagi.

Kalau muncul peringatan Windows (SmartScreen), klik **More info → Run anyway**. Itu karena app-nya belum punya tanda tangan digital. Pastiin aja download-nya dari link di atas.

Pertama kali dibuka emang agak lama, sabar ya.

## Cara pakai

1. Pilih **canvas** (ukuran video hasil).
2. Klik **Pilih video**. Boleh lebih dari satu.
3. Isi **nama in-game** kamu, tanpa rank/tag.
4. Klik **START**, tunggu sampai klipnya nongol.
5. Klik klipnya buat preview. Hapus centang yang nggak mau dipakai.
6. Atur tampilan kalau perlu.
7. Klik **EXPORT**, pilih folder, beres.

## Atur tampilan

| Mau ngapain | Caranya |
|---|---|
| Pindahin elemen | Drag kotaknya |
| Gedein/kecilin elemen | Tarik pojok kanan bawah, atau scroll di atas kotaknya |
| Geser video | Drag area di luar kotak |
| Zoom video | Scroll di luar kotak |
| Potong/lebarin elemen | Ubah angka Kiri, Atas, Kanan, Bawah |
| Mundur/maju 5 detik | Tombol panah kiri/kanan |

Kalau udah pas, ketik nama di **Preset** terus klik **Simpan**.

## Kalau ada masalah

**Nggak ada kill yang kedetek**
Cek lagi nama in-game-nya. Kalau killfeed-nya nggak kebaca, pilih elemen **Killfeed**, klik **Pilih area dari video asli**, terus klik START lagi.

**Posisi HUD berantakan**
Atur areanya lewat **Pilih area dari video asli**, terus simpan jadi preset.

**Export pakai CPU padahal punya GPU**
Biasanya gara-gara driver lama. Update dulu driver GPU-nya.

**CPU tetap tinggi padahal pakai GPU**
Normal. GPU cuma bantu encode, nyusun gambarnya tetap di CPU.

## Yang perlu kamu tahu

- Buat Windows 10 atau 11.
- Paling pas pakai rekaman 16:9, minimal 1080p.
- Posisi bawaan dibuat buat satu jenis HUD. Server lain mungkin perlu diatur ulang.
- Deteksi kill nggak selalu 100% akurat, jadi cek dulu klipnya sebelum upload.
- Settingan disimpan di `settings.json` di sebelah file exe. Jangan dihapus kalau nggak mau reset.

## Update

Kalau ada versi baru, bakal muncul pop-up pas app dibuka. Klik **Yes**, nanti app download, restart, dan langsung pakai versi terbaru. Bisa juga klik **Cek update**.

---

Copyright © 2026 by @lei_fisco
