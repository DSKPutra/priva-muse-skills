# Publishing Notes

Repo lokal ini disiapkan untuk publikasi ke `DSKPutra/priva-muse-skills`. Belum di-push oleh pembuat paket ini.

## Angka

- Skill dengan `SKILL.md`: 3,399
- File sumber diperiksa: 10,295
- File disertakan: 9,274
- File dikecualikan: 1,021
- Skill yang script-nya dikecualikan (`has_scripts_omitted`): 242
- Ukuran repo sebelum file catatan ini: 77.9 MB

## File dikecualikan per alasan

| Alasan | Jumlah |
|---|---:|
| executable_script | 903 |
| extension_not_allowed | 105 |
| env_or_lockfile | 13 |

## Aturan penyertaan

Disertakan hanya file teks aman: `.md .txt .json .yaml .yml .toml .csv .html .css .svg .xml .xsd .tex .mdx .template` dan `LICENSE*`/`NOTICE`/`COPYING`, maksimal 1 MB per file.

Dikecualikan: executable/script, `.env`, `*.write-lock`, binary/gambar dan ekstensi lain di luar daftar aman, file >1 MB, serta file yang mengandung pola secret atau data pribadi pemilik.

## Kategorisasi

Satu kategori utama per skill, ditentukan aturan keyword transparan dari nama folder + nama dan deskripsi di `SKILL.md` (hit di nama berbobot 3, di deskripsi berbobot 1; seri diputuskan urutan prioritas kategori). Mapping lengkap ada di `catalog.json`. Kategorisasi otomatis ini bisa salah untuk skill lintas bidang; pindahkan manual bila perlu.

## Lisensi

Jangan klaim semua karya pemilik repo. Mayoritas dari aicodedecode/awesome-muse-skills (originals MIT, imports lisensi masing-masing); sisanya dari repo asal masing-masing. Cek `LICENSE`/atribusi per skill.
