# CINORA — Netlify + TMDB

## 1) Add the secret token in Netlify
1. Open your CINORA site in Netlify.
2. Open **Project configuration → Environment variables** (the exact menu label may vary).
3. Add:
   - Key: `TMDB_READ_ACCESS_TOKEN`
   - Value: your TMDB API Read Access Token
4. Save it. Do not put the token in `index.html`, GitHub, or any public file.

## 2) Deploy this project with its Netlify Function
This updated version includes a server-side function. A simple static drag-and-drop upload will not deploy the function. Use one of these supported approaches:
- Connect a Git repository to Netlify and deploy the project from that repository; or
- Deploy the project with Netlify CLI, which uploads both the static site and functions.

Keep the project structure intact:
- `public/index.html` — website
- `netlify/functions/tmdb.mjs` — secure TMDB proxy
- `netlify.toml` — Netlify configuration

After deploying, open the site and the home page should load TMDB data.

## Notes
- Opening `public/index.html` directly from your computer will not run the Netlify Function.
- This site uses TMDB metadata and artwork. It does not provide movie/TV streaming or streaming rights.
- Review TMDB's current attribution and commercial-use terms before using it in a paid service.
- Subscription cards remain display-only; no payments or account/subscription enforcement are implemented.
- Watchlists remain local to each browser.
- Attribution displayed in the footer: "This product uses the TMDB API but is not endorsed or certified by TMDB."
