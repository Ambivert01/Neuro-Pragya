# NeuroPragya Website — Full Documentation

## Table of Contents
1. [Project Overview](#1-project-overview)
2. [Tech Stack](#2-tech-stack)
3. [Project Structure](#3-project-structure)
4. [Configuration Files](#4-configuration-files)
5. [Design System](#5-design-system)
6. [Data Layer](#6-data-layer)
7. [Entry Points](#7-entry-points)
8. [Shared Components](#8-shared-components)
9. [Pages](#9-pages)
10. [Routing](#10-routing)
11. [Contact Form](#11-contact-form)
12. [Assets](#12-assets)
13. [Build & Deployment](#13-build--deployment)
14. [Adding & Editing Content](#14-adding--editing-content)
15. [Biomarker AI/ML Model](#15-biomarker-aiml-model)
16. [Known Constraints & Notes](#16-known-constraints--notes)

---

## 1. Project Overview

NeuroPragya Private Limited (CIN: U72100GJ2026PTC177596, incorporated 08 June 2026) is a neuroscience and healthcare technology company based in Vadodara, Gujarat, India.

**Tagline:** *Empowering Minds. Enriching Lives.*
**Brand footer line:** *Science. Innovation. Empathy. For a healthier brain. For a better future.*

**About Us (official copy):** We combine neuroscience, advanced technology and empathy to develop research-driven diagnostic and screening solutions that support brain health and improve quality of life.

**Our Vision (official copy):** To become a leading force in neurotechnology by delivering reliable, non-invasive and cost-effective diagnostic solutions that empower individuals and healthcare providers across India and beyond.

Their flagship product is **Mastiksh Yantra™** — a semi-automated electrochemical biosensing platform for early detection of neurodegenerative disorders (Alzheimer's, Parkinson's) via blood-based biomarkers.

This repository is the **public marketing website** for NeuroPragya. It is a fully client-side React SPA with no backend, deployed as static files.

### Live URLs

| Environment | URL |
|---|---|
| Production | https://neuropragya.tech/ |
| Render (staging) | https://neuro-pragya.onrender.com/ |

---

## 2. Tech Stack

| Layer | Technology | Version |
|---|---|---|
| UI framework | React | 18.3.1 |
| Build tool | Vite | 5.4.2 |
| Styling | Tailwind CSS | 3.4.10 |
| Routing | React Router DOM | 6.26.0 |
| Email | EmailJS Browser | 4.4.1 |
| PostCSS | autoprefixer | 10.4.20 |
| React plugin | @vitejs/plugin-react | 4.3.1 |

**Why HashRouter?** The site uses `HashRouter` (URLs like `/#/about`) so it works on any static file host (GitHub Pages, Netlify, S3) without needing server-side URL rewriting.

**Why Vite `base: './'`?** Ensures all asset paths are relative, so the built `dist/` folder works when served from any subdirectory or opened directly as a file.

---

## 3. Project Structure

```
Neuro Pragya/
├── public/
│   └── img/                  # Static images served as-is
│       ├── logo.png           # Brand logo (used in header, footer, favicon)
│       ├── device.jpg         # Mastiksh Yantra device photo
│       ├── mukul.jpg          # Team member photo
│       ├── khemraj.jpg        # Team member photo
│       ├── dhwani.jpg         # Team member photo
│       └── bhavya.jpg         # Team member photo
├── src/
│   ├── pages/
│   │   ├── PageHero.jsx       # Reusable hero banner for inner pages
│   │   ├── Home.jsx           # / route
│   │   ├── About.jsx          # /about route
│   │   ├── Technology.jsx     # /technology route
│   │   ├── Research.jsx       # /research route
│   │   ├── Team.jsx           # /team route
│   │   └── Contact.jsx        # /contact route
│   ├── App.jsx                # Route definitions
│   ├── Layout.jsx             # Header + Footer
│   ├── Neural.jsx             # Animated canvas background
│   ├── ui.jsx                 # Reveal, Heading, Icon components
│   ├── data.js                # All site content / copy
│   ├── index.css              # Tailwind directives + global styles
│   └── main.jsx               # React root + HashRouter
├── index.html                 # HTML shell + font imports
├── vite.config.js
├── tailwind.config.js
├── postcss.config.js
└── package.json
```

---

## 4. Configuration Files

### `vite.config.js`
```js
import {defineConfig} from 'vite';
import react from '@vitejs/plugin-react';
export default defineConfig({ plugins: [react()], base: './' });
```
- `base: './'` — all built asset URLs are relative (critical for static hosting).

### `tailwind.config.js`
- `content` scans `./index.html` and `./src/**/*.{js,jsx}` for class names.
- Extends theme with custom colors, fonts, keyframes, and animations (see Section 5).

### `postcss.config.js`
- Runs `tailwindcss` and `autoprefixer` plugins.

### `index.html`
- Sets `lang="en"`, page `<title>`, and `<meta name="description">`.
- Loads Google Fonts: **Bricolage Grotesque** (display/headings) and **Instrument Sans** (body).
- Favicon is `./img/logo.png`.
- Single `<div id="root">` mount point.

---

## 5. Design System

### Colors (`tailwind.config.js` → `theme.extend.colors`)

| Token | Hex | Usage |
|---|---|---|
| `navy` | `#0B2A6F` | Primary brand, headings, buttons |
| `navy-900` | `#06163D` | Footer background |
| `navy-800` | `#0A2259` | Dark sections |
| `teal` | `#12A0B8` | Accent, links, highlights |
| `teal-400` | `#3CC3D8` | Lighter accent, icon highlights |
| `teal-50` | `#E8F6F9` | Subtle teal backgrounds |
| `ice` | `#F3F8FC` | Light section backgrounds |
| `ink` | `#0A1630` | Body text |

### Typography

| Token | Font | Usage |
|---|---|---|
| `font-display` | Bricolage Grotesque | All headings (h1–h4) |
| `font-body` | Instrument Sans | Body text (default) |

Applied globally in `index.css`:
```css
body { @apply font-body text-ink bg-white antialiased }
h1,h2,h3,h4 { @apply font-display tracking-tight }
```

### Utility Classes (`index.css`)

| Class | Definition |
|---|---|
| `.wrap` | `mx-auto w-full max-w-6xl px-5 md:px-8` — page-width container |
| `.sec` | `py-20 md:py-28` — standard section vertical padding |
| `.btn` | Base button: `inline-flex items-center justify-center rounded-full px-6 py-3 text-sm font-semibold transition duration-300` |
| `.btn-p` | Primary button: navy bg, white text, teal on hover, slight lift |
| `.btn-o` | Outline button: navy border/text, teal on hover |
| `.rv` | Reveal animation start state: `opacity:0; translateY(24px)` |
| `.rv.in` | Reveal animation end state: `opacity:1; translateY(0)` |

### Animations (Tailwind keyframes)

| Name | Class | Effect |
|---|---|---|
| `floaty` | `animate-floaty` | Gentle 6s vertical float (logo badge on hero) |
| `pulseRing` | `animate-ring` | Expanding ring pulse (live indicator dot) |
| `draw` | `.curve` | SVG stroke draw-on animation |

### Accessibility
- `prefers-reduced-motion` media query disables all animations and transitions.
- Skip-to-content link: `<a href="#main">` visible on focus (`.sr-only focus:not-sr-only`).
- Focus ring: `2px solid #12A0B8` with `3px` offset on `:focus-visible`.

---

## 6. Data Layer

**File:** `src/data.js` — single source of truth for all site content.

### `CONTACT`
```js
{
  email: 'neuropragya22@gmail.com',       // FormSubmit/EmailJS recipient
  displayEmail: 'cto@neuropragya.tech',   // Shown publicly on contact page
  phone: '+91 9974096180',
  tel: '+919974096180',                   // tel: href format
  address: 'Aaradhya Bungalows, opposite Apollo Manufacturing Factory,
             Limda, Waghodia Road, Vadodara-391760, Gujarat, India'
}
```

### `COMPANY`
```js
{
  name: 'NeuroPragya Private Limited',
  cin: 'U72100GJ2026PTC177596',
  inc: '08 June 2026'
}
```

### `FOCUS` — array of 4 research focus areas
Each item: `{ t: string, d: string, i: iconName }`
- Dementia & Alzheimer's research (`brain`)
- Parkinson's disease screening (`neuron`)
- Biomarker detection (`flask`)
- Point-of-care diagnostics (`device`)

### `VALUES` — array of 4 company values
Each item: `[title, description]`
- Science driven, Innovation, Empathy, Integrity

### `TEAM` — array of 4 team members
Each item: `{ n, r, b, s, img }`
- `n` — full name
- `r` — role/title
- `b` — background/affiliation
- `s` — specialisation/focus
- `img` — filename (without extension) in `public/img/`

### `STEPS` — array of 5 workflow steps
Each item: `[title, description]`
Collect → Sense → Measure → Analyse → Report

---

## 7. Entry Points

### `src/main.jsx`
```jsx
createRoot(document.getElementById('root')).render(
  <HashRouter><App/></HashRouter>
);
```
Wraps the entire app in `HashRouter`. No `StrictMode` currently.

### `src/App.jsx`
Renders the persistent `<Header>` and `<Footer>` from `Layout.jsx`, with a `<main id="main">` containing all `<Routes>`. The `id="main"` is the skip-link target.

Route table:

| Path | Component |
|---|---|
| `/` | `Home` |
| `/about` | `About` |
| `/technology` | `Technology` |
| `/research` | `Research` |
| `/team` | `Team` |
| `/contact` | `Contact` |
| `*` (catch-all) | `Home` |

---

## 8. Shared Components

### `src/Layout.jsx` — Header

**Behaviour:**
- Fixed to top (`fixed inset-x-0 top-0 z-50`).
- Transparent when at top of page and menu is closed; gains `bg-white/90 backdrop-blur shadow` on scroll (`scrollY > 16`) or when mobile menu is open.
- Closes mobile menu and scrolls to top on every route change (`useLocation` effect).

**Desktop nav (≥ lg):**
- `NavLink` for each of the 6 routes. Active route gets `bg-navy text-white` pill; others get hover teal tint.
- "Get in touch" CTA button (`.btn-p`) linking to `/contact`.

**Mobile nav (< lg):**
- Hamburger/close SVG toggle button.
- Dropdown panel below header with full-width nav links.

**NAV array:**
```js
['/', 'Home'], ['/about', 'About'], ['/technology', 'Mastiksh Yantra'],
['/research', 'Research'], ['/team', 'Team'], ['/contact', 'Contact']
```
Note: `/technology` displays as "Mastiksh Yantra" in the nav.

### `src/Layout.jsx` — Footer

Three-column grid (`md:grid-cols-[1.4fr_1fr_1.2fr]`):
1. Brand column — logo, company name, tagline.
2. Explore column — all 6 nav links.
3. Contact column — address, email, phone with Icon components.

Bottom bar: copyright, CIN, and device disclaimer.

---

### `src/Neural.jsx` — Animated Canvas

Interactive neural network particle animation used as a background on the Home hero, PageHero, and the CTA section.

**How it works:**
- Creates `n` points (max 70, scaled to `clientWidth * clientHeight / 14000`).
- Each point drifts with a random velocity vector (`vx`, `vy` ≈ ±0.35 px/frame), bouncing off edges.
- Points within 130px of each other are connected with a teal line; opacity fades with distance.
- Points within 120px of the mouse cursor turn bright teal (`#3CC3D8`) and grow slightly (r=3.2 vs r=2).
- Uses `devicePixelRatio` for sharp rendering on HiDPI screens.
- Motion is disabled entirely when `prefers-reduced-motion: reduce` matches.
- Cleans up `requestAnimationFrame`, `resize`, and `mousemove` listeners on unmount.

**Props:**
- `className` (string, default `''`) — appended to the `<canvas>` element. Typically `opacity-40` or `opacity-60`.

**Usage:**
```jsx
<Neural className="opacity-40" />
// canvas is position:absolute inset-0 h-full w-full, aria-hidden
// parent must be position:relative overflow-hidden
```

---

### `src/ui.jsx` — UI Primitives

#### `Reveal`
Scroll-triggered fade-up animation using `IntersectionObserver`.

```jsx
<Reveal delay={120} className="...">
  {children}
</Reveal>
```

- Wraps children in a `<div>` with class `rv` (opacity 0, translateY 24px).
- When the element enters the viewport (threshold 0.15), adds class `in` (opacity 1, translateY 0).
- `delay` (ms) is applied as `transitionDelay` inline style.
- Observer disconnects after first trigger (fires once).
- Transition: `opacity 0.8s` + `transform 0.8s` with `cubic-bezier(.2,.7,.2,1)`.

#### `Heading`
Standard section heading block.

```jsx
<Heading title="What we work on" sub="Optional subtitle text." center />
```

- Renders an `<h2>` inside a `Reveal`.
- `center` prop adds `mx-auto text-center`.
- `sub` renders a `<p>` below the heading.
- Container: `mb-12 max-w-2xl`.

#### `Icon`
Inline SVG icon component. All icons are custom-drawn paths on a `24×24` viewBox.

```jsx
<Icon n="brain" c="h-7 w-7 text-teal" />
```

- `n` — icon name (string).
- `c` — className for the `<svg>` element (default `"h-7 w-7"`).
- All icons use `fill:none`, `stroke:currentColor`, `strokeWidth:1.6`.

Available icons:

| Name | Used for |
|---|---|
| `brain` | Dementia/Alzheimer's focus, About "Who we are" |
| `neuron` | Parkinson's focus |
| `flask` | Biomarker detection focus |
| `device` | Point-of-care diagnostics focus |
| `drop` | Blood-based detection feature |
| `target` | High accuracy feature |
| `touch` | User-friendly design feature |
| `shield` | Affordable/accessible feature, values list |
| `clock` | Early detection (About) |
| `heart` | Better outcomes (About) |
| `globe` | Wider impact / Our vision (About) |
| `mail` | Email contact info |
| `phone` | Phone contact info |
| `pin` | Address contact info |
| `people` | Team/wider impact |

---

## 9. Pages

### `PageHero` (`src/pages/PageHero.jsx`)
Reusable hero banner used by all inner pages (About, Technology, Research, Team, Contact).

```jsx
<PageHero title="Page title" sub="Optional subtitle." />
```

- Full-width section with `bg-gradient-to-b from-ice to-white`.
- `pt-36 pb-16 md:pt-44 md:pb-20` — top padding accounts for the fixed 72px header.
- `Neural` canvas at `opacity-60`.
- Title: `text-4xl md:text-6xl font-extrabold text-navy`.

---

### `Home` (`src/pages/Home.jsx`)

The most complex page. Contains 8 sections plus the shared `CTA` section.

#### Section 1 — Hero
- Full viewport height (`min-h-[100svh]`), `bg-gradient-to-b from-ice via-white to-white`.
- Two-column grid on large screens: copy left, `LiveChart` right.
- Badge pill: "Neuroscience and healthcare technology".
- H1: "Catch brain disease years sooner, with one drop of blood."
- Two CTAs: "Explore Mastiksh Yantra" (`.btn-p` → `/technology`) and "Our story" (`.btn-o` → `/about`).
- Floating logo badge (bottom-right of chart, `animate-floaty`).

#### `LiveChart` (internal component)
Animated mock biosensor readout displayed in the hero.

- `<canvas>` (400×140) draws a scrolling electrochemical waveform: sum of three sine waves at different frequencies, scrolling left at 1.4px/frame.
- Horizontal grid lines at 25%, 50%, 75% height.
- Stroke is a left-to-right linear gradient: navy → teal.
- Four biomarker value cards (NfL, GFAP, Aβ42/40, p-tau181) update with random values every 2 seconds via `setInterval`.
- Disclaimer: "Illustrative graphic, not measured data."

#### Section 2 — Feature strip
Dark navy bar, 4 icon+text pairs in a 2×2 / 4-column grid:
Blood-based detection, High accuracy, User-friendly design, Affordable.

#### Section 3 — Problem statement
Two-column text: "Diagnosis often comes too late…" with explanation of the access gap.

#### Section 4 — Focus areas
`bg-ice`, uses `FOCUS` data. 4 cards in a responsive grid. Cards lift and ring on hover.

#### Section 5 — Device showcase
Device photo (`device.jpg`) left, copy + feature list right. Links to `/technology`.

#### Section 6 — Steps
Dark `bg-navy-900`, uses `STEPS` data. 5-column ordered list with numbered cards.

#### Section 7 — Values
Uses `VALUES` data. 4-column grid with teal top-border cards.

#### `CTA` (exported named component)
Navy section with Neural background. Heading + subtext + two buttons (Contact us, See Mastiksh Yantra). **Exported and reused** at the bottom of About, Technology, Research, and Team pages.

---

### `About` (`src/pages/About.jsx`)

4 sections:

1. **PageHero** — company mission statement.
2. **Who we are / Our vision** — two `bg-ice` cards side by side.
3. **Why it matters** — 3 cards: Early detection, Better outcomes, Wider impact.
4. **Our values + Company details** — two-column: values list (from `VALUES`) + navy card with company registration details (name, incorporated date, CIN, directors, location).

---

### `Technology` (`src/pages/Technology.jsx`)

3 sections:

1. **PageHero** — "Mastiksh Yantra" title.
2. **Device overview** — device photo + 4 feature tiles (icon + label).
3. **How it works** — `STEPS` displayed as a horizontal stepper with a teal gradient connector line on desktop.
4. **Target biomarkers** — 4 navy cards, one per biomarker (NfL, GFAP, Aβ42/40, p-tau181/217), each with abbreviation in large teal display font, full name, and description.
   - Disclaimer: "Mastiksh Yantra is under development. Performance claims will be published only after validation."

---

### `Research` (`src/pages/Research.jsx`)

2 sections:

1. **PageHero** — "Research focus".
2. **Focus areas** — `FOCUS` items as alternating-background full-width rows (white ring / ice bg), each with large icon + heading + description.
3. **Our approach** — 3 cards: Bench, Build, Bring to care.

---

### `Team` (`src/pages/Team.jsx`)

1 section:

1. **PageHero** — "A diverse team with one mission".
2. **Team cards** — 2-column grid of `<article>` cards. Each card: circular photo, role (teal), name, background/affiliation, focus area. Cards get teal ring on hover.
3. **Stats bar** — 4 stats: 4 Team members, 2 Co-founders, 3 Directors, 100% Committed.

---

### `Contact` (`src/pages/Contact.jsx`)

Two-column layout:

**Left — Info panel:**
- 4 info cards (icon + label + value): CTO Email, General Email, Phone, Address.
- Embedded Google Maps iframe for the Vadodara address.

**Right — Contact form:**
Fields: Name, Email (grid row), Topic (select), Message (textarea), "Also send via WhatsApp" checkbox.

Topics: General enquiry, Research collaboration, Clinical partnership, Investment, Careers.

Form states: `idle` → `sending` → `ok` / `err`.

On success: shows green confirmation message. On error: shows red message with mailto fallback link.

WhatsApp option: if checked, opens `wa.me/919974096180` with a pre-filled message in a new tab after successful email send.

---

## 10. Routing

React Router v6 `HashRouter`. All URLs are hash-based (`/#/`, `/#/about`, etc.).

**Navigation flow:**
- `Header` uses `NavLink` with `end` prop on `/` to prevent it matching all routes.
- Every route change triggers `scrollTo(0,0)` and closes the mobile menu (via `useLocation` effect in `Header`).
- Catch-all `path="*"` renders `Home` (no 404 page).

**Linking between pages:**
Always use `<Link to="/path">` or `<NavLink to="/path">` from `react-router-dom`. Never use `<a href>` for internal navigation.

---

## 11. Contact Form

**Service:** EmailJS (`@emailjs/browser`)

**Credentials (in `Contact.jsx`):**

| Key | Value |
|---|---|
| Service ID | `service_p9kelvi` |
| Template ID | `template_tu25rvv` |
| Public Key | `_UFQlU_je6sm8kOe5` |

**Template variables sent:**
- `name` — sender's name
- `email` — sender's email
- `topic` — selected topic
- `message` — message body

**First-time setup:** Log in to [emailjs.com](https://emailjs.com), connect a Gmail/SMTP service, create an email template using the variable names above, and replace the three credential values in `Contact.jsx`.

**WhatsApp integration:**
If the user checks "Also send via WhatsApp", after a successful EmailJS send the browser opens:
```
https://wa.me/919974096180?text=<url-encoded message>
```
The pre-filled message includes Name, Email, Topic, and Message in bold WhatsApp markdown.

**Changing the recipient email:** Update `CONTACT.email` in `src/data.js` and reconfigure the EmailJS service/template to deliver to the new address.

---

## 12. Assets

All static assets live in `public/img/` and are referenced with `./img/filename` paths (relative, works with Vite's `base: './'`).

| File | Used in |
|---|---|
| `logo.png` | Header brand, Footer brand, `index.html` favicon, Home hero floating badge |
| `device.jpg` | Home device section, Technology page |
| `mukul.jpg` | Team page — Mukul Jain |
| `khemraj.jpg` | Team page — Dr. Khemraj Deshmukh |
| `dhwani.jpg` | Team page — Dhwani Dedhia |
| `bhavya.jpg` | Team page — Bhavyarajsinh Zala |

**Adding a new team member photo:**
1. Place `name.jpg` in `public/img/`.
2. Add `img: 'name'` to the member object in `TEAM` in `src/data.js`.

**Recommended image sizes:**
- Team photos: square, minimum 200×200px (displayed at 112×112px / `h-28 w-28`).
- Device photo: landscape, minimum 800px wide.
- Logo: square PNG with transparency.

---

## 13. Build & Deployment

### Development
```bash
npm install
npm run dev
# Vite dev server at http://localhost:5173
```

### Production build
```bash
npm run build
# Output: dist/
```
The `dist/` folder is fully self-contained. All assets are hashed for cache-busting.

### Preview built output
```bash
npm run preview
```

### Deployment targets

**GitHub Pages:**
- Set `base` in `vite.config.js` to your repo path if not at root, e.g. `base: '/repo-name/'`.
- Push `dist/` contents to the `gh-pages` branch, or use the GitHub Actions Vite deploy workflow.
- HashRouter means no `404.html` redirect trick is needed.

**Netlify / Vercel:**
- Point build command to `npm run build`, publish directory to `dist`.
- No redirect rules needed (HashRouter handles all routing client-side).

**Any static host (S3, cPanel, etc.):**
- Upload `dist/` contents. No server configuration required.

### Live deployments

| Environment | URL | Notes |
|---|---|---|
| Production | https://neuropragya.tech/ | Primary public domain |
| Render (staging) | https://neuro-pragya.onrender.com/ | Hosted on Render free tier; may cold-start after inactivity |

---

## 14. Adding & Editing Content

### Edit any text, contact info, or company details
→ Edit `src/data.js` only. All pages pull from this file.

### Add a new research focus area
```js
// src/data.js — FOCUS array
{ t: 'New focus title', d: 'Description text.', i: 'iconName' }
```
Pick `i` from the available Icon names listed in Section 8.

### Add a new team member
```js
// src/data.js — TEAM array
{ n: 'Full Name', r: 'Role', b: 'Background', s: 'Specialisation', img: 'filename' }
```
Place `filename.jpg` in `public/img/`.

### Add a new workflow step
```js
// src/data.js — STEPS array
['Step title', 'Step description.']
```
Note: The Technology page stepper uses `md:grid-cols-5` — adding a 6th step will break the layout. Update the grid class in `Technology.jsx` if needed.

### Add a new page
1. Create `src/pages/NewPage.jsx`.
2. Import and add a `<Route path="/new-page" element={<NewPage/>}/>` in `App.jsx`.
3. Add `['/new-page', 'Label']` to the `NAV` array in `Layout.jsx`.

### Add a new icon
In `src/ui.jsx`, add a new key to the `m` object inside `Icon`:
```jsx
myicon: <path d="..." />
```
Then use `<Icon n="myicon" c="h-6 w-6" />` anywhere.

### Change brand colors
Edit the `colors` object in `tailwind.config.js`. The entire site will update since all color usage goes through Tailwind tokens.

### Change fonts
1. Update the Google Fonts `<link>` in `index.html`.
2. Update `fontFamily.display` and/or `fontFamily.body` in `tailwind.config.js`.

### Update EmailJS credentials
In `src/pages/Contact.jsx`, update the three string arguments to `emailjs.send()`:
```js
emailjs.send('SERVICE_ID', 'TEMPLATE_ID', { ...vars }, 'PUBLIC_KEY')
```

### Update WhatsApp number
In `src/pages/Contact.jsx`, update the number in the `wa.me` URL. Also update `CONTACT.phone` and `CONTACT.tel` in `src/data.js`.

---

## 15. Biomarker AI/ML Model

NeuroPragya has developed a separate machine learning model for neurodegenerative disease diagnosis from blood biomarker data. This is the AI analysis layer that Mastiksh Yantra's "Analyse" step (see `STEPS` in `data.js`) is built around.

| | URL |
|---|---|
| GitHub repository | https://github.com/Ambivert01/Biomarker |
| Live demo | https://biomarker-v715.onrender.com |

**What it does:**
- Takes blood biomarker inputs: NfL, GFAP, Aβ42/40, p-tau181/217.
- Runs an ML classification model to predict likelihood of neurodegenerative disease.
- Outputs a diagnostic result that maps to what Mastiksh Yantra™ displays on its touchscreen.

**Brochure context:** The official NeuroPragya brochure specifically highlights NfL and GFAP as the primary blood-based biomarkers for early neurodiagnosis. Aβ42/40 and p-tau181/217 are additionally covered on the website's Technology page. The brochure does not publish dataset details, ML model architecture, diagnostic thresholds, or validation results — those are internal.

**Relationship to this website:**
- This website (`neuropragya.tech`) is the marketing/informational frontend only.
- The biomarker model is a standalone Python/ML project in its own repository.
- The two are separate deployments; the website does not call the model API directly.
- If integration is planned (e.g. a clinician portal), the model's Render endpoint (`https://biomarker-v715.onrender.com`) would be the API base URL.

**Note on Render free tier:** Both `neuro-pragya.onrender.com` and `biomarker-v715.onrender.com` are on Render's free tier. Services spin down after 15 minutes of inactivity and take ~30 seconds to cold-start on the next request.

---

## 16. Known Constraints & Notes

- **No SSR / SEO limitation:** As a pure client-side SPA with HashRouter, search engine crawlers may not index inner pages. If SEO matters, consider migrating to a framework with SSR (Next.js, Remix) or adding a prerender step.
- **EmailJS public key exposure:** The EmailJS public key is visible in client-side code. This is normal for EmailJS — rate limiting and domain restrictions should be configured in the EmailJS dashboard to prevent abuse.
- **LiveChart is illustrative:** The animated chart on the Home hero uses randomly generated sine wave data. It is explicitly labelled "Illustrative graphic, not measured data."
- **Mastiksh Yantra disclaimer:** The footer and Technology page both note the device is under development and not yet a certified diagnostic device.
- **Google Maps iframe:** The Contact page embeds a Google Maps iframe with a text query (`q=Limda+Waghodia+Road+Vadodara`). For a precise pin, replace with a specific `place_id` or coordinates embed URL.
- **No state management library:** All state is local React `useState`. No Redux, Zustand, or Context is used.
- **No test suite:** There are currently no unit or integration tests in the project.
