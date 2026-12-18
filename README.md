# FlowDub · Platform kerja dubbing RHS Studio

Prototipe platform kerja untuk studio dubbing microdrama China, dari video mentah sampai episode siap kirim. Dibuat untuk Tugas Akhir mata kuliah *Product Development for Media Intelligence & OTT Media* (Produksi Media, Vokasi UI).

> *Naskah dubbing yang pas sejak awal, bukan diperbaiki di booth.*

**Coba langsung:** **https://ndhiyo8.github.io/flowdub/** (tanpa daftar, tanpa instalasi). Klik **Coba demo**, lalu pilih peran.

> ⚠️ **DATA CONTOH.** Proyek A dan C fiktif. Proyek B memakai dialog 10 episode drama asli sebagai contoh, bukan proyek RHS Studio. Semua nama anggota tim fiktif. Isian tidak disimpan: semuanya kembali ke data contoh setiap halaman dibuka ulang.

## 1. Masalah dan keputusan

AI sudah mempercepat terjemahan naskah dubbing, tetapi naskah sering terlalu panjang atau terlalu pendek untuk durasi adegan dan gerak mulut. Masalah ini biasanya baru ketahuan saat recording, lalu memicu retake atau redub, padahal batas kirim hanya 9 hari.

**Kalimat keputusan.** *Lip-sync fitter* memutuskan baris mana yang harus dipendekkan atau dipanjangkan **sebelum naskah satu episode dikunci**, dibantu penanda durasi otomatis dan glossarium bersama.

## 2. Pengguna

Halaman depan adalah landing page produk. Tombol **Coba demo** membuka halaman pilih peran (simulasi, tanpa kata sandi). Setiap peran hanya melihat ruang kerjanya. Klik logo **FlowDub** untuk kembali ke beranda.

| Peran | Yang dikerjakan di FlowDub |
|---|---|
| PM | Unggah banyak video + SRT sekaligus, jumlah episode dan durasi terhitung otomatis, bagi tim per rentang episode, masukkan glossarium Mandarin dari klien, pantau Project Tracking |
| Translator & adaptor | Sunting draf AI per baris sambil menonton video, tulis nama tokoh versi Indonesia di Glossarium, serahkan ke fitter |
| Lip-sync fitter | Cocokkan kalimat dengan durasi lewat penanda Pas / Kepanjangan / Kependekan, cek nama, kunci naskah final |
| Scripting | Tonton video per episode di Glossarium, potret tokoh, pilih dubber, tambah figuran; tandai tokoh per baris (dubber terisi otomatis) |
| Operator recording, Mixing, QC, Finishing | Lembar recording, retake, catatan redub, mixing, subtitle |
| Pimpinan studio | Progres semua proyek, skor mutu naskah, biaya |

Menu **Settings** (ikon roda gigi di kanan atas) mengatur tema **Sistem / Terang / Gelap** dan bahasa **Indonesia / English**. Nama tools tetap English di kedua bahasa; isi naskah (dialog, nama tokoh, judul proyek, chat) tidak diterjemahkan.

Setiap peran punya **Tugas Saya** (daftar pekerjaan + notifikasi serah-terima) dan **SOP Journey** (langkah kerja berurutan). **Chat** dibagi per room: Umum untuk semua tim dan room PM untuk tiap tim. Peran lain bisa dihubungi dengan tag `@peran`, dan yang di-tag mendapat notifikasi.

## 3. Arsitektur

```
index.html (satu berkas, di-hosting GitHub Pages)
 ├─ HTML + CSS (font sistem, tanpa CDN)
 └─ JavaScript murni
     ├─ seed()    → data contoh, dimuat setiap halaman dibuka
     ├─ state S   → seluruh data hidup di memori tab browser
     ├─ render()  → menyusun tampilan dari state
     └─ rumus     → penanda durasi, cek nama, skor mutu, jadwal 9 hari
```

- **Tanpa server, tanpa database, tanpa API key.** Semua berjalan di browser pengguna. Isian demo tidak pernah mengubah file di repo.
- Video dan SRT yang diunggah lewat Assign Project dibaca langsung di browser (tidak dikirim ke mana pun) dan bisa diputar di link publik.
- Video bawaan Proyek B **tidak ikut di repo** (hak cipta dan ukuran). Di link publik, pemutarnya diganti simulasi. Video asli hanya terputar saat dijalankan lewat server lokal di komputer pembuat.

