# Business Vocabulary Spelling Bee

An interactive, audio-based spelling bee for practicing business English vocabulary and Thai translations. Words are organized into weeks, played back with text-to-speech, and scored on both English spelling and Thai translation accuracy.

Live data is stored in Firebase (Firestore), so anyone with the link can practice, while only the site owner can add, edit, or delete weeks.

---

## Features

- **Week-based word lists** — organize vocabulary into weeks (e.g. Week 1, Week 2...), each with its own set of words.
- **Listen-only prompts** — no word or translation is shown on screen; the word is spoken aloud via the browser's built-in text-to-speech (Web Speech API), and can be replayed anytime with "Listen Again."
- **Dual-answer scoring** — for each word, you must correctly type *both* the English spelling and the Thai translation to earn a point.
- **Answer comparison, on demand** — after checking (or skipping) a word, your answer and the correct answer are shown side by side; nothing advances until you click **Continue →**.
- **End-of-round summary** — final score plus a list of missed words to review.
- **Public read, admin-only write** — anyone with the link can pick a week and take the quiz. Only the logged-in admin can add, edit, or delete weeks.

---

## Tech stack

- Plain HTML/CSS/JavaScript — a single static file, no build step.
- **Firebase Firestore** — stores weeks and their word lists, publicly readable.
- **Firebase Authentication** (Email/Password) — gates write access to a single admin account.
- **Web Speech API** (`SpeechSynthesisUtterance`) — browser-native text-to-speech, no audio files needed.
- **GitHub Pages** — free static hosting for the file.

---

## Using the app

### As a visitor
1. Open the page and pick a week from the list.
2. Click **🔊 Listen Again** to hear a word as many times as needed.
3. Type the English spelling and the Thai translation.
4. Click **Check** (or **Skip** if you're stuck).
5. Compare your answer against the correct one, then click **Continue →**.
6. After the last word, review your score and the list of missed words.

---
## Notes & limitations

- Text-to-speech quality and available voices depend on the visitor's browser/OS — most modern browsers (Chrome, Edge, Safari) support it well.
- Thai translation checking is an exact string match, so answers must be typed precisely (no partial credit for near-matches).
- All app data lives in Firestore's free tier, which comfortably covers personal or small-classroom use.

