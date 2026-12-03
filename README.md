# NeuroPragya Website

Official marketing website for **NeuroPragya Private Limited** — a neuroscience and healthcare technology company building affordable, portable biosensing devices for early detection of neurodegenerative disorders.

> *Empowering Minds. Enriching Lives.*
> *Science. Innovation. Empathy. For a healthier brain. For a better future.*

> **Mastiksh Yantra** is under development and is not yet a certified diagnostic device.

## Live Links

| | URL |
|---|---|
| 🌐 Production | [neuropragya.tech](https://neuropragya.tech/) |
| 🚀 Render (staging) | [neuro-pragya.onrender.com](https://neuro-pragya.onrender.com/) |

---

## Tech Stack

- **React 18** + **Vite 5** — UI and build
- **Tailwind CSS 3** — styling
- **React Router v6** (HashRouter) — client-side routing
- **EmailJS** — contact form delivery

---

## Getting Started

```bash
npm install
npm run dev       # dev server → http://localhost:5173
npm run build     # production build → dist/
npm run preview   # preview the built output
```

---

## Project Structure

```
src/
├── data.js          # All site content (edit this to update copy)
├── pages/           # One file per route
├── Layout.jsx       # Header + Footer
├── Neural.jsx       # Animated canvas background
├── ui.jsx           # Reveal, Heading, Icon components
└── index.css        # Tailwind + global utility classes
public/
└── img/             # Static images (logo, device, team photos)
```

---

## Pages & Routes

| Route | Page |
|---|---|
| `/` | Home |
| `/about` | About |
| `/technology` | Mastiksh Yantra |
| `/research` | Research |
| `/team` | Team |
| `/contact` | Contact |

---

## Editing Content

All text, contact info, team members, and company details live in **`src/data.js`**. Edit that file — the entire site updates automatically.

**To add a team member:** add an entry to `TEAM` in `data.js` and place their photo in `public/img/`.

---

## Contact Form

Powered by [EmailJS](https://emailjs.com). Credentials are in `src/pages/Contact.jsx`:

```js
emailjs.send('service_p9kelvi', 'template_tu25rvv', { ...vars }, '_UFQlU_je6sm8kOe5')
```

Template variables: `name`, `email`, `topic`, `message`.
First submission requires one-time activation from the inbox.

---

## Deployment

The `dist/` output is fully static — deploy to GitHub Pages, Netlify, Vercel, S3, or any static host with no server configuration needed. HashRouter means no URL rewrite rules are required.

| Environment | URL |
|---|---|
| Production | https://neuropragya.tech/ |
| Render (staging) | https://neuro-pragya.onrender.com/ |

---

## Contact

**NeuroPragya Private Limited**
CIN: U72100GJ2026PTC177596 · Incorporated: 08 June 2026
Vadodara, Gujarat, India

- Email: neuropragya22@gmail.com
- Phone: +91 9974096180

For full technical documentation see [`DOCUMENTATION.md`](./DOCUMENTATION.md).

---

## Related: Biomarker AI/ML Model

NeuroPragya has also built a machine learning model for neurodegenerative disease diagnosis from blood biomarker data — the AI backbone behind Mastiksh Yantra's analysis layer.

| | URL |
|---|---|
| GitHub | [github.com/Ambivert01/Biomarker](https://github.com/Ambivert01/Biomarker) |
| Live demo | [biomarker-v715.onrender.com](https://biomarker-v715.onrender.com) |

The model takes biomarker inputs (NfL, GFAP, Aβ42/40, p-tau181/217) and outputs a diagnostic prediction. It is developed and maintained separately from this website repository.
