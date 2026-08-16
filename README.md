# Domestro — Website Source

Static site for domestrohome.com. Plain HTML/CSS, self-hosted fonts
(Fraunces + Inter, woff2, in `assets/fonts/`) — no build step, no
external font CDN dependency, no framework. GitHub Pages serves these
files directly.

## Repo structure

```
/
├── index.html                  Homepage
├── properties/
│   ├── index.html              "Find your community" directory
│   ├── _TEMPLATE.html          Copy this for every new property
│   └── broadstone-toscano.html First live property page
├── assets/
│   ├── css/style.css           Shared design system — edit once, applies everywhere
│   ├── fonts/                  Self-hosted Fraunces + Inter (woff2)
│   └── img/                    Crest logo, favicons, QR codes
├── CNAME                       Custom domain config (domestrohome.com)
└── .nojekyll                   Tells GitHub Pages to skip Jekyll processing
```

## Adding a new property (every time you launch at a new building)

1. Duplicate `properties/_TEMPLATE.html` as `properties/your-slug.html`
   (slug = lowercase, hyphens — e.g. `hanover-parkview.html`).
2. Fill in the placeholder values (search for `[[` to find them all):
   property name, slug, two Stripe links, phone, email.
3. Generate a QR code pointing to
   `https://domestrohome.com/properties/your-slug.html` and save it to
   `assets/img/qr-your-slug.png`.
4. Add one entry to `properties/index.html` (copy an existing
   `<a class="property-item">` block).
5. Commit and push. GitHub Pages rebuilds automatically, usually live
   within a minute or two.

You're never rebuilding the design — only filling in facts about the
new property. All styling lives in one file.

## One-time setup: GitHub Pages

1. Create a new GitHub repo (e.g. `domestro-site`) — keep this
   separate from your pastthepanel.com repo; each repo gets its own
   independent Pages configuration and custom domain, so there's no
   conflict between the two.
2. Push these files to the `main` branch.
3. In the repo: **Settings → Pages → Source** → `main` branch,
   `/ (root)` folder.
4. Still in **Settings → Pages**, under **Custom domain**, enter
   `domestrohome.com` and save — GitHub will detect the `CNAME` file
   already in this repo.

## One-time setup: DNS at Porkbun

Since domestrohome.com is registered at Porkbun, do this there:

1. Log in to Porkbun → **Domain Management** → click on
   `domestrohome.com` → **DNS Records**.
2. Delete any existing default `A` or `ALIAS` records on the root
   domain (Porkbun sometimes adds a parking-page record by default).
3. Add four `A` records, all with **Host** left blank (or `@`),
   pointing to GitHub Pages' servers:
   - `185.199.108.153`
   - `185.199.109.153`
   - `185.199.110.153`
   - `185.199.111.153`
4. Add one `CNAME` record: **Host** = `www`, **Answer** =
   `yourusername.github.io` (your actual GitHub username/org).
5. Save. DNS propagation is often fast with Porkbun (minutes), but can
   take up to 24 hours.
6. Back in GitHub → Settings → Pages, once DNS has propagated, check
   **Enforce HTTPS**.

## Mobile responsiveness

All responsive rules live at the bottom of `assets/css/style.css`
under `@media` breakpoints — real CSS media queries. To test locally,
run a simple local server from this folder and open it in a browser:

```
python3 -m http.server 8000
```

Then visit `http://localhost:8000` and resize the window, or use your
browser's device-toolbar/responsive mode. (Opening the HTML files
directly via `file://` will not load the CSS correctly, since the
stylesheet is referenced by absolute path — this is intentional and
required for the site to work correctly once actually deployed.)
