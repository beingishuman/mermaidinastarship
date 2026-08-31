# Mermaid in a Starship

Landing page for the book by Jessica Ann.

## Upload these to the repo root

```
index.html
mermaid-hero.jpg
jessica-portrait.jpg
robots.txt
sitemap.xml
README.md
.nojekyll        (empty file — GitHub Pages only)
```

## The one required edit

Replace **`REPLACE-WITH-YOUR-DOMAIN`** with your live URL:

- `index.html` — 15 occurrences (head tags + the JSON-LD block at the bottom)
- `robots.txt` — 1
- `sitemap.xml` — 1

Use **one canonical host**. If the site lives on Netlify or a custom domain,
use that everywhere — not the github.io address. Two live copies on two domains
split your search signal and send link previews to the wrong place.

Find-and-replace across all three files at once, then commit.

## Deploying

**Netlify** — drag the folder in, or connect the repo. No build command;
publish directory is the root.

**GitHub Pages** — Settings → Pages → Deploy from a branch → `main` → `/ (root)`.
Add an empty `.nojekyll` file so Pages serves everything untouched.

**Custom domain** — add a `CNAME` file containing only your domain, then point
DNS at your host.

## After it's live

1. Paste the URL into LinkedIn's post composer — confirm the mermaid and
   subtitle appear in the preview card.
2. Submit the address in [Google Search Console](https://search.google.com/search-console)
   and request indexing. Nothing gets found until this happens.
3. Test the JSON-LD at [validator.schema.org](https://validator.schema.org/).
4. Submit the form once yourself to confirm the Substack prefill still works.
5. **Link to this page from techstorystudios.com and artofhumanity.io.** This is
   the single highest-value SEO action available — real links from related
   domains you already control.

## What the metadata does

`index.html` carries Schema.org structured data describing a **Book**, its
**Person** author, and the **WebSite**. The `sameAs` array connects this page to
Frequency Field, The Art of Humanity, Tech Story Studios and LinkedIn, which is
how search engines learn these properties are one person.

This page targets the author's name and the book's title — queries it can
realistically win. It does not target broad competitive terms, which a single
page with no backlink history cannot rank for and which would misdescribe the
content.

## Notes

- **The email form** is a GET to `frequencyfield.substack.com/subscribe` passing
  `?email=`. Verified working. No backend, no keys.
- **Animation** (drifting tail and hair) pauses on hidden or background browser
  tabs — normal behavior, not a bug. It stops entirely for visitors using
  "reduce motion."
- **Fonts** come from Google Fonts: Fraunces, Karla, JetBrains Mono, Allura.
- **No build step, no dependencies, no framework.** One HTML file plus assets.
