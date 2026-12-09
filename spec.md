# Portfolio Site Specification (`index.html`)

Baseline specification documenting the current implementation of `index.html` as-is (2,962 lines, single-file static HTML/CSS/JS portfolio for **Alan Ciccarelli**). No code changes are proposed here; this document captures the existing architecture, visual system, controls, external dependencies/links, and state behavior for future Spec-Driven Development (SDD).

## Global Constraints & Invariants (Strict Preservation)
- **Immutable Baseline:** Everything documented in this `spec.md` represents the locked production state. Do NOT alter, refactor, restyle, rename, or remove any existing HTML structure, CSS variables, layout grids, responsive breakpoints, JavaScript state logic, or copy unless explicitly modified in the diff below.
- **Minimal Diff Policy:** Apply only the exact delta requested. Keep existing class names, IDs, external repository URLs, and asset paths intact.
- **No Unsolicited Cleanup:** Do not "improve" formatting, reorganize working functions, or fix unrelated quirks outside the scope of the requested change.

---

## 1. Document Metadata & Runtime Dependencies

- **Document Title:** `Alan Ciccarelli — Software Developer & C++ Engineer`
- **Language / Root Element:** `<html lang="en" class="scroll-smooth">`
- **Viewport:** `width=device-width, initial-scale=1.0`
- **Architecture:** Single self-contained HTML file with inline Tailwind configuration, inline `<style>` block, and inline `<script>` block (no bundler, no external local assets).
- **Runtime CDN Dependencies:**
  - Tailwind CSS Play CDN (`https://cdn.tailwindcss.com`), configured with `darkMode: 'class'`.
  - Google Fonts (`Inter` and `JetBrains Mono`).

---

## 2. Layout Structure

### 2.1 Layering & Z-Index Stack

| Layer | Element(s) | Positioning | `z-index` | Notes |
| --- | --- | --- | --- | --- |
| Ambient Background | `#cursor-halo-canvas` | `fixed inset-0` | `z-0` | Full-viewport `<canvas>`, `pointer-events-none`, `aria-hidden="true"` |
| Page Content | All `<section>` and `<footer>` elements | `position: relative` | `z-10` | Explicitly elevated in `<style>` so cards/text sit above `#cursor-halo-canvas` |
| Floating Controls | `#scroll-to-bottom`, `#project-side-prev`, `#project-side-next` | `fixed` | `z-30` | Dynamically shown/hidden based on scroll position |
| Sticky Header | `<header>` | `sticky top-0` | `z-40` | Frosted glass (`backdrop-filter: blur(12px)`) |
| Overlays, Modals, Drawer, Toast, Progress Bar | `#scroll-progress`, `#toast`, `#drawer-backdrop`, `#drawer`, `#note-backdrop`, `#note-modal`, `#calc-live-modal`, `#enf-live-modal`, `#chal-live-modal` | `fixed` | `z-50` | Fullscreen/overlay layer |

### 2.2 Page Section Hierarchy

All primary sections use a centered container (`max-w-5xl mx-auto px-4 sm:px-6`) separated by top borders (`border-t border-borderLight dark:border-borderDark`), except Hero.

1. **Top Scroll Progress Bar (`#scroll-progress`)**
   - Full-width horizontal hairline (`h-0.5`) fixed at top-left; width updated from `0%` to `100%` on scroll.
2. **Sticky Header (`<header>`)**
   - Height `h-16`, flex row (`justify-between`):
     - **Brand Link (`href="#"`)**: Pulsing emerald dot + `Alan Ciccarelli` + desktop-only subtitle `/ C++ & SDD`.
     - **Desktop Nav (`hidden md:flex`)**: Hash links `#workflow`, `#projects`, `#education`, `#notes`, `#contact`.
     - **Action Group**: `#theme-toggle` button (sun icon in dark mode, moon icon in light mode).
