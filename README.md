# Portfolio — Niels Rowan Houpa Ndounkeu

Personal academic & engineering portfolio built in plain HTML, CSS, and JavaScript (no build step required), ready to deploy on GitHub Pages (`https://RowanHoupa35.github.io`).

## Structure

- `index.html` — Main portfolio page (Hero, About, News, Experience & Education, Projects with domain filters, Skills & Languages, Beyond Research, Contact)
- `cv.html` — Dedicated CV viewer & download page
- `assets/css/style.css` — Light/dark design system and responsive layout
- `assets/css/cv.css` — CV viewer styles
- `assets/js/main.js` — Theme toggle, mobile drawer, scroll-spy, project filters, and scroll reveal
- `assets/img/profile-placeholder.svg` — Temporary monogram portrait (replace with your own photo)
- `assets/img/favicon.svg` — Site favicon
- `assets/docs/Niels_Rowan_Houpa_CV.pdf` — Embedded & downloadable CV

## Local preview

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000` in your browser.

## Adding your profile photo

1. Copy your photo into `assets/img/profile.jpg` (a square or portrait photo works best).
2. In `index.html`, replace `assets/img/profile-placeholder.svg` with `assets/img/profile.jpg`.

## Deploying to GitHub Pages (when ready)

Create a public repository named `RowanHoupa35.github.io` on GitHub and push this folder to its `main` branch. GitHub Pages will publish it automatically at `https://rowanhoupa35.github.io`.
