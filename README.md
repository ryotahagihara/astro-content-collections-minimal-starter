# astro-content-collections-minimal-starter

![NPM](https://img.shields.io/badge/npm-CB3837?style=for-the-badge&logo=npm&logoColor=white)
![Astro](https://img.shields.io/badge/Astro-0C1222?style=for-the-badge&logo=astro&logoColor=FDFDFE)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=for-the-badge&logo=Cloudflare&logoColor=white)
![Prettier](https://img.shields.io/badge/prettier-1A2C34?style=for-the-badge&logo=prettier&logoColor=F7BA3E)
![ESLint](https://img.shields.io/badge/eslint-3A33D1?style=for-the-badge&logo=eslint&logoColor=white)
![MIT](https://img.shields.io/badge/MIT-green?style=for-the-badge)

A starter template for [astro-content-collections-minimal](https://github.com/ryotahagihara/astro-content-collections-minimal), a minimal theme integration for Astro.

**Demo:** [astro-content-collections-minimal.rhghr.com](https://astro-content-collections-minimal.rhghr.com/)

## Quick Start

```bash
npm create astro@latest -- --template ryotahagihara/astro-content-collections-minimal-starter
```

This creates a project with Tailwind CSS and Content Collections already configured.

## What's Included

- [Astro](https://astro.build/) v6
- [astro-content-collections-minimal](https://www.npmjs.com/package/astro-content-collections-minimal) — Minimal theme integration
- [Tailwind CSS](https://tailwindcss.com/) v4 with [Typography plugin](https://github.com/tailwindlabs/tailwindcss-typography)
- [Cloudflare Workers](https://www.cloudflare.com/developer-platform/products/workers/) configuration for deployment
- [Prettier](https://prettier.io/) and [ESLint](https://eslint.org/) for code formatting and linting
- Sample content pages

## Project Structure

```text
├── astro.config.mjs
├── src/
│   ├── content/
│   │   ├── index.md               # Home page (→ /)
│   │   ├── features.md            # Features page (→ /features)
│   │   ├── customization.md       # Customization page (→ /customization)
│   │   └── nested/
│   │       └── example.md         # Nested page example (→ /nested/example)
│   ├── content.config.ts          # Content Collections config
│   └── styles/
│       └── global.css             # Global styles (Tailwind entry)
└── package.json
```

## Development

```bash
npm install
npm run dev
```

Open [http://localhost:4321](http://localhost:4321) in your browser.

## Deployment

Automatically create a repository and deploy to hosting services via the buttons below.

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/ryotahagihara/astro-content-collections-minimal-starter)
[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/ryotahagihara/astro-content-collections-minimal-starter)
[![Deploy to Netlify](https://www.netlify.com/img/deploy/button.svg)](https://app.netlify.com/start/deploy?repository=https://github.com/ryotahagihara/astro-content-collections-minimal-starter)

### Cloudflare Workers

This repository includes a [Cloudflare Workers](https://workers.cloudflare.com/) configuration (`wrangler.jsonc`) for static site deployment. The demo site is deployed using this setup.

```bash
npm run build && npx wrangler deploy
```

### Other Environments

Builds as a pure static site (SSG), compatible with Vercel, Netlify, GitHub Pages, or any standard server. See [Deploy your Astro Site | Docs](https://docs.astro.build/en/guides/deploy/) for details.

## Customization

See the [astro-content-collections-minimal README](https://github.com/ryotahagihara/astro-content-collections-minimal/tree/main/packages/astro-content-collections-minimal) for configuration options including component overrides and CSS customization.

## Contact

Please report issues or feature requests via [GitHub Issues](https://github.com/ryotahagihara/astro-content-collections-minimal-starter/issues).

## License

MIT License - See [LICENSE](LICENSE) for details.

Copyright &copy; 2026 [Ryota Hagihara](https://www.ryotahagihara.com/)