3. **Hero Section (no `id`)**
   - Vertical stack (`pt-16 sm:pt-24 pb-16`) with staggered entrance animations (`.animate-hero-1` through `.animate-hero-4`):
     - Availability status pill (`Open to Trainee / Junior Software Developer roles`) with pinging dot.
     - `<h1>`: `Hi, Alan here.` (`Alan` highlighted in emerald).
     - Monospace subtitle: `Software Developer · C++ & Clean Code · San Fernando, Buenos Aires`.
     - Lead bio paragraph mentioning **Universidad Tecnológica Nacional (UTN)**, C++, **Spec-Driven Development (SDD)**, and **Google Antigravity**.
     - CTA link row: `GitHub` and `LinkedIn` cards.
4. **Section 1: Development Approach (`#workflow`)**
   - Heading (`## / development approach`) + intro paragraph.
   - 3-column responsive grid (`grid-cols-1 md:grid-cols-3 gap-6`) of equal-height cards (`min-h-[380px] sm:min-h-[420px]`):
     1. **Core Engineering** (emerald icon/accent) — tags: `C++`, `Clean Code`, `Modular Architecture`.
     2. **Modern Workflow** (indigo icon/accent) — tags: `SDD`, `Google Antigravity`, `Code Quality`.
     3. **Version Control & Deployment** (emerald icon/accent) — tags: `Git`, `GitHub`, `GitHub Pages`.
5. **Section 2: Projects (`#projects`)**
   - Heading (`## / projects built in C++`) + intro paragraph.
   - **Projects Slider Panel (`#projects-slider-panel`, `tabindex="0"`)**:
     - **Top Bar**: Status label (`PROJECT PANEL`) + slide counter (`#project-slide-counter`, `01 / 03`), 3 quick-jump tab buttons (`#project-tab-0..2`), and Prev/Next buttons (`#project-prev-btn`, `#project-next-btn`).
     - **Slider Viewport (`#projects-slider-viewport`) & Track (`#projects-slider-track`)**: Horizontal flexbox translating by `-index * 100%`, with dynamic height synced to the active slide:
       - **Slide 0 (`data-project-slide="0"`): Descriptive Statistics Calculator** (`Personal Project`)
         - CTAs: `Live Interface`, `GitHub Repo`, `Case Study →`.
         - Interactive switcher (`calc`): `Live Interface` (embedded iframe, `h-[680px] sm:h-[740px]`), `.h / .cpp Architecture` (file tree), `C++ Console Mirror & Inspector` (nested 3-tab inspector: `Live Console Output`, `Step-by-Step Formulas`, `.h / .cpp Architecture` + `Copy Console Output` button), plus `⤢ Expand` and `Open ↗`.
       - **Slide 1 (`data-project-slide="1"`): The Programming Challenges** (`Continuous Practice`)
         - CTAs: `Live Interface`, `GitHub Repo`, `Case Study →`.
         - Interactive switcher (`chal`): `Live Interface` (embedded iframe), `Algorithmic Runner` (static sample run), `Repo Structure` (file tree), `Solution Audit` (C++ `compute3nPlus1CycleLength` snippet), plus `⤢ Expand` and `Open ↗`.
       - **Slide 2 (`data-project-slide="2"`): EnfrenDados** (`Collaborative Academic Project`)
         - CTAs: `Live Interface`, `GitHub Profile`, `Case Study →`.
         - Interactive switcher (`enf`): `Live Interface` (embedded iframe), `.h / .cpp Architecture` (file tree), `C++ Console Mirror & Inspector` (nested 3-tab inspector: `Live Console Output`, `Turn-by-Turn Audit`, `.h / .cpp Architecture` + `Copy Console Output` button), `Turn Engine Logic` (C++ turn resolution snippet), plus `⤢ Expand` and `Open ↗`.
6. **Section 3: Learning Log & Qualifications (`#education`)**
   - Heading (`## / learning log & qualifications`).
   - 2-column responsive grid (`grid-cols-1 lg:grid-cols-2 gap-8`):
     - **Left Column (`Academic Background`)**:
       - Education card: `2024 – In Progress`, **University Technical Degree in Programming**, *Universidad Tecnológica Nacional (UTN) · Buenos Aires, Argentina*, plus curriculum summary.
       - **Languages** card: `Spanish` (`Native`), `English` (`Intermediate (EF SET Cert) ↗`).
     - **Right Column (`Technical Stack & Capabilities`)**:
       - Single card containing two capability groups:
         - **Programming Languages**: `C++` (bold), `Git`, `GitHub`.
         - **Tools**: `Google Antigravity`.
