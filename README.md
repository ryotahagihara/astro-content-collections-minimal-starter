# astro-content-collections-minimal-starter

![NPM](https://img.shields.io/badge/npm-CB3837?style=for-the-badge&logo=npm&logoColor=white)
![Astro](https://img.shields.io/badge/Astro-0C1222?style=for-the-badge&logo=astro&logoColor=FDFDFE)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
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

This repository includes a [Cloudflare Workers](https://workers.cloudflare.com/) configuration (`wrangler.jsonc`) for static site deployment. The demo site is deployed using this setup.

```bash
npm run build
npx wrangler deploy
```

## Customization

See the [astro-content-collections-minimal README](https://github.com/ryotahagihara/astro-content-collections-minimal/tree/main/packages/astro-content-collections-minimal) for configuration options including component overrides and CSS customization.

## Contact

Please report issues or feature requests via [GitHub Issues](https://github.com/ryotahagihara/astro-content-collections-minimal-starter/issues).

## License

MIT License - See [LICENSE](LICENSE) for details.

Copyright &copy; 2026 [Ryota Hagihara](https://www.ryotahagihara.com/)