| Pelaku | Tugas | Status |
|---|---|---|
| AI (Gemini) | Draf terjemahan per baris dari SRT Mandarin | **Asli dari Gemini** (`gemini-3.8-flash`, 18 Des 2026), dijalankan sekali lalu disimpan di `index.html`. Prompt dan skrip ada di [`ai-cache/`](ai-cache/) |
| Rumus tetap | Penanda durasi, cek nama-istilah, jadwal 9 hari, milestone, skor mutu | Berjalan di browser |
| Manusia | Makna, gaya bahasa, gerak bibir, kunci naskah final, tokoh dan dubber | Wajib |

### API yang dipakai

| | |
|---|---|
| **API** | Gemini API dari Google (model `gemini-3.8-flash`) |
| **Untuk apa** | Membuat draf terjemahan Mandarin → Indonesia per baris dialog, memakai templat prompt dari proposal skripsi |
| **Cara kerja** | Video dan SRT Mandarin tiap episode dikirim ke Gemini. Gemini mengembalikan SRT Mandarin yang dirapikan dan draf terjemahan Indonesia per baris. Untuk episode yang sedang dikerjakan, dibuat juga versi terjemahan harfiah ("kaku") sebagai pembanding |
| **Kapan dijalankan** | Sekali, 18 Des 2026, lewat skrip lokal di [`ai-cache/`](ai-cache/). Hasilnya disimpan di `index.html`, sehingga aplikasi tidak memanggil Gemini saat dibuka |
| **Kunci API** | Hanya disimpan di file `.env` di komputer pembuat, tidak pernah masuk ke kode atau repo |
| **Belum ada** | SRT yang baru diunggah lewat Assign Project belum diterjemahkan Gemini secara langsung. Aplikasi memakai draf yang sudah tersimpan bila dialognya cocok |

Di versi lengkap, Gemini akan dipanggil dari server setiap kali PM mengunggah SRT baru, dengan kunci disimpan di server.

### Arti "belum ada database"

Database adalah penyimpanan di server yang menyimpan data secara permanen dan bisa diakses seluruh tim: akun pengguna, proyek, naskah, glossarium, chat, dan file video. Di prototipe ini semua data hanya disimpan di browser yang sedang dipakai. Fitur berjalan, tetapi isian hilang saat halaman ditutup, dan anggota tim di perangkat lain tidak melihat perubahan yang sama.

## 4. Data aktual vs simulasi

| Data | Status |
|---|---|
| Proyek A & C, nama tim, dubber | **Simulasi** (data contoh buatan) |
| Proyek B: dialog Mandarin 10 episode | **Aktual**, dari drama asli sebagai contoh (bukan proyek RHS) |
| Draf AI Proyek B | **Aktual**, keluaran asli Gemini (cache, tidak dipanggil ulang) |
| Upload video/SRT | Diproses di browser saja, hilang saat halaman ditutup |
| Data uji skripsi | **Tidak dimuat** (disimpan terpisah agar penilaian tetap buta) |

## 5. Privasi & hak cipta

- Tidak ada data pribadi asli. Semua nama anggota tim fiktif (UU No. 27/2022 tentang PDP).
- Video drama tidak diunggah ke repo (UU No. 28/2014 tentang Hak Cipta). Dialog Proyek B dipakai terbatas sebagai contoh fitur.
- Tidak ada API key, token, atau kata sandi di kode maupun riwayat komit. Key Gemini hanya dibaca dari `.env` lokal oleh skrip di `ai-cache/`; `.env` diabaikan lewat `.gitignore`, contoh formatnya di `.env.example`.

## 6. Cara menjalankan

**Online:** buka https://ndhiyo8.github.io/flowdub/ → **Coba demo** → pilih **Lip-sync fitter** untuk fitur inti, atau **PM** untuk mulai dari awal alur.

**Lokal:** unduh repo (*Code → Download ZIP*), lalu buka `index.html` di Chrome / Edge / Firefox. Tidak butuh instalasi apa pun.

## 7. Keterbatasan

- Login masih simulasi (tanpa akun dan kata sandi).
- Belum ada database: isian hilang saat halaman ditutup, dan tidak bisa dipakai bersama oleh beberapa orang.
- AI belum dipanggil langsung; draf disimpan dulu. SRT baru memakai draf yang sudah ada bila dialognya cocok.
- Ambang penanda durasi dan acuan suku kata per detik masih asumsi, belum diuji di studio.

## 8. Rencana lanjutan

Login sungguhan dan database bersama (misalnya Supabase dengan hak akses per peran), sambungan langsung ke Gemini dengan kunci disimpan di server, dan penyimpanan video di cloud.

---
Dibuat oleh Andhiya Putrikadita Saridiningrat · Produksi Media, Vokasi Universitas Indonesia · 2026
