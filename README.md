# Spotify Shuffle

Play a random song from your albums, playlists, and liked songs — inspired by classic iPod shuffle.

The App picks a random track from your library and plays it in the browser via the Spotify Web Playback SDK. Requires Spotify Premium.

## Stack

| Layer | Choice | Why |
|-------|--------|-----|
| Web | Vite + React + TypeScript | Desktop player, OAuth with PKCE |
| Mobile | Expo (SDK 58) in `mobile/` | Shared path toward iOS and Android |

Library fetching and shuffle selection live in `shared/` and are imported by both apps. Login, token storage, and in-browser playback stay in the web app.

## Prerequisites

- Node.js 22+ (Expo SDK 58). The web app also runs on this.
- A [Spotify Developer app](https://developer.spotify.com/dashboard)
- Spotify Premium (required for in-browser playback)

## Spotify dashboard setup

In your app settings at [developer.spotify.com/dashboard](https://developer.spotify.com/dashboard):

1. **Redirect URI** — add exactly (Spotify rejects `localhost`; use the loopback IP):
   ```
   http://127.0.0.1:5173/callback
   ```
2. Save.
3. Enable the **Web Playback SDK** for this app (in app settings).

For production, also add:

```
https://spotify-shuffle.com/callback
```

## Run locally

```bash
npm install
npm run dev
```

Open **http://127.0.0.1:5173** (not `localhost`), click **Log in with Spotify**, approve access, wait for "Playing in this browser", then hit **Shuffle & Play**.

If you logged in before playback was added, log out and back in — new scopes (`streaming`, playback state) are required.

## Run on a phone

The Expo app is in `mobile/`. It can log in with Spotify, load your library through `shared/`, show the counts, and open a shuffled track in the Spotify app. Pause/auto-advance from inside this app still needs Spotify App Remote.

```bash
cd mobile
npx expo start
```

The phone runs a development build of this app, not Expo Go. Expo Go cannot register a redirect Spotify will send the login back to.

Copy `mobile/.env.example` to `mobile/.env` and set `EXPO_PUBLIC_SPOTIFY_CLIENT_ID` to the same client ID as the web app.

Add this redirect URI in the [Spotify dashboard](https://developer.spotify.com/dashboard), then save:

```
spotify-shuffle://callback
```

**Android.** Turn on Developer options and USB debugging, plug the phone in, then install the app once:

```bash
cd mobile
npx expo run:android
```

That build needs a JDK 17 or 21 and the Android SDK. It installs **Spotify Shuffle** on the phone. After that, start the dev server and open that installed app (the phone and computer need to be on the same Wi-Fi):

```bash
npx expo start
```

Once the app is open on the phone, you can reload it after a code change by pressing **r** in the terminal where `npx expo start` is running. Restart the dev server after changing `mobile/.env`.

**iPhone.** A development build needs a Mac or a cloud build. App Store Expo Go cannot open this project. Locked-screen playback will need that build too, because Spotify audio has to run in the Spotify app.

## Environment

Copy `.env.example` to `.env` and set your client ID:

```
VITE_SPOTIFY_CLIENT_ID=your_client_id_here
```

Do **not** put your client secret in this project — the web app doesn't need it.

## Deploy the web app

The site is static files only (no Shuffle backend). GitHub Actions builds on push to `main` and publishes to GitHub Pages at **https://spotify-shuffle.com**.

1. In the GitHub repo: **Settings → Secrets and variables → Actions**, add `VITE_SPOTIFY_CLIENT_ID` (same value as in `.env`).
2. **Settings → Pages**: Source = **GitHub Actions**. Under Custom domain, set `spotify-shuffle.com` and wait for DNS checks (after step 3).
3. At Freeola DNS for `spotify-shuffle.com`, add GitHub Pages apex records:

   | Type | Name | Value |
   |------|------|--------|
   | A | `@` | `185.199.108.153` |
   | A | `@` | `185.199.109.153` |
   | A | `@` | `185.199.110.153` |
   | A | `@` | `185.199.111.153` |
   | AAAA | `@` | `2606:50c0:8000::153` |
   | AAAA | `@` | `2606:50c0:8001::153` |
   | AAAA | `@` | `2606:50c0:8002::153` |
   | AAAA | `@` | `2606:50c0:8003::153` |

   Optional: `CNAME` `www` → `TommyHerbert.github.io`.
4. In the [Spotify dashboard](https://developer.spotify.com/dashboard), add redirect URI `https://spotify-shuffle.com/callback` and save.
5. Push to `main` (or run the **Deploy web to GitHub Pages** workflow). Open https://spotify-shuffle.com and log in.

## Phone away from home Wi‑Fi

The phone app also has no Shuffle backend — it calls Spotify over the network and opens the Spotify app. A **release** install (JS bundled in the APK) is what removes the need for Metro on your home Wi‑Fi; cellular is enough. Dev builds still need `npx expo start` on the same LAN.

## Next steps

1. Ship an Android release build so Shuffle works on walks without Metro
2. Control playback from the phone app via Spotify App Remote (pause, auto-advance without leaving Shuffle)

