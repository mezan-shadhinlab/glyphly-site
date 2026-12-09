# Glyphly website

The public landing page for [Glyphly](https://mezan-shadhinlab.github.io/glyphly-site/), a browser extension that formats social media posts with Unicode styles.

Plain static files, served by GitHub Pages from the root of `main`. The source of truth is the `site/` folder of the private `glyphly-extension` repository: change it there, then copy the folder here.

- `index.html` and `styles.css`: the landing page
- `privacy.html` and `terms.html`: generated from `docs/legal/` in the extension repo
- Fonts (Inter, Geist Mono) are self-hosted under the SIL Open Font License, and the page loads nothing from third parties.
- The design follows the [unslop](https://github.com/heydamir/unslop) process by Damir Sokolovsky (CC BY 4.0).
