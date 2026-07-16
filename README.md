# Crimio Portfolio

A one-page portfolio site for a digital marketer / content editor, built with
**Next.js (pages router)**, **Tailwind CSS**, and **EmailJS** for the contact
form. The look follows the reference deck: cream background, condensed
display headline, a recurring "x x x x x" mark, script-font accent labels,
and torn brush-stroke corner marks as the signature detail.

## 1. Install

```bash
npm install
```

## 2. Set up EmailJS (for the contact form)

1. Create a free account at [emailjs.com](https://www.emailjs.com).
2. Add an **Email Service** (e.g. Gmail) — note the **Service ID**.
3. Create an **Email Template** with these variables so it matches the form
   fields in `components/Contact.js`: `{{user_name}}`, `{{user_email}}`,
   `{{message}}` — note the **Template ID**.
4. Grab your **Public Key** from Account → API Keys.
5. Copy `.env.local.example` to `.env.local` and fill in the three values:

```bash
cp .env.local.example .env.local
```

```
NEXT_PUBLIC_EMAILJS_SERVICE_ID=service_xxxxxxx
NEXT_PUBLIC_EMAILJS_TEMPLATE_ID=template_xxxxxxx
NEXT_PUBLIC_EMAILJS_PUBLIC_KEY=xxxxxxxxxxxxxxxx
```

## 3. Run it

```bash
npm run dev
```

Visit http://localhost:3000.

## 4. Swap in real content

- `components/Hero.js` — name, years, tagline.
- `components/About.js` — bio, photo (`img src`), phone, Instagram handle.
- `components/SkillsServices.js`, `StoriesPhoto.js`, `VideoEdit.js` — replace
  the Unsplash placeholder images with your own work (drop files in
  `public/images` and point `src` at `/images/your-file.jpg`).
- `components/Contact.js` — phone / handle in the footer row.

## Project structure

```
pages/
  _app.js        global styles
  _document.js   font loading
  index.js       assembles all sections
components/
  Nav.js
  Hero.js
  About.js
  SkillsServices.js
  StoriesPhoto.js
  VideoEdit.js
  Contact.js      EmailJS form
  XGrid.js        recurring "x" motif
  BrushCorner.js  brush-stroke corner accent
  SlideCard.js    shared card shell for the work sections
styles/
  globals.css
```

## Design tokens

| Role | Value |
|---|---|
| Background | `#F3EDE1` (cream) / `#FAF6EC` (card) |
| Ink | `#17140F` |
| Muted text | `#4A463F` |
| Accent (script labels) | `#C0596B` (rose) |
| Accent (video mark) | `#E8B84B` (gold) |
| Hairline | `#D8D1C0` |
| Display font | Anton |
| Script accent font | Caveat |
| Body font | DM Sans |
