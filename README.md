# Academic website: how to edit and publish

## Files
- `index.html`: the whole site. Search for "Your Name", "Paper Title", "Module name" and the email address, and replace them.
- `data.js`: portfolio returns that drive the chart and the statistics table. Replace the placeholder numbers with your own monthly returns and set `isSample: false`.
- `images/profile.jpg`: your photo.
- `files/`: put `CV.pdf` and `paper.pdf` here (the buttons on the site link to these names).

## Publish free on GitHub Pages (recommended)
1. Create a free account at github.com, e.g. username `yourname`.
2. Create a new **public** repository named exactly `yourname.github.io`.
3. Click "Add file → Upload files" and drag in everything in this folder (keep the `images` and `files` folders).
4. Go to Settings → Pages → Source: "Deploy from a branch" → branch `main`, folder `/ (root)` → Save.
5. After a minute or two the site is live at `https://yourname.github.io`.

To update the performance results later, edit `data.js` on GitHub (pencil icon) and commit; the site refreshes automatically.

## Optional: custom domain
Buy a domain such as `yourname.com` (around £10 a year) and add it under Settings → Pages → Custom domain.
