# The Income Switch — Landing Page

A static landing page for **The Income Switch**, a free identity & rebuilding
experience for women who are tired of starting over. Direction: *Grounded
Structure* — Playfair Display headings, Hanken Grotesk body, the Slate /
Taupe / Ivory palette, and a dark slate founder card.

## Structure

```
index.html              # the page (self-contained HTML/CSS/JS)
assets/ada-pinales.png  # founder photo
```

No build step or dependencies. Fonts load from Google Fonts; everything else
is inline. The three "Get Instant Access" CTAs point to
`https://www.skool.com/the-income-switch-8221/about`.

## Run locally

Open `index.html` directly, or serve the folder:

```sh
python3 -m http.server 8000   # then visit http://localhost:8000
```

## Deploy

Static host — push to any of GitHub Pages / Netlify / Vercel / Cloudflare
Pages with this directory as the site root.

---

*Created by Ada Pinales · Part of The Girl Mompreneur ecosystem.*
*Originally designed in [Claude Design](https://claude.ai/design); the
iteration transcript is preserved in `chats/`.*
