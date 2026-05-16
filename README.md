# Week 1 — Day 2 Assignment

CSS styling exercises for McTaba Labs (Week 1, Day 2). Each task builds on semantic HTML from Day 1 by adding an external stylesheet, layout with Flexbox, and interactive polish.

## Contents

| Task | Files | Description |
|------|-------|-------------|
| **Task 1** | [`Task-1/business-card.html`](Task-1/business-card.html), [`Task-1/style.css`](Task-1/style.css) | Styled digital business card: centred card layout, CSS variables, Google Fonts (Inter), form and link styling |
| **Task 2** | [`Task-2/pricing.html`](Task-2/pricing.html), [`Task-2/style.css`](Task-2/style.css) | Three-tier pricing page (Free, Pro, Enterprise) in a Flexbox row with a featured “Most Popular” card |
| **Task 3** | [`Task-3/pricing.html`](Task-3/pricing.html), [`Task-3/style.css`](Task-3/style.css) | Responsive pricing cards from Task 2, plus hover effects and a mobile-first media query |

## Project structure

```
week-1-day-2-assignment/
├── README.md
├── screenshots/          ← save desktop & mobile captures here (see below)
├── Task-1/
│   ├── business-card.html
│   └── style.css
├── Task-2/
│   ├── pricing.html
│   └── style.css
└── Task-3/
    ├── pricing.html
    └── style.css
```

## Setup

### Prerequisites

