=== Grade 3 Social Studies (Guam Edition) — Lightweight Web Bundle ===

All Base64 images have been extracted and deduplicated into the `assets/` folder.
Every HTML file now loads images via clean external/relative URLs (`assets/...`).

[How to Deploy to GitHub Pages (Free, ~2 minutes)]
1. Create a new public repository on GitHub (e.g., `guam-g3-social-studies`).
2. Unzip this archive and upload ALL files (`index.html`, `guam_g3_*.html`, and the `assets/` folder) to the repository root.
3. In GitHub: Settings -> Pages -> Source: `Deploy from a branch` -> Branch: `main` / `/ (root)` -> Save.
4. Your site will be live at:
   https://<YOUR-USERNAME>.github.io/guam-g3-social-studies/

[How to Embed in Google Sites]
- Recommended (easiest): In Google Sites, click `Embed` -> `By URL` and paste:
  https://<YOUR-USERNAME>.github.io/guam-g3-social-studies/guam_g3_textbook_unit1_en.html
  (or any other Unit / Worksheet HTML URL!)
- Alternative (Embed Code): If pasting raw HTML code into Google Sites, uncomment the
  `<base href="https://YOUR-USERNAME.github.io/YOUR-REPO/">` line in `<head>` and replace
  with your GitHub Pages URL.
