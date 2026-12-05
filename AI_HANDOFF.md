# TOTC E-Learning Website — AI Handoff & Context Guide

This document gives the next AI complete context on the project state, changes already made, design constraints, processes used, and verification notes so work can continue without breaking existing pages or deviating from the reference design.

---

## 1. Repository & Tech Stack
- **Stack:** Plain static HTML5 and CSS3 only (no frameworks, CSS preprocessors, bundlers, JavaScript, or external runtime dependencies).
- **Fonts:** Google Fonts (`Poppins` primary, `Nunito Sans` secondary) loaded in `<head>` in `index.html`, `blog.html`, `login.html`, `register.html`, `membership.html`, and `courses.html`.

---

## 2. Files Modified and Created

### Existing Files
- **`index.html`** (1,415 lines) — Homepage with header navigation linked to standalone pages:
  - Line 37: `<a href="courses.html" class="header__link">Courses</a>`
  - Line 39: `<a href="blog.html" class="header__link">Blog</a>`
  - Line 44: `<a href="login.html" class="btn btn--light">Login</a>`
  - Line 45: `<a href="register.html" class="btn btn--glass">Sign Up</a>`
  - Line 62: `<a href="membership.html" class="btn btn--hero">Join for free</a>`
  - All other markup, course shelf accordion cards, sections, and footer remain intact.
- **`assets/style.css`** (2,775 lines) — Holds all global `:root` tokens, base reset, utility classes, homepage layout, course shelf styles, and `.footer` styling. **Keep untouched for subpages** (scope page-specific styles in dedicated stylesheets).

### Blog Page Files
- **`blog.html`** (453 lines) — Standalone Blog page loading `assets/style.css` first and `assets/blog.css` second, wrapped in `<body class="blog-page">`.
- **`assets/blog.css`** (695 lines) — Stylesheet scoped entirely under `.blog-page` so no global selectors or `:root` variables are modified.
- **6 free-license photos in `assets/photos/`** (all under Unsplash License, zero `plus.unsplash.com` / paid stock):
  - `assets/photos/blog-ux-ui.jpg` (`900x600`, `https://images.unsplash.com/photo-1759984782172-84281984ce4d`)
  - `assets/photos/blog-react.jpg` (`900x599`, `https://images.unsplash.com/photo-1498050108023-c5249f4df085` — Christopher Gower)
  - `assets/photos/blog-php.jpg` (`900x600`, `https://images.unsplash.com/photo-1555066931-4365d14bab8c` — Fotis Fotopoulos)
  - `assets/photos/blog-javascript.jpg` (`900x600`, `https://images.unsplash.com/photo-1780253240775-901a90864401`)
  - `assets/photos/blog-student-online.jpg` (`900x807`, `https://images.unsplash.com/photo-1704748082614-8163a88e56b8`)
  - `assets/photos/blog-video-call.jpg` (`900x506`, `https://images.unsplash.com/photo-1758874384722-ab97b4c9af89`)

### Reused Local Photos (`assets/photos/`)
- `avatar-ux-class.jpg` (`600x393`) — Header user avatar (`Lina`) in `blog.html`, `membership.html` & `courses.html`, Related Blog / Marketing Articles / Courses card author avatars.
- `news-featured.jpg` (`600x387`) — Featured Hero desk/coffee photo, Related Blog Card 2 thumbnail, Marketing Articles Card 3 thumbnail, `Become a Teacher` / `Become a Coursector` card thumbnails in `membership.html`, Lesson card 1 & Course grid cards 2/4 in `courses.html`.
- `testimonial-student.jpg` (`600x390`) — Student testimonial card portraits (`Bulkin Simons`) in `membership.html`.
- `blog-ux-ui.jpg` (`900x600`) — Reading blog list UX/UI card and Lesson card 2 in `courses.html`.
- `blog-php.jpg` (`900x600`) — Reading blog list PHP card and Lesson card 3 in `courses.html`.
- `blog-student-online.jpg` (`900x807`) — Course grid cards 1 & 3 in `courses.html`.
- `instructor-card.jpg` (`600x390`) — Related Blog Card 1 thumbnail (instructor at whiteboard).
- `news-thumb-3.jpg` (`600x437`) — Marketing Articles Card 4 thumbnail (cat beside laptop).

### Courses Page Files
- **`courses.html`** (781 lines) — Standalone Courses page loading `assets/style.css` first and `assets/courses.css` second, wrapped in `<body class="courses-page">`.
- **`assets/courses.css`** (568 lines) — Stylesheet scoped entirely under `.courses-page`, reusing `:root` tokens from `assets/style.css`.

