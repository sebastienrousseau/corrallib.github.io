# Changelog

All notable changes to corrallib.com are documented here. The format is
based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). The site
ships in lockstep with corralctl; iterations before 0.0.55 were never
tagged and are recorded in pull requests #1 to #5.

## [Unreleased]

### Changed

- The Cloudflare Workers say what they are: `corrallib` is now
  `corrallib-site` and `corrallib-preview` is now `corrallib-site-preview`.
  The route and the site are unchanged.

## [0.0.68] - 2026-12-27

There was no 0.0.67 of this site; it goes from 0.0.66 to 0.0.68.

### Added

- Pages describe what corralctl 0.0.68 adds: `init`, `migrate`, the
  `by-owner` and `by-forge` layouts, shared clones for agents,
  `--workspace-manifest`, `--full-clone`, `deps` and MCP Tasks.
- The security page says which version to run and links to the advisory.
- Documentation pages have a section menu, breadcrumbs and previous and
  next links.

### Changed

- The layouts are the CLI theme from ssg-themes v0.0.9 (it was called
  Fleet) plus its top bar fix for sites in one language, and the home page uses its command-line design with real
  terminal output. `make theme-sync` and CI name `themes/cli`.
- The performance page shows the figures corralctl now publishes, in place
  of two older ones that its repository no longer supports.
- Release dates, stars and the Scorecard result were read again on
  27 December 2026.

### Fixed

- The MCP server has 11 read-only tools and 18 in all, not 9 and 13, and
  indexes 11 languages, not 5.
- The sync record is `.git/corral-state.json`; the release SBOMs are SPDX;
  the default for `--concurrency` is 4 to 8; corralctl needs git 2.31.
- Links to the user manual go to docs.corrallib.com.

## [0.0.66] - 2026-12-09

### Changed

- `VERSION` moves to 0.0.66, in lockstep with corralctl 0.0.66, which
  makes `sync --dry-run` read each destination and changes no command or
  flag the site describes.

## [0.0.65] - 2026-12-09

### Changed

- `VERSION` moves to 0.0.65, in lockstep with corralctl 0.0.65, which
  fixes `sync` skipping repositories whose `HEAD` dangles and changes no
  command or flag the site describes.

## [0.0.64] - 2026-12-09

### Changed

- `VERSION` moves to 0.0.64, in lockstep with corralctl 0.0.64, which
  fixes `worktree prune` and changes no command the site describes.

## [0.0.63] - 2026-12-08

### Changed

- `VERSION` moves to 0.0.63, in lockstep with corralctl 0.0.63, which
  changes no command or flag the site describes.

## [0.0.62] - 2026-12-08

### Changed

- The features page describes `corralctl sync --check` (corralctl
  0.0.62).
- `VERSION` moves to 0.0.62, in lockstep with corralctl 0.0.62.

## [0.0.61] - 2026-12-08

### Removed

- `pages.yml` and the `CNAME` file: corrallib.com is served by Cloudflare
  Workers since 0.0.57, so GitHub Pages no longer deploys, and the build
  no longer publishes `/CNAME`, a file only GitHub Pages read.
- `/.well-known/ai-plugin.json` and `mcp.json`: they named an OpenAPI
  file and an HTTP MCP endpoint the site does not have, and
  support@corrallib.com, a mailbox on a domain with a null MX.

### Changed

- The features page describes `corralctl sync --exact` and `--verify`
  (corralctl 0.0.61): "branches are never force-pushed" is now the
  default, not a promise `--exact` would break.
- `VERSION` moves to 0.0.61, in lockstep with corralctl 0.0.61. The
  site did not ship with corralctl 0.0.58 to 0.0.60.
- The layouts come from the renamed, brand-free `fleet` theme
  (formerly `corrallib`) in ssg-themes.github.io. The product copy the
  old layouts printed now lives in each page's front matter, so the
  pages render as before.
- The privacy page names Cloudflare as the site's host, and the "Made
  with SSG" page says it is deployed to Cloudflare Workers; both still
  said GitHub Pages.

## [0.0.57]

### Changed

- The layouts now come from the corrallib theme in ssg-themes.github.io.
  CI checks the theme out at a pinned commit and fails when `_layouts/`
  differ; `make theme-sync` copies a theme change in.
- Built with ssg 0.0.77, the latest release, up from 0.0.76. Both
  workflows pin the 0.0.77 archive by SHA-256.
- Wide-gamut screens get Display P3 accent and focus colours at
  unchanged luminance, from the theme. Contrast ratios are unchanged.
- The light/dark control is the 44px round button every ssg-themes
  theme uses, and the "Docs" and "FAQ" top-bar links are at least 44px
  wide (WCAG 2.5.5); they were 37 and 30px.
- Brackets in highlighted code no longer take the page sections'
  vertical padding; their boxes covered nearby tokens, which axe could
  not then measure.
- corrallib.com is served by Cloudflare Workers static assets, deployed
  by `deploy-cloudflare.yml` (`feat/` branches to a workers.dev preview),
  with IndexNow notified on each production deploy. `_headers` now
  applies: the security headers GitHub Pages ignored are sent, `/404/`
  answers 404 and `/about` redirects to `/about/`.
- The build drops the sitemap, feed, robots and manifest copies ssg
  writes into every directory, and publishes the 404 page only at
  `/404.html`, marked noindex and kept out of the feeds.
- `VERSION` moves to 0.0.57, in lockstep with corralctl 0.0.57.

### Added

- `scripts/check-seo.py` runs in `make build` and fails on non-canonical
  internal links, sitemap entries, hreflang or og:url, and
  development-host URLs.

## [0.0.56]

### Changed

- `VERSION` moves to 0.0.56, in lockstep with corralctl 0.0.56. Nothing
  else on the site changed in this iteration.

## [0.0.55]

### Changed

- Built with ssg 0.0.76, the latest release, up from 0.0.69. Both
  workflows pin the 0.0.76 archive by SHA-256.
- `VERSION` moves to 0.0.55, the corral family's version: the site was
  never tagged, so it first ships at the family's version.

### Added

- `.github/dependabot.yml`, so the SHA-pinned actions get update PRs.
