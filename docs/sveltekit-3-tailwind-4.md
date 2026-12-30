# SvelteKit 3 and Tailwind CSS 4

- SvelteKit 3 needs Node.js 22.17 or newer. `engines.node` in `package.json` allows Node.js 22 and 24, and the Vercel function runtime follows the Node.js version of the build.
- SvelteKit options, including the Vercel adapter, live in `vite.config.js`. There is no `svelte.config.js`.
- Import from `src/lib` with `#lib/...` and the full file name (`#lib/components/ui/button/index.js`). The alias is defined under `imports` in `package.json`.
- Tailwind runs through `@tailwindcss/vite`. The theme is defined in `src/app.css`; there is no `tailwind.config.js` or `postcss.config.js`.
- Wrap internal links in `resolve()` from `$app/paths`. ESLint checks this.
- Both `pnpm-lock.yaml` and `package-lock.json` are committed. Security overrides exist twice: in `pnpm-workspace.yaml` for pnpm and under `overrides` in `package.json` for npm. Change them together.
- `@lucide/svelte` 1.97.0 was published without its entry point and does not build. Stay on 1.96.x or move to a later fixed release.
