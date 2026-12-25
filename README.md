# AIO Muse Skills — Priva Muse Skills

Website katalog statis ada di `index.html` (siap Vercel & GitHub Pages, tanpa build step), membaca `catalog.json`.

Kumpulan **3,399 skill Muse** yang terpasang di Muse milik DSKPutra, disusun per kategori supaya mudah dicari dan diambil satu per satu.

> Ini kurasi/mirror untuk kemudahan akses, **bukan klaim bahwa semua skill adalah karya DSKPutra**. Mayoritas berasal dari [aicodedecode/awesome-muse-skills](https://github.com/aicodedecode/awesome-muse-skills): skill original upstream berlisensi MIT, sedangkan skill impor mempertahankan lisensi masing-masing. Sebagian lain dipasang terpisah dari repo masing-masing. Selalu cek file `LICENSE`/`NOTICE` dan atribusi di dalam folder skill sebelum memakai ulang atau mendistribusikan.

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

## Ambil satu skill

Cara paling mudah: buka folder skill dari tabel kategori di atas, lalu unduh/salin foldernya.

Ambil satu folder saja dengan sparse-checkout:

```bash
git clone --depth 1 --filter=blob:none --sparse https://github.com/DSKPutra/priva-muse-skills.git
cd priva-muse-skills
git sparse-checkout set skills/<kategori>/<nama-skill>
```

Atau unduh seluruh repo sebagai ZIP dari tombol **Code → Download ZIP** di GitHub.

## Pasang ke Muse

1. Salin folder skill yang dipilih (yang berisi `SKILL.md`) ke folder custom skills Muse kamu.
2. Baca `SKILL.md`-nya dulu sampai selesai.
3. Minta Muse memakai skill itu untuk tugas yang relevan, atau sebut namanya secara eksplisit.

## Keamanan — baca sebelum pakai

- **Scan dulu setiap skill sebelum dipakai.** Skill adalah instruksi untuk agen; skill pihak ketiga bisa berisi instruksi berbahaya, exfiltrasi data, atau perintah menjalankan script.
- Repo ini **sengaja tidak menyertakan file executable/script** (`.py`, `.sh`, `.js`, dan sejenisnya), file `.env`, binary, dan file besar. Skill yang ditandai `has_scripts_omitted` di `catalog.json` berarti aslinya punya script yang tidak disertakan di sini, jadi skill itu mungkin tidak lengkap — ambil script-nya hanya dari repo asal setelah kamu scan sendiri.
- Jangan jalankan installer/self-update dari skill mana pun tanpa memeriksa isinya.
- Jangan masukkan API key/password ke dalam file skill.

## Atribusi & lisensi

- Sumber mayoritas: [aicodedecode/awesome-muse-skills](https://github.com/aicodedecode/awesome-muse-skills) — originals MIT, imports lisensi masing-masing per skill.
- Skill lain yang dipasang terpisah tetap milik penulis/repo asalnya; lihat atribusi dan `LICENSE` di folder skill terkait.
- Jika kamu penulis salah satu skill dan ingin atribusi diperbaiki atau skill dihapus dari mirror ini, buka issue di repo ini.
