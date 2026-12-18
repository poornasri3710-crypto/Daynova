# Shine Day by Day ✨ – website

A plain static website: no build step, no server, no accounts, no Claude dependency.

```
index.html        the page
css/style.css     design (navy, silver, orange; responsive)
js/app.js         all features
assets/           logo + favicons
404.html  robots.txt  _headers
```
Your data is stored only in your own browser (localStorage). Nothing is sent to any server.

## Deploy with Netlify (free, HTTPS automatic)
1. Unzip `shine-day-by-day-website.zip` so you have a folder containing `index.html`.
2. Create a free account at https://app.netlify.com (sign up with email or Google).
3. In the dashboard choose **Add new site → Deploy manually** (or open https://app.netlify.com/drop while logged in).
4. Drag the whole unzipped folder onto the upload box. After a few seconds you get a URL like `https://random-name-123.netlify.app`.
5. Rename it: **Site configuration → Change site name** → e.g. `shine-day-by-day` gives `https://shine-day-by-day.netlify.app`.
6. Open the URL on your phone and laptop. Bookmark it. That is your permanent link.
To update later: **Deploys → drag the new folder** onto the page.

## Alternative: GitHub Pages (free)
1. Create a GitHub account and a new **public** repository, e.g. `shine`.
2. Upload all files (index.html at the top level, not inside another folder).
3. **Settings → Pages → Deploy from a branch → main / (root) → Save.**
4. After ~1 minute your site is at `https://YOUR-USERNAME.github.io/shine/`.
(Cloudflare Pages and Vercel also work: upload the folder as a static site, no build command.)

## Move your existing progress to the new website (important)
Browsers store data per web address, so the new URL starts empty until you import.
1. Open the version you have been using (Claude preview or the installed app) → **Settings → Backup → Export**. Save the downloaded file, or copy the text from the box.
2. Open your new website → **Settings → Backup**. Either choose the file with the file picker, or paste the text into the box and tap **Import text**.
3. Check Home, Tasks, Calendar and Journal. Your old data stays where it was.
Old backups from "MY 30" and the earlier Shine versions import fine.

## Keeping data safe
- Use the same browser on the same device each time. Phone and laptop do not sync; export from one and import to the other.
- Don't clear site data or cookies for the site, and avoid private/incognito windows.
- Export a backup weekly and keep the file in Google Drive or email.

## Privacy note
The URL is public, so anyone can open it, but each visitor only sees their own browser's data. Add `<meta name="robots" content="noindex">` in index.html if you don't want search engines to list it.
