# Aturan untuk AI Agent

Berlaku untuk semua AI agent yang bekerja di repo ini (Claude Code, Codex, Cursor, dan lainnya).

## Penulisan

- Jangan memakai double dash (`--`) sebagai tanda baca dalam teks: dokumen, komentar, copy UI, commit message, dan deskripsi PR. Pakai koma, titik, titik dua, atau kalimat baru.
- Pengecualian: sintaks yang memang wajib memakainya, seperti flag CLI (`git push --force-with-lease`), CSS custom property (`--color-primary`), dan operator dekremen (`i--`).

## Commit

- Jangan menambahkan atribusi AI di commit message maupun deskripsi PR. Tidak ada `Co-Authored-By: Claude ...`, `Generated with Claude Code`, atau baris serupa dari tool AI lain.
- Commit message ditulis singkat dan menjelaskan perubahan.

## Ukuran file

- Satu file kode maksimal 500 baris.
- Jika file mendekati batas (sekitar 400 baris), pecah menjadi beberapa modul sesuai tanggung jawabnya sebelum menambah kode baru. Contoh: pisahkan komponen, hook atau util, tipe, konstanta, dan akses data ke file masing-masing.
- Pemecahan harus mengikuti tanggung jawab kode, bukan sekadar memotong di baris ke-500.
- Batas ini tidak berlaku untuk file hasil generate (lockfile, migrasi hasil Drizzle Kit, build output) dan file dokumentasi `.md`.

## Prinsip desain: SOLID

- **S, Single Responsibility:** satu modul, kelas, atau fungsi hanya punya satu alasan untuk berubah.
- **O, Open/Closed:** tambah perilaku dengan memperluas, bukan mengubah kode yang sudah stabil.
- **L, Liskov Substitution:** implementasi pengganti harus bisa dipakai di tempat abstraksinya tanpa merusak perilaku.
- **I, Interface Segregation:** buat interface kecil dan spesifik; jangan paksa pemakai bergantung pada method yang tidak dipakainya.
- **D, Dependency Inversion:** modul tingkat tinggi bergantung pada abstraksi, bukan detail implementasi (misalnya akses database lewat lapisan repository, bukan query langsung di komponen halaman).

Terapkan SOLID secara proporsional. Jangan membuat abstraksi yang belum dibutuhkan, seperti interface dengan satu implementasi tanpa alasan yang jelas.
