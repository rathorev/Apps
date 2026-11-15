# GahanAdhyaay (गहनाध्याय) changelog

Versioning: SemVer with a 0.x beta phase. File names carry the version after the name.

## 0.1.0-beta-2 · 15 Nov 2026

### New
- **Hide timer in Practice mode**: a setting in Quiz Setup (off by default). The timer keeps counting quietly, so the Results screen still shows the time taken.
- A 🙈 Timer / ⏱ Show button in the Practice quiz header turns the timer on or off at any time.
- Exam mode always shows the timer.

## 0.1.0-beta-1 · 13 Nov 2026 · base release

Built from Smart Quiz Studio v0.3.0-beta-3, so every earlier feature is included.

### New
- **Content Review mode** (F-19), opened from a new header switch: Review, Practice, Exam.
- Chapters with several sections each; create, rename, delete, reorder.
- Paste text from a book or summary; pasted content is cleaned to text formatting only.
- **Split into sections** at headings or numbered titles, or about every 250 or 500 words.
- Five section tags: Important, Needs more focus, Confusing, Memorize, Understood.
- Typed notes per section: Important point, Needs focus, Question, Memory aid, Own summary.
- Link each section to a quiz Topic; **Start quiz from this review** practices those questions.
- **Listen**: reads the selection or the whole section with on-device voices, sentence by sentence; Pause, Stop, speed and voice settings kept per device; online voices off by default.
- Highlight selected text; start a note from selected text.
- **Recite from memory**: hide the text, write what you remember, compare, save as an Own summary note.
- Mark sections reviewed; reviewed count shown on the dashboard.
- Export a chapter file (.json), a printable study sheet (.html) or a notes-only file (.md); import chapter files.
- Chapters, tags and notes are saved with Save Progress and merged by Append.
- Backup status shown in the review window.

### Changed
- Product name, title, header, sign-in screen and About card.
- Storage key is now `gahanadhyaay_v1`; progress file is `gahanadhyaay_progress.json`.
- Built-in sample questions renamed (IDs GA-01 and up) and extended to 22.
- Older changelog entries are labelled "Smart Quiz Studio".
- Note IDs from imported files are reduced to safe characters.

### Compatibility
- Smart Quiz Studio progress files load with Replace or Append. Existing review chapters are kept.
- Smart Quiz Studio browser data is not read automatically; save progress there and load it here.

### Known limitations
- Chapters live in browser storage (size limit; browsers can clear it). Use Save Progress or a chapter file as the backup. IndexedDB is planned.
- Images and tables in pasted text are not kept. Highlight works within one paragraph.
- No review-again date or back-to-section links after a quiz yet.
- Listen depends on the voices installed in the OS and browser; the current sentence is not highlighted.

### Tested
Playwright in Chromium: no page errors; paste and import sanitising (script, image, event and javascript: payloads removed); split, tags, notes, highlight, Listen (stubbed speech), recite, exports, quiz handoff, reload persistence, Replace and Append, Smart Quiz Studio progress file; no horizontal overflow on phone, portrait tablet and landscape tablet. Not tested with real speech voices or on a physical tablet.
