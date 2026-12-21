# SEO Dossier website

The public website for the SEO Dossier Chrome extension: a home page, SEO guides and the privacy policy.

Live at: https://sanjeevpatel3007.github.io/seo-dossier-site/

## What is where

| Path | Page |
|---|---|
| `index.html` | Home page |
| `guides/` | List of guides, one folder per guide |
| `privacy/` | Privacy policy. Use this link in the Chrome Web Store |
| `support/` | Help and contact. The Support URL in the Chrome Web Store |
| `404.html` | Shown for addresses that do not exist |
| `assets/` | Style and icons |
| `images/` | Screenshots, and share images in `images/share/` |
| `sitemap.xml` | List of pages for Google |

Plain HTML, no build step. Edit a file, commit, push, and the site updates in a minute or two.

## Chrome Web Store link

Every install button and review link uses this address:
https://chromewebstore.google.com/detail/seo-dossier/cgegcdeojbcjkkopejmoeghmfgcdbflp

After you change `assets/site.css`, raise the number in `site.css?v=2` on every page, so visitors get the new style at once.

## When you add or change a page

- Add the new page to `sitemap.xml`.
- Keep the title at 41 to 60 characters and the description at 101 to 160.
- Check the page with SEO Dossier after it goes live.
