# Patent First Steps

"Got an invention? Here's step one." A plain-English first-steps guide to patents for young inventors and their families in Hawaiʻi, by RN Collins. First written for Hawaiʻi Tech Week 2026.

**Live:** https://patent-first-steps.vercel.app

## Repository contents

- `index.html`: the whole site (inline CSS, a little JS; all content shows without JS)
- `img/`: public-domain patent drawings (Edison, U.S. Pat. 223,898; Wright, U.S. Pat. 821,393; U.S. National Archives via Wikimedia Commons), WebP
- `fonts/`: Lexend Exa, Lexend and Reddit Mono (SIL Open Font License, licence texts included)
- `manifest.json`, `favicon.svg`, `favicon.ico`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `og-card.png` (link preview card)
- `.vercelignore`: keeps studio files (CLAUDE.md, AGENTS.md, this README, scripts) off the live site

## Local development

Static site. No build step. Open `index.html`, or serve the directory with any static file server.

## Deployment

Deployed on Vercel from `main`. Every push to `main` triggers a production build; other branches get preview builds.

## License

Apache-2.0, see [LICENSE](LICENSE). Drawings are public domain; fonts are under the SIL Open Font License.
