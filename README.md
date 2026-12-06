# Rakibul Islam – Portfolio

A fast, static, no-build portfolio (HTML, CSS, JavaScript). Editorial type-led design, light and dark themes, responsive, accessible.

## Files
- `index.html` – all content (edit text here)
- `styles.css` – design and colours (change the `--accent` variables at the top)
- `script.js` – theme toggle, menu, scroll animations
- `assets/photo.jpg` – optional profile photo. Add a portrait photo with this exact name and it appears in the About section in black and white. Without it, that spot stays empty.

## Preview locally
```bash
python3 -m http.server 4173
```
Then open http://localhost:4173

## Deploy on GitHub Pages
1. Copy these files into your portfolio repository (replace the old Flutter source), commit and push to the default branch.
2. In the repository go to Settings → Pages, choose "Deploy from a branch", select the branch and the `/ (root)` folder, and save.
3. The site appears at `https://<username>.github.io/<repository>/`.
