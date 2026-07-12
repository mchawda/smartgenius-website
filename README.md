# smartgenius website

Marketing site for **smartgenius**, an adaptive AI teaching companion for students aged 11-16. It explains STEM subjects (maths, physics, chemistry, biology, computer science) in whatever style helps a student understand, and adapts in real time when the first explanation doesn't land.

## What's in this repo

A single self-contained page: `index.html`. No build step, no dependencies to install, no framework. HTML, CSS, and vanilla JS all live in that one file, with Google Fonts loaded from a CDN.

## Running it locally

Just open the file in a browser:

```bash
open index.html
```

Or serve it so relative paths and fonts behave exactly as they will in production:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploying

Because it's a static file with no build step, it deploys anywhere that serves static sites: Netlify, Vercel, GitHub Pages, Cloudflare Pages, or a plain S3 bucket. Drag-and-drop the folder, or point your host at this repo with:

- **Build command:** none
- **Publish directory:** `/` (repo root)

## Editing the content

Everything is in `index.html`:

- **Copy and structure**: in the HTML body, organized by section (`hero`, `how`, `mission`, `curriculum`, `pricing`, `waitlist`).
- **Design tokens**: at the top of the `<style>` block under `:root`, covering colors, fonts, and radius.
- **Waitlist form**: near the bottom of the `<script>` block. It currently only validates the email and shows a confirmation message in the browser; it does not send data anywhere yet. To collect real signups, wire the `TODO` in that handler up to a form backend (Formspree, Mailchimp, a Supabase table, or your own API).

## License

Private. All rights reserved, smartgenius.
