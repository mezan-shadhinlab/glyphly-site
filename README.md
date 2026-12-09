# Glyphly website

The public landing page for [Glyphly](https://mezan-shadhinlab.github.io/glyphly-site/), a browser extension that formats social media posts with Unicode styles.

Plain static files, served by GitHub Pages from the root of `main`. The source of truth is the `site/` folder of the private `glyphly-extension` repository. Its Publish site workflow copies that folder here after CI passes on `stage`.

- `index.html` and `styles.css`: the landing page
- `privacy.html` and `terms.html`: generated from `docs/legal/` in the extension repo
- Fonts (Inter, Geist Mono) are self-hosted under the SIL Open Font License, and the page loads nothing from third parties.
- The design follows the [unslop](https://github.com/heydamir/unslop) process by Damir Sokolovsky (CC BY 4.0).
- `downloads/`: the newest extension build, named `glyphly-v<version>-<short commit>.zip`. `downloads/latest.json` names it, and the page's Download buttons read that file.
