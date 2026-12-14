# Dr. Akshay Mane — Academic Website

A responsive, static academic portfolio designed for GitHub Pages. No build tools or framework are required.

## Files

- `index.html` — homepage
- `teaching.html` — teaching resource library
- `assets/style.css` — responsive visual design
- `assets/script.js` — mobile navigation and small interactions
- `downloads/` — add lecture notes, practical manuals and question papers here

## Publish with GitHub Pages

1. Sign in to GitHub and create a **new public repository**. For a personal site, name it exactly `YOUR-GITHUB-USERNAME.github.io`.
2. Upload the contents of this folder (upload `index.html`, `teaching.html`, `assets/`, and `downloads/` — not just the ZIP file).
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then click **Save**.
6. Wait for GitHub Pages to publish. Your site will be available at `https://YOUR-GITHUB-USERNAME.github.io/`.

## Before publishing: personalisation checklist

- [ ] Replace `YOUR.EMAIL@EXAMPLE.COM` in `index.html` with your public academic email.
- [ ] Add your Google Scholar, ORCID and LinkedIn profile URLs.
- [ ] Add your photograph later if desired.
- [ ] Verify and complete each publication title, author list, volume, pages/article number and DOI. The current journal entries are placeholders, not full citations.
- [ ] Add PhD university, thesis title and supervisor details if you want them displayed.
- [ ] Add MSc and BSc institution names.
- [ ] Add actual PDF files to `downloads/` and link them from `teaching.html`.
- [ ] Review the manuscript status and all dates immediately before publishing.

## Add a teaching PDF

1. Create a folder named `downloads` in the repository.
2. Upload a PDF, for example `downloads/wave-optics-notes.pdf`.
3. In `teaching.html`, add a link such as:
   `<a href="downloads/wave-optics-notes.pdf">Download Wave Optics Notes (PDF)</a>`

## Update the website

Edit the relevant HTML or CSS file in GitHub (or locally), commit the change to the `main` branch, and GitHub Pages will redeploy automatically.

## Notes

- The site is static and does not collect visitor data or use a backend.
- The fonts are loaded from Google Fonts; system fonts remain as fallbacks.
- The publication section deliberately asks for exact metadata to avoid publishing incomplete or inaccurate citations.
