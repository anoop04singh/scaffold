# Scaffold - Paper to First Commit

Implementation-first research paper extractor.

## Setup

1. Create `.env` from `.env.example`.
2. Set `GEMINI_API_KEY` in `.env`.
3. Install dependencies:

```bash
npm install
```

4. Start:

```bash
npm start
```

Open `http://localhost:3000`.

## Security

- Gemini API key is loaded only on the server via `dotenv`.
- Frontend calls `/api/gemini` proxy route.
- `.env` is gitignored.

## What it generates

- Core contribution in developer terms
- Key primitives
- Dependency map
- Protocol steps with code hints
- Implementation roadmap
- Runnable starter scaffold in target language
