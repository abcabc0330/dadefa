# Starter

A three-page static site with no build step, used to prove the Git → GitHub → Cloudflare Pages pipeline.

## Files

- `index.html`, `about.html`, `privacy.html` — the pages
- `styles.css`, `script.js` — presentation and the tiny bit of interactivity
- `sitemap.xml`, `robots.txt` — crawler basics
- `docs/` — timestamped decision and deployment notes

## Local preview

```sh
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Deploy

Connected to GitHub as `abcabc0330/dadefa`. Push to `main` triggers an automatic production deployment on the Cloudflare Pages project `dadefa`.

No manual upload is needed:

```sh
git push
```

Live at https://dadefa.com (apex and www both point to the Pages project).
