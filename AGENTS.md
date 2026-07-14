<!-- Satellite context file — extends the global hub (~/.claude/CLAUDE.md | ~/.pi/agent/AGENTS.md). Host-neutral; project-specific only. Do not duplicate hub standards here. -->

# rzswap (Criptic)

> A Web3 DEX frontend (Next.js Pages Router) — swap, liquidity, farms, NFT, governance, and profile flows. Package name `Criptic`. (README is a stub: "rzswap documentations".)

**Org:** RZ-Labs.

## Stack

- **Framework:** Next.js (Pages Router, `src/pages`)
- **Styling:** Tailwind CSS (`@tailwindcss/forms`, `@tailwindcss/typography`)
- **State:** Jotai, little-state-machine, React Query, react-hook-form + yup/zod resolvers
- **Web3:** `ethers`, `web3modal`
- **UI:** Headless UI, Framer Motion, recharts, rc-slider, swiper, overlayscrollbars
- **Tooling:** Husky + lint-staged, next-pwa, next-seo, next-sitemap, next-themes
- **Package manager:** yarn (lockfile present) — note: project predates the pnpm convention

## Project Structure

```
src/
  pages/            # Routes (Pages Router)
    index.tsx · swap.tsx · liquidity.tsx · liquidity-position.tsx
    farms.tsx · farms-2.tsx · create-nft.tsx · nft-details.tsx
    proposals/ · vote.tsx · profile.tsx · search.tsx
    notifications.tsx · minimal.tsx · 404.tsx
    _app.tsx · _document.tsx
  components/       # UI components
  layouts/          # page layouts
  lib/               # utilities, providers
  config/            # app config
  data/              # static / mock data
  types/             # shared TS types
  assets/           # images / static assets
```

## Common Commands

```bash
yarn dev          # next dev
yarn build        # next build
yarn start        # next start
yarn lint         # next lint
yarn clean        # rimraf node_modules .next out.cache
```

Husky pre-commit runs `lint-staged` (see `lint-staged.config.js`).

## Notes

- This is a legacy DEX UI template (Criptic-based) — treat as reference/starting point, not active product.
- No tests configured. If asked to add tests, surface and ask preference before scaffolding.