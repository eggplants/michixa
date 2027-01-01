# AGENTS.md

## Toolchain

This project uses **Vite+** (`vp` CLI), a unified toolchain wrapping Vite, Rolldown, Oxlint, Oxfmt, and Vitest. It is distinct from plain Vite. Docs: `node_modules/vite-plus/docs` or https://viteplus.dev/guide/

Runtime and package management also go through `vp`. Use `vp help` to list commands.

## Commands

```bash
vp install          # install dependencies (run after pulling)
vp dev              # dev server at http://localhost:5173/michixa/
vp run build        # vite build → dist/
vp check            # oxfmt + oxlint + type check of the .ts files
vp check --fix      # auto-fix formatting issues
vp test             # unit tests + the stories in headless Chromium (see Tests)
vp test --coverage  # the same with a report in coverage/; what CI runs
mise run ghalint    # lint GitHub Actions workflows (ghalint)
mise run pre-commit # ghalint + svelte-check + vp check --fix + knip

mise run svelte-check       # type check the .svelte files
mise run renovate-validate  # check .github/renovate.json
mise run renovate-dry-run   # report what Renovate would raise, changing nothing
```

Renovate (`.github/renovate.json`) raises the action digests and the tools in `mise.toml` once a month, and refreshes `pnpm-lock.yaml` then; a range in `package.json` changes only when a release falls outside it. It leaves a tool set to `latest` alone, so `mise.toml` names a version for each.

`vp check` and `mise run svelte-check` must pass (0 errors, 0 warnings) before committing; `mise run pre-commit` runs both. `vp check` formats, lints and type checks the `.ts` files; `svelte-check` does the Svelte-specific type checking and the a11y warnings.

svelte-check runs on TypeScript 7.1, which reads `.svelte` files through a content mapper (`@sveltejs/ts-content-mapper`). The mapper is named in `tsconfig.svelte.json`, not in `tsconfig.json`: the type check of `vp check` refuses a tsconfig with `contentMappers` (`Content mappers require the '--runExternalCode' command line flag`). For the same reason Storybook, which looks in `tsconfig.json`, warns that it cannot read the component types for Controls and the Docs args table.

## Tests

`vp test` runs the two projects in the `test` block of `vite.config.ts`: `unit`, the in-source tests of `src/**/*.ts` (the `if (import.meta.vitest)` blocks) in happy-dom, and `storybook`, the stories in headless Chromium through `@storybook/addon-vitest`. The second needs Playwright's Chromium: `vp run sb:setup-playwright`, once.

- Test code imports from `vite-plus/test` (the provider from `vite-plus/test/browser-playwright`), not `vitest`; the lint rule `vite-plus/prefer-vite-plus-imports` reports a `vitest` import. The type of `import.meta.vitest` comes from `vite-plus/test/importMeta` in `tsconfig.json`.
- `vitest` is in `devDependencies` though no file imports it: `@vitest/browser-playwright`, `@vitest/coverage-v8` and `@storybook/addon-vitest` name it as a peer. They resolve to the Vitest that comes with `vite-plus` without it too, but `vp migrate` puts it back in a project that uses browser mode, so it stays.
- The catalog of `pnpm-workspace.yaml` is one release of Vite+: `npm view vite-plus@<version> dependencies.vite` names the `vite` alias, `… dependencies.vitest` the version of `vitest` and of the two `@vitest/*` packages. With `vite-plus` moved and not the alias, `vp build` stops with `Expected @voidzero-dev/vite-plus-core@…, but found …`. A pull request that moves only one (a security update does) is put right with `vp migrate --no-interactive --no-hooks --no-agent --no-editor` on its branch.

## Architecture

Single-page Svelte 5 app. All logic lives in **`src/App.svelte`**; there are no routes or sub-components.

**Data flow:**

1. On mount, fetch JSON from `iranika/mo-code-4koma` on GitHub (raw URL).
2. Sort entries: non-numeric `Index` (only `"ri"`) sorts first via `NEGATIVE_INFINITY`; numbered episodes follow ascending.
3. Map to `Episode[]` (see `src/types.ts`), resolving image paths to WebP URLs under `WEBP_BASE`.
4. Restore position from `?i=<Index>` URL param (takes priority) or `michixa_page` cookie.

**Navigation model:** episode-level (not page-level). All images in an episode render stacked vertically; prev/next moves between episodes. Position is saved to cookie and shareable via `?i=` URL param + X (Twitter) intent link.

**State (Svelte 5 runes):**

- `loadState`, `episodes`, `currentEpisodeIdx`, `errorMessage` — core state
- `currentEpisode`, `prevEpisode`, `nextEpisode`, `xIntentUrl` — `$derived`
- `showAbout`, `showEpisodeMenu` — modal visibility

**Image URL resolution:** `ImagesUrl` entries like `"./1.jpg"` → strip `./` and extension → append `.webp` to `WEBP_BASE`. `BaseUrl` field in the JSON is not used.

**`Index` typing:** `number | string`. Only one episode has a string index (`"ri"` = りれきしょ). Template guards (`typeof ep.index === "number"`) suppress the `第X話` prefix for non-numeric indices.

## Deployment

Pushes to `main` trigger `.github/workflows/deploy.yml`, which builds and deploys to GitHub Pages at `https://eggplants.github.io/michixa/`. The `base: "/michixa/"` in `vite.config.ts` must stay in sync with the Pages URL.

Before merging workflow changes, run `mise run ghalint` — it enforces job-level permissions, `timeout-minutes`, and `persist-credentials: false` on checkout steps.