7. **Section 4: Engineering Notes (`#notes`)**
   - Heading (`## / engineering notes`) + intro paragraph.
   - 3-column responsive grid (`grid-cols-1 md:grid-cols-3 gap-6`) of clickable note cards opening `#note-modal`:
     1. `Practices · C++` — *Clean Code, DRY & SRP in C++* (`openNoteModal(1)`)
     2. `Workflow · SDD` — *Spec-Driven Development with Google Antigravity* (`openNoteModal(2)`)
     3. `Teamwork · EnfrenDados` — *Collaborative Git & GitHub Workflow* (`openNoteModal(3)`)
8. **Section 5: Contact (`#contact`)**
   - Centered card (`max-w-3xl mx-auto rounded-3xl`):
     - Section badge (`## / get in touch`), headline (`Let's build structured software together.`), seeking roles copy.
     - Interactive email copy pill: `#email-text` (`ciccarellialan@outlook.com`) + `#copy-btn`.
     - Secondary inline row: `Say hi! (Mailto) ↗`, `LinkedIn Profile ↗`, `GitHub ↗`, phone number `+54 11 7134-5808`.
9. **Footer (`#page-bottom`)**
   - Split bar (`flex-col sm:flex-row justify-between`): copyright (`© 2026 Alan Ciccarelli · Engineered with C++ spirit & Clean Code.`) and tagline (`Inspired by high-craft editorial design`).
10. **Floating Controls & Overlay Containers (outside sections)**
    - `#scroll-to-bottom`: Bottom-center circular chevron button.
    - `#project-side-prev` / `#project-side-next`: Fixed left/right circular arrows aligned horizontally at `max(0.75rem, calc(50% - 34.5rem))` and vertically clamped to `#projects-slider-panel`.
    - `#toast`: Bottom-right transient notification banner.
    - `#drawer-backdrop` + `#drawer`: Right slide-over Case Study drawer (`max-w-2xl`).
    - `#note-backdrop` + `#note-modal`: Centered Note modal (`max-w-xl max-h-[85vh]`).
    - `#calc-live-modal`, `#enf-live-modal`, `#chal-live-modal`: Fullscreen live-interface iframe modals.

---

## 3. Color Palette & Typography

### 3.1 Custom Tailwind Color Tokens

Defined in `tailwind.config.theme.extend.colors`:

| Token | Hex | Role |
| --- | --- | --- |
| `paper` | `#faf9f6` | Light mode page background & inner chip/code surfaces |
| `paper-dark` | `#0b0f17` | Dark mode page background & inner chip/code surfaces |
| `card` | `#ffffff` | Light mode card/panel/modal surface |
| `card-dark` | `#111726` | Dark mode card/panel/modal surface |
| `borderLight` | `#e5e5e0` | Light mode borders & section dividers |
| `borderDark` | `#1f293d` | Dark mode borders & section dividers |
| `ink` | `#111111` | Light mode primary text |
| `ink-dark` | `#f3f4f6` | Dark mode primary text |
| `muted` | `#5c5c58` | Light mode secondary/caption text |
| `muted-dark` | `#9ca3af` | Dark mode secondary/caption text |
| `accent` | `#10b981` | Primary brand accent (Emerald 500) |
| `accentIndigo` | `#4f46e5` | Secondary accent (Indigo 600) |

### 3.2 Utility & Canvas Palettes

