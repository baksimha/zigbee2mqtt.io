# CLAUDE.md

Guidance for AI assistants (and humans) working in this repository.

## What this repository is

This is the source for **[zigbee2mqtt.io](https://www.zigbee2mqtt.io)**, the documentation
site for [Zigbee2MQTT](https://github.com/Koenkk/zigbee2mqtt). It is **a documentation site,
not the Zigbee2MQTT application itself.** The application, adapter firmware, and device
converters all live in separate repositories (`Koenkk/zigbee2mqtt`,
`Koenkk/zigbee-herdsman`, `Koenkk/zigbee-herdsman-converters`).

The site is built with **[VuePress v2](https://v2.vuepress.vuejs.org/)** (beta), using the
webpack bundler and the default theme. Content is Markdown; the toolchain and a few
interactive components are TypeScript/Vue.

## Repository layout

| Path | Purpose |
|------|---------|
| `docs/` | The actual documentation content (Markdown). This is what most edits touch. |
| `docs/devices/` | **Auto-generated** device pages (~3200 files, one per device). Do not hand-edit except the Notes section — see below. |
| `docs/.vuepress/` | VuePress client config, custom Vue components, and SCSS styles. |
| `docs/guide/`, `docs/advanced/`, `docs/getting_started/`, `docs/information/`, `docs/how_tos/` | Hand-written docs sections. |
| `docgen/` | TypeScript scripts that generate the device pages and the supported-devices list, plus tests. |
| `supported-devices-component/` | Vue.js component rendering the interactive Supported Devices overview page. |
| `public/` | Static assets served at the site root (images, favicons, `images/devices/*` device pictures). |
| `vuepress.config.ts` | Main VuePress config (title, theme, plugins, bundler, page patterns). |
| `navbar.ts` | Top navigation configuration. |
| `sidebar.ts` | Per-section sidebar configuration (Guide / Advanced). |
| `getBase.ts` | Computes the site base path and domain; `isDevelop` flag driven by `DEVELOP_BRANCH` env var. |
| `.github/workflows/` | CI: build & deploy, master→develop merge, Algolia index update, stale bot. |

## Node version

Use **Node.js 18** for VuePress builds (`.nvmrc` pins `18`; the devcontainer uses the
node-18 image). Other versions are not officially supported for the build, though CI's
build-deploy job runs on Node 20. Run `nvm use` to switch.

## Common commands

```bash
npm ci                 # Install dependencies (use ci, not install, to respect the lockfile)

npm run dev            # VuePress dev server with hot reload — EXCLUDES device pages (fast)
npm run dev:devices    # Dev server INCLUDING all device pages (slow, needs ~8GB heap)
npm run build          # Production build → dist/ (includes everything)

npm run docgen         # Regenerate docs/devices/*.md and the supported-devices list
npm run test           # Run docgen tests (image checks, link checks, notes checks)
```

Useful dev-mode environment variables (via `cross-env`):

```bash
# Include exactly one device page while developing (e.g. improving its Notes)
npx cross-env INCLUDE_DEVICE=TS011F_plug_1 npm run dev

# Change the dev server port (default 8080)
npx cross-env DEV_PORT=15080 npm run dev
```

Docker alternative (no local Node needed):

```bash
docker run --rm -v $PWD:/app -u $UID -ti node:18-slim bash
# then inside: cd /app && npm ci && npm run dev
```

## Device pages: how generation works (important)

Device pages under `docs/devices/*.md` are **auto-generated** by the docgen scripts from
[`zigbee-herdsman-converters`](https://github.com/Koenkk/zigbee-herdsman-converters) (pinned
as a devDependency in `package.json`). Each file begins with an auto-generated banner warning
not to edit it.

- **`npm run docgen`** (entry: `docgen/index.ts`) removes obsolete device pages, regenerates
  every device page, and regenerates the supported-devices list. The generated content — the
  title, description, exposes table, options, and picture — comes from the converters package,
  not from the Markdown file.
- **The only hand-editable part of a device page is the Notes section**, delimited by
  `<!-- Notes BEGIN ... -->` and `<!-- Notes END ... -->`. Docgen reads the existing Notes
  block back out of the file and preserves it across regeneration (`docgen/generate_device.ts`).
  Do **not** add `h1`/`h2` headings inside the Notes section other than `## Notes` itself.
- The `addedAt` frontmatter value is also preserved from the existing file.
- Some Notes-like content (pairing instructions, warnings) is injected programmatically per
  vendor/device in `docgen/device_page_notes.ts` — that is code, not the editable Notes block.

**Practical rule:** to change a device page's prose, edit the text between the Notes
BEGIN/END comments. To change the tables/exposes, the fix belongs upstream in
`zigbee-herdsman-converters`, not here. Never bulk-hand-edit generated device pages.

Related docgen scripts:
- `docgen/generate_supported-devices.ts` — builds the data for the Supported Devices page.
- `docgen/remove-obsolete-devices.ts` — deletes pages for devices no longer supported.
- `docgen/missing_device_images.ts` — helpers to download/move missing device images
  (`npm run download-missing-device-images`, `npm run move-missing-device-images`).

## Tests

`npm run test` runs `docgen/tests/index.ts`, which runs these in parallel and exits non-zero
if any fail:

- `check-device-images` — flags devices missing an image.
- `check-device-image-size` — flags images with wrong/invalid dimensions.
- `check-links` — checks for broken internal links. **Iterates over the built VuePress
  output**, so you must run `npm run build` first for meaningful results.
- `check-notes-commet` — validates the Notes BEGIN/END comment markers in device pages.

## Navigation and sidebars

- Top nav lives in `navbar.ts`; per-section sidebars in `sidebar.ts`.
- Both use the `getFiles(dir)` helper (defined in `navbar.ts`) to auto-list `.md` files in a
  directory (excluding `README.md`). Some sidebar sections list files explicitly to control
  ordering. When adding a new page to a section that uses an explicit list, add it there too.

## Content conventions

- Content pages are Markdown with optional YAML frontmatter. A `content-page` CSS class is
  applied automatically to pages without an explicit `pageClass` (see `extendsPageOptions` in
  `vuepress.config.ts`); device pages set `pageClass: device-page`.
- Internal links between docs use relative Markdown paths (e.g.
  `../guide/usage/ota_updates.md`). Keep them relative so `check-links` can resolve them.
- Static assets referenced from docs live under `public/` and resolve from the site base.
- Respect `.editorconfig` for indentation/whitespace.

## CI / deployment

Defined in `.github/workflows/`:

- **`build-deploy.yml`** — runs on every push and PR. Installs deps (with a `node_modules`
  cache), runs `npm run build` on `master`/`develop`, runs `npm run test` on all refs, and
  **deploys `dist/` to the `gh-pages` branch only on `master`** (via GitHub Pages deploy
  action). A `build.txt` with the commit hash and timestamp is written into the deploy.
- **`merge_master_to_dev.yml`** — auto-merges `master` into `develop` on every push to master.
- **`update-algolia-index.yml`** — after a successful master deploy, refreshes the Algolia
  DocSearch index (waits for `build.txt` to reflect the new commit before indexing).
- **`stale.yml`** — stale-issue/PR bot.

The default/production branch is **`master`**; **`develop`** is the staging branch.
`getBase.ts` prefixes the base path with `/develop/` when the `DEVELOP_BRANCH` env var is set.

## Working in this repo — guidance for assistants

- **Prefer editing hand-written docs** under `docs/guide/`, `docs/advanced/`, etc. Treat
  `docs/devices/*.md` as generated output.
- **Do not run `npm run docgen` to "fix" a device page's data** — that regenerates thousands
  of files from the pinned converters version and will produce a huge, noisy diff. Only run it
  if regeneration is genuinely the task.
- Use `npm run dev` (device pages excluded) for fast iteration on non-device docs; only use
  `dev:devices` or a targeted `INCLUDE_DEVICE=...` when working on device content.
- Run `npm run build && npm run test` before finishing changes that could affect links or
  images.
- Keep diffs minimal and scoped to what the task asks; avoid reformatting untouched files.