### Membership Page Files
- **`membership.html`** (473 lines) — Standalone Membership page loading `assets/style.css` first and `assets/membership.css` second, wrapped in `<body class="membership-page">`.
- **`assets/membership.css`** (720 lines) — Stylesheet scoped entirely under `.membership-page`, reusing `:root` tokens from `assets/style.css`.

### Login & Register Page Files
- **`login.html`** (98 lines) — Standalone Login page loading `assets/style.css` and `assets/auth.css`, wrapped in `<body class="auth-page">`.
- **`register.html`** (103 lines) — Standalone Register page loading `assets/style.css` and `assets/auth.css`, wrapped in `<body class="auth-page">`.
- **`assets/auth.css`** (487 lines) — Stylesheet scoped entirely under `.auth-page`, reusing `:root` tokens (`--color-primary`, `--color-heading`, `--color-bg-soft`, `--color-text-muted`, `--color-white`, `--transition-base`).
- **2 free-license classroom photos in `assets/photos/`**:
  - `assets/photos/auth-login.jpg` (`1200x1800`, Pexels free license — Photo by Pavel Danilyuk: `https://www.pexels.com/photo/a-student-seated-at-a-desk-smiling-and-raising-her-hand-in-an-indoor-classroom-setting-8500274/`)
  - `assets/photos/auth-register.jpg` (`1080x1439`, Unsplash License — Photo by Yegor Makarenko: `https://unsplash.com/photos/child-raising-hand-at-table-J91OeZ3BlEw`)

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
1. **Do not modify `assets/style.css`** for subpages or add unscoped global rules in `assets/blog.css`, `assets/auth.css`, `assets/membership.css`, or `assets/courses.css`. Every rule in `assets/blog.css` must remain prefixed with `.blog-page`, every rule in `assets/auth.css` with `.auth-page`, every rule in `assets/membership.css` with `.membership-page`, and every rule in `assets/courses.css` with `.courses-page`.
2. **Do not alter `index.html`** apart from preserving its page links (`courses.html` on line 37, `blog.html` on line 39, `login.html` on line 44, `register.html` on line 45, `membership.html` on line 62) unless adding links for newly created pages.
3. **Zero JavaScript by default:** Keep pages pure HTML5 + CSS3 unless interactivity is explicitly requested.
4. **Preserve the screenshot blueprint** for `blog.html`:
   - **`.blog-header`:** Compact single-row white header with the TOTC diamond SVG (`stroke="#00FFF0"`, wordmark `fill="#5B5B5B"`), nav links (`Home` → `index.html`, `Courses` → `courses.html`, `Careers` → `index.html#features`, `Blog` → `blog.html`, `About Us` → `index.html#about`), circular avatar, `"Lina"`, and chevron. (Uses `.blog-header` rather than `.header` so `assets/style.css`'s `1024px` hamburger collapse does not trigger.)
   - **`.blog-hero`:** `#EBF5FF` background, `"By Themadbrains in inspiration"`, `"Why Swift UI Should Be on the Radar of Every Mobile Developer"`, 3-line lorem description, `"Start learning now"` CTA button, and rounded photo (`news-featured.jpg`, `aspect-ratio: 780 / 527`).
   - **`.blog-reading`:** White section `"Reading blog list"` with 4 equal cards (`UX/UI`, `React`, `PHP`, `JavaScript`, `aspect-ratio: 356 / 327`) and centered frosted white labels near the bottom.
   - **`.related-blog`:** `#EBF5FF` section `"Related Blog"` + `"See all"`, 2 side-by-side white cards (`aspect-ratio: 720 / 382` thumbnails), title `"Class adds $30 million to its balance sheet for a Zoom-friendly edtech solution"`, circular Lina avatar + `"Lina"`, excerpt, `"Read more"` link, teal eye SVG + `251,232`, and bottom-right `<` / `>` square pagination buttons.
   - **`.marketing-articles`:** White section `"Marketing Articles"` + `"See all"`, 4 equal cards in one row using 4 distinct thumbnails (`aspect-ratio: 334 / 238`), `Design` + `3 Month` metadata (`#A0A3B5` icons), `"AWS Certified solutions Architect"`, lorem description, Lina avatar + `"Lina"`, struck-through `$100` + teal `$80`. Note `.marketing-card__img--top` uses `object-position: center 20%` to keep subjects well-framed.
   - **`.footer`:** Reuses `.footer` from `index.html`, with scoped `.blog-page .footer` rules in `assets/blog.css` keeping the brand row and newsletter form horizontal down to `361px`.
5. **Preserve the screenshot blueprint** for `login.html` & `register.html`:
   - **Split layout (`.auth-layout`):** Full-height white canvas (`max-width: 1440px`) with left rounded classroom photo card (`.auth-media`, `border-radius: 29px` on desktop, dark bottom gradient scrim + `"Lorem Ipsum is simply"` title & subtitle) and right centered form panel (`.auth-panel__inner`, `max-width: 435px`).
   - **Mode switch (`.auth-tabs`):** Centered pill switch (`rgba(73, 187, 189, 0.6)` track, `#49BBBD` active pill) linking `login.html` ↔ `register.html`.
   - **Exact Figma copy preserved:** `"Welcome to lorem..!"`, `"Lorem Ipsum is simply dummy text of the printing and typesetting industry."`, `"Rememebr me"` checkbox label (exact design spelling), `"Forgot Password ?"` link, pill-shaped `#49BBBD` bordered inputs with visual eye-slash SVG on password inputs (0 JS), and right-aligned `#49BBBD` pill submit button.
   - **Responsive behavior (`login.html` & `register.html`):** Side-by-side split down to `961px`; single-column stack with top banner photo card at `<= 960px`; compact spacing and full-width submit button at `<= 480px`, verified down to `320px`.
6. **Preserve the screenshot blueprint** for `membership.html`:
   - **`.membership-header`:** Matches `.blog-header` (dark-wordmark TOTC SVG logo, nav links, `Lina` profile).
   - **`.pricing-section`:** Teal underlined `"Affordable pricing"` heading + 3 pricing cards (`Like a pussy` `Free / FOREVER` with `"Try for free"`, elevated `Individual` `$24 / MONTH` with `BEST!` pill + amber checkmarks + `"Regular license"`, and `Corporate` `$12 / EDITOR` with mint checkmarks + `"Extended license"`).
   - **`.coaching-banner`:** `#252641` rounded banner `"Online coaching lessons for remote learning."` + description + `"Start learning now"` button.
   - **`.faq-section`:** 5 native `<details>`/`<summary>` accordion items (0 JS) with mint dots and item 4 `open` by default.
   - **`.students-section`:** `#EBF5FF` section `"What our students have to say"` with 4 `"Bulkin Simons"` cards (`testimonial-student.jpg`) and `<` / `>` circular teal arrow buttons.
   - **`.app-banner-wrap`:** Split `#EBF5FF` / `#FFFFFF` backdrop behind `#252641` bar `"APP is available for free"` with `Android APP` (`#29B9E7`) and `IOS APP` (`#49BBBD`) buttons.
   - **`.apply-section`:** 2 side-by-side cards (`Become a Teacher` / `Become a Coursector`) with `news-featured.jpg`, description, and right-aligned `"Apply a Teacher"` / `"Apply a Coursector"` buttons, followed by `.footer`.
7. **Preserve the screenshot blueprint** for `courses.html`:
   - **`.courses-header`:** Matches `.blog-header` with `Courses` active (`courses.html`).
   - **`.courses-lessons`:** `#EBF5FF` band `"Welcome back, ready for your next lesson?"` + `"View hisotry"`, 3 lesson cards (`AWS Certified Solutions Architect`, `Lina`, teal progress bar, `Lesson 5 of 7`), and bottom-right `<` / `>` pager buttons.
   - **`.courses-categories`:** White section `"Choice favourite course from top category"` with 4×2 grid (`Design`, `Development`, `Development`, `Business`, `Marketing`, `Photography`, `Acting`, `Business`).
   - **Course grids:** 4-column grids (`Recommended for you` on `#EBF5FF` with `<` / `>` pager, `Get choice of your course` on white, `The course in personal development` on white, `Student are viewing` on `#EBF5FF`), separated by `#252641` `"Online coaching lessons for remote learning."` banner (`Start learning now` → `membership.html`), followed by `.footer`.
   - **Responsive behavior (`courses.html`):** 3/4/4 columns on desktop (`>= 1025px`), 2×2 categories & courses (`<= 1024px`), 2-col lessons (`<= 900px`), 1-col lessons & courses (`<= 580px`), 1-col categories (`<= 380px`), verified down to `320px`.

### Responsive Behavior (`blog.html`, `1920px` down to `320px`)
- **`1920px` down to `361px` (including `424px`):** Proportional `clamp(..., ...vw, ...)` scaling maintains the exact desktop multi-column layout at `424px`: single-row header, side-by-side hero, 4-column category cards, 2-column related cards, and 4-column marketing cards.
- **`<= 360px` (`320px`):** `.blog-categories` and `.marketing-articles__grid` become `2×2`, `.related-blog__grid` stacks to 1 column, and `.footer .footer__form` stacks while keeping `.blog-header` on a single row.

---

## 4. Processes & Verification Notes

### How Previous Work Was Carried Out
1. **Blog Page Audit & Verification:** Sampled colors/ratios from reference screenshots, sourced 6 free-license Unsplash photos, and verified via local Node.js static server + CDP (`Emulation.setDeviceMetricsOverride`) across `320`, `424`, `768`, `1024`, `1440`, and `1920px` (`brokenImages: []`, `overflowEls: []`, `navSingleRow: true`, `4 / 2 / 4` grids at `424..1920px` and `2 / 1 / 2` at `320px`).
2. **Auth Pages Audit & Verification:** Sourced 2 portrait free-license classroom photos (`auth-login.jpg`, `auth-register.jpg`), implemented `login.html`, `register.html`, and `.auth-page`-scoped `assets/auth.css`, linked `index.html` header buttons, and verified via Node.js static server + headless Chrome CDP across `1920`, `1440`, `1024`, `768`, `424`, and `320px` (`scrollWidth === innerWidth` and `brokenImages: []` on all 12 captures, with visual screenshot inspection).
3. **Membership Page Audit & Verification:** Implemented `membership.html` and `.membership-page`-scoped `assets/membership.css` (reusing `avatar-ux-class.jpg`, `testimonial-student.jpg`, and `news-featured.jpg`), linked Hero `"Join for free"` (`index.html` line 62) to `membership.html`, and verified via headless Chrome CDP across `1920`, `1440`, `1024`, `768`, `424`, and `320px` (`scrollWidth === innerWidth` and `brokenImages: []` on all 6 viewports, with visual screenshot inspection).
4. **Courses Page Audit & Verification:** Implemented `courses.html` and `.courses-page`-scoped `assets/courses.css` (reusing `avatar-ux-class.jpg`, `news-featured.jpg`, `blog-ux-ui.jpg`, `blog-php.jpg`, and `blog-student-online.jpg`), updated header `Courses` links across `index.html`, `blog.html`, and `membership.html` to `courses.html`, and verified via headless Chrome CDP across `1920`, `1440`, `1024`, `768`, `424`, and `320px` (`scrollWidth === innerWidth` and `brokenImages: []` on all 6 viewports, with visual screenshot inspection).
5. **Windows Chrome Gotcha:** Running `chrome.exe --headless --window-size=320,...` directly on Windows hits Windows' ~500px minimum desktop window width; use CDP `Emulation.setDeviceMetricsOverride` (`mobile: width <= 424`) or Playwright instead.

---

## 5. Ready-to-Paste Prompt for the Next AI

```markdown
You are continuing work on my static TOTC E-Learning website (`e-learning-courses` repo on branch `ai-version`).
Read `AI_HANDOFF.md`, `index.html`, `assets/style.css`, `blog.html`, `assets/blog.css`, `login.html`, `register.html`, `assets/auth.css`, `membership.html`, `assets/membership.css`, `courses.html`, and `assets/courses.css` before making any edits.

Key rules:
1. Plain HTML5 and CSS3 (plus vanilla JS only if explicitly requested for interactivity). No frameworks or build tools.
2. Keep `assets/style.css` untouched for subpage work. Keep `index.html` untouched except for existing/new navigation links.
3. Scope every page-specific stylesheet under its body class (e.g., `.blog-page` in `assets/blog.css`, `.auth-page` in `assets/auth.css`, `.membership-page` in `assets/membership.css`, `.courses-page` in `assets/courses.css`) and reuse `:root` tokens from `assets/style.css`.
4. Before editing, list the exact files you will create or modify.
5. Verify responsive rendering at `320`, `424`, `768`, `1024`, `1440`, and `1920px` using CDP `Emulation.setDeviceMetricsOverride` (`mobile: true` for narrow viewports) or Playwright rather than bare `chrome --window-size` on Windows. Check `scrollWidth <= innerWidth`, zero broken images, and visually inspect screenshots.

Next task:
[DESCRIBE YOUR NEXT TASK HERE]
```
