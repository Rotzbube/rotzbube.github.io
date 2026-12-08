# Rotzbube project hub — development guidance

- Keep the landing page independent from project repositories. Do not copy trainer code into this repository.
- Preserve the dark blueprint-inspired design, responsive layout, accessible focus states and static links. Add only verified public projects.
- Keep root favicon, canonical URL, WebSite structured data and sitemap consistent. Preserve the Google Search Console verification tag. Maintain one central root sitemap containing all public canonical project URLs; update it when adding a project. Keep robots.txt pointing to this central sitemap. Do not include noindex pages. The root site name is Rotzbube; individual projects retain their own titles. Preserve existing project URLs.
- Keep the landing page free of third-party scripts and embedded trackers unless explicitly requested. GitHub and Ko-fi are ordinary external links.
- Work on a separate branch, inspect actual source, create a pull request and never merge without maintainer approval. Keep PR descriptions in English with a few short bullets and test status.
- For user-facing changes, provide a link to the exact branch ZIP and a short pre-merge test checklist. Extract and open index.html via a local server (python -m http.server 8080, then http://localhost:8080/). Root-relative project links need the published GitHub Pages site to reach the separate project. Test desktop/mobile layout, keyboard focus, metadata and links; disclose checks not performed.
