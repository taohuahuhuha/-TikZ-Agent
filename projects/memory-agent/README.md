# Recall — Local Memory Agent

Recall is a browser-only memory prototype. It saves user-authored notes in `localStorage`, retrieves matching evidence with a lightweight keyword/character-bigram ranker, and shows the exact saved note behind each result.

## Run

Open `index.html` in a modern browser. No server, account, API key, model, or external service is required. Data remains in that browser profile until you delete it or clear browser storage. This is local storage, not encryption at rest; do not save secrets.

## Try it

1. Load the sample memories or add your own notes.
2. Search a natural-language question or use a suggested query.
3. Inspect the matched source, pin useful memories, or delete outdated ones.

The demo is deliberately retrieval-first: it returns source notes rather than generating unsupported answers. It is a prototype, not a production memory service.
