# Lyric Pal

A songwriting app: lyrics in sections, syllable counts, rhymes and thesaurus, chords and tabs, voice memos, a metronome and tuner, full-screen auto-scrolling lyrics and 40 themes.

- Runs entirely in the browser (installable as a home-screen app). Hosted on GitHub Pages at `https://gravyfbg.github.io/Lyric-Pal/`.
- Songs live in **lyric books**. Each book is one small .json file in the Google Drive of the person who started it (in My Drive), shared with anyone else who uses it. You can keep several books and switch between them from the dropdown at the top of the Library.
- Google access uses the `drive.file` permission only: the app can open files it created or that you picked, nothing else in your Drive.
- Works offline: the app, your songs, the word lists, fonts and themes are kept on the device. Changes made offline wait on the device and save when you're back online.
- Voice memos stay on the device that recorded them. Backup files carry them to another device.
- No server, no AI, no ads, no tracking.

## Files
Everything sits at the top level of the repo, plus the `data` folder:
`index.html`, `config.js`, `sw.js`, `manifest.webmanifest`, `privacy.html`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `README.md`, and `data/` (the word lists for rhymes, the thesaurus, the dictionary and syllable counts, with their licenses).

Never upload personal files (lyric backups, the client-secret JSON from Google Cloud). The repo is public.

## Turning on GitHub Pages
Repo → **Settings** → **Pages** → Source: **Deploy from a branch** → Branch: **main**, folder **/ (root)** → Save. After a minute the app is at `https://gravyfbg.github.io/Lyric-Pal/`.

## Google Cloud setup
Lyric Pal uses the same Google Cloud project as Budget Pal and Recipe Pal. Because the GitHub account was renamed (YummyGravy → GravyFBG), the app moved to `https://gravyfbg.github.io/Lyric-Pal/`, and Google Cloud must allow the new address. Google wants just the site part here, `https://gravyfbg.github.io`, without `/Lyric-Pal`:
1. Google Cloud Console → **Google Auth Platform → Clients** → the web client → **Authorized JavaScript origins** → add `https://gravyfbg.github.io` → Save.
2. **APIs & Services → Credentials** → the API key → **Website restrictions** → add `https://gravyfbg.github.io/*` → Save.
3. If the consent screen asks for a privacy policy link, use `https://gravyfbg.github.io/Lyric-Pal/privacy.html`.
4. Changes can take a few minutes to start working. You can remove the old yummygravy addresses afterwards.

The Google sign-in screen shows the consent screen's app name, currently whatever the consent screen is named. To make it fit all the apps, rename it in Google Cloud Console → Google Auth Platform → Branding.

## About the key in config.js
`config.js` holds the Google OAuth client ID, an API key and the project number. All three are meant to be public in a browser app. None of them gives access to anyone's Drive: that always takes the person's own Google sign-in, and then only to lyric book files (`drive.file`). The API key is restricted in Google Cloud to `https://gravyfbg.github.io/*` and to the Google Picker API. Never put the OAuth **client secret** in the repo. This app doesn't use one.

## First run
1. **First person:** open the site → **Continue with Google** → name the book → **Start a new lyric book**. Then Settings › Backup › **Load backup file** and pick a backup saved from the Claude version (Settings › Backup › Save backup file there). Loading a backup adds its songs to the open book and never removes anything.
2. **Everyone else:** share the book from Settings › Backup & sharing. They open the site → **Continue with Google** → **Open a lyric book shared with me** → pick the book.
3. Add to home screen: Chrome ⋮ → **Add to home screen** (or **Install app**). On iPhone: Safari → Share → **Add to Home Screen**.

## Your data
- Don't edit a book's .json by hand or move it to the trash. Renaming it in Drive is fine.
- Drive keeps earlier versions of the file (Drive → the file → **Manage versions**).
- If two people edit the same song at the same moment, the last save of that song wins. Different songs never overwrite each other.
- Display settings (theme, text size, colors, switches) are saved per device.

## Updating
Upload the changed files to the repo. Each release bumps the `?v=` number on `config.js` in `index.html`, the cache name in `sw.js`, and `APP_VERSION` in `index.html`. Data in Drive is never touched by an update.

## Troubleshooting
- **"Chrome blocked the sign-in window":** tap the button again; sign-in has to start from a tap.
- **"Access blocked" / "redirect_uri_mismatch":** the Authorized JavaScript origin in Google Cloud doesn't match `https://gravyfbg.github.io` exactly.
- **"Sign in to sync" after an hour:** Google sign-ins last an hour. Tapping Continue with Google (or saving a change) renews it.
