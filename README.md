# Agrobiz Global Indo

Static company website for GitHub Pages. Website content is stored in `content/site.json`; the editor configuration is `.pages.yml`.

## Publishing

1. In GitHub, open **Settings → Pages** and set the source to **GitHub Actions**.
2. Merge the website files into `main`. The workflow in `.github/workflows/pages.yml` will publish the site.
3. The expected address is `https://suhendarsam.github.io/agrobizglobalindo/`. GitHub Pages can take a few minutes to activate.

The site remains public because this repository is public. Review the phone number, email, product descriptions, and company/supply claims in `content/site.json` before making it live.

## Editing content

1. Sign in to [Pages CMS](https://app.pagescms.org) with GitHub.
2. Install its GitHub App for `suhendarsam/agrobizglobalindo`, then open this repository.
3. Use **Website content** to edit company details, page copy, products, image uploads and photo credits, optional prices, and section order/visibility.
4. Save changes. Pages CMS commits them to GitHub; the Pages workflow republishes the website from `main`.

Prices are hidden unless a price is entered and **Show price publicly** is enabled. The supplied page contained no public prices, so none are prefilled. Starter catalog photos are illustrative and their creator/source/license credits appear below each image. Replace them with company-owned product photos through the CMS when available, and update or remove the associated credit fields when replacing a photo.

## Local preview

Run `python -m http.server 8000` from the repository root, then open `http://localhost:8000`. Do not open `index.html` directly as a `file://` URL because the page loads `content/site.json` with `fetch`.
