# Changelog

All notable changes to corrallib.com are documented here. The format is
based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). The site
ships in lockstep with corralctl; iterations before 0.0.55 were never
tagged and are recorded in pull requests #1 to #5.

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
