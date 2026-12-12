# HSK 3.0 Study Reference (Elementary Stage: Levels 1–3)

Open, clean **CSV, JSON, and Markdown** datasets for the **HSK 3.0 Elementary Stage** Mandarin Chinese syllabus (scheduled by CTI for global launch on **December 13, 2026**):

- **1,000 cumulative vocabulary words** across HSK 1 (300), HSK 2 (200), and HSK 3 (500), including Simplified Chinese, Traditional variants, tone-marked Pinyin, English meanings, and parts of speech.
- **90 explicit grammar patterns** across HSK 1 (32), HSK 2 (27), and HSK 3 (31), including formulas, explanations, common mistakes, and bilingual examples.

Maintained by **[Xue Chinese](https://xuechinese.yudis.dev/)** — an independent HSK 3.0 Mandarin learning app for iPhone, iPad, and Android.

## Files Included

| Dataset | CSV (Anki-ready) | JSON | Readable Markdown |
| --- | --- | --- | --- |
| HSK 3.0 Level 1 (300 words) | [`data/hsk-1-words.csv`](data/hsk-1-words.csv) | [`data/hsk-1-words.json`](data/hsk-1-words.json) | [`wordlists/hsk-1.md`](wordlists/hsk-1.md) |
| HSK 3.0 Level 2 (200 words) | [`data/hsk-2-words.csv`](data/hsk-2-words.csv) | [`data/hsk-2-words.json`](data/hsk-2-words.json) | [`wordlists/hsk-2.md`](wordlists/hsk-2.md) |
| HSK 3.0 Level 3 (500 words) | [`data/hsk-3-words.csv`](data/hsk-3-words.csv) | [`data/hsk-3-words.json`](data/hsk-3-words.json) | [`wordlists/hsk-3.md`](wordlists/hsk-3.md) |
| All HSK 1–3 (1000 words) | [`data/hsk-1-to-3-all-1000-words.csv`](data/hsk-1-to-3-all-1000-words.csv) | [`data/hsk-1-to-3-all-1000-words.json`](data/hsk-1-to-3-all-1000-words.json) | — |
| HSK 1–3 Grammar (90 patterns) | [`data/hsk-1-to-3-grammar-90-patterns.csv`](data/hsk-1-to-3-grammar-90-patterns.csv) | [`data/hsk-1-to-3-grammar-90-patterns.json`](data/hsk-1-to-3-grammar-90-patterns.json) | [`grammar/hsk-1-to-3-grammar.md`](grammar/hsk-1-to-3-grammar.md) |

## HSK 2.0 vs. HSK 3.0 Elementary Stage at a Glance

| Level | HSK 2.0 Cumulative Words | HSK 3.0 Cumulative Words | New Words at Level (HSK 3.0) | Grammar Patterns in This Repo |
| --- | ---: | ---: | ---: | ---: |
| HSK 1 | 150 | 300 | 300 | 32 |
| HSK 2 | 300 | 500 | 200 | 27 |
| HSK 3 | 600 | 1,000 | 500 | 31 |

## One-Click Anki Deck Download (.apkg)

Download the ready-to-import Anki package with all **1,000 HSK 1–3 words** pre-organized into 3 subdecks (`HSK 1`, `HSK 2`, `HSK 3`), styled light/dark cards, Simplified + Traditional variants, tone-marked Pinyin, English, part of speech, and links to free browser TTS audio:

- **Direct `.apkg` file:** [`anki/hsk-3-0-levels-1-to-3-xue-chinese.apkg`](anki/hsk-3-0-levels-1-to-3-xue-chinese.apkg) (or download from [GitHub Releases](https://github.com/yudistiraashadi/hsk-3-0-study-reference/releases/latest))

## Quick Import into Anki

1. Download `data/hsk-1-words.csv` (or `hsk-2-words.csv`, `hsk-3-words.csv`, or `hsk-1-to-3-all-1000-words.csv`).
2. Open Anki → **File → Import** and select the CSV file.
3. Keep field separator as **Comma** and enable **First line is header**.
4. Map `simplified` to Front and `pinyin` + `english` (+ `part_of_speech` / `traditional`) to Back.

## Interactive Web Tools & Mobile App

If you want browser Chinese TTS audio, interactive dialogues with independent Pinyin ON/OFF and English ON/OFF toggles, or guided HSK 3.0 mock exams:

- **Searchable HSK 3.0 Word Lists (with TTS audio):** https://xuechinese.yudis.dev/hsk/wordlist/
- **HSK 3.0 Grammar Patterns Guide (All 90 Patterns):** https://xuechinese.yudis.dev/guides/hsk-grammar-patterns/
- **Free 10-Question HSK 3.0 Level Check:** https://xuechinese.yudis.dev/hsk-practice/level-check/
- **HSK 3.0 Syllabus & Transition Guide (Dec 13, 2026):** https://xuechinese.yudis.dev/guides/hsk-3-0/
- **iPhone & iPad App:** https://apps.apple.com/us/app/xue-chinese-learn-hsk-3-0/id6824436440
- **Android App:** https://play.google.com/store/apps/details?id=com.otomindo.xuechinese

In **Xue Chinese**, all 91 HSK 1 lessons (19 units, 300 words, 32 grammar patterns, 50 dialogues), all 19 HSK 1 unit quizzes, unlimited HSK 1 mock exams, the timed HSK 1 graduation exam, and Unit 1 of HSK 2 & HSK 3 (105 lessons total) are free forever with no ads.

## Scope & Disclaimer

- This repository is an **independent educational study reference** compiled for learners preparing for the HSK 3.0 Elementary Stage.
- Xue Chinese is **not affiliated with, endorsed by, or officially connected to CTI (Chinese Testing International)** or the official HSK exam body.
- Coverage currently focuses on the Elementary Stage (HSK 1–3). Intermediate and Advanced levels (HSK 4–9) are not yet included.

## License

Released under the [MIT License](LICENSE).
