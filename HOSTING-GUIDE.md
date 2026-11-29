# Putting olivatech.ai live for free

The site is a plain static site: `index.html` is the whole page. `404.html` is shown for broken links, and the `fonts` folder holds the two typefaces (self-hosted, so visitors' details are never sent to Google). Upload the whole folder, including `fonts`. Nothing to install, no database, no monthly cost.

## Option A: Cloudflare Pages (recommended, drag and drop)

1. Create a free account at dash.cloudflare.com.
2. Go to **Workers & Pages > Create > Pages > Upload assets**.
3. Name the project (for example `oliva-ai`) and drag in this whole folder.
4. Click **Deploy**. You get a free `oliva-ai.pages.dev` address straight away. Check it looks right.
5. Open the project, then **Custom domains > Set up a custom domain**, and enter `olivatech.ai`.
6. Cloudflare shows what to change at your domain registrar. The simplest route is to move your domain's nameservers to Cloudflare (free); it then sets everything up for you. HTTPS is automatic.
7. Do the same for `www.olivatech.ai` if you want that address to work too.

DNS changes can take from a few minutes to a few hours.

## Option B: GitHub Pages

1. Create a free GitHub account and a new public repository (for example `oliva-ai-site`).
2. Upload everything in this folder (the `CNAME` file already contains `olivatech.ai`).
3. In the repository go to **Settings > Pages**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`.
4. At your domain registrar add these DNS records for `olivatech.ai`:
   - A records: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - CNAME record: `www` pointing to `<your-github-username>.github.io`
5. Back in **Settings > Pages**, enter `olivatech.ai` as the custom domain and tick **Enforce HTTPS** once it becomes available.

## Making changes later

Open `index.html` in any text editor. Everything (text, styles, script) is in that one file. Search for the words you want to change, edit them, save, and upload the file again.

## Things to check before you publish

- **Contact form:** it opens the visitor's email app addressed to info@olivatech.ai, and stores nothing. To receive messages directly from the page instead, use a free form service such as Web3Forms or Formspree.
- **Roadmap labels:** the "Where we are now" marker moves automatically using today's date. If your real progress differs from the dates in the roadmap, edit the dates (the `data-start` and `data-end` attributes) or the wording.
- **Public claims:** the Ruya Genomics partnership, the company number and the registered address come from your pitch deck. Confirm you are happy for each to be public.
- **Link preview image:** LinkedIn and other sites show a text-only card when the page is shared. For a picture, add a 1200 x 630 PNG (for example `og-image.png`) and a `<meta property="og:image" content="https://olivatech.ai/og-image.png">` line in the `<head>` of `index.html`.
- **Email at your domain:** `info@olivatech.ai` must exist for the contact links to work.
