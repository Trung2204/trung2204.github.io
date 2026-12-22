# trung2204.github.io

My landing page and results pages for Computer Vision & Perceptive AI (VGU, 2026/27).
Plain HTML, no build step. GitHub Pages serves the files as they are.

| File | What it is |
|---|---|
| `index.html` | Landing page with four links per assignment |
| `i1/` to `i4/` | Results page of each individual assignment |
| `style.css` | The look of every page |
| `scene.svg`, `avatar.jpg` | Drawing and portrait on the landing page |
| `favicon.svg`, `favicon.png` | Browser tab icon |

The group project's page lives in the team repository, not here.

## Editing

- **Preview:** open `index.html` in a browser. For links between pages, run `python3 -m http.server` here and open http://localhost:8000.
- **Add a link:** change `<a>Video</a>` to `<a href="ADDRESS">Video</a>`.
- **Results page addresses:** `i1/`, `i2/`, `i3/` and `i4/`.
- **Find what is missing:** `grep -rn TODO --include="*.html" .` and `grep -rn "<a>" --include="*.html" .`
- **Images and PDFs:** put them next to the page that uses them, for example `i1/report.pdf`.
