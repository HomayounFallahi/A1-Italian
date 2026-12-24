# A1-Italian – Vocabulary Master

An interactive flashcard web app for **every word** of *Nuovo Espresso 1 – Glossario* (lessons 1–10): **1436 words**, each with its Persian meaning, part of speech, grammar (articles, plural, adjective forms, verb group), an A1 example sentence with Persian translation, and Italian text-to-speech.

Plain HTML/CSS/JavaScript: no framework, no build step, no backend. Progress is stored in your browser.

## Run it

- **Online:** GitHub Pages — https://homayounfallahi.github.io/A1-Italian/
- **Locally:** open `index.html` in a browser (works from `file://`), or serve the folder: `python3 -m http.server` and visit http://localhost:8000.
- **Offline:** when served over http(s) a service worker caches the app.

## Features

- Four modes sharing one database: **Flashcards**, **Vocabulary list**, **Review**, **Bookmarks** (Review/Bookmarks work per lesson or across all lessons, as cards or list).
- Card: tap to flip; Previous / Next; **Known**, **Needs review**, **Bookmark**; "N / total" counter; swipe left/right on touch screens.
- Nouns: gender, singular/plural, definite article (il/i, lo/gli, l'/gli, la/le, l'/le) in a Word / Article / Complete form table. Adjectives show only the forms that exist (4, 2 or 1). Verbs show infinitive, group (-ARE/-ERE/-IRE) and reflexive status.
- **Pronunciation** with the Web Speech API (it-IT) for the word and the example. Quality depends on the voices installed on your device; a warning appears if no Italian voice exists. Voice and speed are selectable in Settings.
- **Global search** in all modes: Italian, Persian, examples, grammar and lesson names; instant, case/accent-insensitive; each result shows its lesson; click to jump to the word. Press `/` to focus.
- Collapsible lessons with counts and progress; a scrollable, clickable/draggable **progress strip** (new / known / review / current), slider, and ±10 / first / last buttons.
- **Automatic resume** at the exact mode, lesson and word; a **Last position** button.
- **Export / Import** progress as JSON (validated, with an overwrite confirmation). The vocabulary database is never mixed into progress data.
- Light / dark / auto theme, responsive layout, portrait and landscape, keyboard shortcuts (←/→, Space, K, R, B, S, E).

## Project structure

```
index.html            app shell
css/style.css         styles (themes, card flip, responsive)
js/config.js          profile name, LinkedIn URL, repo URL, storage key
js/ui.js              DOM helpers, icons, toasts, dialogs
js/storage.js         localStorage wrapper, export/import validation
js/progress.js        progress state and persistence
js/speech.js          text-to-speech
js/search.js          search index
js/flashcards.js      flashcard rendering and swipe
js/listview.js        collapsible lesson list
js/app.js             controller: modes, sidebar, progress strip, resume
data/vocabulary.json  the vocabulary database (source of truth)
data/vocabulary.js    same data as a script (used on file:// and as fallback)
assets/fonts/         Vazirmatn, Fraunces, Inter (all SIL OFL), bundled locally
sw.js                 offline cache
```

## Data structure

`data/vocabulary.json`:

```json
{ "meta": {...}, "lessons": [
  { "number": 1, "id": "L01", "title": "Lezione 1", "count": 175, "words": [
    { "id": "L01-001", "n": 1, "it": "ciao", "fa": "سلام، خداحافظ (دوستانه)", "pos": "Espressione", "posEn": "Expression", "tts": "ciao",
      "grammar": { "kind": "phr" },
      "example": { "it": "*Ciao*, come stai?", "fa": "سلام، حالت چطوره؟", "tts": "Ciao, come stai?" } } ] } ] }
```

`grammar.kind` is `noun` (with `gender`, `singular`, `plural`, article fields), `adjective` (with `pattern` and `forms`), `verb` (`infinitive`, `group`, `reflexive`), or another part of speech. `*…*` in an example marks the target word.

## Credits

Vocabulary from *Nuovo Espresso 1 – Glossario*, compiled by Homayoun Fallahi following the lesson order of the course. Example sentences and Persian translations were written for this app. This project is not affiliated with Alma Edizioni. Fonts: Vazirmatn, Fraunces, Inter (SIL Open Font License).

## Limitations

- Persian meanings and example sentences should be proofread by a native speaker.
- Speech quality depends on the browser/OS voices.
- Progress lives in the browser's local storage: use Export to move it between devices.

## License

[MIT](LICENSE) © 2026 Homayoun Fallahi
