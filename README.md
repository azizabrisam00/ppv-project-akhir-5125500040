# TASK DO

Aplikasi web pencatat tugas (To Do List) untuk mahasiswa: catat tugas beserta deadline, tandai selesai, lihat statistik 7 hari terakhir, dan lengkapi profil.

Versi final: **v1.0.0** · Praktikum Pemrograman Visual (TB033109) · Kaysan Aziz Abrisam, NRP 5125500040, 3 D3 MM B, PENS.

## Cara menjalankan
1. Clone repositori: https://github.com/azizabrisam00/ppv-project-akhir-5125500040
2. Jalankan server lokal dari folder proyek: `python -m http.server 5500`
3. Buka http://127.0.0.1:5500/

Aplikasi memuat Bootstrap dan Google Fonts dari CDN, jadi butuh koneksi internet.

## Mode demo (kit demo)
Tambahkan `?demo=1` di akhir alamat, misalnya http://127.0.0.1:5500/?demo=1.
- Panel di kanan atas berisi pengatur waktu (oranye pada menit ke-5, merah pada menit ke-7), tombol **Isi contoh**, dan tombol **Reset**.
- **Isi contoh** mengisi 6 tugas contoh (`DEMO_KIT.isiContoh` di `index.html`); **Reset** menghapus data tugas dan profil lalu memuat ulang halaman.
- Kesalahan JavaScript tampil sebagai banner merah dengan tombol **Muat ulang**, dan tetap tercatat di Console.
- Tanpa `?demo=1`, kit tidak aktif dan aplikasi berjalan biasa.

## Fitur dan status
| Fitur | Status |
|---|---|
| Catat tugas + deskripsi + deadline (Hari ini, Besok, 1 minggu lagi, atau kalender) | Selesai |
| Edit tugas yang sudah dicatat | Selesai (v1.0.0) |
| Tandai selesai dan hapus tugas (dengan konfirmasi) | Selesai |
| Statistik persentase dan diagram batang 7 hari terakhir | Selesai |
| Profil pengguna (data diri dan foto dengan pemotong foto) | Selesai |
| Penyimpanan aman (tahan data rusak dan penyimpanan diblokir) | Selesai (Sprint 4) |
| Pengelompokan tugas seperti folder/kartu baru | Belum, rencana pengembangan (usulan uji usability) |
| Ekspor JSON | Belum, rencana pengembangan (risiko di charter) |

## Struktur modul
- `index.html`: halaman utama, pemuatan Bootstrap, dan pengaturan kit demo
- `css/style.css`: gaya tampilan
- `src/main.js`: titik masuk (modul ES): tugas, statistik, profil
- `src/komponen.js`: pembentuk kartu tugas dan pesan kosong (DOM API)
- `src/storage.js`: penyimpanan aman tugas (`muat()` dan `simpan()` tidak pernah melempar galat)
- `src/ui-pustaka.js`: pembungkus Bootstrap Toast dan Modal
- `src/state.js`: berkas kosong, belum dipakai
- `demo-kit.js`: kit demo dari dosen (lihat bagian sumber)
- `docs/konsep/`: halaman konsep produk (Tugas 7)
- `assets/`: ikon, logo, dan manifest

Dokumen proyek: `CHARTER.md`, `ROADMAP.md`, `CHANGELOG.md`, `DEPENDENCIES.md`, `MODULE_MAP.md`.

## Hasil uji usability
Penguji: 3 orang (Arjuna, Farid, Byan). Tanggal: 30 November 2026. Tiga tugas: (1) mencatat to-do beserta deadline, (2) mengecek statistik persentase, (3) melengkapi profil.

| Pengguna | Tugas 1 (catat + deadline) | Tugas 2 (statistik) | Tugas 3 (profil) | Catatan |
|---|---|---|---|---|
| Arjuna | 38 detik | 5 detik | 38 detik | Tidak ada kebingungan |
| Farid | 5 menit (±5 tugas detail) | 53 detik | 1 menit | Bingung menambah tugas, tidak ada tombol "tambahkan tugas"; minta deadline 1 minggu dan pengelompokan folder |
| Byan | 50 detik | 30 detik | 56 detik | Bingung cara menambah tugas |

Temuan dan tindak lanjut:
| Temuan | Angka | Perbaikan | Bukti commit |
|---|---|---|---|
| Bingung cara menambah tugas | 2 dari 3 pengguna | Tombol berlabel "Tambahkan tugas" dan teks arahan | `861f82d` |
| Butuh deadline cepat | 1 dari 3 (Farid) | Tombol "1 minggu lagi" | `d3a6b2b` |
| Perlu mengoreksi tugas yang sudah dicatat | dari pengamatan saat uji | Fitur edit tugas | `d3a6b2b` |
| Pengelompokan tugas seperti folder | 1 dari 3 (Farid) | Belum dikerjakan, masuk rencana pengembangan | - |

## Sumber kode dan bantuan
- Bootstrap 5.3.3 (CDN, versi dikunci): https://getbootstrap.com/
- Google Fonts "Google Sans Flex": https://fonts.google.com/
- `demo-kit.js`: disalin dari lampiran soal Demo Akhir TB033109 (dosen pengampu Aji Sapta Pramulen, S.T., M.T.); isinya hanya diubah pada warna tombol panel (commit `2f9876b`).
- Sebagian perubahan awal dibantu AI agent di Visual Studio Code (lihat pesan commit `1202136`).
