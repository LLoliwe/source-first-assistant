# Source-First Assistant

Pryntor's African AI product — hybrid inference demo for #BuildHybridAI 2026.

A single-page web app that answers questions **only** from a fixed set of source documents, cites the source for every fact, and abstains when no source covers the question. Built with Firebase AI Logic using `InferenceMode.PREFER_ON_DEVICE` with automatic cloud fallback.

## What it does

- Shows three synthetic source documents (S1–S3), created for this hackathon. No real client or personal data.
- On-source questions are answered from the sources with citations, e.g. `[S1]`.
- Off-source questions get exactly: `I abstain: no source document covers this question.`
- Displays the inference path actually used (`result.response.inferenceSource`: `in_cloud` or `on_device`).

## Hybrid behavior

The app requests `InferenceMode.PREFER_ON_DEVICE` via Firebase AI Logic (web SDK v12.6.0, ESM from gstatic). In this demo browser (Chrome 156 without the on-device LanguageModel API in this context), availability reports `no-api`, so the SDK automatically falls back to the cloud model (`gemini-3.5-flash-lite`) — the designed hybrid behavior. On a browser with the on-device model available, the same code runs on-device with no changes.

## Running it

1. Create a Firebase project (Spark/free plan works) and register a web app.
2. Enable Firebase AI Logic with the Gemini Developer API provider.
3. App Check is enforced. Register a reCAPTCHA v3 site key for your domain in the Firebase console (App Check → your web app) and set it as `APPCHECK_SITE_KEY` in `index.html`. For local development you can register a debug token instead and set `self.FIREBASE_APPCHECK_DEBUG_TOKEN`.
4. Create `config.json` next to `index.html` with your Firebase web config (`{"apiKey": "...", "authDomain": "...", "projectId": "...", "storageBucket": "...", "messagingSenderId": "...", "appId": "..."}`). `config.json` is deliberately not committed, so no API key lives in this repository; the deployed copy is protected by API-key HTTP-referrer restrictions and App Check.
5. Open `index.html` in a browser (serve the folder over HTTP).

## Screenshots

- `screenshot-initial.png` — the app and its three synthetic source documents.
- `screenshot-cited-answer.png` — on-source question answered from `[S1]` with citation; inference path `in_cloud`.
- `screenshot-abstain.png` — off-source question; the assistant abstains.

## Demo video

`demo.mp4` (18s) walks through: sources shown → cited on-source answer via hybrid inference → off-source abstention.
