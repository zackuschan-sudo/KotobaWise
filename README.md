# 言葉智學 KotobaWise

Japanese learning **Progressive Web App (PWA)** inspired by WordWise 3.0 — **offline-ready & installable on iOS and Android**, defaulting to **Traditional Chinese (`繁體中文`)** with a live **English** switch in Settings.

## Live App (GitHub Pages)
**https://zackuschan-sudo.github.io/KotobaWise/**

### Install on Your Phone
- **iPhone / iPad (Safari):** Open the link above → tap **Share** → **Add to Home Screen** → **Add**.
- **Android (Chrome):** Open the link above → tap **Install** (or menu **⋮** → **Install app** / **Add to Home screen**).

## Highlights
- **Local Device Vault (`IndexedDB + localStorage`)**: Dual-layer auto-save with `Save Now` button, live timestamp (`Auto-saved · DD Mon, HH:MM ✓`), cross-tab sync, Full/Delta JSON backup, lossless merge import, and pre-import rollback (`Undo Last Import`).
- **Low-Token Non-JSON Gemini Bulk Import**: Compact pipe-line format (`漢字|平假名|音調核|詞性|JLPT|繁中釋義|英文釋義|日語例句（繁中翻譯）|重點筆記`, ~67% smaller than JSON with auto romaji & verb group) + readable `=== NEXT WORD ===` card format.
- **Post-Quiz 4-Option Meaning Inspector**: Inspect Traditional Chinese & English meanings, readings, pitch contours, examples, and quick `+ Recall` / Dictionary links for **all 4 options** right after answering (Quiz, Practice & Antonyms MCQ).
- **7 Dedicated Japanese Study Sections**:
  1. **假名與濁音道場 (Kana Dojo)** — Gojūon / Dakuon / Yōon charts, confusable kana tips & handwriting canvas pad
  2. **漢字音訓與和漢異義詞 (Kanji & False Friends)** — Multi-reading Kanji breakdown, ZH-JP false friend traps & writing pad
  3. **動詞活用與自他動詞 (Conjugation & Transitivity)** — Algorithmic 13-form conjugator, sound-change drill & `が/を` pair table
  4. **助詞精練專區 (Particle Mastery)** — `は/が`, `に/で`, `を/が`, `へ/に`, `のに/ので`
  5. **敬語與語域實驗室 (Keigo & Register Lab)** — 4-tier register matrix, scenario drills & cushion words
  6. **助數詞與音變特訓 (Counters Lab)** — 10 counter sets (1–10) with irregular sound-change highlights
  7. **JLPT 文型與 ★ 語順重組 (JLPT Grammar & Star Scramble)** — N5–N1 patterns & 4-tile sentence ordering drills