| Requirement | Notes |
|-------------|--------|
| **Web browser** | Chrome, Edge, or Firefox (latest recommended) |
| **Text editor** | Optional — [Cursor](https://cursor.com/) or [VS Code](https://code.visualstudio.com/) for editing HTML/CSS |
| **Internet connection** | Required on first load — [Google Fonts](https://fonts.google.com/) (Inter) is loaded from a CDN in each `style.css` |

No Node.js, npm, Python, or other runtime is needed. There is no install command or build step.

### 1. Get the project on your machine

**If you already have this folder** (e.g. inside McTaba Labs on your Desktop), skip to step 2.

**If you use Git:**

```bash
git clone <your-repo-url>
cd "McTaba labs/Assignments/week-1-day-2-assignment"
```

**If you received a ZIP:** extract it and open the `week-1-day-2-assignment` folder in your editor or File Explorer.

### 2. Confirm each task folder is complete

Each task is self-contained. The HTML file and `style.css` **must stay in the same folder** so this line in the HTML works:

```html
<link rel="stylesheet" href="style.css">
```

| Folder | Required files |
|--------|----------------|
| `Task-1/` | `business-card.html`, `style.css` |
| `Task-2/` | `pricing.html`, `style.css` |
| `Task-3/` | `pricing.html`, `style.css` |

Do not move `style.css` to the assignment root or rename it without updating the `<link>` tag.

### 3. Open a task in the browser

**Option A — File Explorer (simplest)**

1. Go to `week-1-day-2-assignment/Task-1/` (or `Task-2/`, `Task-3/`).
2. Double-click the `.html` file, or right-click → **Open with** → your browser.

**Option B — From Cursor / VS Code**

1. **File → Open Folder** → select `week-1-day-2-assignment`.
2. Open the HTML file for the task you want.
3. Either:
   - Right-click the HTML tab → **Open with Live Preview** / **Reveal in File Explorer** and open in the browser, or
   - Install the **Live Server** extension, right-click the HTML file → **Open with Live Server** (serves the page at `http://127.0.0.1:...` and auto-refreshes when you save CSS).

**URLs when opening from disk** look like:

`file:///C:/Users/.../week-1-day-2-assignment/Task-1/business-card.html`

That is normal for static assignments.

### 4. Test Task 3 (responsive + hover)

1. Open [`Task-3/pricing.html`](Task-3/pricing.html) in the browser.
2. Press `F12` → **Toggle device toolbar** (`Ctrl+Shift+M` in Chrome).
3. Pick a phone preset or set width to **768px** or less for mobile; widen past **768px** for desktop.
4. Check: three columns on wide screens, stacked cards on narrow screens, no horizontal scrollbar on mobile.
5. Hover over a card and its **Choose Plan** button to see scale, shadow, and colour transitions.

### 5. Screenshots (for README / submission)

Place desktop and mobile captures in [`screenshots/`](screenshots/) using the filenames listed in the [Screenshots](#screenshots) section below. The README embeds those images automatically when the files are present.

### Troubleshooting

| Problem | What to check |
|---------|----------------|
| Page looks unstyled (plain HTML) | `style.css` is in the **same folder** as the HTML file; `<link rel="stylesheet" href="style.css">` is in `<head>`. |
| Wrong or missing font | You are online; allow the browser to load `fonts.googleapis.com`. |
| Task 3 layout does not change when resizing | Hard-refresh (`Ctrl+F5`); confirm you opened `Task-3/pricing.html`, not Task 2. |
| Screenshot missing in README preview | File exists under `screenshots/` and the name matches the path in this README (including `.png.png` if you have not renamed yet). |

## What each task covers

### Task 1 — Styled business card

- External CSS linked from HTML (`<link rel="stylesheet" href="style.css">`)
- **CSS custom properties** on `:root` for brand colours and typography
- **Flexbox** on `body` to centre the `.card` on the page
- Card design: max-width, border-radius, box shadow, left accent border
- Styled contact links, horizontal social nav, form inputs, focus states, and submit button
- Comments in HTML and CSS explain structure and styling choices

### Task 2 — Pricing cards

- Three `<article class="pricing-card">` elements inside a `.pricing` flex container
- **KES** pricing (Free, Pro, Enterprise) with feature lists and CTA buttons
- **Featured card** (`.pricing-card--featured`): blue border, tinted background, `scale(1.05)`, and a `.badge` pill
- Flex column inside each card so buttons align at the bottom (`flex-grow` on the list)
- Shared theme variables and Inter font (same palette as Task 1)

### Task 3 — Responsive pricing + hover

Extends Task 2 with:

| Breakpoint | Layout | Card width |
|------------|--------|------------|
| **≤ 768px** (mobile) | Cards stack vertically (1 column) | `max-width: 100%` |
| **> 768px** (desktop) | Cards sit side by side (3 columns) | `max-width: 350px` |

Additional requirements:

- **Mobile padding** on `body` so content does not touch screen edges
- **No horizontal scrollbar** on narrow viewports (no permanent scale on mobile)
- **Hover effects** on cards: `transform: scale(1.05)`, stronger `box-shadow`, `transition: all 0.3s ease`
- **Button hover**: darker brand colour with the same smooth transition

## Screenshots

Desktop and mobile captures for each task (saved in [`screenshots/`](screenshots/)).

| Task | Desktop file | Mobile file |
|------|--------------|-------------|
| Task 1 | `task-1-desktop.png.png` | `task-1-mobile.png.png` |
| Task 2 | `task-2-desktop.png.png` | `task-2-mobile.png.png` |
| Task 3 | `task-3-desktop.png.png` | `task-3-mobile.png.png` |

---

### Task 1 — Business card

**Desktop view**

![Task 1 — desktop view](screenshots/task-1-desktop.png.png)

**Mobile view**

![Task 1 — mobile view](screenshots/task-1-mobile.png.png)

---

### Task 2 — Pricing cards

**Desktop view**

![Task 2 — desktop view](screenshots/task-2-desktop.png.png)

**Mobile view**

![Task 2 — mobile view](screenshots/task-2-mobile.png.png)

---

### Task 3 — Responsive pricing + hover

**Desktop view** (three cards side by side)

![Task 3 — desktop view](screenshots/task-3-desktop.png.png)

**Mobile view** (stacked cards, ≤ 768px)

![Task 3 — mobile view](screenshots/task-3-mobile.png.png)

---

## Concepts practiced

- External stylesheets and separation of structure (HTML) from presentation (CSS)
- `box-sizing: border-box`, CSS variables, Google Fonts
- Flexbox for centreing, rows, columns, and equal-height cards
- BEM-style modifiers (e.g. `pricing-card--featured`)
- **Media queries** (`@media (min-width: 769px)`) and mobile-first layout
- **`:hover`** states with `transform`, `box-shadow`, and `transition`
- Accessible markup: semantic elements, `aria-label`, `type="button"` on CTAs

## Notes

- Task 1 HTML is the Day 1 business card content with Day 2 styling applied.
- Task 3 HTML matches Task 2; the main differences are in `style.css` (responsive rules and hover).
- All tasks use the same blue brand palette (`#2563eb`) for a consistent look across the assignment.

## Author

Raphael Karani
