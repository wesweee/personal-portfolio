# Personal portfolio

A static, single-page portfolio. No build step and no dependencies.

- `index.html`: all content (hero, about, experience, projects, skills, contact)
- `styles.css`: styling, with light and dark themes
- `script.js`: theme toggle and footer year

## Preview

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

## Customising

The content in `index.html` is placeholder text. Replace the name, title, section
content, email, and links, and add your resume as `resume.pdf` in this folder so the
"Download resume" button works.

## Deploying

Any static host works (GitHub Pages, Vercel, Netlify). Point it at the repository root.
