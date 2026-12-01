# TOTC E-Learning Website — AI Handoff & Context Guide

This document gives the next AI complete context on the project state, changes already made, design constraints, processes used, and verification notes so work can continue without breaking existing pages or deviating from the reference design.

---

## 1. Repository & Tech Stack
- **Root Path:** `C:\Users\User\Documents\GitHub\e-learning-courses`
- **Stack:** Plain static HTML5 and CSS3 only (no frameworks, CSS preprocessors, bundlers, or external runtime dependencies).
- **Fonts:** Google Fonts (`Poppins` primary, `Nunito Sans` secondary) loaded in `<head>` in both `index.html` and `blog.html`.

---

## 2. Files Modified and Created

### Existing Files
- **`index.html`** (953 lines) — **Modified on line 39 only:**
  - Changed the Blog header nav link from `<a href="#news" class="header__link">Blog</a>` to `<a href="blog.html" class="header__link">Blog</a>`.
  - All other markup, sections, scripts/assets, and footer remain identical.
- **`assets/style.css`** (2,643 lines) — **Unchanged (0 diff lines).**
  - Holds all global `:root` tokens, base reset, utility classes, homepage layout, and `.footer` styling.

### Newly Created Files
- **`blog.html`** — Standalone Blog page loading `assets/style.css` first and `assets/blog.css` second, wrapped in `<body class="blog-page">`.
- **`assets/blog.css`** — Stylesheet scoped entirely under `.blog-page` so no global selectors or `:root` variables are modified.
- **6 new free-license photos in `assets/photos/`** (all under Unsplash License, zero `plus.unsplash.com` / paid stock):
  - `assets/photos/blog-ux-ui.jpg` (`900x600`, `https://images.unsplash.com/photo-1759984782172-84281984ce4d`)
  - `assets/photos/blog-react.jpg` (`900x599`, `https://images.unsplash.com/photo-1498050108023-c5249f4df085` — Christopher Gower)
  - `assets/photos/blog-php.jpg` (`900x600`, `https://images.unsplash.com/photo-1555066931-4365d14bab8c` — Fotis Fotopoulos)
  - `assets/photos/blog-javascript.jpg` (`900x600`, `https://images.unsplash.com/photo-1780253240775-901a90864401`)
  - `assets/photos/blog-student-online.jpg` (`900x807`, `https://images.unsplash.com/photo-1704748082614-8163a88e56b8`)
  - `assets/photos/blog-video-call.jpg` (`900x506`, `https://images.unsplash.com/photo-1758874384722-ab97b4c9af89`)

### Reused Local Photos (`assets/photos/`)
- `avatar-ux-class.jpg` (`600x393`) — Header user avatar (`Lina`), Related Blog author avatars, Marketing Articles author avatars.
- `news-featured.jpg` (`600x387`) — Featured Hero desk/coffee photo, Related Blog Card 2 thumbnail, Marketing Articles Card 3 thumbnail.
- `instructor-card.jpg` (`600x390`) — Related Blog Card 1 thumbnail (instructor at whiteboard).
- `news-thumb-3.jpg` (`600x437`) — Marketing Articles Card 4 thumbnail (cat beside laptop).

---

## 3. Design System & Non-Negotiable Rules

### Tokens Reused from `assets/style.css`
- `--color-primary`: `#49BBBD`
- `--color-primary-bright`: `#00CBB8`
- `--color-heading`: `#2F327D`
- `--color-dark`: `#252641`
- `--color-text`: `#696984`
- `--color-text-muted`: `#5B5B5B`
- `--color-bg-soft`: `#EBF5FF`
- `--color-white`: `#FFFFFF`
- `--font-primary`: `"Poppins", sans-serif`
- `--font-secondary`: `"Nunito Sans", sans-serif`
- `--container-width`: `1640px`
- `--shadow-card`: `0 10px 60px rgba(38, 45, 118, 0.08)`
- `--radius-circle`: `50%`
- `--transition-base`: `0.25s ease`

