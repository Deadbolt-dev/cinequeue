# Architecture

How CineQueue is put together. Read this before changing how data flows.

## The big picture

CineQueue is a **single-page app with no backend**. The browser downloads static files once, then everything runs on the user's device.

```
        Browser (user's device)
┌───────────────────────────────────────────────┐
│  React UI (src/components)                    │
│     │ user actions                            │
│     ▼                                         │
│  App.tsx  - state, search, filters, routing   │
│     │ read / write                            │
│     ▼                                         │
│  src/lib/db.ts  - the only storage layer      │
│     │                                         │
│     ▼                                         │
│  localStorage  ("cinequeue_items_v1", ...)    │
└───────────────────────────────────────────────┘
        ▲
        │ static files only (HTML, JS, CSS, fonts, images)
  Cloudflare Pages  +  _headers (security)  +  _redirects (page addresses)
```

There is no API, no database and no login. That is a deliberate choice: it keeps user data private and the hosting free.

## Folder guide

| Path | Purpose |
|---|---|
| `src/main.tsx` | Starts React, wraps the app in the error screen, loads fonts and styles |
| `src/App.tsx` | Main screen: all shared state, handlers, search, filtering, sorting, routing effects, notifications |
| `src/types.ts` | Shared types (`WatchlistItem`, filter and sort options) |
| `src/components/` | Interface pieces: `Header`, `HeaderProgress`, `SidebarNav`, `Toolbar` (search and Filter menu), `MovieCard`, `AddEditModal`, `EmptyState`, `Toast`, `SettingsData`, `StorageBar`, `StarRating`, `ErrorBoundary` |
| `src/components/icons/` | Custom icons (the Marvel genre icon) |
| `src/lib/db.ts` | Reads and writes the list. Damaged-data copies, import safety copy |
| `src/lib/backup.ts` | Last export time and backup reminder rules |
| `src/lib/storageUsage.ts` | Measures browser storage for the storage meter |
| `src/lib/routes.ts` | Turns app state into a page address and back |
| `src/lib/constants.ts` | Content types, genres, industries, colours and icons |
| `public/` | Files copied as-is: icons, social image, `_headers`, `_redirects` |

## State

All main state lives in `App.tsx` with React hooks. The important pieces:

| State | Meaning |
|---|---|
| `items` | The full list, loaded from storage |
| `view` | `library` or `data` (the Data page) |
| `activeContext` | Sidebar choice: all, a content type or an industry |
| `filter` | All, To Watch or Watched tab |
| `sort`, `sortDirection` | Recently added (default), release year or rating |
| `genreFilter`, `contentTypeFilter` | Filter menu choices |
| `search`, `submittedSearch` | What is typed, and what was submitted with Enter |
| `visibleCount` | How many cards are drawn (starts at 50) |

The visible list is derived in a chain of memoised steps: sidebar choice, then watched tab, then genre and content type, then search, then sort. Changing one input only recomputes the steps after it.

## Data flow for one change

Example: ticking a card as watched.

1. `MovieCard` calls `onToggleWatched(id)`.
2. `App.tsx` updates `items` and calls `db.updateItem`.
3. `db.ts` reads the list from `localStorage`, changes the item, and writes it back.
4. If the write fails (for example storage is full) a red notification is shown.

Components never read or write the watchlist in `localStorage` themselves.

## Search

Built in `App.tsx` and fully local.

1. When the list loads, each title is prepared once: normalised (lowercase, accents and punctuation removed) and split into words. This index is rebuilt only when the list changes.
2. When the user submits a query, it is normalised the same way.
3. Each title gets a score: exact match, then title starts with the query, then every query word starts a title word, then a typo match (only for query words of 6+ letters, small edit distance). Mid-word matches are intentionally not allowed.
4. Matches are sorted by score, and by the chosen sort when scores tie.

Measured on a laptop, 20,000 titles take about 15 ms for a normal search and about 65 ms with typo matching, so search is never the slow part.

## Routing

No router library. `src/lib/routes.ts` has three small functions:

- `stateToPath(...)` turns `view`, `activeContext` and `filter` into a path.
- `pathToState(path)` does the reverse. Unknown paths return nothing and the app goes home.
- `titleForState(...)` gives the tab title.

`App.tsx` reads the path on load, pushes a new path with the History API when state changes, and listens to `popstate` for Back and Forward. On Cloudflare, `public/_redirects` (`/* /index.html 200`) makes every path load the app, so refresh and direct links work.

## Long lists

The list shows 50 cards, and an `IntersectionObserver` near the bottom adds 10 more as the user scrolls. The counter resets only when the user changes something that changes the list (search, filter, sort, section), never when a card is edited.

Known limit: cards that were loaded stay on the page, so very long scrolls make the page heavy. A "render only what is visible" approach is on the [roadmap](../README.md#roadmap).

## Notifications

`Toast.tsx` shows one message at a time at the bottom left, sliding in from the left. `App.tsx` decides what to show:

- result-count message (delayed 600 ms after the last filter change so quick clicks give one message),
- zero-rating reminder with an anti-spam rule,
- red error variant for failed saves.

A new message replaces the old one, so messages never stack.

## Errors and recovery

- `ErrorBoundary` catches render crashes and shows a recovery screen.
- `db.ts` copies unreadable saved data to a separate key before returning an empty list, so it cannot be overwritten silently.
- Import replaces the list only after a safety copy is stored; if the copy cannot be saved, the import is cancelled.

## PDF export

`jspdf` and `jspdf-autotable` are loaded with a dynamic `import()` only when the user clicks the PDF button, so they add nothing to the normal first load.

## Build and deploy

- `npm run build` runs the TypeScript check, then Vite writes the site to `dist/`.
- Cloudflare Pages builds from GitHub, serves `dist/`, and applies `public/_headers` and `public/_redirects`.
- `public/_headers` sets the Content Security Policy and other security headers. Because the policy allows only the site's own files, any new external resource will be blocked unless the policy is changed on purpose.

## Design decisions

| Decision | Reason |
|---|---|
| No backend | Privacy, zero cost, no downtime, nothing to hack on a server |
| One storage file (`db.ts`) | One place to protect data and to change if storage ever changes |
| No router or state library | The app has few screens; plain React is enough and smaller |
| Bundled fonts | No third-party requests, so the strict CSP works |
| Safety copies | A backup file is only useful if the user makes one, so the app protects data itself |
