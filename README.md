# Platinum Fence & Iron Works — Website

A single-page marketing site for **Platinum Fence & Iron Works LLC**, a fence, gate and structural steel fabricator in Queen Creek, Arizona.

Live at **https://janikaconcon.github.io/platinum-ironworks/**

---

## Pages

| File | Purpose |
|---|---|
| `index.html` | The entire site — one page, seven sections, inline CSS and JS |

All styling and scripting live inside `index.html`. There is no build step, no bundler and no dependencies to install: open the file in a browser and it runs.

## Structure

```
.
├── index.html          # the whole site (markup, <style>, <script>)
├── images/
│   ├── logo.png        # logo, background removed (used in header + footer)
│   ├── hero.jpg        # hero photograph, horizontal-slat fence
│   ├── gate.jpg        # courtyard gate
│   ├── pool.jpg        # pool enclosure
│   ├── rail.jpg        # stair railing
│   ├── steel.jpg       # structural steel / I-beam
│   ├── commercial.jpg  # commercial build
│   ├── weld.jpg        # shop — welding
│   └── logo.jpg        # original supplied logo (black background)
└── README.md
```

## Sections

1. **Hero** — headline, primary call to action, AZ-ROC credential card
2. **Marquee** — scrolling service categories
3. **Services** — six cards: fence, gates, railings, structural steel, access control, commercial
4. **Why Platinum** — in-house fabrication and licensing credentials
5. **Selected Work** — filterable project grid (All / Fence / Gates / Railings / Steel) with a lightbox
6. **Process** — four steps, from measurement to install
7. **Reviews** — Google rating and quoted customer reviews
8. **Contact** — address, hours, embedded map, live open/closed status

## Business details

| | |
|---|---|
| **Address** | 19211 E Chandler Hts Rd, Queen Creek, AZ |
| **Phone** | (602) 369-1762 |
| **Licences** | AZ-ROC 335322 · 359732 |
| **Hours** | Mon 8:30–4:30 · Tue–Thu 8:00–4:30 · Fri 8:00–4:00 · Sat 8:00–12:00 · Sun closed |
| **Facebook** | https://www.facebook.com/PlatinumIronLLC/ |
| **Instagram** | https://www.instagram.com/platinum_ironworks/ |
| **Google Maps** | https://maps.app.goo.gl/aG7F3LHnDgJErC1n7 |

## Design

The colour palette is sampled directly from the logo, not approximated:

| Token | Value | Source |
|---|---|---|
| `--steel` | `#084063` | dominant blue in the logo |
| `--silver` | `#838584` | silver lettering |
| `--silver-dim` | `#9A9C9B` | secondary text (lifted from `#838584` for contrast) |
| `--ink` | `#000000` | logo background |

**Typography:** [Archivo](https://fonts.google.com/specimen/Archivo) for headings and UI, [Barlow](https://fonts.google.com/specimen/Barlow) for body copy, and [Yellowtail](https://fonts.google.com/specimen/Yellowtail) used once in the footer as a callback to the logo's script lettering. All three load from Google Fonts.

## Local preview

```bash
cd platinum-ironworks
python3 -m http.server 8000
# then open http://localhost:8000
```

A local server is needed rather than opening `index.html` directly, because some browsers restrict local asset loading from `file://`.

## Deployment

The site is published with **GitHub Pages** from the `main` branch, root folder, HTTPS enforced.

- **Live URL:** https://janikaconcon.github.io/platinum-ironworks/
- **Repository:** https://github.com/janikaconcon/platinum-ironworks

To publish an update:

```bash
git add .
git commit -m "Describe the change"
git push origin main
```

GitHub rebuilds the site automatically within about a minute.

### Using a custom domain

`janikaconcon.github.io/platinum-ironworks` is a free GitHub Pages subdomain, not a custom domain. To move to something like `platinumfenceandiron.com`:

1. Buy the domain from any registrar (about $10–15/year).
2. In the repository, go to **Settings → Pages → Custom domain**, enter the domain and save. This writes a `CNAME` file into the branch.
3. At the registrar, add DNS records:
   - `A` records on the apex domain pointing to `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - a `CNAME` record for `www` pointing to `janikaconcon.github.io`
4. Tick **Enforce HTTPS** once the certificate is issued.

## Notes and limitations

- **The contact CTAs are phone links, not a form.** Every "contact" button is a `tel:` link to (602) 369-1762. A static page cannot send anything, so no form was added rather than shipping one that appears to submit and silently discards the message. A working form needs a form service (Formspree, Netlify Forms) or a server.
- **The project photographs are stock imagery of the work types Platinum builds**, not photographs of specific completed jobs. The Selected Work section says so in a line under the grid. Replace `images/gate.jpg` and friends with real project photography when it is available, and remove that note.
- **Reviews** are the two public Google reviews quoted verbatim, alongside the 4.0 rating from 8 reviews as shown on the Google listing.
- **Hours** are static text; the "open now" indicator is computed live in the browser against `America/Phoenix`, which has no daylight saving, so it stays correct year-round.
- The Facebook page blocks automated fetching, so the phone number and owner name came from the page's public search snippet rather than a direct read.
