# Ahamed Zubair A. — Personal Portfolio

A responsive personal portfolio built with plain HTML, CSS and vanilla JavaScript.

## Project files

All files are kept directly in the project root. There are no `src`, `public`, `assets`, or `images` folders.

- `index.html` — portfolio content and structure
- `style.css` — styling and responsive layouts
- `main.js` — mobile navigation and current-year footer
- `profile.jpg` — supplied profile photograph
- `resume.pdf` — supplied resume PDF

## Run locally

Open `index.html` in a browser, or start a local server from this folder:

```bash
python -m http.server 8000
```

Then visit <http://localhost:8000>.

## Resume

Both resume buttons use the relative path `./resume.pdf` and download the included PDF.

## Deployment

For Vercel static deployment, set the project root to this folder. No build command or output directory is required; serve the root files as static assets.
