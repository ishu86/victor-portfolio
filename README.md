# British Bankshare Investment Holdings — demo landing page

Single-file sales demo for a Monday client pitch. Open `index.html` in a browser (double-click works; no build step).

## Edit live during the pitch

Company name, domain, email, LinkedIn, and logo toggle live in **one place** near the top of `index.html`:

```js
window.SITE_CONFIG = { ... }
```

## Assets

- Hero: `assets/london-hero.jpg` + `assets/london-skyline.jpg` (parallax plates)
- Portrait: drop `assets/victor.jpg` (4:5). Initials show until then.
- Logo: drop `assets/logo.svg`, set `useLogo: true` in `SITE_CONFIG`.

## Stack

- One HTML file
- Tailwind CSS via CDN
- One Google font (Cormorant Garamond) + system sans
- Cinematic hero: sticky frame + multi-layer scroll parallax
- Form is visual only (no backend)

## Out of scope for this demo

Monetization of bank instruments, named banks/logos, phone number, Next.js production build.