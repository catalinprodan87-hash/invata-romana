# Învață Româna

**A free app that helps Ukrainian speakers learn the Romanian they need in daily life: greetings, errands, paperwork, renting a home, finding work.**

**[Open the app](https://catalinprodan87-hash.github.io/invata-romana/)** · installs on the phone · works offline after the first visit · no account

![The home screen and a first lesson: a short Romanian dialogue with Ukrainian translation](docs/screenshots/app.png)

## Why

Someone who has just moved from Ukraine to Romania needs words for the pharmacy, the landlord and the town hall, with explanations in Ukrainian. The whole interface is in Ukrainian, and pronunciation is written in Cyrillic.

## What is inside

- **16 short lessons in 5 units**, labelled A1 to B2: first week, errands, documents and appointments, housing, work and interviews
- **439 words and phrases**, each with a translation, pronunciation and an example
- **A daily session** that mixes reviews that are due with one new lesson
- **Several kinds of practice**: recall, dictation, telling similar words apart by ear, short comprehension questions, repeating aloud and building sentences
- **Real-life missions**: rehearse a situation in the app, then go and do it
- **A vocabulary drill**, most frequent words first, and a **timed quiz**: read or hear a word and pick its meaning before the time runs out

## Design choices

- **Spaced repetition.** Words you know come back at growing intervals and words you miss are due again the same day, using a simplified version of the SM-2 method.
- **Honest about speech.** The app gives no pronunciation score, because a browser cannot measure that well. You listen, repeat and compare your recording with the model.
- **Helpful corrections.** Leaving out ă, â, î, ș or ț is not marked as a mistake; the app points out the letters to watch.
- **Private by design.** Progress stays on the device. There is no account and no analytics.

## Tech

React, TypeScript and Vite · Tailwind CSS · installable offline app (PWA, Workbox) · IndexedDB for progress · the browser's own speech tools for audio · Vitest · GitHub Actions and GitHub Pages.

Every build first checks the lesson content. A word without a translation, or a lesson that points to a word that does not exist, stops the build.

## Run it locally

Needs Node.js 22.

```bash
npm install
npm run dev      # http://localhost:5173
npm test         # unit tests and content checks
npm run build    # content checks, type-check and production build
```

The original design is in [`docs/superpowers/specs`](docs/superpowers/specs).

## Licence

[MIT](LICENSE), © 2026 Catalin Prodan. Built with AI-assisted development.
