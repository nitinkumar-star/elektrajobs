# ElektraJobs website

Single-page static website for ElektraJobs, a specialist recruitment agency for India's power and energy industry.

## Before going live

Open `index.html` and fill the `window.ELEKTRA` config block near the top:

- `whatsapp` — WhatsApp number with country code, digits only (e.g. `919812345678`)
- `email` — public contact email
- `formEndpoint` — optional. A Formspree (or similar) endpoint. When empty, every form sends its details to the WhatsApp number instead.

Also replace the remaining placeholders in the page: `[X] days`, `[min]`, `[max]`, `[N]`, `[Founder photo]`, `[+91 XXXXX XXXXX]`.

## Hosting

Static HTML, no build step. Works on GitHub Pages, Vercel, Netlify or Cloudflare Pages.

GitHub Pages: Settings → Pages → Source: `main` branch, `/ (root)`. For a custom domain, add it there and point the domain's DNS to GitHub Pages.
