# Jonatan Córdoba | Signal Graph portfolio v0.4.0

Static, bilingual professional website. English pages are in the root, Spanish equivalents in `es/`. Shared CSS, theme script and vector monogram are in `assets/`. No runtime dependencies, third-party scripts, trackers or external font requests.

## Local preview

Extract into a separate directory. Run `python3 -m http.server 8000` there and open `http://localhost:8000/`. Theme persistence requires browser storage.

## Update an existing installation

Back up or commit local changes first. Copy the new archive contents into the existing repository root, including `.nojekyll`. Remove the obsolete `research.html` and `es/research.html` files if they remain in your checkout. Review `git status` and `git diff` before committing. The GitHub Pages configuration does not need to change if the existing publishing source is main and /(root).

Official deployment guide: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## v0.3.0

- Applied the approved minimalist website concept: spacious section cards, restrained nested cards, amber highlights, teal primary accents and a monogram hero.
- Removed both Research pages and all navigation references; retained Home, About, Projects, Blog and Contact plus two project detail pages, in each language.
- Included the previously selected vector J favicon. Preserved the menu separator and omitted horizontal section rules.
- Shortened homepage project descriptions; full project details and development limitations remain. No invented research or employment claims.
- Retained dark/light themes and English/Spanish navigation.

## QA and limitations

14 HTML pages checked for one H1, internal file paths, no Research links and no U+2014. 84 isolated Chromium render checks across both themes at 320, 390 and 1280px: no horizontal overflow or script errors; theme toggling passed. Direct HTTP navigation was blocked by the test environment, so on-origin cross-page persistence and live links still need verification. No comprehensive accessibility certification. Montserrat and Inter are specified with system fallbacks, not bundled. Public project development status is from the last documented review and should be rechecked before publishing. No public résumé or private contact details included. No repository changes performed.

## v0.4.0: search and sharing metadata

- Unique English/Spanish titles and descriptions, canonical URLs, reciprocal hreflang, x-default English, WebSite and Person JSON-LD, ProfilePage on home/about, SoftwareSourceCode and breadcrumbs on project details. No ratings, fake credentials or job-posting markup.
- Localized 1200 x 630 Open Graph and X cards; SVG favicon retained with 96px PNG fallback.
- Root sitemap.xml (14 canonical URLs), robots.txt, custom non-indexed 404. No tracking scripts or verification tokens. Existing styles, content, theme JS and monogram unchanged; homepage links use canonical directory URLs.

After deployment: verify the HTTPS domain is correct. Add https://jonatancordoba.github.io/ as a URL-prefix property in Google Search Console and use the exact HTML verification file supplied by Google. Commit it to the repository root, verify ownership, and submit sitemap.xml. Inspect the homepage and project URLs; request indexing when appropriate. Keep the verification file. Use LinkedIn Post Inspector to check sharing previews. If switching domains, regenerate all canonical, alternate, social-image, structured-data and sitemap URLs.

Sources (checked 2026-12-14):
- https://developers.google.com/search/docs/appearance/title-link
- https://developers.google.com/search/docs/appearance/snippet
- https://developers.google.com/search/docs/specialty/international/localized-versions
- https://developers.google.com/search/docs/crawling-indexing/consolidate-duplicate-urls
- https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap
- https://developers.google.com/search/docs/appearance/structured-data/profile-page
- https://developers.google.com/search/docs/appearance/site-names
- https://developers.google.com/search/docs/appearance/structured-data/breadcrumb
- https://ogp.me/
- https://support.google.com/webmasters/answer/9008080
- https://www.linkedin.com/post-inspector/

SEO QA is local only. No live indexing, Google rich-result eligibility, sharing preview fetch or ranking outcome is asserted. Original v0.3.0 QA above applies to that release; visual layout code is unchanged in v0.4.0. Social assets use Inter because Montserrat was unavailable locally.
