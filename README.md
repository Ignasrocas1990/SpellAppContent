# Autocorrect Rehab — dictionary content

This repository holds the ready-to-download dictionary files for the Android
app **Autocorrect Rehab**.

- `dictionaries/fr-FR.json` — French dictionary (338 words).
- `dictionaries/manifest.json` — language list and file checksums.
- `dictionaries/images/en-GB/` — 60 small word pictures for British English
  (OpenMoji 72px PNGs). The app downloads a picture only when the user taps
  "Show picture" in a lesson.

The app downloads `dictionaries/fr-FR.json` from this repository (see
`dictionaryBaseUrl` in the app project).

## Licence

The dictionary data is adapted from these sources:

- Wiktionary (via Kaikki) — CC BY-SA 4.0 / GFDL
- Tatoeba (example sentences) — CC BY 2.0 FR
- Lexique 3 — CC BY-SA 4.0
- FrequencyWords — CC BY-SA 4.0
- OpenMoji (word pictures, https://openmoji.org) — CC BY-SA 4.0

Changes were made. Words were selected, put into levels, and given hints and
tricky-part notes.

The adapted dictionary data is shared under **CC BY-SA 4.0**. The full licence
text is in `LICENSE`.