- **Tailwind Palette Accents Used in Markup:**
  - Emerald (`emerald-400`, `emerald-500`, `emerald-600`, `emerald-700`): Primary CTAs, active tabs, live indicators, status badges, scroll progress bar, text selection (`emerald-500/20`).
  - Indigo (`indigo-400`, `indigo-500`, `indigo-600`): Secondary pillar accents, badges, Tools heading, EF SET link, scroll progress midpoint.
  - Amber (`amber-400`, `amber-600`): Dark mode sun icon, dispersion formula card heading.
  - Blue / Purple (`blue-400`, `blue-600`, `purple-400`, `purple-600`): LinkedIn icon, C++ code syntax highlighting (keywords/comments).
  - Slate (`slate-200`..`slate-950`): Body copy contrast, secondary UI.
- **Ambient Particle Canvas Palettes (`#cursor-halo-canvas`):**
  - **Light Mode:** Emerald `rgb(16, 185, 129)`, Indigo `rgb(79, 70, 229)`, Cyan `rgb(6, 182, 212)`, Amber `rgb(217, 119, 6)`.
  - **Dark Mode:** Emerald `rgb(52, 211, 153)`, Indigo `rgb(129, 140, 248)`, Cyan `rgb(34, 211, 238)`, Amber `rgb(251, 191, 36)`.
- **Custom Scrollbar:** `6px` width, transparent track, `rgba(156, 163, 175, 0.4)` pill thumb.

### 3.3 Typography

- **Font Families:**
  - `font-sans`: `'Inter', sans-serif` (weights loaded: 300, 400, 500, 600, 700) — headings, body copy, descriptions.
  - `font-mono`: `'JetBrains Mono', monospace` (weights loaded: 400, 500, 600, 700) — brand header, nav links, section prefixes (`## /`), badges, buttons, tags, code blocks, console mirrors, terminal outputs, footer.
- **Typographic Scale:**
  - Hero `<h1>`: `text-4xl sm:text-6xl font-bold tracking-tight`
  - Hero subtitle: `text-lg sm:text-2xl font-mono tracking-tight`
  - Contact `<h2>`: `text-3xl sm:text-4xl font-bold tracking-tight`
  - Drawer `<h3>`: `text-3xl font-bold`
  - Project `<h3>` & Note modal `<h3>`: `text-2xl font-bold`
  - Section `<h2>`: `text-xl sm:text-2xl font-bold tracking-tight`
  - Card titles (`<h3>` / `<h4>`): `text-lg` to `text-xl font-bold`
  - Lead/body paragraphs: `text-base sm:text-lg` (hero) and `text-sm sm:text-base` (sections)
  - Technical labels, chips, nav, console output, buttons: `text-xs` (`12px`), `text-[11px]`, `text-[10px]`, with `uppercase tracking-wider` on subheadings and `tabular-nums` on console mirrors.

### 3.4 Animations & Motion

- **CSS Keyframes:**
  - `fadeSlideUp`: `opacity: 0; translateY(20px)` → `opacity: 1; translateY(0)` used by `.animate-hero-1..4` (`0.6s`, delays `0.1s`, `0.25s`, `0.4s`, `0.55s`).
  - `subtleChevronFloat`: `2.2s` vertical bob (`0` ↔ `3px`) on `.scroll-down-chevron`; disabled under `@media (prefers-reduced-motion: reduce)`.
  - `flowDash` (`.pipeline-dash`) and `pulseGlow`: defined in `<style>` (not currently referenced by any HTML element).
- **Scroll Reveal:** `.reveal-on-scroll` transitions `opacity` and `translateY(24px)` over `0.7s cubic-bezier(0.16, 1, 0.3, 1)` when `.is-visible` is added.
- **Hover/Focus Transitions:** Cards lift (`hover:-translate-y-1`), borders highlight emerald/indigo, slider track translates over `500ms cubic-bezier(0.16, 1, 0.3, 1)`, viewport height animates over `300ms`.

---

## 4. Interactive Controls

### 4.1 Navigation & Global Chrome

| Control | Selector / Trigger | Action / Handler |
| --- | --- | --- |
| Brand link | `<header> a[href="#"]` | Scrolls to top of page |
| Section anchor links | `nav a[href="#workflow\|#projects\|#education\|#notes\|#contact"]` | Smooth-scrolls to section |
| Theme toggle | `#theme-toggle` (`click`) | Toggles `dark` class on `<html>`, saves to `localStorage`, posts theme to all 6 iframes |
| Scroll-to-bottom button | `#scroll-to-bottom` (`click`) | Prevents default jump; smooth-scrolls to `document.documentElement.scrollHeight` |

