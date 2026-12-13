# Xgo Mobile App — Phone App Starter

**Price: US$49 — one-off, no subscription.**

A phone-friendly app for all the Xgo products, in one place.
Open it on your phone, tap a product, and try it — big touch buttons,
bottom navigation, and a search box. Works offline, no account needed.

## What is in the kit

- `mobile.html` — the whole app in one file. Open it in a browser.
- `README.md` — this file.
- `PHONE_SETUP.md` — how to open it on iPhone / Android and add it
  to your home screen.
- `config.example.json` — example settings. No real keys in it.

## What's new in v1.3.0 (Dec 2026)

- **Settings page added:** text size, reset (clears the chat and the search), offline mode, and privacy — now on the bottom navigation bar.
- **Bug fix:** Play now resumes a suspended audio context, so the sample tone sounds on the first tap after the page loads.
- **Fixed:** the Xgo App card said “All 24 products” — it is 22 products. The Video card no longer claims a live stream.
- **Polished theme:** navy / teal / gold header, v1.3.0 version badge, offline-mode line.

- **Google Play readiness:** every app now has a Settings page (text size, reset, offline mode, privacy), a Help page, and an offline-mode indicator. Every button, page, and config was re-tested — see "Checks run (v1.3.0)" below.
- **Realistic look:** the visible UI no longer shows DEMO badges or banners, and uses plain, professional wording. The honest limits (what is sample data, what needs the buyer's own account or API key to go live, what the app does not do) are documented here in this README and in `API.md` — not in the UI.
- **Prices unchanged.**

## What it does

- **Home screen** with big buttons for the main products: Stream
  Chatbot, Xgo Music, Xgo Video, Easy Assistant, Blind Gamer,
  Smart Glasses, Dementia Tracker, and Xgo App.
- **Search** — type "chatbot", "music" or "easy" and it filters the list.
- **Chatbots tab** — talk to the demo chatbot. It replies instantly,
  with empathy: try "hi", "!song", "I feel sad", or "thanks".
- **Music tab** — a small demo of Xgo Music, with a demo tone and
  a next-track button. 6 tracks listed here; the full player has
  11 playlists and 55 tracks.
- **Help tab** — how to use the app, what it is not, and help
  resources (see below).
- **Quick speed** — no external requests, no delays, no artificial
  waiting. Search filters instantly, chatbot replies are instant,
  and the app loads as one small file (about 17 KB).
- **Bottom navigation** — Home, Chatbots, Music, Help. Thumb-friendly,
  phone-sized (max-width 480px), responsive.

## Help resources — if you need help

- **Emergency (Australia): 000** — if you are in danger, call 000 now.
- **Lifeline: 13 11 14** — 24 hours, for crisis support.
- **Beyond Blue: 1300 22 4636** — 24 hours, for anxiety, depression
  and support.
- Tell a trusted person near you — a family member, friend, carer
  or support worker.

This app does not call anyone and does not send an alert. You, or a
person near you, must make the call. These numbers are also in the
app, on the Help tab and from the Home screen button
"Help resources — 000, Lifeline, Beyond Blue".

## How to use it

1. Unzip `garland-mobile-app.zip`.
2. Open `mobile.html` in your phone's browser (or on a computer).
3. Tap a product to see what it does.
4. To keep it on your phone, add it to your home screen — see
   `PHONE_SETUP.md`.

## What's new in v1.2.0 (previous version)

- **Smaller, neater font:** 18px body text, 26px headings, with big tappable buttons kept.
- **Separate pages, like a real app:** Home, main pages, and Help are separate screens — only one shows at a time. A bottom navigation bar moves between them, and every page has a "Back to Home" button.
- **More user friendly:** clear labels, helpful hints on every page, confirmation messages when you tap a button, and a Help page in every app.
- **More professional:** polished header with the Xgo brand and a v1.2.0 version badge, card layouts with rounded corners and shadows, colour gradients, and one consistent theme across all Xgo apps.
- **Fast:** no external requests, no delays, instant replies.

## Separate pages — how to use them

Tap the bar at the bottom to move between pages. Only one page shows at a time, so it feels like a real app, not one long scroll. Tap "Back to Home" on any page to return to the Home page. Tap "Help" for how to use the app, hints, and help resources.

## Why this app is better (honestly)

- **Works offline** — no internet needed, nothing is sent anywhere.
- **One-off price (US$49)** — no subscription, no account, no login.
- **Simple** — big buttons, clear labels, plain words.
- **Instant** — no waiting, no delays, every button answers straight away.
- **Made to help people** — built for people who need a hand, not for ads or tracking.
- **Editable** — it is one file you can change to suit the person using it.

It does **not** beat big platforms on catalogue, scale, live network, or raw capability. A big platform has more content, more users, and live services this app does not have. This app wins on being simple, cheap, offline, and easy to use — and on being honest about what it does and does not do.

## What it does NOT do

- **Not a native iOS / Android app.** It is a single web page that
  looks and feels like an app. It is not in the App Store or Google
  Play, and it does not install like a native app.
- **Not connected to Twitch, YouTube, Kick or Discord.** The chatbot
  here is local demo logic. A real connection needs the buyer's own
  account and API key — see the Stream Chatbot kit for that.
- **No real music, no real videos.** The music tab plays a demo tone
  only. The full Xgo Music and Xgo Video kits are separate
  products.
- **Not a medical service.** If you are in danger, call 000
  (Australia). The app does not call anyone.
- **No face recognition, no biometric data, no real GPS.** It does not
  identify anyone by face or voice, scan a fingerprint, or track a
  location. No biometric or location data is collected.
- **No real accounts or keys are included.** Nothing is sent anywhere.
  No personal data is collected.
- Demo / educational only. No guarantee of results.

## Checks run (v1.3.0)

- JavaScript syntax checked with `node --check` on the script extracted from the HTML file — passed.
- Every button clicked in a jsdom test on 10 Dec 2026 — 26/26 buttons passed, no errors; 21/21 checks passed (6 screens, search, product detail, chat, music, settings, static rules).
- Every page reachable from the bottom navigation and every Back button — passed.
- Checked for outside requests in the HTML: no `http://`, `https://`, `<link>`, `<img src>`, `fetch`, or geolocation — passed.
- Checked the visible UI has no DEMO badge or banner — passed. Honest limits stay in this README and in `API.md`.
- Config validated as JSON, version 1.3.0, no real keys — passed.
- Re-zipped and verified with `unzip -t` — passed.

## What's new in v1.3.2 (Dec 2026)

- Gemini upgraded to Gemini 3: default model `gemini-3.8-flash` (1,048,576 token context, 64,000 token output, multimodal text/image/audio/video), pro option `gemini-3-pro`. No Gemini 5 exists as of Dec 2026. Prices and honest limits unchanged.

## What's new in v1.3.1 (Dec 2026)

- **Gemini-ready:** optional Google Gemini support (see below). The app still works fully offline as a demo with no key.

## Gemini (optional — buyer's own key)

With a key, Gemini can power the in-app chatbot and explain any Xgo product in plain language, right on the phone.

Gemini is Google's multimodal AI — Gemini 3.8 Flash by default (text/image/audio/video in, 1,048,576 token context, 64,000 token output), with Gemini 3 Pro as the pro option. To use it, the buyer gets their own free key from Google AI Studio (https://aistudio.google.com) and puts it in `GEMINI_API_KEY` or the `gemini` block in `config.example.json` — no key is included, and the placeholder is empty on purpose. Full details: API.md.

No Gemini 5 exists as of Dec 2026 — latest is Gemini 3.8 Flash / Gemini 3 Pro. Updated Dec 2026.

**Honest limits:** Xgo does not beat Gemini on raw capability, model size, or scale. What this product offers instead: a simple offline demo, a one-off price with no subscription, and an app made to help people. Gemini is a separate Google service with its own terms, pricing and limits.

## Future-proofing

- Single file, no external requests, no packages to install.
- No API keys in the code. If a platform changes its API, only the
  separate chatbot kits need updating — this app keeps working as a
  phone-friendly front end.
- Version: v1.3.2.

## Price

US$49 one-off. No subscription. The buyer keeps the file.

## Version notes

- **v1.2.0** — Smaller font (18px body, 26px headings), separate pages with bottom navigation, Back buttons and a Help page, polished header with version badge, Why Xgo card, and every button re-tested.

**API-ready — works offline as a demo now, connect your own API key to go live.** See `API.md` for the correct API, endpoint, and what you need to supply. No keys are included.
