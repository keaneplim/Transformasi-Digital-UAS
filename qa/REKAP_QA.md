# Rekap QA — Jelajah Taman

Status dokumen: Aktif
Tujuan: status persetujuan QA per fitur, menjadi bahan bagian "Status QA" di `.agents/PROGRESS.md`.
Penulis: Jacob (PM/QA), diperbarui setelah setiap fase uji selesai, dari `HASIL.md` kedua penguji (QA1 Jacob, QA2 Mike) di branch `qa`, folder `qa/`. Agen AI boleh menyusun draf dengan tanda `Draf AI`; draf baru berlaku setelah Jacob mengonfirmasi.

## Cara membaca

- **Fase uji:** Fase 1 = semua skenario di luar Tahura (tanpa GPS, mode demo, fake GPS, GPS asli di luar ruangan); Fase 2 = skenario yang harus dikonfirmasi di dalam Tahura (`qa/README.md` §3). Uji ulang setelah perbaikan dicatat di fase yang sama dengan build barunya.
- **Status QA:** `Belum diuji` · `Lulus` (semua skenario wajib lulus pada ≥2 HP) · `Sebagian` (ada kriteria yang belum terpenuhi atau baru satu HP) · `Gagal` (ada cacat Kritis/Mayor terbuka) · `Perlu uji ulang` (kode berubah setelah disetujui) · `Terblokir` (tidak dapat diuji; sebutkan sebabnya).
- **Cara uji:** `Luar` = sudah lulus di Fase 1 · `Tahura` = sudah dikonfirmasi di Fase 2.
- "Kode selesai" di `PROGRESS.md` bukan "disetujui QA". Hanya tabel ini yang menyatakan persetujuan QA.
- Detail per skenario: branch `qa`, `qa/QA1 - Jacob/HASIL.md` dan `qa/QA2 - Mike/HASIL.md`.

## Fase uji


| Fase | Build (APK) | Tanggal | Penguji | Cakupan | Status |
|---|---|---|---|---|---|
| 1 | `apk-latest` = `32018e3` (v0.1.0+1, release arm64) | 23 Nov – 7 Des | Jacob (POCO X8 Pro, Android 16), Mike (Samsung S25 Ultra, Android 17) | Semua skenario, di luar Tahura (tanpa GPS, mode demo, mock GPS Lockito, GPS asli) | Selesai (QA1 113/113 terisi; QA2 114/118, USB-01…04 belum) |
| 2 | — | — | — | Skenario Fase 2 di Tahura | Tidak dijalankan: keputusan tim 7 Des 2026 (QA2: 6 Des) |

Kode aplikasi di `main` tidak berubah sejak `32018e3` (per 7 Des hanya commit deck `f8594f8`), jadi hasil ini berlaku untuk `apk-latest` saat ini.

## Status per fitur

Ringkas hasil = Lulus / Sebagian / Gagal / Tidak dijalankan, gabungan kedua penguji (termasuk skenario lintas perangkat).

