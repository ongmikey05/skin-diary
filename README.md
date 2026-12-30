# Skinseed

*Formerly Skin Diary.*

A private, offline-first iPhone app for tracking skin progress day by day, with a built-in AI assistant that reads your diary and compares your photos over time.

**▶ Try it live:** https://superb-gingersnap-1dc67b.netlify.app/

It opens in any browser and starts empty, because your diary is stored only on your own device. The screenshots below show it filled in. On iPhone, open it in Safari, then Share → Add to Home Screen.

![Skinseed screenshots](screenshots.png)

*Screenshots use drawn placeholder faces and made-up entries, not real photos.*

## Why I built it

I was repairing my skin barrier and wanted to introduce adapalene, a retinoid, slowly while tracking how my skin responded. I wanted a tracker that supported that kind of schedule, kept my photos on my phone, and could tell me honestly whether things were improving, so I used AI to build my own.

## Features

- **Home:** today's photos, a countdown to the next retinoid day and your streak, above a calm calendar of the last three weeks. One tap opens the full month.
- **3 photos a day:** front, left side and right side, taken with a built-in camera that has a round frame, so nothing gets cut off.
- **Themes and colours:** Lilac and Chocolate themes, and 30+ product colours plus a custom colour.
- **Morning and night checklists:** each product belongs to a morning, night or as-needed routine.
- **Slow introduction planner:** bring in a product like adapalene in phases (for example, spot test daily for a week, then full face every 3rd day, then every 2nd), and change any single day. Each phase can run every few days or on chosen weekdays, with a note on when to move on. Each use is logged as a spot test or full face.
- **Test areas:** try a product on one small patch a step ahead of the rest of the face, on its own schedule, and get a warning about products that shouldn't share a night.
- **Ask (free AI chatbot):** ask whether your skin is improving. It reads the whole diary (products, routines, plans, notes) and compares a labelled set of photos: day 1, the day before an active started, a midpoint and the latest days, plus any dates you mention.
- **Photo timeline and compare:** two photos share one circle, and you drag to reveal the change. Plus backup and restore.
- **Sync (optional, off by default):** copies the diary to a private GitHub repository you own, one file per day and per photo. It sends only what changed, waits when offline, and carries on after an interruption. It refuses to connect to a public repository.
- **Private by design:** no accounts or server. Data stays on the phone unless you turn on sync or ask the AI a question, which sends the diary and a few photos to Google's Gemini API.
- **Works offline:** everything except Ask runs with no internet.

## How it works

| Area | Approach |
| --- | --- |
| Platform | Progressive Web App built for iPhone: standalone display, safe-area insets, haptics |
| Front end | Plain HTML, CSS and JavaScript, with no frameworks or dependencies |
| Storage | IndexedDB (days, products, photos and thumbnails as blobs, chats). Photos are resized on the device |
| Camera | `getUserMedia` with a circular guide that matches how photos are displayed, falling back to the system camera |
| AI | Google Gemini API (free tier) called directly from the device with the user's own key: streamed responses, labelled photo selection, and automatic fallback to another Gemini model if one is busy or out of free quota |
| Sync | GitHub REST API called directly from the device with a key limited to one repository. The phone is the source of truth: each run compares saved revisions with what was last sent, and a remote file is deleted only after the user deletes it in the app |
| Offline | A service worker caches every file, with a content-hash version so updates install automatically |
| Security | A strict Content Security Policy: only the app's own script can run, and network access is limited to the Gemini and GitHub APIs |

## Run locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Credits

Fonts: Figtree and Yeseva One, both under the SIL Open Font License (see FONT-LICENSES.txt).

Designed and product-managed by Mikey Ong. Built with AI assistance (Claude by Anthropic).
