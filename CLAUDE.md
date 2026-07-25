# CLAUDE.md

Guidance for AI assistants working in this repository.

## What this repository is

This is the **documentation website for [Zigbee2MQTT](https://zigbee2mqtt.io)** — the source for the site published at https://www.zigbee2mqtt.io. It is a static site built with [VuePress v2](https://v2.vuepress.vuejs.org/) (webpack bundler) and deployed to GitHub Pages.

This repo is **documentation, not the Zigbee2MQTT application**. The application lives at [`Koenkk/zigbee2mqtt`](https://github.com/Koenkk/zigbee2mqtt), and device support/converters live at [`Koenkk/zigbee-herdsman-converters`](https://github.com/Koenkk/zigbee-herdsman-converters). The canonical upstream for this repo is `Koenkk/zigbee2mqtt.io`.

## Repository layout

| Path | Purpose |
|------|---------|
| `docs/` | The actual documentation (Markdown). Root of the VuePress site. |
| `docs/README.md` | Site home page (VuePress `home: true` frontmatter). |
| `docs/devices/` | **Auto-generated** device pages (~3200 `.md` files). Do not hand-edit except the Notes section (see below). |
| `docs/guide/`, `docs/advanced/`, `docs/how_tos/`, `docs/getting_started/`, `docs/information/` | Hand-written documentation sections. |
| `docs/supported-devices/README.md` | **Auto-generated** supported-devices overview page. Do not edit. |
| `docs/.vuepress/` | VuePress client enhancements: `client.ts`, `components/` (Vue), `styles/` (SCSS palette + overrides). |
| `docgen/` | TypeScript scripts that generate/update device pages and the supported-devices list. |
| `docgen/tests/` | Documentation test scripts (image checks, link checks). |
| `supported-devices-component/` | Vue.js component (`SupportedDevices.vue` + subcomponents) rendering the interactive devices overview. |
| `public/` | Static assets served at site root (favicons, `images/devices/` device pictures). |
| `vuepress.config.ts` | Main VuePress config (theme, plugins, bundler, page patterns). |
| `navbar.ts` | Top navigation config. |
| `sidebar.ts` | Per-section sidebars (Guide, Advanced). |
| `getBase.ts` | Base URL / domain helpers; `isDevelop` toggling for the develop build. |
| `.github/workflows/` | CI: build+deploy, master→develop merge, stale bot, Algolia index update. |

## Tooling & environment

- **Node.js 18** is required for building VuePress (see `.nvmrc`; other versions are not officially supported). CI's build/deploy workflow runs on Node 20, but local dev should use 18.
- Package manager: **npm**. Use `npm ci` for reproducible installs.
- Docgen is TypeScript run via `ts-node`.
- Indentation is **2 spaces**, LF line endings, UTF-8, final newline (see `.editorconfig`). Markdown and Pug files keep trailing whitespace; everything else trims it.

## Common commands

```bash
npm ci                 # Install dependencies (reproducible)

npm run dev            # VuePress dev server with hot-reload, EXCLUDES device pages (fast)
npm run dev:devices    # Dev server INCLUDING all device pages (slow, high memory)
npm run build          # Production build -> dist/  (raises max_old_space_size to 8000)

npm run docgen         # Regenerate device pages + supported-devices list
npm run test           # Run documentation tests (docgen/tests)
```

Useful dev flags (via `cross-env`):

```bash
# Include only one device while in fast dev mode (filename without .md)
npx cross-env INCLUDE_DEVICE=TS011F_plug_1 npm run dev

# Change the dev server port (default 8080)
npx cross-env DEV_PORT=15080 npm run dev
```

Environment variables read by `vuepress.config.ts` / `getBase.ts`:
- `EXCLUDE_DEVICES` — skip device pages during dev (set by `npm run dev`).
- `INCLUDE_DEVICE` — include a single named device page.
- `DEV_PORT` — dev server port.
- `DEVELOP_BRANCH` — builds the `/develop/` variant of the site (title suffix, `noindex`, base path).

## The docgen system (important)

Device pages under `docs/devices/*.md` and `docs/supported-devices/README.md` are **generated**, not written by hand. The device list comes from the `zigbee-herdsman-converters` npm dependency (pinned in `package.json`).

Flow (`docgen/index.ts`):
1. `removeObsoleteDevices` — deletes device pages that no longer exist in the converters.
2. `generateDevice` (per device, throttled to 20 concurrent) — writes each `docs/devices/<model>.md`.
3. `generate_supportedDevices` — writes `docs/supported-devices/README.md` with the embedded device JSON consumed by the `SupportedDevices` Vue component.

Key docgen files:
- `docgen/generate_device.ts` — builds a single device page (frontmatter, metadata table, options, exposes).
- `docgen/device_page_exposes.ts` / `device_page_options.ts` — render the Exposes / Options sections.
- `docgen/device_page_notes.ts` — vendor-specific auto-injected notes (e.g. Hue pairing, AwoX warning, Sengled device type).
- `docgen/utils.ts` — definitions loading (incl. white-label handling), image resolution, `addedAt` preservation, model→filename normalization.
- `docgen/constants.ts` — device dir, image dir/URL constants.

### Editing device pages — the ONE editable region

A generated device page contains an auto-generated preamble and a hand-written **Notes** block. Only the content between these two markers is preserved across regeneration:

```
<!-- Notes BEGIN: You can edit here. Add "## Notes" headline if not already present. -->
... your notes here ...
<!-- Notes END: Do not edit below this line -->
```

Rules for the Notes section:
- Only edit between `Notes BEGIN` and `Notes END`. Everything else is overwritten by docgen.
- Do **not** use `#` (h1) or `##`... actually: add a `## Notes` heading if not present, but do not use h1/h2 headings *within* the notes body beyond that (see the comment banner in each file). Use `###`+ for sub-headings.
- `addedAt` in frontmatter is preserved from the existing file; do not manually change it.
- To make a broad change across all device pages (structure, sections), edit the docgen scripts and regenerate — never bulk-edit the generated `.md` files.

Because there are ~3200 device pages, use `INCLUDE_DEVICE=<name>` for previewing a single device rather than `dev:devices`.

## Tests

`npm run test` runs `docgen/tests/index.ts`, which executes (and aggregates failures from):
- `check-device-images` — flags missing device images.
- `check-links` — flags broken internal links. **Requires a prior `npm run build`** because it iterates over generated VuePress output.
- `check-device-image-size` — validates device image dimensions.
- `check-notes-commet` — validates the Notes BEGIN/END comment markers are intact in device pages.

CI runs the tests on every push and pull request.

## CI / Deployment

Workflows in `.github/workflows/`:
- **`build-deploy.yml`** — on push/PR: installs deps (cached), builds (only on `master`/`develop`), runs tests, and on `master` deploys `dist/` to the `gh-pages` branch (the live site).
- **`merge_master_to_dev.yml`** — auto-merges `master` into `develop` on every push to master.
- **`update-algolia-index.yml`** — after a successful master build, rebuilds the Algolia DocSearch index.
- **`stale.yml`** — closes stale issues/PRs (180 days stale, +30 to close).

The published build stamps `dist/build.txt` with the commit hash + date; the Algolia workflow waits for that to appear on the live site before reindexing.

## Working conventions for AI assistants

- **Branch:** Develop on the branch you were assigned. Do not push to `master`/`develop` directly. `master` is the production branch; `develop` is the staging variant.
- **Prefer editing prose docs** in `docs/guide/`, `docs/advanced/`, `docs/how_tos/`, `docs/information/`, etc. These are safe to hand-edit.
- **Never bulk-edit generated files** (`docs/devices/*.md` bodies outside Notes, `docs/supported-devices/README.md`). Change docgen scripts and regenerate instead.
- **Internal links** are relative Markdown links (e.g. `../guide/usage/ota_updates.md`). Keep them valid — `check-links` will fail CI otherwise. When adding/moving pages, update `navbar.ts` and/or `sidebar.ts` if the page belongs in navigation.
- **Sidebars/navbar:** Some sections auto-include all `.md` files in a directory via `getFiles()` (`navbar.ts`); others list pages explicitly (`sidebar.ts`). Check which applies before assuming a new file appears in nav.
- **Images** for devices go in `public/images/devices/`; general doc images in `docs/images/`.
- **Do not bump `zigbee-herdsman-converters`** or run `npm run docgen` unless the task specifically calls for refreshing the device list — it rewrites thousands of files.
- Keep changes minimal and consistent with `.editorconfig` (2-space indent, LF, trailing newline).
- Do not create a pull request unless explicitly asked.

## Quick verification before finishing

For prose/doc changes, a quick sanity check is:

```bash
npm run dev            # confirm the page renders (fast, excludes devices)
```

For anything touching links or generated pages, a full check is:

```bash
npm run build && npm run test
```
