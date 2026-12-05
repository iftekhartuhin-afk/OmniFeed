# OmniFeed (YouTube edition)

A free, static website: a YouTube-style scrolling feed. Add a video link or import a whole channel/playlist; videos play with YouTube's official embedded player. No server, no paid service, no credit card.

## Files
- `index.html` – the whole app (HTML + CSS + JS)
- `data/videos.json` – the shared video list everyone sees (starts empty: `[]`)
- `README.md` – this file
- `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`, `icon-512-maskable.png` – make it installable on your phone like an app

## Put it online from an Android phone (GitHub Pages, free)
1. Create a free account at github.com (Chrome → menu → *Desktop site* makes the next steps easier).
2. Tap **+ → New repository**. Name it `omnifeed`, choose **Public**, tap **Create repository**.
3. Tap **Add file → Upload files**, upload `index.html` and `README.md`, then **Commit changes**.
4. Tap **Add file → Create new file**. Name it `data/videos.json`, type `[]` as content, **Commit**.
5. Go to **Settings → Pages**. Under *Branch* choose `main` and `/ (root)`, tap **Save**.
6. After 1–2 minutes your site is at `https://YOUR-USERNAME.github.io/omnifeed/`.

## YouTube API key (free, no billing)
1. console.cloud.google.com → create a project → **APIs & Services → Library** → enable **YouTube Data API v3**.
2. **Credentials → Create credentials → API key**. Under *Application restrictions* choose **Websites** and add `https://YOUR-USERNAME.github.io/*`.
3. Open your site → ⚙ Settings → paste the key. **Never put the key in a GitHub file**; it stays only in your browser.

## Use it
- Tap **＋ Add**: paste one YouTube link, or a channel (`@handle` or `/channel/UC…`) / playlist link and tap **Import**.
- In Settings, **Sync** fetches newer videos from an imported channel or playlist.
- To show your videos to everyone: Settings → **Export videos.json**, then in GitHub open `data/videos.json` → edit/replace with the exported content → Commit.

## Honest limits
- **Likes, Watch later and comments are saved only in the visitor's own browser.** They are not shared between people. Shared comments would need a database (e.g. Supabase free tier) – not included.
- Visitors only see videos that are in `data/videos.json`. Videos added through ＋ on someone's phone stay on that phone until exported.
- Some videos disallow embedding; use the *Open on YouTube* link.
- API quota is 10,000 units/day per key; importing costs about 1 unit per 50 videos.
- Not supported: channel links of the old `/c/name` form, private videos, YouTube login, Watch History, uploading video files.
- Embedded players come from YouTube and may send data to Google.

## Test checklist
1. Open the site: empty-state message appears. 2. ＋ → paste a video link → Add → it appears and plays. 3. ♥, ⏱, 💬 post a comment, ↗ Share. 4. Settings → paste key → ＋ → import a playlist → scroll to load more. 5. Reload: everything is still there. 6. Export, commit, open the site on another phone: videos appear.

## Install on your phone
Open your site in Chrome on Android. A banner "Install OmniFeed on your phone" appears at the top; tap **Install**. If it doesn't, tap Chrome's ⋮ menu → **Install app** (or **Add to Home screen**), or open ⚙ Settings → **Install app**. It then opens full-screen from your home screen with its own icon. This needs the `https://` GitHub Pages address.

## Updating after changes
Upload the new files to the repo root (Add file → Upload files; the same names replace the old ones) and Commit. Wait 1–2 minutes, then reload the site (close and reopen the installed app).

## Version 2 changes
- One tap on a video opens it playing. (If Chrome blocks it, or you open a shared link directly, tap ▶ once.)
- The player stays pinned at the top while you scroll comments and "Up next"; tap a video in Up next to play it.
- History tab (stored only on this device) with a Clear button.

## Version 3: YouTube-style Home
- Bottom bar (Home, Liked, Later, History), full-width cards with channel letter, views, "x days ago", duration badge and a ⋮ menu (Like, Watch later, Comments, Share).
- Views and durations are fetched automatically with your API key (about 1 unit per 50 videos). Export videos.json afterwards so everyone gets them.
- A "Shorts" shelf appears on Home when at least 3 videos are 60 seconds or shorter.
