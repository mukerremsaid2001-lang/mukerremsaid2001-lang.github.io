# Personal academic site

## One-time setup

1. Install Quarto from <https://quarto.org/docs/get-started/>. Check it worked:

   ```bash
   quarto --version
   ```

2. Add two images to `images/`:
   - `headshot.jpg` — the small circular photo in the header. Crop it square, roughly 400×400.
   - `portrait.jpg` — the larger photo beside the intro text on the home page. Around 600px wide.

3. Put your CV at `files/cv.pdf`.

4. Find-and-replace `USERNAME` and `you@example.com` across all `.qmd` files and `_quarto.yml`.

## Working locally

```bash
quarto preview
```

This opens the site in your browser and reloads on every save. Stop it with Ctrl-C.

## Publishing to GitHub Pages

Create an empty repo on GitHub named `USERNAME.github.io`, then:

```bash
git init
git add .
git commit -m "Initial site"
git branch -M main
git remote add origin https://github.com/USERNAME/USERNAME.github.io.git
git push -u origin main

quarto publish gh-pages
```

The first `quarto publish` creates the `gh-pages` branch and sets Pages up for you. After that, every update is:

```bash
quarto publish gh-pages
```

## Structure

| File | What it does |
|---|---|
| `_quarto.yml` | Site title, navigation, theme |
| `custom.scss` | All styling — fonts, colors, the circular header |
| `head.html` | Loads Playfair Display and Lora from Google Fonts |
| `index.qmd` | Home / about |
| `research.qmd`, `cv.qmd`, `contact.qmd` | Content pages |
| `notes.qmd` + `notes/` | Blog listing; each `.qmd` in `notes/` becomes a post |
| `_site/` | Generated output — do not edit, do not commit |

## Adjusting the look

Everything visual lives in `custom.scss`. The variables at the top are the fastest levers:

- `$link-color` — the blue used for links and navigation
- `$body-bg` — the off-white page background
- `$headings-font-family` — swap in any Google Font (also update `head.html`)
- `$font-size-root` — global text size

Further down, `.navbar-logo` controls the circular photo size and `main.content { max-width }` controls how narrow the text column is.

To drop the blog, delete `notes.qmd`, the `notes/` folder, and the Notes entry in `_quarto.yml`.
