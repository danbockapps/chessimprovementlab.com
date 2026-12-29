# Adding a Site

The card grid wraps automatically, so a new Site is just a screenshot plus one
`<a class="card">` block. No other changes needed.

## 1. Capture the Screenshot

Take a desktop-viewport browser capture of the Site's homepage at 1280×800
(16:10), PNG. From a clean, logged-out browser profile:

```sh
# macOS: resize any 2000×1400 (2× DPR) capture down to 1280×800
sips -z 800 1280 capture.png --out screenshots/<slug>.png
```

Name the file after the Site with hyphens (e.g. `chesslog-me.png`). Keep these
rules so every card matches:

- Viewport crop only, never a full-page scroll capture
- Logged-out view, no cookie banners, no admin chrome
- If the Site is a graphing or data tool, capture it with real data loaded, not
  an empty form

## 2. Add the Card

In `index.html`, add a card inside `<main class="yard">`:

```html
<a class="card" href="https://example.com" target="_blank" rel="noopener">
  <img src="screenshots/<slug>.png" alt="One sentence describing what is visible" width="1280" height="800">
  <h2>Site name</h2>
  <p>One-line description, ideally in the Site's own words.</p>
</a>
```

## 3. Check

Open `index.html` in a browser and confirm:

- The new card wraps onto the grid cleanly (2-up on desktop, 1-up on mobile)
- The Screenshot is crisp at card size and looks consistent with the others
- The description is one or two lines, not three
