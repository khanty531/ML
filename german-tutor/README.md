# Sprechtrainer – German speaking tutor

A one-file web app for Google Chrome. You speak German into the microphone; Lena, your tutor,
answers out loud in natural everyday German, corrects your mistakes with a simple English
explanation, and asks the next question.

## What it does
- **Find my level** – a short adaptive spoken test that places you at A1–C2 and saves it.
- **Conversation & role-plays** – small talk, café, doctor, job interview, flat viewing, Bürgeramt.
- **Everyday native phrases** – one real-life phrase per turn, then a situation to use it in.
- **Mistake log** – every correction is saved in your browser, grouped by rule and counted.
  *Practise my mistakes* builds drills from the ones you make most.
- **Phrasebook** – every native phrase you meet is collected with an example.
- Repeat / slower playback, Space bar push-to-talk, typing as a fallback, export/import of progress.

## How to run
1. Open `index.html` in **Google Chrome** (double-click it, or serve it: `python3 -m http.server` and open
   http://localhost:8000). Serving it from localhost means Chrome remembers the microphone permission.
2. Click **⚙️ Settings** and paste an Anthropic API key (console.anthropic.com → API Keys).
3. Choose **Find my level**, press the red 🎤 (or Space), speak, press again to send.

## How it works
- Speech in: Chrome's Web Speech API (`de-DE`). Chrome sends the audio to Google for recognition, so you need to be online.
- Speech out: the browser's German voice ("Google Deutsch" in Chrome sounds best).
- Brain: Claude via the Anthropic Messages API, called directly from the browser. The key, your level,
  mistakes and phrases are stored only in this browser's localStorage.
- Costs: each turn is one API call (roughly 2–3k input tokens). Haiku is the cheapest option in Settings.
