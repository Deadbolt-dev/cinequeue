# Changelog

All notable changes to CineQueue are listed here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses [Semantic Versioning](https://semver.org/).

> **About the early versions.** Versions before 1.0.0 were never tagged in Git. They were rebuilt afterwards from the commit history (dates are commit dates). 1.0.0 is the first version meant for public use.

## [Unreleased]

Nothing yet. See the [roadmap](README.md#roadmap) for ideas.

## [1.0.0] - 2026-12-03

First public release. CineQueue now stores everything in the browser and has no backend.

### Added
- **Safe storage:** if saved data cannot be read, a copy is kept before anything can overwrite it. A red banner lets you download the copy, and the copy is deleted after you download it or confirm the delete.
- **Import safety copy and undo:** importing a backup first saves your current list, so "Undo last import" brings it back. A one-time reminder appears 24 hours later to delete the copy.
- **Browser storage meter** on the Data page, with a breakdown and the option to delete safety copies.
- **Backup reminder** when the list has more than 20 titles and the last export was over 30 days ago (or never), plus a "Last backup" line on the Data page.
- **Error screen** with a "Reload page" button and a way to download the raw list if something breaks.
- **Duplicate warning** when adding a title that has the same name, type and year. Different years are allowed, so "Forensic" (2020) and "Forensic" (2022) can both be added.
- **Clear date errors:** invalid or incomplete dates now show a message instead of failing silently.
- **Genre hint** in the Add form when no genre is selected.
- **Red error notification** in the same place as the other notifications when a save fails.
- Share tags (Open Graph), a social preview image, favicon and home-screen icons.
- `.editorconfig` and `.gitattributes` to keep line endings consistent.
- A request to the browser to keep the site's data (`navigator.storage.persist()`).
- Open the same list in two tabs: the other tab updates when you change something.

### Changed
- Data is stored **only in the browser**. The optional Supabase backend was removed.
- Fonts are bundled with the app (Fontsource) instead of loaded from Google, so no third-party requests remain.
- Content Security Policy tightened to match: no external styles or fonts allowed.
- Phones and tablets are now supported. The earlier "desktop only" screen was removed.
- Clearer messages when storage is full or a save fails.

### Fixed
- Damaged saved data was silently replaced on the next save.
- The list could collapse back to the first 50 cards after ticking a title as watched.

## [0.10.0] - 2026-12-01

### Added
- Notification showing how many cards match after you change genre, content type or sidebar category.

### Changed
- Filter menu, toolbar and notification polish.

## [0.9.0] - 2026-11-26

### Added
- **URL routing.** Every view has its own address: `/`, `/to-watch`, `/watched`, `/movies`, `/web-series`, `/short-films`, `/industry/<name>` and `/settings/data`. Back, forward, refresh and direct links work; unknown addresses go to the home page. Page titles change per view.
- **Security headers** (`_headers`): CSP, `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`, HSTS.
- **Import checks:** file size limit, item limit, rating and date ranges, only known fields kept. Title length limited to 200 characters.

### Changed
- Polish across header, sidebar, cards, toolbar and Data page.

## [0.8.0] - 2026-11-19

### Changed
- Responsive and tablet layout improvements, header progress bar refinements.

## [0.7.0] - 2026-11-15

### Added
- **Marvel** genre with a custom logo icon.

## [0.6.0] - 2026-11-09

### Added
- **Notifications** that slide in from the left. The first one reminds you when you mark a title with a 0 rating as watched, with an anti-spam rule for fast clicking.

## [0.5.0] - 2026-11-07

### Added
- **Content Type filter** (Movies, Web Series, Short Films) in the Filter menu.

## [0.4.0] - 2026-11-02

### Added
- **Filter menu** with release year and rating sorting in both directions, and a genre filter (up to 3 genres, all must match).
- **Lazy loading:** 50 cards first, then 10 more as you scroll.

## [0.3.0] - 2026-10-26

### Added
- More industries: Bengali Cinema, Kollywood, Mollywood, Sandalwood, K-Movies, Japanese Films, Chinese Films, IND and INT.

### Changed
- Add/Edit form, cards and storage layer improvements.

## [0.2.0] - 2026-09-12

### Added
- **Smart search:** ignores capitals, spaces and punctuation, matches the start of words, tolerates small typos, and has a clear (X) button.

### Changed
- Header, sidebar, toolbar and empty-state updates. Small fixes to the Add/Edit form, sidebar and Data page through 2026-09-19.

## [0.1.0] - 2026-09-04

Initial version.

### Added
- React, Vite, TypeScript and Tailwind project.
- Add, edit, delete and mark titles as watched, with star rating.
- Content types, industries and genres, sidebar navigation and a stats header.
- Export and import as JSON, and export as PDF.
- Optional Supabase backend (later removed in 1.0.0).
- Cloudflare Pages setup (`wrangler.toml`, `_redirects`).

[Unreleased]: https://github.com/Deadbolt-dev/cinequeue/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/Deadbolt-dev/cinequeue/releases/tag/v1.0.0
