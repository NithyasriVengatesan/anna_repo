# Kaliraj A — Mechanical Engineering Portfolio

A responsive personal portfolio built with plain HTML, CSS and vanilla JavaScript.

## Project files

All files are intentionally kept directly in this folder. There are no nested asset or image folders.

- `index.html` — portfolio page
- `style.css` — responsive styles and visual design
- `main.js` — accessible mobile navigation behaviour
- `kaliraj-photo.webp` — supplied profile photograph
- `resume.pdf` — PDF converted from the supplied resume document

## Run locally

Open `index.html` in a browser, or start a simple local server from this folder:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Resume

The View Resume and Download Resume links point to `./resume.pdf`. Keep the PDF in the same folder as `index.html` when hosting the site.

## Deployment

Deploy this folder as the project root on a static hosting service. No build command or framework is required. Ensure the host publishes the root directory so that `index.html`, `style.css`, `main.js`, `kaliraj-photo.webp`, and `resume.pdf` are served from the same level.
