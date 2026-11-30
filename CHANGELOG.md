# Changelog

## [1.0.0] - 2026-11-30
### Added
- Kit demo (`demo-kit.js`, aktif dengan `?demo=1`) dengan data contoh, tombol Reset, pengatur waktu, dan banner kesalahan.
- Tombol deadline "1 minggu lagi".
- Fitur edit tugas (tombol edit pada kartu, mode Simpan/Batal pada formulir).
- Tombol berlabel "Tambahkan tugas", teks arahan pada tab Tugas, dan keterangan tanggal yang dipilih (dari temuan uji usability 30/11/2026).
### Changed
- Tata letak tab Profil dan Statistik dirapikan; area pemotong foto dibuat persegi.
- Logika pemilihan tanggal pada pencatat tugas diperbaiki.
- README dan ROADMAP dilengkapi (mode demo, uji usability, sumber kode, status Sprint 1 dan Sprint 6).
### Fixed
- Profil dimuat dari localStorage saat aplikasi dibuka.

## [0.5.0] - 2026-11-22
### Added
- Halaman konsep produk di `docs/konsep/` (Tugas 7).

## [0.4.0] - 2026-11-15
### Added
- Modul src/storage.js dengan KUNCI berversi "taskdo.tasks.v1"; muat() dan simpan() tidak pernah melempar galat dan menyaring tugas rusak.
- Banner pemberitahuan di halaman Tugas saat data rusak atau penyimpanan penuh/diblokir.
### Changed
- src/main.js memakai muat() dan simpan() dari storage.js menggantikan loadTasks/saveTasks lama.
- Komponen kartu tugas dipisah ke src/komponen.js (buatKartuTugas dan buatPesanKosong).
### Fixed
- TASK DO tidak lagi diam-diam menimpa data saat penyimpanan gagal; pengguna kini diberi tahu.

## [0.3.0] - 2026-11-03
### Changed
- Kode dipindah ke folder src/ sebagai modul ES (src/main.js) dan ditambah MODULE_MAP.md; tampilan diubah dari Dark Mode ke Light Mode.

## [0.2.0] - 2026-11-02
### Added
- Pustaka UI Bootstrap 5.3.3 (CDN, versi dikunci): modal konfirmasi hapus dan toast; DEPENDENCIES.md.
### Fixed
- Foto profil hilang setelah halaman dimuat ulang; teks judul meluber pada modal.
- Perbaikan style.css dan tampilan hasil diagnosis Tugas P09.

## [0.1.0] - 2026-11-02
### Added
- Basis kode Tugas 4 dan charter proyek.