### 4.2 Projects Slider & Embedded Project Panels

| Control | Selector / Trigger | Action / Handler |
| --- | --- | --- |
| Quick-jump project tabs | `#project-tab-0`, `#project-tab-1`, `#project-tab-2` (`onclick`) | `goToProjectSlide(0\|1\|2)` |
| Top bar prev/next buttons | `#project-prev-btn`, `#project-next-btn` (`onclick`) | `prevProjectSlide()` / `nextProjectSlide()` (wraps modulo 3) |
| Floating side prev/next buttons | `#project-side-prev`, `#project-side-next` (`onclick`) | `prevProjectSlideFromSide()` / `nextProjectSlideFromSide()` (advances slide + smooth-scrolls to active project `<h3>`) |
| Keyboard navigation | `window` `keydown` (`ArrowLeft`/`a`/`A`, `ArrowRight`/`d`/`D`) | Pulses corresponding floating side arrow and switches slide when panel is visible or focused and no overlay/input is active |
| Touch swipe | `#projects-slider-viewport` (`touchstart` / `touchend`) | Horizontal swipe `> 45px` triggers `nextProjectSlide()` / `prevProjectSlide()` |
| Project 1 view switcher (`calc`) | `#calc-btn-live`, `#calc-btn-tree`, `#calc-btn-inspector` | `switchProjectView('calc', 'live'\|'tree'\|'inspector')` |
| Project 1 inspector tabs | `#calc-insp-btn-output`, `#calc-insp-btn-formulas`, `#calc-insp-btn-arch` | `switchCalcInspectorTab('output'\|'formulas'\|'arch')` |
| Project 1 copy console output | `onclick="copyCalcConsoleOutput()"` | Copies `#calc-insp-view-output` text (Clipboard API with `execCommand` fallback) + toast |
| Project 1 expand modal | `onclick="openCalcModal()"` | Opens `#calc-live-modal` and lazy-loads `#calc-modal-iframe` |
| Project 2 view switcher (`chal`) | `#chal-btn-live`, `#chal-btn-output`, `#chal-btn-tree`, `#chal-btn-code` | `switchProjectView('chal', 'live'\|'output'\|'tree'\|'code')` |
| Project 2 expand modal | `onclick="openChalModal()"` | Opens `#chal-live-modal` and lazy-loads `#chal-modal-iframe` |
| Project 3 view switcher (`enf`) | `#enf-btn-live`, `#enf-btn-tree`, `#enf-btn-inspector`, `#enf-btn-code` | `switchProjectView('enf', 'live'\|'tree'\|'inspector'\|'code')` |
| Project 3 inspector tabs | `#enf-insp-btn-output`, `#enf-insp-btn-audit`, `#enf-insp-btn-arch` | `switchEnfInspectorTab('output'\|'audit'\|'arch')` |
| Project 3 copy console output | `onclick="copyEnfConsoleOutput()"` | Copies `#enf-insp-view-output` text + toast |
| Project 3 expand modal | `onclick="openEnfModal()"` | Opens `#enf-live-modal` and lazy-loads `#enf-modal-iframe` with `#theme=<theme>` |
| Case Study drawer triggers | `onclick="openDrawer('calc'\|'challenges'\|'enfren')"` | Renders project case study into `#drawer-content` and slides open `#drawer` |

### 4.3 Notes, Contact & Overlays

