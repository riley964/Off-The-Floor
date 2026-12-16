# Off the Floor

A daily tidying checklist that turns chores into songs. Give each task a number of songs (two for the dishes, one for making the bed), tap **Start**, and your Spotify playlist plays. When the last song ends, an alarm rings and you tick the task off. Finish everything for a day to grow your streak.

It is a single static `index.html`. There is no backend and no build step. Your tasks, streak and Spotify tokens are stored in your own browser (`localStorage`).

## What it does

- Daily task list with a progress bar and a four-week habit calendar.
- Each task has a song count. The timer is the songs themselves, not a clock.
- A spinning record in the middle shows the album cover of the song that is playing.
- A small record in the top right shows the song that is **next up**.
- Skip, pause and resume, a song progress bar, and an alarm when the last song finishes.
- Records slide and spin between songs, and a tonearm drops when the music starts.
- Stats for tasks completed and songs cleaned to, plus a time estimate for what is left today.
- Without Spotify connected it falls back to a plain timer (songs x average song length).

## Setup

### 1. Create a Spotify app

1. Go to the [Spotify Developer Dashboard](https://developer.spotify.com/dashboard) and create an app.
2. Add your **Redirect URI** (see "Run it" below). It has to match the page's address exactly, including the trailing slash.
3. Copy the app's **Client ID**.

The app uses the PKCE login flow, so there is no client secret. Never put a client secret in this repo.

Spotify only lets this app control playback for Premium accounts, and apps in development mode only work for accounts you have added under User Management in the dashboard. Check Spotify's current developer-mode rules if login fails.

### 2. Run it

**GitHub Pages (recommended)**

1. Push this repo to GitHub.
2. In the repo go to Settings > Pages, choose "Deploy from a branch", branch `main`, folder `/ (root)`.
3. Your site will be at `https://YOUR-USERNAME.github.io/off-the-floor/`. Add exactly that (with the trailing slash) as a Redirect URI in the Spotify dashboard.

**On your computer**

```
python3 -m http.server 8000
```

Open `http://127.0.0.1:8000/` (Spotify does not accept `localhost`, use `127.0.0.1`) and add that as a Redirect URI too.

### 3. Connect

1. Open the page and expand **Music settings**.
2. Paste your Client ID (or set the default `CLIENT_ID` near the top of the script in `index.html`).
3. Paste a Spotify playlist link and set the average song length (only used for the fallback timer).
4. Press **Connect Spotify** and approve.
5. Open Spotify on your phone or computer, then tap **Start** on a task. The playlist plays on that device, shuffled.

## Files

- `index.html` - the whole app (HTML, CSS and JavaScript)

## Licence

Add a licence file of your choice before sharing widely (MIT is a common pick).
