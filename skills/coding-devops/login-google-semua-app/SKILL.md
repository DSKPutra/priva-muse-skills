---
name: login-google-semua-app
description: Pasang Login Google (GIS) di semua app statis: satu OAuth Client ID dengan semua origin terdaftar, consent screen production, jangan pakai Client ID app lain. Use for Google sign-in rollout.
---

# Login Google Semua App
Pola perintah: login Google untuk semua app.
## Cara kerja
1. Pasang tombol GIS idempotent di tiap app; sesi client-side ditampilkan jujur sebagai sesi lokal, bukan otorisasi server.
2. Satu OAuth Client ID Web bisa menampung banyak Authorized JavaScript origins; daftarkan tiap domain persis.
3. Jangan pakai Client ID milik app lain di domain yang tidak terdaftar; itu penyebab error invalid_client.
4. Placeholder Client ID harus menampilkan pesan jujur belum dikonfigurasi, bukan login palsu.
5. Publish consent screen ke production: butuh nama app, email support, homepage, dan privacy policy URL.
6. Client secret tidak pernah diminta, disimpan di kode, atau dilaporkan.

---
Skill ini disusun dari pola perintah berulang pemiliknya dan dikurasi oleh Dea Saka Kurnia Putra.
