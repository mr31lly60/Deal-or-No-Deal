# Deal or No Deal Host Console

A mobile-friendly, offline-capable Deal or No Deal host console with no framework or build step.

## Run locally

Open `index.html` directly in a browser, or start a local server:

```powershell
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Audio files

Place MP3 files in `assets/sounds/`. The app uses:

- `theme.mp3`
- `suspense.mp3`
- `case_reveal.mp3`
- `banker_phone.mp3`
- `banker_offer.mp3`
- `deal.mp3`
- `no_deal.mp3`
- `victory.mp3`

The page also detects missing files and shows which clips need to be added.

Currently missing clip paths are expected to be supplied by the host: `case_reveal.mp3`, `banker_offer.mp3`, and `victory.mp3`. The app will mark these buttons as missing until valid files are added. `deal.mp3` and `no_deal.mp3` are not separate in the current combined Deal/No Deal soundboard; the combined clip is `deal_no_deal.mp3`.

## Deploy with GitHub Pages

1. Push this repository to GitHub.
2. Open **Settings** > **Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**.
4. Choose the repository's default branch and `/ (root)`.
5. Save and wait for the Pages deployment to finish.

Your site will be available at:

`https://<USERNAME>.github.io/<REPOSITORY>/`
