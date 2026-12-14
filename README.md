# Jonatan Córdoba | Signal Graph portfolio prototype

Editable static site. English pages are in the root and Spanish equivalents in `es/`. Shared styling and theme controls are in `assets/`. No runtime dependencies, third-party scripts, trackers, or external font requests.

## Local preview

Extract the site. Open `index.html` in a browser, or serve the directory from a terminal with `python -m http.server 8000` and open `http://localhost:8000`. Theme persistence requires browser storage; direct file previews may vary by browser.

## Proposed GitHub Pages deployment

Review all copy before publishing. Create or use your public `JonatanCordoba.github.io` repository, copy the contents of this folder to the publishing branch root, including `.nojekyll`, then select Settings > Pages > Deploy from a branch > main > /(root). Do not overwrite an existing site without backing it up. The proposed URL is `https://jonatancordoba.github.io/`. See https://docs.github.com/en/pages/quickstart and https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site.

## Editing

The eight HTML pages in each language share the same CSS and JavaScript. Update both language versions together. The blog currently points to existing LinkedIn posts; article labels are descriptive summaries, not verbatim post titles. Research includes a synthetic XOR example, not empirical project results. Project development status must be checked again before public release. No public résumé or personal contact details are included. Montserrat and Inter are specified with system fallbacks; fonts are not bundled. Add licensed font assets later if exact cross-device rendering is required.

## Prototype QA

16 documents checked for one H1, internal file paths and absence of em dashes. 96 isolated Chromium renders (both themes, 320/390/1280px) checked for horizontal overflow and theme toggle. Direct browser navigation was blocked in the test environment; on-origin storage persistence, live external links and deployment remain to be tested. No comprehensive accessibility certification. No repository was changed.
