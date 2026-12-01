# Reel Diary

**A private diary for every film you watch, as an iOS app.** Pick tonight's film by mood and time, log what you watched, rate it, and see your taste over the year.

![Reel Diary demo](media/preview.gif)

[Watch the full demo video](media/demo.mp4) (78 s, screen recording on iPhone)

## Features

- **Onboarding by mood:** choose how you feel (slow-burn, cozy, hype…) and how long you have, and the app matches films to your taste and tells you why.
- **Taste test:** swipe right on films you would watch, left to skip. The answers seed your recommendations.
- **Tonight:** a featured pick plus mood chips (cozy, mind-bending, heartbreaking…) and a time limit (≤ 90, ≤ 120, ≤ 150 min). Each suggestion says why it fits, for example the runtime and the genres you like.
- **Who's watching:** pick an age group (Kids 0–6, Kids 7–12, Teens or Adults) and suggestions are filtered by each film's age rating. This is age-appropriate filtering, not parental control.
- **Log and watchlist:** log a film with a rating (and mark rewatches), or add it to the watchlist.
- **Friends without accounts:** compare diaries by sharing a friend code, then see your taste match percentage with each friend. There are no accounts and nothing syncs in real time.
- **Diary stats:** hours watched, films logged and average rating, with a yearly goal ring you can adjust.
- **Achievements:** badges such as First Frame, Double Digits, Genre Hopper and Kindred Taste (an 80% taste match with a friend) that unlock as you log films.
- **Profile and history:** recent logs, a genre breakdown and a watch-days calendar heatmap.
- **Pro tier (design mock-up):** unlimited picks and deeper stats (heatmap, genre breakdown) are shown as locked Pro features with a "Go Pro" screen. There is no real payment or subscription behind it; it demonstrates how a paid tier would look.
- **Private by design:** the diary is kept on the device.

## Screenshots

| Onboarding | Taste test | Tonight | Diary | Profile |
|---|---|---|---|---|
| ![Onboarding](screenshots/01-onboarding.jpg) | ![Taste test](screenshots/02-taste-test.jpg) | ![Tonight](screenshots/03-tonight.jpg) | ![Diary](screenshots/04-diary.jpg) | ![Profile](screenshots/05-profile.jpg) |

## Try the web version

`index.html` is a single-file web version of the app that mirrors its design and flow. It runs entirely in the browser with no server, no account and no network requests.

```bash
git clone https://github.com/ArdanKani/ReelDiary-app.git
cd ReelDiary-app
open index.html        # macOS; on Windows use: start index.html
```

Best viewed at phone width (open it on a phone, or use your browser's device mode).

The web version uses a bundled sample catalogue of **fictional films**, so titles, directors and posters are made up and not real movies.

## About the project

Reel Diary started as an iOS app project, built with Xcode and SwiftUI, and the web version follows the same design tokens and layout as the app. The demo video was recorded on an iPhone.

## Author

**Ardan Kani**: Energy Systems Engineering student at Yaşar University, Izmir. Portfolio: https://ardankani.github.io

