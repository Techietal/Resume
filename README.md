# Resume site

Single-file LaTeX resume auto-compiled to PDF and served on GitHub Pages.
One permanent URL shows the latest version rendered inline in the browser.

## One-time setup

1. Drop your Overleaf `main.tex` into this folder (next to `index.html`).
2. Create a new (empty) repo on GitHub, e.g. `resume`.
3. Push everything to the `main` branch:
   ```
   cd ~/Desktop/resume-site
   git init
   git add .
   git commit -m "Initial resume site"
   git branch -M main
   git remote add origin git@github.com:YOURNAME/resume.git
   git push -u origin main
   ```
4. In the repo: **Settings → Pages → Build and deployment → Source: GitHub Actions**.
5. The workflow runs on push. When it finishes, your resume is live at:
   ```
   https://YOURNAME.github.io/resume/
   ```
   The root URL redirects to `main.pdf`, which browsers render inline (no download).

## Updating

Edit `main.tex`, then:
```
git add main.tex
git commit -m "Update resume"
git push
```
The PDF at the link updates automatically (~1–2 minutes). The URL never changes —
send it once, reuse forever.

## If your template needs XeLaTeX

If your Overleaf project uses `\usepackage{fontspec}` or custom fonts (common with
modern templates), pdfLaTeX will fail. Uncomment these two lines in
`.github/workflows/deploy.yml`:
```
latexmk_use_xelatex: true
texlive_version: 2025
```
Then push again.
