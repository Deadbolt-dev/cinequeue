<div align="center">

<img src="assets/banners/cinequeue-banner.png" alt="CineQueue - your personal watchlist" width="100%">

# CineQueue

**A fast, private watchlist for movies, web series and short films.**
Your list lives in your browser. No account. No server. No tracking.
**Open source under the [MIT License](LICENSE).**

[**Live demo**](https://cinequeuee.pages.dev) &nbsp;·&nbsp; [Features](docs/FEATURES.md) &nbsp;·&nbsp; [Report a bug](https://github.com/Deadbolt-dev/cinequeue/issues/new?template=bug_report.md) &nbsp;·&nbsp; [Request a feature](https://github.com/Deadbolt-dev/cinequeue/issues/new?template=feature_request.md)

![Open source](https://img.shields.io/badge/open_source-yes-2EA043?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-F5B817?style=flat-square)
![React](https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-5-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Cloudflare Pages](https://img.shields.io/badge/Cloudflare_Pages-hosted-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![Local first](https://img.shields.io/badge/data-stays_on_your_device-2EA043?style=flat-square)
![PRs welcome](https://img.shields.io/badge/PRs-welcome-F5B817?style=flat-square)

</div>

---

## Why CineQueue?

Most watchlist apps want an account and keep your list on their servers. CineQueue does the opposite. It is a single static web page: your list is saved on your own device, it works without signing in, and you can export it as a file whenever you like.

- **Private by design.** No login, no analytics, no ads, no third-party requests.
- **Fast.** The app is small, fonts are bundled, and search runs on your device, so results appear instantly.
- **Made for people who watch a lot.** Handles hundreds of titles with search, filters, ratings and progress tracking.
- **Safe.** Backups, an undo for imports, and a recovery path if saved data is ever damaged.

## Screenshots

<table>
  <tr>
    <td width="50%"><img src="assets/screenshots/home-desktop.png" alt="Home screen with sidebar, stats and cards"><br><sub><b>Home</b> - sidebar, progress stats and cards</sub></td>
    <td width="50%"><img src="assets/screenshots/filter-menu.png" alt="Filter menu with genre picker"><br><sub><b>Filters</b> - release year, content type, genre, rating</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/screenshots/search.png" alt="Search results for the word thor"><br><sub><b>Smart search</b> - partial words and small typos</sub></td>
    <td width="50%"><img src="assets/screenshots/add-movie.png" alt="Add to watchlist form"><br><sub><b>Add a title</b> - type, industry, genres, date, rating</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/screenshots/data-page.png" alt="Data and backup page with storage usage"><br><sub><b>Data &amp; Backup</b> - export, import, storage usage</sub></td>
    <td width="50%" align="center"><img src="assets/previews/mobile.png" alt="Phone layout" width="220"><br><sub><b>Phone</b> - same app, one column</sub></td>
  </tr>
</table>

## Features

**Organise**
- Movies, web series and short films, each with 12 industries (Hollywood, Bollywood, Bengali Cinema, Tollywood, Kollywood, Mollywood, Sandalwood, K-Movies, Japanese Films, Chinese Films, IND, INT) and 18 genres.
- Mark titles as watched, rate them from 0 to 10, add the release date.
- Live progress header: total, watched, pending and a percentage bar.

**Find things quickly**
- Smart search: partial words, any word order, small typos, and punctuation like `X-Men` found by `xmen`.
- Filter by release year, content type, up to 3 genres (all must match) and rating. Sidebar shortcuts for every industry and content type.
- Every view has its own URL (`/movies`, `/watched`, `/industry/bollywood`). Refresh, back, forward and bookmarks all work.

**Keep your data safe**
- Export and import your list as a JSON file. Importing keeps a safety copy so you can undo it.
- Backup reminder after 30 days, a browser-storage meter, and recovery if saved data is damaged.
- Export the list as a PDF.

**Feels good to use**
- Dark theme with a gold accent. Works on phone, tablet and desktop.
- Short notifications that slide in from the left, such as how many cards match your filters.
- Keyboard friendly forms with clear error messages.

Full details: [docs/FEATURES.md](docs/FEATURES.md)

## Your data and privacy

- Everything is stored in your browser's `localStorage`. Nothing is sent to any server.
- There is no account, no cookie banner, no analytics and no tracking.
- Fonts are bundled with the app, so no request goes to Google or any other service.
- Because the data lives in one browser, **export a backup regularly**. Clearing site data, or Safari after 7 days without a visit, can remove it. See [docs/STORAGE.md](docs/STORAGE.md).

## Tech stack

| Area | Tools |
|---|---|
| UI | React 18, TypeScript 5 |
| Build | Vite 5 |
| Styling | Tailwind CSS 3, Inter and Bricolage Grotesque fonts (bundled with Fontsource) |
| Icons | lucide-react |
| PDF export | jsPDF and jspdf-autotable (loaded only when you click the PDF button) |
| Storage | Browser `localStorage` |
| Hosting | Cloudflare Pages |

More detail: [docs/TECH_STACK.md](docs/TECH_STACK.md) and [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Getting started

You need [Node.js](https://nodejs.org/) 18 or newer.

```bash
git clone https://github.com/Deadbolt-dev/cinequeue.git
cd cinequeue
npm install
npm run dev
```

Open the address shown in the terminal (usually `http://localhost:5173`).

| Command | What it does |
|---|---|
| `npm run dev` | Starts the development server |
| `npm run build` | Type-checks and builds the site into `dist/` |
| `npm run preview` | Serves the built site locally |

## Deploy to Cloudflare Pages

1. Push the repository to GitHub.
2. In Cloudflare, open **Workers & Pages**, create a Pages project and connect the repository.
3. Use these settings:
   - Build command: `npm run build`
   - Build output directory: `dist`
   - Root directory: `/`
4. Deploy. The files in `public/` do the rest: `_redirects` makes page addresses like `/movies` work after a refresh, and `_headers` adds the security headers.

Or deploy by hand: `npm run build` then `npx wrangler pages deploy dist`.

## Security

CineQueue has no server and no secrets, so the attack surface is small. It still follows good practice:

- A strict Content Security Policy, plus `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy` and HSTS headers (`public/_headers`).
- React escapes all text. The code never uses `innerHTML` or `eval`.
- Imported files are checked before use: size limit, item limit, value ranges, known fields only.
- No third-party scripts, fonts or analytics.

Found a problem? Please read [SECURITY.md](SECURITY.md) and report it privately.

## Project structure

```
cinequeue/
├── public/            Static files: icons, social image, _headers, _redirects
├── src/
│   ├── components/    UI pieces (cards, sidebar, toolbar, modals, toasts)
│   ├── lib/           Storage, routing, constants, backup helpers
│   ├── App.tsx        Main screen and application state
│   ├── main.tsx       Entry point
│   └── types.ts       Shared types
├── docs/              Features, architecture, tech stack, storage, FAQ
├── assets/            Screenshots, banners and previews for the docs
└── .github/           Issue and pull request templates
```

## Roadmap

Ideas, not promises. Open an issue to discuss or to help.

- [ ] Keep the page light on very long lists (render only visible cards)
- [ ] Automated tests for search, filters, import and export
- [ ] Optional sync between devices (only if it can stay private)
- [ ] Offline support and "install to home screen"
- [ ] Accessibility review

## Contributing

Contributions are welcome, from typo fixes to new features. Please read [CONTRIBUTING.md](CONTRIBUTING.md) and the [Code of Conduct](CODE_OF_CONDUCT.md) first. See the [changelog](CHANGELOG.md) for what changed in each version.

## License

CineQueue is **open source**. The source code is released under the [MIT License](LICENSE), so you may use, change and share it. The CineQueue name, logo and artwork in `assets/` and `public/` are not covered by that license. Please do not reuse them to present your own project as CineQueue.

## Author

**Rupam Sen** (DeadBolt), frontend developer from India.

[GitHub](https://github.com/Deadbolt-dev) · [Instagram](https://www.instagram.com/deadbolt_61/) · [Portfolio](https://rupamsen.pages.dev)

Built in Visual Studio Code, with some help from [Claude](https://claude.ai) for code and documentation. Every change is reviewed and tested by the maintainer.

## Disclaimer

CineQueue is a personal tracking tool. It does not stream, host or link to any films. Movie and series titles, and any names or logos of studios and franchises, belong to their respective owners. CineQueue is not affiliated with or endorsed by them.
