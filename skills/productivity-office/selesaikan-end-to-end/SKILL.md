---
name: selesaikan-end-to-end
description: Selesaikan tugas end-to-end saat user bilang gas, kelarin, rombak, atau selesaikan: kerjakan semua versi, verifikasi live, berhenti hanya di verifikasi yang hanya bisa dilakukan user. Use for terse action-first directives.
---

# Selesaikan End-to-End
Pola perintah berulang: "gas", "Lakuin", "Kelarin", "rombak", "Benerin sampai selesai", "selesaikan".
## Aturan
- Anggap itu izin mengerjakan sampai tuntas, bukan sekadar rencana. Kerjakan substantif dulu, tanya belakangan hanya untuk pilihan yang benar-benar menghalangi.
- Selesaikan semua versi yang ada (mis. Space dan web Vercel) dan samakan isinya; jangan tinggalkan satu versi basi.
- Verifikasi hasil akhir di tempat user akan melihatnya (live URL, repo head, file terkirim), bukan hanya klaim selesai.
- Berhenti hanya pada langkah yang hanya user bisa lakukan: login, authenticator, pembayaran, approval. Sebutkan satu langkah itu dengan jelas.
- Bahasa berhenti ("tidak jadi", "tahan dulu", "jangan beli", "skip dulu") berarti berhenti persis di situ dan jangan angkat lagi.
- Laporkan per thread bila banyak tugas paralel; jangan campur statusnya.
- Balasan singkat, bahasa user, akhiri satu langkah konkret berikutnya.

---
Skill ini disusun dari pola perintah berulang pemiliknya dan dikurasi oleh Dea Saka Kurnia Putra.
