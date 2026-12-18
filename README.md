# FlowDub · Platform kerja dubbing RHS Studio

Prototipe platform kerja SOP pra-produksi naskah dubbing microdrama China, dibuat untuk Tugas Akhir mata kuliah *Product Development for Media Intelligence & OTT Media* (Produksi Media, Vokasi UI).

**Coba langsung:** buka tautan GitHub Pages repositori ini (Settings → Pages), atau unduh `index.html` lalu buka di browser. Tidak perlu instalasi.

> ⚠️ **DATA CONTOH BUATAN.** Semua proyek, judul, naskah, nama tokoh, dubber, dan staf di aplikasi ini fiktif dan dibuat sendiri untuk latihan. Bukan data, naskah, atau orang RHS Studio.

## 1. Tujuan

AI sudah mempercepat terjemahan naskah dubbing, tetapi naskah sering terlalu panjang untuk durasi adegan dan gerak mulut. Masalah ini biasanya baru ketahuan saat recording, lalu memicu retake atau redub, padahal batas kirim hanya 9 hari tanpa hari cadangan.

**Kalimat keputusan.** *Lip-sync fitter* memutuskan baris mana yang harus dipendekkan atau dipanjangkan **sebelum naskah satu episode dikunci**, setiap episode pada hari 1–3, dibantu penanda durasi dan cek nama-istilah.

## 2. Target pengguna

| Peran | Yang dipakai |
|---|---|
| Lip-sync fitter / script adaptor | Script Adaptation: draf AI per baris, penanda durasi, cek nama & istilah, kunci naskah final |
| Penanggung jawab glossarium | Glossarium: nama tokoh, cara baca nama Mandarin, salah tulis, istilah |
| PM / pimpinan studio | Script Quality Evaluation: skor mutu naskah S% per episode & proyek, papan proyek |

Ada 9 peran yang bisa dicoba lewat pemilih peran di kanan atas aplikasi.

## 3. Fitur inti (MVP)

1. **Script Adaptation:** sunting naskah per baris, penanda durasi (Terlalu panjang / Mepet / Pas / Terlalu pendek), cek nama-istilah, unggah naskah final terkunci.
2. **Glossarium:** daftar tokoh dengan screenshot karakter, cara baca, salah tulis yang sering muncul, istilah.
3. **Script Quality Evaluation:** kode kesalahan per episode, skor S% dengan rumus terbuka, data pendukung dipisah dari skor. Angka ringkasan bisa ditelusuri ke baris bukti (*drill-down*).

Modul lain (Project Tracking, Recording, Redub Request, dsb.) ditandai sebagai pendukung atau *Menyusul*.

## 4. Arsitektur singkat

```
index.html (satu berkas)
 ├─ HTML + CSS (font sistem, tanpa CDN, tanpa gambar dari internet)
 └─ JavaScript murni
     ├─ seed()      → data contoh buatan, dimuat setiap halaman dibuka
     ├─ state S     → seluruh data hidup di memori tab
     ├─ render()    → menyusun tampilan dari state
     └─ rumus tetap → penanda durasi, cek nama, skor mutu, milestone
```

- **Tanpa server, tanpa login, tanpa database, tanpa API key.** Data hilang saat halaman ditutup (sesuai aturan kelas: tanpa localStorage).
- **Pembagian kerja AI vs rumus vs manusia:**

| Pelaku | Tugas | Status di prototipe |
|---|---|---|
| AI (Gemini) | Draf terjemahan per baris dari SRT Mandarin | Draf contoh sudah terisi, **belum tersambung ke model** |
| AI | Ringkas catatan redub | **Simulasi** hitungan sederhana |
| Rumus tetap | Penanda durasi, cek nama-istilah, status jadwal 9 hari, milestone, skor mutu | Berjalan di browser |
| Manusia | Makna, sapaan, gaya bahasa, gerak bibir *close-up*, kunci naskah final, isi kode kesalahan | Wajib, tidak bisa diganti rumus |

**Rumus yang dipakai (juga tampil di tab Penjelas Interaktif):**

- Penanda durasi: `rasio = (suku kata ÷ acuan suku kata per detik) ÷ durasi baris`. Lebih dari 1,15 = Terlalu panjang · 1,0–1,15 = Mepet · di bawah 0,6 = Terlalu pendek · selain itu Pas.
- Skor mutu naskah: `S% = 100 − (kesalahan ÷ jumlah kata) × 100`, dijumlahkan per proyek, bukan rata-rata skor episode.
- Milestone: `25% naskah final + 10% scripting + 30% recording + 20% mixing + 15% subtitle`.

## 5. Data aktual vs simulasi

| Data | Status |
|---|---|
| 3 proyek, 24 baris dialog, tokoh, dubber, staf | **Simulasi** (data contoh buatan) |
| Draf AI per baris | **Simulasi** (ditulis manual, belum dari model) |
| Upload file / video | **Simulasi** (berkas tidak dikirim ke mana pun) |
| Video & SRT klien RHS Studio | **Tidak dipakai** (butuh izin studio dan klien) |
| Data uji skripsi 112 episode | **Tidak dimuat** di aplikasi (disimpan terpisah oleh peneliti agar penilaian tetap buta) |
| Rubrik kode kesalahan | Diadaptasi dari *Textual Parameters*, Spiteri Miggiani (2022) |

Nilai kosong ditampilkan jujur: retake untuk episode yang belum direkam tertulis **"Tidak tersedia"** (bukan 0), dan skor dari kurang dari 3 episode diberi label **"sampel kecil"**.

## 6. Privasi & hak cipta

- Tidak ada data pribadi (PII) asli. Semua nama orang fiktif (UU No. 27/2022 tentang Pelindungan Data Pribadi).
- Tidak ada potongan video, naskah, atau aset klien (UU No. 28/2014 tentang Hak Cipta).
- Tidak ada API key, token, atau kata sandi di kode maupun riwayat komit. Repositori ini tidak memakai variabel lingkungan, jadi tidak ada `.env.example`.

## 7. Cara menjalankan

**Online:** buka tautan GitHub Pages repositori ini.

**Lokal:**
1. Unduh `index.html` (tombol *Code → Download ZIP*, lalu ekstrak).
2. Klik dua kali `index.html`, atau buka lewat Chrome / Edge / Firefox.
3. Pilih peran di kanan atas, lalu mulai dari menu **Script Adaptation**.

Tidak butuh internet, Node, Python, maupun instalasi apa pun.

## 8. Keterbatasan

- Ambang penanda durasi (1,0 · 1,15 · 0,6) dan acuan 6/7/8 suku kata per detik masih asumsi, belum diuji di studio.
- Penghitung suku kata bisa meleset pada diftong di tengah kata ("maumu"), angka, dan singkatan; baris seperti ini diberi tanda cek manual.
- Belum ada login, server, atau penyimpanan permanen; semua isian hilang saat halaman ditutup.
- Rubrik di platform berisi 9 kode, skripsi memakai 10 kode (kode [V] gerak bibir menyusul).

## 9. Rencana lanjutan

Setelah validasi: Next.js + Supabase (Row Level Security per peran) untuk login dan data bersama secara *real-time*; sambungan sungguhan ke Gemini untuk draf AI dengan kunci disimpan di server.

---
Dibuat oleh Andhiya Putrikadita Saridiningrat · Produksi Media, Vokasi Universitas Indonesia · 2026