| Control | Selector / Trigger | Action / Handler |
| --- | --- | --- |
| Engineering Note cards | `<article onclick="openNoteModal(1\|2\|3)">` | Populates `#note-category`, `#note-title`, `#note-body` and opens `#note-modal` |
| Close Note modal | `#note-backdrop`, modal `Esc ✕` button (`onclick="closeNoteModal()"`) | Hides `#note-modal` and `#note-backdrop` |
| Close Case Study drawer | `#drawer-backdrop`, drawer `✕ Close` button (`onclick="closeDrawer()"`) | Slides `#drawer` offscreen and hides `#drawer-backdrop` |
| Close Live Project modals | `✕ Close` buttons (`closeCalcModal`, `closeChalModal`, `closeEnfModal`) or `Escape` key | Hides fullscreen modal and restores `document.body.style.overflow` |
| Copy email button | `#copy-btn` (`onclick="copyEmail()"`) | Copies `ciccarellialan@outlook.com` via `textarea` + `execCommand('copy')`, changes button label to `✓ Copied!` for 3s, shows toast |

### 4.4 Ambient Cursor & Particle Field (`#cursor-halo-canvas`)

- Window-level passive listeners (`pointermove`, `mousemove`, `touchstart`, `touchmove`, `touchend`, `scroll`, `resize`, `blur`, `document` `mouseleave`) drive the cursor halo, spring-damped particle repulsion/swirl, and proximity connecting lines without blocking pointer events.

---

## 5. External Links & Embedded Resources

### 5.1 External CDN & Font Resources

| Purpose | URL |
| --- | --- |
| Google Fonts preconnect | `https://fonts.googleapis.com` / `https://fonts.gstatic.com` |
| Inter & JetBrains Mono stylesheet | `https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&family=JetBrains+Mono:wght@400;500;600;700&display=swap` |
| Tailwind CSS Play CDN | `https://cdn.tailwindcss.com` |

### 5.2 Outbound Links (`<a>`) & Embedded `<iframe>` Sources

| Destination | URL | Used In | Target / Behavior |
| --- | --- | --- | --- |
| GitHub Profile | `https://github.com/ciccarellialan` | Hero CTA, EnfrenDados slide CTA, EnfrenDados Case Study drawer, Contact section | `_blank` `noopener` |
| LinkedIn Profile | `https://www.linkedin.com/in/alanciccarelli/` | Hero CTA, Contact section | `_blank` `noopener` |
| Descriptive Statistics Calculator (Live Web UI) | `https://ciccarellialan.github.io/Descriptive-Statistics-Calculator-Web/` | Slide 0 CTA, Slide 0 `Open ↗`, `#calc-live-iframe` (`loading="lazy"`), `#calc-live-modal` link & `#calc-modal-iframe`, `calc` Case Study drawer | `_blank` `noopener` / `<iframe>` |
| Descriptive Statistics Calculator (GitHub Repo) | `https://github.com/ciccarellialan/Descriptive-Statistics-Calculator` | Slide 0 CTA, `calc` Case Study drawer | `_blank` `noopener` |
| The Programming Challenges (Live Web UI) | `https://ciccarellialan.github.io/The-programming-Challenges-Web/` | Slide 1 CTA, Slide 1 `Open ↗`, `#chal-live-iframe` (`loading="lazy"`), `#chal-live-modal` link & `#chal-modal-iframe`, `challenges` Case Study drawer | `_blank` `noopener` / `<iframe>` |
| The Programming Challenges (GitHub Repo) | `https://github.com/ciccarellialan/The-programming-Challenges` | Slide 1 CTA, `challenges` Case Study drawer | `_blank` `noopener` |
| EnfrenDados (Live Web UI) | `https://ciccarellialan.github.io/Game-EnfrenDados-Web/` | Slide 2 CTA, Slide 2 `Open ↗`, `#enf-live-iframe` (`loading="lazy"`), `#enf-live-modal` link & `#enf-modal-iframe` (with `#theme=<theme>`), `enfren` Case Study drawer | `_blank` `noopener` / `<iframe>` |
| EF SET English Certificate | `https://cert.efset.org/en/eiAj85` | Education → Languages card (`Intermediate (EF SET Cert) ↗`) | `_blank` `noopener` |
| Email (`mailto:`) | `mailto:ciccarellialan@outlook.com` | Contact section (`Say hi! (Mailto) ↗`) | Default mail client |

*(Non-link contact metadata in `#contact`: copyable email `ciccarellialan@outlook.com`, plain-text phone `+54 11 7134-5808`.)*

