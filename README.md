# Ajay Kishore — Portfolio

A modern, responsive single-page portfolio for **Ajay Kishore**, Java Full Stack Developer.
Built with plain HTML, CSS, and vanilla JavaScript — no build step, no dependencies.

## Features
- Responsive layout (desktop, tablet, mobile)
- Light / dark theme toggle (remembers your choice)
- Smooth scroll, scroll progress bar, reveal-on-scroll animations
- Sections: Hero, About, Experience, Projects, Skills, Education, Contact
- Downloadable resume (`assets/Ajay_Kishore_Resume.pdf`)

## Run locally
Just open `index.html` in any browser. That's it.

Or serve it with a tiny local server (nicer for testing):
```bash
# Python 3
python -m http.server 8000
# then visit http://localhost:8000
```

## File structure
```
PortFolio/
├── index.html      # markup & content
├── styles.css      # all styling + responsive rules
├── script.js       # theme toggle, menu, scroll effects
├── assets/
│   └── Ajay_Kishore_Resume.pdf
└── README.md
```

## How to edit
- **Text/content** → `index.html`
- **Colors/spacing** → CSS variables at the top of `styles.css` (`:root { ... }`)
- **Update resume** → replace the PDF in `assets/`

## Deploy (free options)
**GitHub Pages**
1. Push this folder to a GitHub repo.
2. Settings → Pages → Branch: `main`, folder: `/root`.
3. Your site goes live at `https://<username>.github.io/<repo>/`.

**Netlify / Vercel**
- Drag-and-drop the folder onto the Netlify dashboard, or import the repo in Vercel.
- No build command needed; publish directory is the project root.

---
Built with care & vanilla JS.
