# TrieVox – Voice Assistant

A browser-based voice assistant built with HTML, CSS and JavaScript. It uses a **Trie** (prefix tree) for live command suggestions and rule-based intent detection to perform actions such as opening YouTube, Google Maps, weather, news and timers.

**Live demo:** https://samkarpagam07.github.io/TrieVox/ *(open in Google Chrome – speech recognition is not supported in Firefox)*

## Features
- Voice input using the Web Speech API (English, Tamil, Hindi, French, Spanish)
- Trie-based prefix autocomplete over 29 commands, with a live visualisation of the Trie
- Rule-based intent and entity extraction (weather, play, call, news, navigate, search, open, timer, alarm)
- Real actions: YouTube, Google Maps, Google Search, Google News, timers
- Query count and average latency shown live

## How it works
1. Speech (or typed text) is captured and shown in the input box.
2. The text is used as a prefix to search the Trie, which returns matching commands.
3. Keyword rules decide the intent and the remaining words become the entity (e.g. `play arijit singh` -> PLAY, `arijit singh`).
4. The matching action opens the relevant website in a new tab.

## Run locally
Download `index.html` and open it in Chrome. No installation needed.

## Tech
HTML, CSS, JavaScript (Trie data structure, Web Speech API, Canvas)
