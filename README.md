# Integration Assistant

Two side-by-side versions hosted from the same repo:

- **v1** (frozen except hotfixes): `/v1/`
- **v2** (active development): `/v2/`

## Live preview (GitHub Pages)

After enabling **Settings → Pages → Build and deployment → Deploy from a branch** and selecting **main** at the **root**:

- `https://<your-username>.github.io/Integration-Assistant/v1/`
- `https://<your-username>.github.io/Integration-Assistant/v2/`

## Versioning

- v1 export format: `"CeligoDiagram/v1"`
- If v2 changes the JSON shape, bump to `"CeligoDiagram/v2"`.

## Dev notes

- v1 pins **LeaderLine 1.0.8** via CDN to reduce breakage risk.
- The v1 app persists node/tile state per page in `localStorage`.
- NetSuite box at 12 o'clock is optional per page.
- Export JSON button produces a bundle for analysis in your Ask Celigo GPT.

## Quick start

- Drop-in HTML for v1 is already in `/v1/index.html`.
- Start experimenting for v2 in `/v2/index.html`.
