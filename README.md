# MuseSkill.id

Website katalog statis ada di `index.html` (siap Vercel & GitHub Pages, tanpa build step), membaca `catalog.json`.

Kumpulan **3.430 skill Muse** yang terpasang di Muse milik DSKPutra, disusun per kategori supaya mudah dicari dan diambil satu per satu.

<sub>Kurasi/mirror untuk kemudahan akses. Sumber mayoritas: [aicodedecode/awesome-muse-skills](https://github.com/aicodedecode/awesome-muse-skills) — originals MIT, imports lisensi masing-masing per skill; cek `LICENSE`/`NOTICE` di folder skill sebelum memakai ulang.</sub>

## Kategori

| Kategori | Folder | Jumlah skill |
|---|---|---:|
| [AI & Agents](categories/ai-agents.md) | `ai-agents` | 285 |
| [Coding & DevOps](categories/coding-devops.md) | `coding-devops` | 920 |
| [Data & Research](categories/data-research.md) | `data-research` | 322 |
| [Design, UI & UX](categories/design-ui-ux.md) | `design-ui-ux` | 409 |
| [Marketing & Content](categories/marketing-content.md) | `marketing-content` | 189 |
| [Business & Finance](categories/business-finance.md) | `business-finance` | 199 |
| [Productivity & Office](categories/productivity-office.md) | `productivity-office` | 228 |
| [Security & Privacy](categories/security-privacy.md) | `security-privacy` | 130 |
| [Education](categories/education.md) | `education` | 49 |
| [Health & Lifestyle](categories/health-lifestyle.md) | `health-lifestyle` | 37 |
| [Language & Writing](categories/language-writing.md) | `language-writing` | 107 |
| [Media & Creative](categories/media-creative.md) | `media-creative` | 196 |
| [Other](categories/other.md) | `other` | 328 |

Daftar lengkap yang bisa dibaca mesin: [`catalog.json`](catalog.json).

## Cara ambil skill — Star & Fork dulu (wajib)

Skill di repo ini **tidak untuk diinstall langsung dari repo asal**. Syarat penggunaan dari pemilik repo:

1. **Beri Star** ke [DSKPutra/priva-muse-skills](https://github.com/DSKPutra/priva-muse-skills) — wajib.
2. **Fork** repo itu ke akun GitHub kamu sendiri.
3. Ambil/clone skill dari **fork kamu sendiri**, bukan dari repo asal.

Ambil satu folder saja dari fork kamu dengan sparse-checkout (ganti `USERNAME` dengan username GitHub kamu):

```bash
git clone --depth 1 --filter=blob:none --sparse https://github.com/USERNAME/priva-muse-skills.git
cd priva-muse-skills
git sparse-checkout set skills/<kategori>/<nama-skill>
```

Catatan jujur: Star dan Fork adalah syarat penggunaan yang ditetapkan pemilik repo ini. Lisensi asal tiap skill impor tetap berlaku sesuai file `LICENSE`/atribusi di folder skill terkait.

## Pasang ke Muse

1. Pastikan kamu sudah memberi Star dan Fork sesuai langkah di atas.
2. Salin folder skill yang dipilih dari fork kamu (yang berisi `SKILL.md`) ke folder custom skills Muse kamu.
3. Baca `SKILL.md`-nya dulu sampai selesai.
4. Minta Muse memakai skill itu untuk tugas yang relevan, atau sebut namanya secara eksplisit.

## Keamanan — baca sebelum pakai

- **Scan dulu setiap skill sebelum dipakai.** Skill adalah instruksi untuk agen; skill pihak ketiga bisa berisi instruksi berbahaya, exfiltrasi data, atau perintah menjalankan script.
- Repo ini **sengaja tidak menyertakan file executable/script** (`.py`, `.sh`, `.js`, dan sejenisnya), file `.env`, binary, dan file besar. Skill yang ditandai `has_scripts_omitted` di `catalog.json` berarti aslinya punya script yang tidak disertakan di sini, jadi skill itu mungkin tidak lengkap — ambil script-nya hanya dari repo asal setelah kamu scan sendiri.
- Jangan jalankan installer/self-update dari skill mana pun tanpa memeriksa isinya.
- Jangan masukkan API key/password ke dalam file skill.

<sub>Atribusi & lisensi — Sumber mayoritas: [aicodedecode/awesome-muse-skills](https://github.com/aicodedecode/awesome-muse-skills) — originals MIT, imports lisensi masing-masing per skill. Skill lain tetap milik penulis/repo asalnya; lihat `LICENSE` di folder skill. Penulis yang ingin atribusi diperbaiki/dihapus, buka issue di repo ini.</sub>

## Copyright

**Made by Dea Saka Kurnia Putra**

© Dea Saka Kurnia Putra. Website, kurasi katalog, dan dokumentasi repo ini dilarang dicopy, didistribusikan, dimodifikasi, dan di-Reverse Engineering tanpa izin tertulis dari Dea Saka Kurnia Putra.

Catatan lisensi: copyright di atas tidak mengklaim skill impor sebagai milik Dea Saka Kurnia Putra. Skill impor tetap milik penulis asalnya dan tunduk pada lisensi masing-masing; lihat atribusi dan `LICENSE` di folder skill terkait.

## Skill baru dari pola perintah pemilik

- `selesaikan-end-to-end`
- `scan-skill-github-sebelum-install`
- `gerbang-star-watch-fork`
- `rombak-desain-premium`
- `logo-favicon-minimalis`
- `copyright-anti-copycat-app`
- `pr-github-nyata-tanpa-farming`
- `antrean-kontributor-open-source`
- `paper-ieee-dua-kolom`
- `statistik-chart-portofolio`
- `sertifikasi-highlight-kredensial`
- `login-google-semua-app`
- `data-pribadi-tanpa-seed-publik`
- `briefing-pagi-dan-roundup`
- `verifikasi-live-space-vercel`
- `suplemen-toko-resmi`
- `cari-venue-konferensi-legit`
- `cleanup-storage-dengan-approval`
