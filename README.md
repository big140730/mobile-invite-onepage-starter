# Mobile Invitation One-Page HTML Starter

**A free, single-file mobile invitation for weddings, parties and shop openings.**
No build tools. No framework. No monthly fee. Open `index.html`, change a few lines, publish it free.

[![Live demo](https://img.shields.io/badge/▶_Live_demo-GitHub_Pages-2ea44f?style=for-the-badge)](https://big140730.github.io/mobile-invite-onepage-starter/)
[![Full 4-in-1 kit](https://img.shields.io/badge/Full_4--in--1_kit-$19-b4673a?style=for-the-badge)](https://bigdreamer52.gumroad.com/l/local-shop-invite-html-kit)

![Maya & Daniel mobile invitation starter — desktop preview](screenshots/starter-desktop.jpg)

> **Live demo:** https://big140730.github.io/mobile-invite-onepage-starter/

---

## What's in this free starter

| File | What it is |
|---|---|
| `index.html` | The whole invitation in one file — layout, styles and a tiny bit of JS are inline |
| `assets/hero.webp` + `gallery1.webp` … `gallery5.webp` | Fictional sample photos (AI-generated) — swap in your own with the same file names |
| `screenshots/` | Desktop + mobile previews of the starter, section shots, plus previews of the paid kit |

**Included in the free starter**

- A calm garden-wedding design built **mobile-first at 390 px** and responsive up to 1440 px (Cormorant Garamond + Jost via Google Fonts, with system-font fallbacks)
- Sticky header with a mobile hamburger menu (no library, ~15 lines of vanilla JS)
- Full-bleed photo hero with names, date, venue and RSVP call-to-action
- **Live D-day countdown** — days / hours / minutes / seconds, ticking every second from a single `data-wedding-date` attribute, with a "Today is the day!" state once the date arrives
- **Our story** section with an arch-framed photo and three milestone facts
- **Photo gallery** — 5 AI-generated sample photos in a responsive grid (big feature image on phones and desktop)
- **Order of the day timeline** — six moments from "Guests arrive" to "Send-off" (semantic `<ol>` with `<time>`)
- **Getting there card** — address, **one-tap "Copy address" button**, "Open in Google Maps" link, parking / shuttle / dress notes, and a dashed **map placeholder** ready for your Google Maps embed
- **Gift details toggle** — click to reveal Zelle / bank-transfer details, each with its own **copy button** (Clipboard API + legacy fallback)
- **RSVP form** — name, email, "Joyfully accepts / Sadly declines" radio cards, party size, menu preference and an optional note, with **JavaScript validation**, inline error messages and a personalized confirmation card (declining hides the party fields)
- **Free vs. $19 4-in-1 kit comparison** in the footer area, with links to the café, beauty and fitness starters
- Responsive at **390 / 768 / 1440 px** — zero horizontal overflow, zero console errors
- Semantic HTML (`<fieldset>`/`<legend>`, real `<label for>`), visible focus rings and `prefers-reduced-motion` support

**Not included (that's in the paid kit)** — `config.json` editing, envelope cover, `.ics` add-to-calendar, photo lightbox, registry links, FAQs, share button, JSON-LD structured data, the café/studio/academy templates and the written guides.

---

## Quick start (3 steps, ~5 minutes)

1. **Get the files** — click **Code → Download ZIP**, or clone:
   ```bash
   git clone https://github.com/big140730/mobile-invite-onepage-starter.git our-invite
   ```
2. **Edit `index.html`** — open it in any text editor and search for `EDIT:`. Those are the only lines to change: names, date, story, timeline, gallery captions, address, gift details and RSVP options.
3. **Publish for free** — either drag the folder to [Netlify Drop](https://app.netlify.com/drop), or push it to GitHub and turn on **Settings → Pages → Deploy from branch → `main` / root**.

No coding needed. Double-click `index.html` to preview your changes locally before publishing — then send the link in KakaoTalk, WhatsApp, iMessage or a QR code on a printed card.

### Where to edit

| What | Where |
|---|---|
| Couple names & date (header) | `<header>` → `.brand` |
| Hero names, kicker, date, venue | `<!-- EDIT: names, kicker, date, place -->` → `.hero-inner` |
| **Countdown date** | `#countdown` → `data-wedding-date="2027-06-12T16:00:00-07:00"` (ISO 8601, include the timezone offset) |
| Story text & milestone facts | `<!-- EDIT: story text & three facts -->` → `.story-text` |
| Gallery photos & captions | `<!-- EDIT: captions; swap files in /assets -->` → `.gallery-grid` |
| Timeline | `<!-- EDIT: times, titles, descriptions -->` → `#timeline` (`<time>` + `<h3>` + `<p>`) |
| Address, parking, shuttle, dress | `<!-- EDIT: address, directions, map embed -->` → `.visit-info` (also update both `data-copy` values) |
| Google Maps link | the `href` on the "Open in Google Maps" button in `#visit` |
| Gift details & copy values | `<!-- EDIT: toggle text, account details -->` → `#giftPanel` (each `data-copy` attribute is what gets copied) |
| RSVP menu / party options | `#rsvpGuests` and `#rsvpMeal` `<option>` lists |
| Colours | CSS variables at the top of `<style>` (`--ivory`, `--forest`, `--rose`, `--blush`, `--gold`, …) |
| Photos | replace the files in `assets/` (keep the same file names) |

### The live countdown

The countdown reads one attribute and does everything else itself:

```html
<div class="countdown" id="countdown" data-wedding-date="2027-06-12T16:00:00-07:00">
```

- Use a full ISO 8601 date-time **with the timezone offset** (`-07:00` for Pacific Daylight Time, `+09:00` for Korea, `Z` for UTC) so every guest sees the same moment in their own timezone.
- The script writes days into `#cd-days` and zero-pads hours, minutes and seconds every second.
- When the date passes it shows `00 / 00 / 00 / 00`, adds the `.is-today` class and swaps the note to "Today is the day!". Clear the `data-wedding-date` and the tiles stay as `—`.

### Copy buttons (address & gift details)

Every element with a `data-copy` attribute is a copy button:

```html
<button class="copy-btn" type="button" data-copy="mayaanddaniel@example.com">Copy</button>
```

The script uses `navigator.clipboard.writeText()` on HTTPS/localhost and falls back to a hidden `<textarea>` + `execCommand('copy')` when the page is opened from a file or an older browser. On success the button text becomes **Copied ✓** for 2.4 seconds; the address button also announces "Copied to clipboard." in a live region.

### RSVP form

The form validates in the browser and shows a personalized confirmation card, but **the demo does not send replies anywhere**. Validation covers:

- name (at least 2 characters) and email format
- an attendance choice is required
- when "Joyfully accepts" is picked: party size and menu preference are required
- when "Sadly declines" is picked: the party/menu block hides and only a short goodbye card is shown

To start receiving replies, pick one of these:

- **Formspree** (free tier): create a form at [formspree.io](https://formspree.io) and copy its endpoint. Change the form tag to
  `<form class="rsvp-form" id="rsvpForm" action="https://formspree.io/f/YOUR_FORM_ID" method="POST">`
  and **delete the demo submit handler** at the bottom of `<script>` (the block starting with `// Demo RSVP form`).
- **Netlify Forms**: add `data-netlify="true"` and a hidden `form-name` input to the same `<form>`, delete the demo submit handler, and deploy on Netlify.
- **Google Forms / your own endpoint**: replace the "Send my RSVP" button with a link to your form, or POST the fields to your endpoint.

### Gift details toggle

"Show gift details" reveals the panel and updates `aria-expanded`; the two copy buttons copy the Zelle email and the bank account line. Replace the sample details — they are fictional.

### Reuse it for a birthday, shower or shop opening

The same page works for any one-day event:

- Swap "Maya & Daniel" for your event name and "A garden celebration" for "A first birthday", "A baby shower" or "Grand opening".
- Change the countdown date and the six timeline items (e.g. "Doors open", "Ribbon cutting", "Tasting", "Giveaway").
- Replace the gift block with a voucher or RSVP incentive, and the story section with "About the shop".
- For a shop opening, point the "Open in Google Maps" link and address copy at your own address — or link to the café/beauty/fitness starters below.

### Map

The visit card has a styled `.map-box` placeholder. To show a real map, open [Google Maps](https://maps.google.com), find your venue → **Share → Embed a map → Copy HTML**, and replace the whole `<div class="map-box" …>…</div>` block with the copied `<iframe …></iframe>` (add `style="width:100%;border:0;min-height:220px;border-radius:18px"` if needed). Until then, the "Copy address" and "Open in Google Maps" buttons already work.

---

## Want all four templates?

The free starter is one lightweight mobile invitation. The full kit is a **4-in-1 one-page HTML kit** for local businesses and celebrations — every template is a single HTML file driven by a simple `config.json`, so you edit plain text instead of HTML.

### 👉 **[Get the 4-in-1 kit on Gumroad — $19](https://bigdreamer52.gumroad.com/l/local-shop-invite-html-kit)**

| # | Template | Best for |
|---|---|---|
| 01 | **Café / Bakery** | cafés, bakeries, brunch spots, coffee bars |
| 02 | **Studio** | pilates, yoga, hair, nails, barber, small fitness studios |
| 03 | **Academy** | music, art, language, dance, tutoring, kids' classes |
| 04 | **Mobile Invitation** | wedding invitations + event invite preset (birthday, shower, anniversary) |

![Café template from the paid kit](screenshots/kit-preview-01-cafe.jpg)
![Studio template from the paid kit](screenshots/kit-preview-02-studio.jpg)
![Academy template from the paid kit](screenshots/kit-preview-03-academy.jpg)
![Mobile invitation template from the paid kit](screenshots/kit-preview-04-invitation.jpg)

**Free starter vs. Full 4-in-1 kit ($19)**

| | Free starter | Full 4-in-1 kit |
|---|:---:|:---:|
| Templates | 1 (mobile invitation) | 4 (café, studio, academy, mobile invitation + event preset) |
| Edit via `config.json` (no HTML) | — | ✅ |
| Envelope cover, `.ics` add-to-calendar, registry links, lightbox, share, FAQs | — | ✅ |
| Service tabs, live "Open now" status, reviews, photo lightbox, JSON-LD | — | ✅ |
| Sticky mobile call / directions bar | — | ✅ |
| Written guides + printable quick-start PDF | — | ✅ `GUIDE.md` (EN), `GUIDE_KO.md` (KO), PDF |
| License | Free starter license | Commercial license, unlimited client projects |
| Price | Free | **$19** one-time |

**In the $19 kit:** 4 templates · sample `config.json`s · AI-generated sample photos · `GUIDE.md` (English) · `GUIDE_KO.md` (한국어) · 2-page `Quick-Start-Guide.pdf` · license · instant ZIP download. Checked at 390 / 768 / 1440 px, no frameworks, no build step, free hosting on GitHub Pages or Netlify.

---

## More free starters

- **Café & bakery starter** — [github.com/big140730/local-shop-onepage-html-starter](https://github.com/big140730/local-shop-onepage-html-starter) · [live demo](https://big140730.github.io/local-shop-onepage-html-starter/)
- **Beauty shop starter** — nail, lash & beauty studio with a service price list, booking form and map placeholder: [github.com/big140730/beauty-shop-onepage-starter](https://github.com/big140730/beauty-shop-onepage-starter) · [live demo](https://big140730.github.io/beauty-shop-onepage-starter/)
- **Fitness studio starter** — pilates & strength studio with a weekly timetable, membership pricing and free trial form: [github.com/big140730/fitness-studio-onepage-starter](https://github.com/big140730/fitness-studio-onepage-starter) · [live demo](https://big140730.github.io/fitness-studio-onepage-starter/)
- **Mobile invitation starter (this repo)** — wedding / party / shop-opening invite with a live D-day countdown, timeline, gallery, address & gift copy buttons and RSVP form: [github.com/big140730/mobile-invite-onepage-starter](https://github.com/big140730/mobile-invite-onepage-starter) · [live demo](https://big140730.github.io/mobile-invite-onepage-starter/)

## Topics

`html-template` · `one-page-website` · `mobile-invitation` · `wedding-invitation` · `digital-invitation` · `event-invite` · `rsvp-form` · `countdown-timer` · `landing-page` · `small-business` · `responsive-template` · `static-site` · `github-pages` · `vanilla-js`

Browse more: [html-template](https://github.com/topics/html-template) · [one-page-website](https://github.com/topics/one-page-website) · [mobile-invitation](https://github.com/topics/mobile-invitation) · [wedding-invitation](https://github.com/topics/wedding-invitation) · [rsvp-form](https://github.com/topics/rsvp-form) · [landing-page](https://github.com/topics/landing-page)

---

## License

The free starter (`index.html` and the files in this repository) is free for personal and commercial use, including client projects — modify it freely. Please don't resell or redistribute it as a template or starter kit. See [LICENSE](LICENSE).

All names, places, addresses, emails, dates, account numbers and prices in the demo are fictional (Maya & Daniel, Lindenwood Garden, Sonoma). Sample photos were generated with AI for this project.

Fonts are loaded from Google Fonts under the SIL Open Font License 1.1 (Cormorant Garamond, Jost). An offline fallback stack is built in.

---

Made by [Hanjang Studio](https://bigdreamer52.gumroad.com/) · [Get the full 4-in-1 kit — $19](https://bigdreamer52.gumroad.com/l/local-shop-invite-html-kit) · [Café & bakery free starter](https://github.com/big140730/local-shop-onepage-html-starter) · [Beauty shop free starter](https://github.com/big140730/beauty-shop-onepage-starter) · [Fitness studio free starter](https://github.com/big140730/fitness-studio-onepage-starter)
