# Ngomong Mandarin 说中文

Aplikasi web penerjemah Indonesia ⇄ Mandarin untuk belajar dan jalan-jalan ke China.

- **Bicara → Mandarin**: ngomong bahasa Indonesia, dapat Hanzi + pinyin + arti per kata, lalu diucapkan dalam bahasa Mandarin.
- **Scan → Indonesia**: foto menu, papan jalan, label atau struk (atau ketik Hanzi / pinyin) dan langsung diterjemahkan.
- **Kosakata HSK**: 11.470 kata HSK 3.0 (level 1–6 dan 7–9) dan HSK 2.0, dengan pencarian, suara, arti Indonesia, contoh kalimat dan tanda hafal.

## Dua mode

| | Gratis (default) | Claude (isi API key di ⚙️ Pengaturan) |
|---|---|---|
| Terjemahan | Google Translate (endpoint publik) | Claude Opus 5.5 |
| Scan foto | OCR di browser (Tesseract) | Claude membaca foto |
| Contoh kalimat | — | ✓ |
| Biaya | Gratis | Sesuai pemakaian di akun Anthropic |

Mikrofon memakai pengenalan suara browser (Chrome/Edge/Safari), suara Mandarin memakai suara bawaan perangkat. API key hanya disimpan di `localStorage` browser dan dikirim langsung ke `api.anthropic.com`.

## Menjalankan

Situs statis, tanpa build. Buka lewat server lokal, misalnya:

```bash
python3 -m http.server 8000
```

lalu buka http://localhost:8000. Untuk GitHub Pages: Settings → Pages → Deploy from a branch → `main` / root.

## Sumber & lisensi

- Daftar kosakata: [drkameleon/complete-hsk-vocabulary](https://github.com/drkameleon/complete-hsk-vocabulary) (MIT), arti dari CC-CEDICT.
- Library di `vendor/`: lihat `vendor/LICENSES.txt` (@anthropic-ai/sdk, pinyin-pro — MIT; tesseract.js — Apache-2.0).
