# olivatech.ai

The public website of Oliva AI Limited. It is a plain static site: no build step, no database, no server code.

## Files

| File | Purpose |
|---|---|
| `index.html` | Home page |
| `research.html` | Applied Research page |
| `privacy.html` | Privacy notice |
| `404.html` | Page shown for broken links |
| `styles.css` | Shared design for all pages |
| `site.js` | Shared menu and header behaviour |
| `fonts/` | Outfit and Instrument Sans, self-hosted, with their licences (`OFL-*.txt`) |
| `favicon.ico`, `favicon.svg`, `favicon-192.png`, `apple-touch-icon.png` | Browser and phone icons |
| `og-image.png` | Image shown when a page is shared on social media |
| `CNAME`, `robots.txt`, `sitemap.xml` | Domain and search engine files |
| `googlea42e0ae6980b97cc.html` | Google Search Console ownership check. Do not delete, or the site becomes unverified |

Publish every file above, including the `fonts` folder.

## Hosting

**Cloudflare Pages (recommended).** In the Cloudflare dashboard go to Workers & Pages > Create > Pages, then either connect this repository (it redeploys on every push, and works with private repositories) or upload the folder directly. Add `olivatech.ai` under Custom domains; HTTPS is automatic.

**GitHub Pages.** Settings > Pages > Deploy from a branch (`main`, root folder), then set the custom domain to `olivatech.ai`. Serving a private repository this way needs a paid GitHub plan.

## Editing

- Wording lives in the HTML files; the look of every page lives in `styles.css`.
- To add a paper, copy one `<li class="pub">` block in `research.html`, edit it, and update the counts in the page header and on the filter buttons.
- The roadmap's "Where we are now" marker moves automatically with today's date, using each phase's `data-start` and `data-end` attributes.
- The logo is drawn in code from the official brand mark (sigma "O", Outfit ExtraBold, green `#00896B`, teal `#00E5C4` on dark). If the logo changes, regenerate the icons and `og-image.png`.

## Keep the privacy notice accurate

The site sets no cookies and uses no analytics, and the contact form only opens the visitor's email app. If you add a form service, analytics, embedded videos or any other third-party tool, update `privacy.html` first, and add a cookie consent banner if the tool sets non-essential cookies.

## Copyright

© 2026 Oliva AI Limited. All rights reserved. This repository is public so the website can be hosted, but no licence is granted to reuse its content, design or code. See [`LICENSE`](LICENSE) for details and for the licences of the bundled fonts.
