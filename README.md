# Yu Zhou — Personal homepage

Bilingual personal portfolio about theoretical physics, symmetry-aware machine learning, and scientific image analysis.

## Pages
- `/`: English portfolio
- `/zh`: Chinese portfolio
- `/cv`: concise, printable web CV

## Development
Requires Node.js 22 or newer and pnpm.

```sh
pnpm install --frozen-lockfile
pnpm dev
pnpm build
```

The static output is `dist/`. Vercel settings: framework Astro, build command `pnpm build`, output `dist`, install command `pnpm install --frozen-lockfile`.

Edit `src/config.ts` for projects, education, skills, and contact details. Layout and bilingual copy are in `src/components/Portfolio.astro`; appearance is in `src/styles/global.css`.

## Attribution
Adapted from [RyanFitzgerald/devportfolio](https://github.com/RyanFitzgerald/devportfolio) at commit `852d650fb0a8cf0c98f874af5a56a0a9b7d7d4b7`, under the MIT license. The Astro foundation and configuration approach were retained; page composition, visuals, content, and styles were rewritten for this portfolio. See LICENSE.md for upstream copyright.

All graphics are illustrative, not experimental results. Research descriptions identify individual contributions and distinguish ongoing work. Private application documents are not included.

## Hosting
Personal homepage: https://me.zhouyu16228057.win
The parent domain's existing application is maintained separately.
