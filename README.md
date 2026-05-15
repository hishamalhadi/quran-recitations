# Quran Recitations

Audio + per-ayah timing data consumed by the [Quran Tools](https://github.com/hishamalhadi/quran-tools) iOS app.

Recitation assets are attached as **release assets**, one release per reciter+version (e.g. `hisham-al-hadi-v20260514`). Each release contains:

- `manifest.json` — reciter info, available surahs, file sizes, SHA256
- `{NNN}.m4a` — gapless surah recording, AAC 64 kbps mono
- `{NNN}.json` — per-ayah timestamps `[ayah, start_ms, end_ms]`

Built by `tools/align/` in the [Quran Tools repo](https://github.com/hishamalhadi/quran-tools).