| Fitur | PB | Penguji | Hasil skenario (L/S/G/TD) | Status QA | Cara uji | Build | Tanggal | Cacat terbuka | Catatan |
|---|---|---|---|---|---|---|---|---|---|
| F01 Location Awareness | PB02 | Jacob | 9/1/1/2 | Sebagian | Luar | `32018e3` | 7 Des | CJ-006 | F01-09 Gagal (lokasi dimatikan tanpa ajakan). F01-02/03 tidak bisa diamati di luar kawasan (titik posisi tidak digambar). Akurasi GPS di Tahura belum terverifikasi |
| F02 Location-Based Trigger | PB06, PB07 | Jacob | 21/2/0/0 | Sebagian | Luar | `32018e3` | 7 Des | CJ-008, CJ-012 | Semua pemicu ≤10 dtk (mock). P09 terpicu di P07 (data radius/koordinat, #29) |
| F03 Multimodal Exploration | PB08, PB09 | Mike | 9/4/2/1 | Gagal | Luar | `32018e3` | — | CD-001, CD-002, CD-003, CD-004, CD-009 | Konten: fakta kunci kosong, foto P03/P09, sumber, teks `[ISI]`. F03-09 TTS cadangan: QA2 Lulus dengan APK yang dibangun ulang tanpa audio satu POI (prasyarat skenario); QA1 tidak memiliki build itu |
| F04 Eyes-Free Interaction | PB11 | Mike | 16/1/2/0 | Gagal | Luar | `32018e3` | — | CD-007, CD-010 | Tidak ada kontrol media di layar kunci (kedua HP). Jeda/lanjut lewat tombol earphone berfungsi |
| F05 Search & Destination | PB13 | Jacob | 16/0/0/0 | Lulus | Luar | `32018e3` | 24 Nov – 6 Des | CJ-002 (Minor) | |
| F06 Navigation | PB12, PB14 | Jacob | 16/1/0/1 | Sebagian | Luar | `32018e3` | 7 Des | CJ-009, CJ-011, CJ-013 | F06-04 reroute 11 dtk (≤5 dtk tidak terbukti). F06-06 ETA tidak bisa diuji tanpa jalan nyata. Graf dari OSM (PB12) |
| F07 Contextual Recommendation | PB15 | Mike | 14/1/0/0 | Sebagian | Luar | `32018e3` | — | CD-006 (Minor) | Alternatif tanpa alasan |
| F08 Wellness Trail Explorer | PB16, PB18 | Mike | 15/4/1/0 | Gagal | Luar | `32018e3` | — | CJ-014, CJ-005 | Pedometer di saku +27% (POCO), di tangan −7,5%; QA2 lulus. 4 Sebagian karena langkah belum ada bukti |
| A01 Offline Mode | PB05 | Jacob | 6/1/0/0 | Sebagian | Luar | `32018e3` | 7 Des | CD-007 | Alur penuh jalan dalam mode pesawat; hanya kontrol media yang gagal |
| A02 QR Fallback | PB10 | Jacob | 9/0/0/1 | Sebagian | Luar | `32018e3` | 7 Des | CJ-007 (Minor) | QR dari layar laptop ±1 dtk (kedua HP). A02-06 gelap tidak dijalankan: QR cetak tidak ada |
| A03 Closing-Time Reminder | PB17 | Mike | 9/1/0/0 | Gagal | Luar | `32018e3` | — | CD-010 | Notifikasi pengingat saat layar terkunci tidak muncul di Samsung; muncul di POCO |
| A04 Facility Finder | PB13 | Jacob | 5/0/0/0 | Lulus | Luar | `32018e3` | 24 Nov – 6 Des | — | |
| A05 Data-Driven Content | PB04 | Mike | 5/1/0/0 | Gagal | Luar | `32018e3` | — | CD-005 | Data bawaan masih DUMMY/`[ISI]`/ESTIMATE |
| A06 Battery-Aware Tracking | PB21 | Jacob | 3/0/0/0 | Lulus | Luar | `32018e3` | 7 Des | — | Baterai −6%/jam (POCO, tidak berjalan); QA2 ≤15%. Mode diam 10 dtk → 3 dtk saat bergerak, kartu 4,53 dtk |
| A07 Accessibility | — | Mike | 5/0/0/0 | Lulus | Luar | `32018e3` | — | — | |
| Pemasangan APK | PB01 | Jacob | 4/0/0/0 | Lulus | Luar | `32018e3` | 24 Nov | CJ-001 (Minor) | Dua HP: POCO X8 Pro (Android 16), S25 Ultra (Android 17) |
| Alur utama PRD §2.1 | — | Jacob | 8/1/0/0 | Sebagian | Luar | `32018e3` | 7 Des | CD-007 | Seluruh alur jalan (mock GPS, mode pesawat); E2E-04 tanpa kontrol media |
| Ketahanan | — | Jacob | 3/1/1/0 | Sebagian | Luar | `32018e3` | 25 Nov | CJ-003, CJ-005, CJ-010 | Landscape tumpang tindih; simulasi demo tertahan saat layar mati (HyperOS) |
| Onboarding, Beranda, Setelan | PB18 | Mike | 11/0/0/0 | Lulus | Luar | `32018e3` | — | — | |
| Non-goals dan teks antarmuka | — | Mike | 12/0/0/0 | Lulus | Luar | `32018e3` | — | — | |
| Usability + SUS | PB20 | Mike | 0/0/0/0 | Belum diuji | — | — | — | — | Tidak dijalankan sebelum tenggat (keputusan tim 7 Des); target ≥5 responden, SUS ≥68 tidak terbukti |

Status mengikuti definisi di atas: `Gagal` bila ada cacat Mayor terbuka, `Sebagian` bila ada skenario Sebagian/Gagal (Minor) atau tidak dijalankan.

### Belum terverifikasi tanpa uji di Tahura

Keputusan tim 7 Des 2026 meniadakan Fase 2. Logika aplikasi teruji di Fase 1, tetapi hal berikut tetap risiko yang diketahui:
- akurasi GPS di bawah kanopi, di lembah, dan di mulut gua (F01-03, F02-02, F02-15);
- 5 koordinat POI ESTIMATE (#28) dan titik P09 dari OSM (#29, CJ-012);
- graf jalur dari OSM, bukan GPX survei (PB12), termasuk arah belokan dan ETA menanjak (F06-06);
- QR tercetak di mulut gua dalam kondisi gelap (A02-06);
- jam tutup ±16.00 dan waktu jalan ke gerbang `[VERIFIKASI]` (A03).

## Cacat terbuka (ringkas)

| ID | Fitur | Tingkat | Ringkasan | Dilaporkan | Status |
|---|---|---|---|---|---|
| CD-001 | F03 | Mayor | Fakta kunci kosong di 11 POI | Mike | Terbuka |
| CD-002 | F03 | Mayor | P03/P09 tanpa foto; 13 dari 18 foto dari Wikimedia | Mike | Terbuka |
| CD-003 | F03 | Mayor | Sumber fakta sebagian besar Wikipedia/draf; teks final `[ISI]` | Mike | Terbuka |
| CD-005 | A05 | Mayor | Data bawaan masih DUMMY, 5 koordinat ESTIMATE | Mike | Terbuka |
| CD-007 | F04, A01 | Mayor | Tidak ada kontrol media di layar kunci (S25 Ultra dan POCO X8 Pro) | Mike, Jacob | Terbuka |
| CD-009 | F03 | Mayor | Isi narasi audio berbeda dengan teks yang tampil | Mike | Terbuka |
| CD-010 | A03, F04 | Mayor | Notifikasi pengingat tidak muncul saat layar terkunci (Samsung) | Mike | Terbuka |
| CJ-014 | F08 | Mayor | Langkah di saku +27% (POCO X8 Pro) | Jacob | Terbuka |
| CD-004 | F03 | Minor | P01/P03 tanpa jam buka dan tata tertib | Mike | Terbuka |
| CD-006 | F07 | Minor | Alternatif rekomendasi tanpa alasan | Mike | Terbuka |
| CJ-001 | Pemasangan | Minor | Nama/ikon aplikasi bawaan Flutter "jelajah_taman" | Jacob | Terbuka |
| CJ-002 | F05, F01 | Minor | POI Detail menulis "dari Anda" padahal dari gerbang | Jacob | Terbuka |
| CJ-003 | Ketahanan | Minor | Landscape tumpang tindih | Jacob | Terbuka |
| CJ-005 | F08 | Minor | Durasi >1 jam terpotong "1:17:" di tab Peta | Jacob | Terbuka |
| CJ-006 | F01 | Minor | Lokasi dimatikan tanpa ajakan menyalakan | Jacob | Terbuka |
| CJ-007 | A02 | Minor | Pemindai membaca QR di luar kotak bidik | Jacob | Terbuka |
| CJ-008 | F02 | Minor | Log sesi tanpa waktu/sumber/akurasi | Jacob | Terbuka |
| CJ-009 | F06 | Minor | Peta navigasi tidak memperbesar ke rute | Jacob | Terbuka |
| CJ-010 | Ketahanan | Minor | Narasi berputar sendiri setelah telepon | Jacob | Terbuka |
| CJ-011 | F06 | Minor | Tombol navigasi POI Detail ikon tanpa label | Jacob | Terbuka |
| CJ-012 | F02 | Minor | Kartu P09 muncul di P07 (radius/koordinat P09) | Jacob | Terbuka |
| CJ-013 | F06 | Minor | Tidak ada tulisan/banner GPS lemah di layar navigasi | Jacob | Terbuka |

Ditolak: CJ-004 (tombol kembali = perilaku standar Android, sesi tetap jalan), CD-008 (opsi "Nanti" ada).

ID cacat: `CJ-nnn` (temuan Jacob), `CD-nnn` (temuan Mike). Rincian ada di `qa/QA1 - Jacob/CACAT.md` dan `qa/QA2 - Mike/CACAT.md` pada branch `qa`.

## Riwayat rekap

| Tanggal | Fase | Perubahan |
|---|---|---|
| 2026-11-22 | — | Kerangka rekap dibuat; semua fitur `Belum diuji`. |
| 2026-12-07 | 1 | Rekap Fase 1 (disusun AI, dikonfirmasi Jacob): hasil Fase 1 kedua penguji, cacat terbuka, Fase 2 tidak dijalankan (keputusan tim). |