### Strict Constraints
1. **Do not modify `assets/style.css`** or add unscoped global rules in `assets/blog.css`. Every rule in `assets/blog.css` must remain prefixed with `.blog-page`.
2. **Do not alter `index.html`** apart from keeping the `blog.html` Blog nav link on line 39.
3. **Preserve the screenshot blueprint** for `blog.html`:
   - **`.blog-header`:** Compact single-row white header with the TOTC diamond SVG (`stroke="#00FFF0"`, wordmark `fill="#5B5B5B"`), nav links (`Home` → `index.html`, `Courses` → `index.html#courses`, `Careers` → `index.html#features`, `Blog` → `blog.html`, `About Us` → `index.html#about`), circular avatar, `"Lina"`, and chevron. (Uses `.blog-header` rather than `.header` so `assets/style.css`'s `1024px` hamburger collapse does not trigger.)
   - **`.blog-hero`:** `#EBF5FF` background, `"By Themadbrains in inspiration"`, `"Why Swift UI Should Be on the Radar of Every Mobile Developer"`, 3-line lorem description, `"Start learning now"` CTA button (matches the screenshot rather than `"Read more"`), and rounded photo (`news-featured.jpg`, `aspect-ratio: 780 / 527`).
   - **`.blog-reading`:** White section `"Reading blog list"` with 4 equal cards (`UX/UI`, `React`, `PHP`, `JavaScript`, `aspect-ratio: 356 / 327`) and centered frosted white labels near the bottom.
   - **`.related-blog`:** `#EBF5FF` section `"Related Blog"` + `"See all"`, 2 side-by-side white cards (`aspect-ratio: 720 / 382` thumbnails), title `"Class adds $30 million to its balance sheet for a Zoom-friendly edtech solution"`, circular Lina avatar + `"Lina"` (no extra date line, matching screenshot), excerpt, `"Read more"` link, teal eye SVG + `251,232`, and bottom-right `<` / `>` square pagination buttons.
   - **`.marketing-articles`:** White section `"Marketing Articles"` + `"See all"`, 4 equal cards in one row using 4 distinct thumbnails (`aspect-ratio: 334 / 238`), `Design` + `3 Month` metadata (`#A0A3B5` icons), `"AWS Certified solutions Architect"`, lorem description, Lina avatar + `"Lina"`, struck-through `$100` + teal `$80`. Note `.marketing-card__img--top` uses `object-position: center 20%` to keep subjects well-framed.
   - **`.footer`:** Reuses `.footer` from `index.html`, with scoped `.blog-page .footer` rules in `assets/blog.css` keeping the brand row and newsletter form horizontal down to `361px` to match the reference screenshot.

### Responsive Behavior (`1920px` down to `320px`)
- **`1920px` down to `361px` (including `424px`):** Proportional `clamp(..., ...vw, ...)` scaling maintains the exact desktop multi-column layout at `424px`: single-row header, side-by-side hero, 4-column category cards, 2-column related cards, and 4-column marketing cards.
- **`<= 360px` (`320px`):** `.blog-categories` and `.marketing-articles__grid` become `2×2`, `.related-blog__grid` stacks to 1 column, and `.footer .footer__form` stacks while keeping `.blog-header` on a single row.

---

## 4. Processes & Verification Notes

### How Previous Work Was Carried Out
1. **Pixel & Asset Audit:** Read `index.html`, `assets/style.css`, and all local images in `assets/photos/`. Cropped and sampled RGB values/ratios directly from the reference screenshots (`451×624` and `440×358`) using PowerShell `System.Drawing` to confirm `#EBF5FF` soft backgrounds, `#252641` footer, `#00FFF0` + `#5B5B5B` header logo, and exact text strings.
2. **Photo Sourcing:** Filtered Unsplash searches away from `plus.unsplash.com`, inspected downloaded images visually, verified dimensions, and recorded source URLs/credits in `blog.html`. (Note: Unsplash HTML/redirect pages returned HTTP `401`/`403` from CLI during metadata lookup; only verified photographer names were written, while the remaining 4 photos list their verified `images.unsplash.com` URLs and Unsplash License.)
3. **Browser Verification & Windows Pitfall:**
   - **Important Windows Gotcha:** Running `chrome.exe --headless --window-size=320,...` or `424,...` directly on Windows hits Windows' ~500px minimum desktop window width, causing Chrome to lay out the page at ~516px and crop the bitmap.
   - **Working Approach:** Used a local Node.js (`v26.13.1`) HTTP static server + Chrome DevTools Protocol (`Emulation.setDeviceMetricsOverride` with `mobile: width <= 424` and `Page.captureScreenshot` with `captureBeyondViewport: true`) across `320`, `424`, `768`, `1024`, `1440`, and `1920px`.
   - **Final Verified Checks:**
     - `brokenImages: []` and `overflowEls: []` at all 6 widths.
     - `scrollWidth <= innerWidth` (`320` at `320px`, `424` at `424px`).
     - `navSingleRow: true` across all 6 widths.
     - Grid columns: `4 / 2 / 4` at `424..1920px` and `2 / 1 / 2` at `320px`.
     - `git diff` confirmed `assets/style.css` untouched and only line 39 modified in `index.html`.

---

## 5. Ready-to-Paste Prompt for the Next AI

```markdown
You are continuing work on my static TOTC E-Learning website at `C:\Users\User\Documents\GitHub\e-learning-courses`.
Read `AI_HANDOFF.md`, `blog.html`, `assets/blog.css`, `index.html`, and `assets/style.css` before making any edits.

Key rules:
1. Plain HTML5 and CSS3 (plus vanilla JS only if requested for interactivity). No frameworks or build tools.
2. Keep `assets/style.css` completely untouched. Keep `index.html` untouched except for its existing `href="blog.html"` link on line 39.
3. Scope every blog CSS rule under `.blog-page` in `assets/blog.css` and reuse the `:root` tokens from `assets/style.css`.
4. Preserve the existing desktop-proportioned multi-column layout from `1920px` down to `424px` (single-row header, side-by-side hero, 4-column Reading Blog List, 2-column Related Blog, 4-column Marketing Articles), switching to 2×2 / 1-column only at `<= 360px`.
5. Before editing, list the exact files you will create or modify.
6. Verify responsive rendering at `320`, `424`, `768`, `1024`, `1440`, and `1920px` using CDP `Emulation.setDeviceMetricsOverride` (`mobile: true` for narrow viewports) or Playwright rather than bare `chrome --window-size` on Windows (which floors around 500px). Check `scrollWidth <= innerWidth`, zero broken images, and visually inspect screenshots.

Next task:
[DESCRIBE YOUR NEXT TASK HERE]
```
