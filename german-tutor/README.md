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

## Use it
Open **https://khanty531.github.io/ML/** in Google Chrome. No sign-in and no API key needed.

1. Pick **Find my level**, press the red microphone (or Space), speak German, press it again to send.
2. The first time, Chrome downloads its built-in AI model (a few GB, once). Progress shows in the chat.
3. Allow the microphone when Chrome asks.

## Which AI answers
- **Free (default): Chrome's built-in AI** (Gemini Nano, via the Prompt API). It runs on your own computer,
  so it costs nothing and your answers stay on your machine. It needs Chrome 148 or newer on Windows 10/11,
  macOS 13+, Linux or a Chromebook Plus, about 22 GB of free disk space, and either a GPU with more than
  4 GB of memory or 16 GB of RAM. It does not work on phones yet.
- **Free online AI (automatic fallback):** on phones and computers that can't run the built-in AI, Lena uses Pollinations.ai's free text API. No key, but only one answer every 45 seconds and about 100 a day, and your messages go to Pollinations.ai.
- **Claude (optional): best corrections.** In Settings, choose Claude and paste an Anthropic API key
  (console.anthropic.com → API Keys). The key is stored only in this browser and sent only to api.anthropic.com.
  Each turn is one API call (roughly 2–3k input tokens); Haiku is the cheapest model.

The small on-device model is good for conversation practice but misses more grammar mistakes than Claude.

## How it works
- Speech in: Chrome's Web Speech API (`de-DE`). Chrome sends the audio to Google for recognition, so you need to be online.
- Speech out: the browser's German voice ("Google Deutsch" in Chrome sounds best).
- Your level, mistakes and phrases are stored only in this browser's localStorage. Settings has backup and restore.
- To run it locally: `python3 -m http.server` in this folder and open http://localhost:8000.
