# Instagram Profile UI Clone

A 3-screen Instagram profile UI built with semantic HTML5 and pure CSS
(Flexbox + Grid, no frameworks).

## Screens

| File | Screen |
|---|---|
| `index.html` | Profile — avatar, stats, bio, highlights, tabs, post grid |
| `create-post.html` | New post editor — story rail, preview, action icons, caption |
| `explore.html` | Explore — search bar + mosaic photo grid |

## Folder structure

```
instagram-clone/
├── index.html
├── create-post.html
├── explore.html
├── css/
│   └── style.css        # single shared stylesheet, CSS custom properties + BEM-ish classes
├── assets/
│   ├── profile-avatar.svg
│   └── nav-avatar.svg
└── README.md
```

## Layout techniques

- **CSS Grid** — `.photo-grid` (3-column profile grid) and `.explore-grid`
  (mosaic layout using `grid-column: span 2` / `grid-row: span 2` on
  selected tiles).
- **Flexbox** — top bars, bottom nav, profile header/stats, story
  highlights, post toolbar.
- Shared utility classes (`.icon-btn`, `.avatar`, `.bottom-nav`, `.top-bar`,
  `.bio-line`) are reused across all three pages so there's one source of
  truth in `css/style.css`.
- Photos are CSS gradients (`--grad-1` … `--grad-6` custom properties) so
  no external images are needed — keeps the repo lightweight and avoids
  copyright issues with placeholder photo services.

## Run locally

Just open `index.html` in a browser, or serve the folder:

```bash
npx serve .
```

## Deploy

**GitHub**
```bash
git init
git add .
git commit -m "Instagram profile UI clone"
git branch -M main
git remote add origin <your-repo-url>
git push -u origin main
```

**Netlify** — drag the project folder into app.netlify.com/drop, or run
`npx netlify-cli deploy --prod`.

**Vercel** — run `npx vercel --prod` from inside the project folder (no
build step needed, it's static HTML/CSS).
