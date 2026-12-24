# Jiahe Xi academic website

Static academic portfolio at https://dachshundog.github.io/.

## Pages

- `index.html`: biography, portrait and three research interests with motivations.
- `cv.html`: education, experience, methods, activities and honors.
- `projects.html`: illustrated projects and activities, linked to five detail pages.
- `publications.html`: illustrated outputs, with TRB first and historical landscape research last.

Shared styles and navigation are in `assets/academic.css` and `assets/academic.js`. The downloadable CV is `assets/JiaheXi_CV.pdf`. Figure excerpts come from the supplied research materials; conceptual project illustrations are labelled as schematics. The original supplied portrait is `assets/profile.jpg`.

## Preview and deploy

The HTML files and `assets/` are the source; no build is required. Fonts use Google Fonts, with system fallbacks. Preview with any static HTTP server.

This folder is a clone of `Dachshundog/dachshundog.github.io` (branch `main`). GitHub Pages serves the repository root; `.nojekyll` keeps it a plain static website. `.gitignore` is a whitelist, so only the website files are published.

After editing a page:

1. `python tools/build_cv_pdf.py` regenerates `assets/JiaheXi_CV.pdf` from the pages (needs `beautifulsoup4` and `pymupdf`; the script itself stays local).
2. `git add -A`, `git commit -m "..."`, `git push origin main`.