---

## 6. State Rules & Cross-Window Messaging

### 6.1 Theme State

- **Source of Truth:** `dark` class on `document.documentElement` (`<html>`) + `localStorage.theme` (`'dark'` | `'light'`).
- **Initialization Rule:** Enables dark mode if `localStorage.getItem('theme') === 'dark'` OR (`'theme'` is absent from `localStorage` AND `window.matchMedia('(prefers-color-scheme: dark)').matches`). Otherwise removes `dark`.
- **Sync Rule:** On theme toggle, iframe `load`, and fullscreen modal open, broadcasts `{ type: 'portfolio-theme-sync', theme }` via `postMessage` (`targetOrigin: '*'`) to all 6 iframe IDs (`calc-live-iframe`, `calc-modal-iframe`, `chal-live-iframe`, `chal-modal-iframe`, `enf-live-iframe`, `enf-modal-iframe`).

### 6.2 Scroll, Reveal & Floating Arrow State

- **Scroll Progress (`#scroll-progress`):** `width = (scrollTop / (scrollHeight - clientHeight)) * 100%` (defaults to `0%` when non-scrollable).
- **Scroll-to-Bottom Button (`#scroll-to-bottom`):** Hidden (`opacity-0`, `pointer-events-none`, `translate-y-3`) when `scrollHeight - (scrollY + innerHeight) <= 120`.
- **Reveal on Scroll (`.reveal-on-scroll`):** `IntersectionObserver` (`threshold: 0.1`) adds `.is-visible` once an element enters the viewport (never removed).
- **Floating Project Side Arrows (`#project-side-prev`, `#project-side-next`):**
  - Shown when `#projects-slider-panel` crosses the vertical midpoint (`rect.top <= viewportMid - arrowHalfHeight` and `rect.bottom >= minBottomLimit`).
  - Vertical `top` is clamped within `[rect.top + arrowHalfHeight, rect.bottom - arrowHalfHeight]` around `viewportMid`.

### 6.3 Projects Slider & View Switcher State

- **State Variables:** `currentProjectSlide` (`0..2`, initialized to `0` via `goToProjectSlide(0)`), `totalProjectSlides = 3`.
- **Wrapping Rule:** `((index % 3) + 3) % 3` for infinite wrap-around navigation.
- **Viewport Height Sync:** `syncProjectViewportHeight()` sets `#projects-slider-viewport.style.height = activeSlide.offsetHeight + 'px'` on slide change, view tab switch, inspector tab switch, inbound iframe inspector sync, window `resize`, and `document.fonts.ready`; also calls `updateScrollUI()`.
- **Keyboard Guard Rules:** Global `ArrowLeft`/`ArrowRight`/`A`/`D` shortcuts ignore events when:
  - Modifier keys (`ctrlKey`, `metaKey`, `altKey`) are pressed.
  - Focus is inside `INPUT`, `TEXTAREA`, `SELECT`, or `contentEditable`.
  - Any overlay is open (`#calc-live-modal`, `#chal-live-modal`, `#enf-live-modal`, `#drawer`, `#note-modal`).
  - Neither the floating side arrows are visible NOR `#projects-slider-panel` contains `document.activeElement`.
- **Per-Project View Switcher (`switchProjectView(prefix, view)`):**
  - Toggles `#<prefix>-code-container` hidden when `view === 'live'`.
  - Shows only `#<prefix>-view-<view>` and applies active emerald styling to `#<prefix>-btn-<view>` across views `['live', 'output', 'tree', 'code', 'inspector']`.

### 6.4 Live Inspector State & `postMessage` Protocol

- **Descriptive Statistics Calculator Inspector (`calc`):**
  - **Initial Default State:** Pre-computes statistics in JS for the 15-value sorted dataset `[12, 15, 15, 18, 20, 22, 22, 22, 25, 30, 31, 35, 40, 42, 45]` and populates `#calc-insp-view-output` (frequency table, ASCII bar chart, central tendency, dispersion, CV interpretation) and `#calc-insp-view-formulas` (3 formula cards).
  - **Iframe Sync:** On iframe `load`, sends `{ type: 'calc-inspector-request' }`. Listens for `{ type: 'calc-inspector-sync', consoleOutput?, formulasHtml? }` to overwrite the output/formulas live and resync slider height.
