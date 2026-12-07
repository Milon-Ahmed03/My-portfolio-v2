# Milon Ahmed — Portfolio (v2)

React 19 + Vite 6 + Tailwind CSS v4 + Framer Motion + EmailJS + SweetAlert2.

This version rebuilds the portfolio from scratch with current package versions,
and matches your own coding style: functional components, Heroicons + react-icons
for icons, `useRef` + `emailjs.sendForm` + SweetAlert2 for the contact form.

## 1. Quick start

```bash
npm install
npm run dev
```

Open the printed local URL (usually `http://localhost:5173`).

## 2. What changed from v1

- **Tailwind v4** instead of v3 — no more `tailwind.config.js` / `postcss.config.js`.
  All design tokens (colors, fonts, animations) now live in `src/index.css` under `@theme`.
- **React 19**, **Vite 6**, **React Router 7** — current versions of everything.
- **Contact form** rewritten using your own pattern: `useRef` on the form,
  `emailjs.sendForm(...)`, and SweetAlert2 (`Swal.fire`) for success/error feedback —
  instead of the old frontend-only form.
- **Icons**: Heroicons (`@heroicons/react/24/outline`) for UI icons (menu, mail, arrows),
  and a small, stable set of `react-icons/fa` / `react-icons/si` for brand logos —
  chosen specifically to avoid the icon-import crash you hit before (some `simple-icons`
  names get renamed upstream; the icons used here have been stable for years).

## 3. About the EmailJS setup

Your real EmailJS credentials and contact details are in **`src/data/config.js`**:

```js
export const emailjsConfig = {
  serviceId: "service_0sxvfdn",
  templateId: "template_5jfbdib",
  publicKey: "JrzXvu5Y2vQbV4hiw",
};
```

These are used in exactly one place: `src/sections/Contact.jsx`, inside the `sendEmail()`
function, in the `emailjs.sendForm(...)` call.

**Field names matter here.** Your EmailJS template on emailjs.com expects specific
variable names — the form inputs use `name="user_name"`, `name="user_last"`,
`name="user_email"`, and `name="message"` to match it. If you ever add a field
(like "Subject") or rename one, you also need to add that variable to your template
on the EmailJS dashboard, or the new field's data just won't show up in the email.

If you'd rather not have real API keys sitting in a public GitHub repo, move the three
values in `emailjsConfig` into a `.env` file (`VITE_EMAILJS_SERVICE_ID`, etc.) and read
them via `import.meta.env` instead — EmailJS's public key is meant to be exposed
client-side either way, but this keeps them out of your commit history.

## 4. Placeholders still needed

| Item | File |
|---|---|
| GitHub URL | `src/data/config.js` → `github` |
| School name | `src/data/config.js` → `education.school` |
| Resume file + flag | `src/data/config.js` → `resumeUrl`, `resumeReady` |
| Domain (SEO/canonical) | `src/data/config.js` → `domain`, and `index.html` |
| AssetVerse live/GitHub URL | `src/data/projects.js` |
| Dubai Real Estate live/GitHub URL | `src/data/projects.js` |

Email and phone are already filled in — you confirmed those are fine to use.

## 5. Images

Same as before — every folder has a `.txt` note telling you the exact filename expected:

```
public/images/hero/hero.png
public/images/profile/profile.png                    (optional)
public/images/projects/assetverse/cover.png
public/images/projects/dubai-real-estate/cover.png
public/images/favicon.png
public/resume/milon-ahmed-resume.pdf
```

## 6. Build & deploy

```bash
npm run build      # outputs to dist/
npm run preview    # preview the production build locally
```

Deploy `dist/` to Netlify or Vercel exactly as before — framework preset "Vite",
build command `npm run build`, publish directory `dist`.

## 7. Project structure

```
src/
├── components/     Navbar, Footer, Button, cards, icon map, background FX
├── sections/       One file per homepage section (Contact.jsx has the EmailJS logic)
├── pages/          Home.jsx, ProjectDetails.jsx
├── data/           config.js (incl. emailjsConfig), projects.js, skills.js, services.js, journey.js
├── context/        ThemeContext.jsx (dark/light mode)
├── App.jsx
├── main.jsx
└── index.css       Tailwind v4 theme tokens + base styles
```
# My-portfolio-v2
