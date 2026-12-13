# Xgo Mobile App — API

API-ready — works offline as a demo now, connect your own API key to go live. No keys are included. Never put a real key in code or in chat.

## Correct APIs

### Twitch Helix API (chatbots tab)
- **Base URL:** `https://api.twitch.tv/helix`
- **Auth:** OAuth 2.0
- **Key / token:** `TWITCH_CLIENT_ID="", TWITCH_OAUTH_TOKEN=""`

### YouTube Data API v3 (video tab)
- **Base URL:** `https://www.googleapis.com/youtube/v3`
- **Auth:** API key
- **Key / token:** `YOUTUBE_API_KEY=""`

### Spotify Web API (music tab)
- **Base URL:** `https://api.spotify.com/v1`
- **Auth:** OAuth 2.0
- **Key / token:** `SPOTIFY_CLIENT_ID="", SPOTIFY_OAUTH_TOKEN=""`

### Google Calendar API (routine tab)
- **Base URL:** `https://www.googleapis.com/calendar/v3`
- **Auth:** OAuth 2.0
- **Key / token:** `GOOGLE_CALENDAR_OAUTH_TOKEN=""`

## What you need to supply to go live

- Your own account for that service, your own API key / OAuth token, entered only in your own terminal or config (never in chat, never in code).
- Follow that service's rules and rate limits.

## Honest limits

This is a single-file web app, not a native iOS/Android app. It works offline as a demo now. Each tab's live version needs the buyer's own account and key for that service — no keys are included.

## Google Gemini API (optional)

This product is **Gemini-ready**: it works offline as a demo with no key at all.
Gemini is optional — add the buyer's own key only if they want live AI answers.

- **Base URL:** `https://generativelanguage.googleapis.com/v1beta`
- **Default model:** `gemini-3.8-flash` — 1,048,576 token context, 64,000 token output, multimodal text/image/audio/video in, $0.75/$3.75 per 1M tokens intro, rising to $1.50/$7.50 after 31 Dec 2026.
- **Pro option:** `gemini-3-pro` — $1.25/$5.00 per 1M tokens, 2M context for paid customers.
- **Preview option:** `gemini-3-flash-preview` — $0.50/$3.00 per 1M tokens, 1M context.
- **Endpoint:** `POST /v1beta/models/gemini-3.8-flash:generateContent`
- **Auth:** API key from the buyer's own Google AI Studio account
  (https://aistudio.google.com) — the buyer creates it, the buyer owns it.
- **Env var / config:** `GEMINI_API_KEY` (empty by default) and the `gemini`
  block in `config.example.json`:
  `{"api_key": "", "model": "gemini-3.8-flash", "pro_model": "gemini-3-pro", "endpoint": "https://generativelanguage.googleapis.com/v1beta"}`
- **No key is included.** Never put a real key in code, in config, or in chat.
  The placeholder above is empty on purpose — never invent a key.

No Gemini 5 exists as of Dec 2026 — latest is Gemini 3.8 Flash / Gemini 3 Pro. Updated Dec 2026.

### What Gemini can do

Gemini 3.8 Flash is a multimodal model: text, image, audio and video in, 1,048,576 token context, 64,000 token output, and fast answers. With the buyer's own key in place, it can give
plain-language answers, rephrase things simply, and help draft text.

### Honest limits

Xgo does **not** beat Gemini on raw capability, model size, or scale —
Gemini is built by Google, with far bigger models and infrastructure.
What Xgo offers instead, honestly: a simple offline demo that works with
no key, a one-off price with no subscription, and an app made to help people.
Gemini is a separate Google service with its own terms, pricing, rate limits
and availability; the buyer is responsible for their own key and use.

### What this product does with Gemini

With a key, Gemini can power the in-app chatbot and explain any Xgo product in plain language, right on the phone.

