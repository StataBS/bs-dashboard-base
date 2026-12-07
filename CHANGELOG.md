# Changelog

## 0.2.5

### Changed

- Dependency updates (vue, vue-router, postcss, @types/*); `nuxt` peer dependency is now `^4.6.4`.
- `bun.lock` is the only lockfile; `package-lock.json` was removed.

### Fixed

- `tailwindcss` is back on `^3.4.1`. The bump to `^4.0.0` was never used (`@nuxtjs/tailwindcss` 6 and the design system bring Tailwind 3) and only added a second Tailwind to dashboards.

## 0.2.4

### Added

- `OnThisPage` — bs.ch-style "Auf dieser Seite" anchor list with a bottom-sticky bar until the list is reached.

### Fixed

- Page header no longer keeps an empty second row below the `lg` breakpoint. Dashboards only use the logo and the about link, so the row reserved for the bs.ch navigation was blank space.
- `Table` scrolls horizontally inside its own container instead of widening the page.
- Default layout clips horizontal overflow (`overflow-x: clip`), so full-bleed bands no longer cause a horizontal scrollbar when the browser shows classic scrollbars.

### Breaking

- `useBsApi` no longer calls the live data.bs.ch portal. It only loads local `/data/{odsId}.json`. Use a Nitro route with `NUXT_BS_API_KEY` + `fetchDatasetJson` / `resolveBsApiKey` for live data.
- `resolveBsApiKey` no longer falls back to `runtimeConfig.public.bsApiKey`. Keep portal keys server-only (never `NUXT_PUBLIC_*`).

## 0.2.3

### Added

- `Dropdown` — Vue implementation of the DDS form dropdown (caret inset + 180° spin when open, listbox overlay, optional close icon to clear).
- `Table` filters use `Dropdown` instead of a native `<select>`.

## 0.2.2

### Added

- `Table` optional `getRowTo` — rows with a return value are clickable and navigate to that route (hover, keyboard, Ctrl/Cmd-click).

## 0.2.1

### Added

- `KPICard` forwards `sparklineLabelLeft` / `sparklineLabelRight` to the sparkline.

### Fixed

- Sparkline y-scale uses the series min/max (no longer floors at 1 or always includes 0), so small ranges like µg/m³ traces stay readable.

## 0.2.0

### Added

- `Sparkline` component: compact D3 area + line chart (`values`, optional `color`, `height`, `labelLeft` / `labelRight`). Solid fill, no fade.
- `KPICard` optional `sparkline` (`number[]`) and `sparklineColor` — renders a trend under the value when at least two points are provided.

## 0.1.0

### Breaking

- Chrome (`AppHeader`, `NavBar`, `NavLinks`, `SiteFooter`, default layout) is driven by `app.config` → `dashboard`. Playground demo routes are no longer hardcoded in the layer components.
- Preferred consume path is a package dependency pinned to a tag (e.g. `#v0.1.0`) plus `extends` to `node_modules/bs-dashboard-base`.
- `nuxt` / `vue` / `vue-router` are peer dependencies.

### Added

- `app.config` dashboard chrome API (`showNavBar`, `navItems`, `navLinksSections`, footer links, etc.)
- Accordion `#item` slot and `openAll` prop
- Optional Table sort/filter (`filterOptions`, `defaultSort`, per-column `sortable` / `sortKey`)
- Hardened `useBsApi` (local `/data/{id}.json` fallback + Apikey) and server util `fetchDatasetJson` / `resolveBsApiKey`
- Layer ships `public/icons/github-mark.svg`

### Fixed

- Nav / sticky navbar CSS no longer relies on Tailwind `@apply` (more reliable under Docker / differing content paths)
