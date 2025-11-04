# ACV Live Inventory (GitHub Pages-ready)

A single-file web app for tracking screens, printing QR labels, scanning labels, and sending **consolidated email alerts** when return dates are past due.

## Deploy to GitHub Pages

**Option 1 — root:**
- Create a new repo on GitHub.
- Upload these files to the repo root.
- In **Settings → Pages**, set **Source: Deploy from a branch → Branch: `main` / root**.
- Your site will be at `https://<user>.github.io/<repo>/`.

**Option 2 — `/docs` folder:**
- Create a repo.
- Put all files into a folder named `docs/`.
- In **Settings → Pages**, set **Branch: `main` / `/docs`**.
- Your site will be at `https://<user>.github.io/<repo>/`.

No build step is needed. `.nojekyll` is included to avoid Jekyll processing issues.

## Email alerts (Zapier + Gmail)
1. In the app, click **Email alerts** (top-right).
2. In Zapier, create a new Zap:
   - **Trigger:** *Webhooks by Zapier → Catch Hook* (copy the URL)
   - **Action:** *Gmail → Send Email* (connect your Gmail)
3. Back in the app, **Enable alerts**, paste the webhook **URL**, and add recipient **emails** (comma-separated).
4. Click **Save**, then **Send test**.
5. In Gmail step:
   - **To** → `to[]`
   - **Subject** → `subject`
   - **Body** → `html`
   - **Body Type** → `HTML`
6. Turn on the Zap. The app will send one consolidated email when any screens are past due, and avoids duplicates for the same screen/date.

## Data
All inventory data is stored locally in the browser (`localStorage`). Use **Export/Import** to move data.

## Local testing
You can run locally with any static server, e.g.:
```bash
python3 -m http.server 5500
# then open http://localhost:5500/index.html
```

## License
MIT
