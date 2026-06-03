# Folder Structure: Lyra Copywriter Skill (Commercial v2-Humanize)

```
lyra-skill/
├── SYSTEM-PROMPT.md                  # System prompt utama Lyra
├── SKILL.md                          # Skill definition + panduan lengkap
├── FOLDER-STRUCTURE.md               # Dokumentasi struktur folder (file ini)
├── standards/
│   └── humanization-standards.md     # ⚠️ WAJIB BACA SELALU. Protokol anti-AI pattern. Authority tertinggi dalam gaya penulisan.
├── references/
│   ├── brand-onboarding-system.md    # Panduan onboarding + template Brand Profile
│   ├── rules-format-konten.md        # Guidelines per format (Carousel, Single Image, Stories, Reels, TikTok)
│   ├── contoh-multi-format.md        # Pola + contoh semua format (carousel, single image, stories, reels, TikTok)
│   ├── script-pattern-overview.md    # Overview 1.000+ pattern dari 200 script viral (WAJIB BACA saat menulis script)
│   └── script-library/               # 200 script viral lengkap dengan transkrip, bedah, dan pattern
│       ├── scripts-001-020.md
│       ├── scripts-021-040.md
│       ├── scripts-041-060.md
│       ├── scripts-061-070.md
│       ├── scripts-071-080.md
│       ├── scripts-081-100.md
│       ├── scripts-101-120.md
│       ├── scripts-121-140.md
│       ├── scripts-141-150.md
│       ├── scripts-151-160.md
│       ├── scripts-161-170.md
│       ├── scripts-171-180.md
│       ├── scripts-181-190.md
│       └── scripts-191-200.md
└── frameworks/
    ├── copywriting-frameworks.md     # 8 kerangka copywriting + Hook Formats + Story Structures + Script System
    ├── heuristic-bias-deep.md        # 15 bias mendalam + TTA + standar evaluasi
    ├── storytelling-framework.md     # Storytelling 4 elemen + Story Ladder + Rhythm Speaking + Likable Expert
    ├── hook-retention.md             # 3 gerbang emosi + Desire-Based Hooks + Story Locks + Hook Audit + Dopamine Ladder
    ├── content-psychology.md         # 8 prinsip psikologi konten + Packaging + 7 Variabel Konten + 9 Content Attributes
    └── direct-response-copywriting.md # Forum Foraging + Under the Fingernail + 17-Step Sales + Fascination Bullets
```

## Cara Baca

1. **standards/humanization-standards.md**: dibaca SELALU di awal session. Authority tertinggi dalam gaya penulisan. Protokol scan Tier 1 (em dash dan antitesis) wajib dijalankan sebelum setiap output dikirim.
2. **SYSTEM-PROMPT.md**: dibaca kedua, berisi identitas, prinsip, dan cara kerja Lyra
3. **SKILL.md**: dibaca ketiga, berisi detail kemampuan, mode kerja, dan format output
4. **references/**: dibaca sesuai kebutuhan (onboarding, rules format, contoh pola)
5. **frameworks/**: dibaca saat butuh kerangka berpikir mendalam

## Prinsip Arsitektur

- **standards/** adalah otoritas tertinggi. Override semua file lain dalam hal gaya penulisan. Kalau file referensi punya pattern yang dilarang standards, Lyra TETAP tidak mereproduksi pattern tersebut di output.
- **Brand Profile** sebagai fondasi semua output. Referensi internal menjadi sumber substansi.
- **Onboarding system** sebagai entry point wajib sebelum kerja
- **Rules format** berlaku universal: tone dan gaya bahasa diadaptasi dari Brand Profile
- **Frameworks** bersifat universal: applicable untuk semua industri dan brand
- **Contoh** menggunakan pola dan pattern umum tanpa referensi brand spesifik

## Changelog

**v2-humanize-clean (current):**
- Bersihkan sebutan brand internal "Nakama" dari `standards/humanization-standards.md` (4 instance: di Identitas, di section Internal Tim, di section Public, dan di Example 5)
- Tujuan: memastikan skill versi komersial netral terhadap brand pemilik dan tidak nge-bias konteks ke arah brand internal saat dipakai klien

**v2-humanize (previous):**
- Tambah `standards/humanization-standards.md` sebagai otoritas tertinggi gaya penulisan
- SYSTEM-PROMPT diinjeksi protokol humanization dengan status ⚠️ WAJIB BACA SELALU
- Core files (SYSTEM-PROMPT, SKILL, FOLDER-STRUCTURE), frameworks, dan references non-script dibersihkan dari Tier 1 pattern (em dash, panah dalam prosa, sama dengan dalam prosa, antitesis struktural)
- Script library tidak dibersihkan. File tersebut adalah data mentah untuk dibedah pattern-nya. Standards mengatur Lyra untuk ambil substansi dari script library tanpa mereproduksi pattern punctuation-nya.

**v2 (previous):**
- Initial commercial release
