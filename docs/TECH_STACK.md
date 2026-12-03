# Tech Stack

What CineQueue is built with, why, and under which licenses. Versions are the ones installed in `package-lock.json` at the time of writing.

## Overview

| Layer | Choice | Why |
|---|---|---|
| Language | TypeScript 5.9 | Catches mistakes before they reach users |
| UI | React 18.3 | Well known, small enough for this app |
| Build tool | Vite 5.4 | Fast dev server and small production build |
| Styling | Tailwind CSS 3.4 with PostCSS and Autoprefixer | Quick, consistent styling with no extra CSS files to manage |
| Icons | lucide-react 0.400 | Clean line icons, only the icons that are used are bundled |
| Fonts | Inter and Bricolage Grotesque via Fontsource | Bundled with the site, so no request to Google |
| PDF | jsPDF 4.2 and jspdf-autotable 5.0 | Makes the PDF list on the user's device. Loaded only on demand |
| Storage | Browser `localStorage` | Private, free, works offline once loaded |
| Hosting | Cloudflare Pages | Free static hosting with a fast global network |
| Editor | Visual Studio Code | |

## Runtime dependencies

| Package | Version | License | Used for |
|---|---|---|---|
| react | 18.3.1 | MIT | UI |
| react-dom | 18.3.1 | MIT | UI in the browser |
| lucide-react | 0.400.0 | ISC | Icons |
| jspdf | 4.2.1 | MIT | PDF export |
| jspdf-autotable | 5.0.8 | MIT | Tables in the PDF |
| @fontsource/inter | 5.3.0 | OFL-1.1 | Body font |
| @fontsource/bricolage-grotesque | 5.3.0 | OFL-1.1 | Headings font |

## Development dependencies

| Package | Version | License | Used for |
|---|---|---|---|
| vite | 5.4.21 | MIT | Dev server and build |
| @vitejs/plugin-react | 4.7.0 | MIT | React support in Vite |
| typescript | 5.9.3 | Apache-2.0 | Type checking |
| tailwindcss | 3.4.19 | MIT | Styling |
| postcss | 8.5.26 | MIT | CSS processing |
| autoprefixer | 10.5.4 | MIT | Browser prefixes |
| @types/react, @types/react-dom | 18.3.x | MIT | Type definitions |

## Browser features used

| Feature | Used for |
|---|---|
| `localStorage` | Saving the list and a few settings |
| History API (`pushState`, `popstate`) | Page addresses without a router library |
| `IntersectionObserver` | Loading more cards while scrolling |
| `Blob` and object URLs | Downloading backups and PDFs |
| `FileReader` | Reading an imported backup |
| `navigator.storage.persist()` | Asking the browser to keep the data |
| `storage` event | Keeping two open tabs in sync |
| CSS `mask-image` | Coloring the Marvel icon like the other icons |

## Why no backend or database?

CineQueue started with an optional Supabase backend. It was removed in 1.0.0 because the app is a personal tool, and a backend added cost, free-tier pauses, security work (logins and row-level rules) and a privacy trade-off, without helping a single-device list. See [STORAGE.md](STORAGE.md) for how data is kept safe without a server.

## License summary

The project is MIT licensed. All direct dependencies use permissive licenses that are compatible with MIT:

- **MIT, ISC** (most packages): free to use, keep the notice.
- **Apache-2.0** (TypeScript, build time only).
- **OFL-1.1** (the two fonts): free to use and bundle. The license text ships inside each Fontsource package and applies to the font files only.
- jsPDF brings a few helper libraries (for example DOMPurify under *MPL-2.0 or Apache-2.0*, html2canvas, canvg and fflate under MIT). They are loaded only when you click the PDF button.
- A build-time browser-data package uses CC-BY-4.0. It is not shipped to users.

To list every license in the install yourself, run:

```bash
npx license-checker --summary
```

## Trademarks

Studio, franchise and film names or logos shown in the app belong to their owners and are used only to label a personal list. CineQueue is not affiliated with them.
