# Usulan redesign StudySnap

Prototipe HTML yang bisa diklik, berisi usulan tampilan baru StudySnap. **Ini hanya usulan desain**: tidak ada kode Flutter di `lib/` yang diubah.

## Cara melihat

Buka `index.html` di browser (klik dua kali file-nya). Butuh internet hanya untuk font Plus Jakarta Sans; tanpa internet font jatuh ke font sistem.

- **Sebelum vs sesudah** (tampilan awal): tangkapan layar aplikasi saat ini di kiri, usulan yang bisa diklik di kanan, dan catatan per layar. Tangkapan layar di folder `before/` diambil dari build web aplikasi (Desember 2026).
- **Prototipe**: satu ponsel 390×844; klik tombol di dalam ponsel atau pilih layar dari daftar kiri. Panel kanan berisi catatan *Sebelum / Sesudah / Kenapa* untuk tiap layar.
- **Semua layar**: semua layar berdampingan; klik salah satu untuk membukanya.
- **Sistem desain**: warna, tipografi, dan komponen.

Layar: Selamat datang, Masuk/Daftar, Beranda, Detail mata kuliah (sheet), Scan materi, Kuis, Hasil kuis, Flashcards, Tanya slide (sheet chat), Profil.

## Arah desain

Identitas diambil dari maskot pinguin (periwinkle, navy, kuning bintang) dengan font Plus Jakarta Sans. Setiap layar punya satu tindakan utama, seluruh teks berbahasa Indonesia, dan status (benar/salah, siap/perlu review) selalu memakai ikon + teks, bukan warna saja.

Isi diambil dari data demo aplikasi (`lib/services/studysnap_storage.dart`); jawaban AI di chat masih contoh.