- **EnfrenDados Inspector (`enf`):**
  - **Initial Default State:** Populates `#enf-insp-view-output` with the C++ ASCII menu banner (`1 = JUGAR`, `2 = REGLAS`, `3 = CREDITOS`, `4 = ESTADISTICAS`, `0 = SALIR`) and `#enf-insp-view-audit` with `"No completed turns in this match yet."`.
  - **Iframe Sync:** On iframe `load`, sends `{ type: 'enf-inspector-request' }`. Listens for `{ type: 'enf-inspector-sync', consoleOutput?, auditHtml? }` to update console output (auto-scrolling parent container to bottom) and turn-by-turn audit HTML, then resyncs slider height.

### 6.5 Modals, Drawer & Toast State

- **Live Fullscreen Modals (`#calc-live-modal`, `#chal-live-modal`, `#enf-live-modal`):**
  - Lazy-set iframe `src` on first open (`calc` and `chal` check exact URL match; `enf` checks `!modalIframe.getAttribute('src')` and appends `#theme=<theme>`).
  - Toggle `hidden` ↔ `flex` and lock/restore `document.body.style.overflow = 'hidden'` / `''`.
  - Closed by button click or global `Escape` keydown listener.
- **Case Study Drawer (`#drawer`):** Opens by removing `translate-x-full` (drawer) and `opacity-0 pointer-events-none` (backdrop); dynamically injects HTML from `caseStudies[key]`. Does not lock `body.style.overflow`.
- **Engineering Note Modal (`#note-modal`):** Opens by removing `scale-95 opacity-0 pointer-events-none` (modal) and `opacity-0 pointer-events-none` (backdrop); populates from `notesData[id]`. Does not lock `body.style.overflow`.
- **Toast (`#toast`) & Email Copy Feedback:**
  - `showToast(msg)` slides `#toast` into view (`translate-y-20 opacity-0` removed) and hides it after `3000ms`.
  - `copyEmail()` changes `#copy-btn-text` to `✓ Copied!` and resets it to `Copy` after `3000ms`.


### 6.6 Ambient Particle & Cursor Halo State

- **Particle Count:** `clamp(floor((width * height) / 14000), 55, 120)` resized dynamically on `window.resize` with DPR capped at `2`.
- **Panel Collision Compression:** Computes signed distance from cursor to visible panels matching `header, .bg-card.rounded-2xl, .bg-card.rounded-3xl, #drawer, #note-modal` (using rounded-rect SDF with radii `0`, `16`, or `24`). Compresses `pointer.panelScale` immediately when shrinking toward a panel edge so the halo never bleeds under cards, and eases back out (`dt * 14`) when moving away.
- **Reduced Motion:** When `prefers-reduced-motion: reduce` is active, slows drift/wave time scale to `0.2` and disables cursor repulsion/swirl forces.

---

## 7. Observed Implementation Quirks (As-Is)

Documented here for awareness without altering current code:

1. **Unclosed container `<div>` inside `<header>`:** `<div class="max-w-5xl ...">` (line 182) has no matching closing `</div>` before `</header>` (line 222); browsers auto-close it at `</header>`.
2. **Partial `Escape` key coverage:** The `Escape` key handler closes the three live project modals (`#calc-live-modal`, `#chal-live-modal`, `#enf-live-modal`), but does not close `#note-modal` (despite its `Esc ✕` button label), `#drawer`.
3. **Unused CSS definitions:** `@keyframes flowDash`, `.pipeline-dash`, and `@keyframes pulseGlow` are declared in `<style>` but not currently applied in markup.
4. **Case Study title mismatch on Project 1:** Slide 0 heading is `"Descriptive Statistics Calculator"`, whereas `caseStudies.calc.title` renders `"Calculadora de Estadística Descriptiva"` in the drawer.
