# Patterns Studio — website v2

Portfolio + services site for Patterns Studio (Singapore). Astro, static, token-driven design system.

- **Live:** https://patternsstudio.co (rebuilt and deployed by GitHub Actions on every push to `main`)
- **Posts:** written in Notion ("Patterns Work Blog Posts"), converted to Markdown in `src/content/work/`
- **Notes & decisions:** [CLAUDE.md](CLAUDE.md)

```sh
nvm use          # Node 22
npm install
npm run dev      # http://localhost:4322
npm run build    # token check + type check + build
```
