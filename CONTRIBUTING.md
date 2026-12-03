# Contributing to CineQueue

Thank you for wanting to help. CineQueue is a small personal project, and every fix, idea and bug report makes it better. This guide keeps contributions smooth for everyone.

By taking part you agree to follow the [Code of Conduct](CODE_OF_CONDUCT.md).

## Ways to help

- **Report a bug.** Use the [bug report form](https://github.com/Deadbolt-dev/cinequeue/issues/new?template=bug_report.md).
- **Suggest a feature.** Use the [feature request form](https://github.com/Deadbolt-dev/cinequeue/issues/new?template=feature_request.md).
- **Improve the docs.** Typos, unclear sentences and missing steps are all welcome fixes.
- **Write code.** Pick an open issue, or one of the [roadmap](README.md#roadmap) items.
- **Test.** Try the app on your phone, tablet or a different browser and tell us what breaks.

**Security problems:** do not open a public issue. Follow [SECURITY.md](SECURITY.md).

## Before you start

1. Search the [issues](https://github.com/Deadbolt-dev/cinequeue/issues) to see if someone already reported or is working on it.
2. For anything bigger than a small fix, open an issue first and describe your idea. This saves you from building something that does not fit the project.
3. Comment on the issue so others know you are working on it.

## Project principles

These keep CineQueue simple and trustworthy. Changes that break them will not be merged.

- **Local first.** Data stays in the browser. No accounts, no backend, no analytics, no ads.
- **No third-party requests.** No external scripts, fonts, images or tracking. The Content Security Policy in `public/_headers` enforces this.
- **Never lose the user's data.** Anything that touches storage, import or export needs extra care (see below).
- **Keep it small.** Prefer a few clear lines over a new library. Add a dependency only when it clearly saves a lot of code.
- **Accessible and responsive.** Works with a keyboard and on phone, tablet and desktop.

## Set up your computer

You need [Git](https://git-scm.com/) and [Node.js](https://nodejs.org/) 18 or newer.

```bash
# 1. Fork the repository on GitHub, then clone your fork
git clone https://github.com/<your-username>/cinequeue.git
cd cinequeue

# 2. Install packages and start the dev server
npm install
npm run dev
```

Create a branch for your work:

```bash
git checkout -b fix/short-description
```

Branch names: `feat/...` for features, `fix/...` for bug fixes, `docs/...` for documentation, `refactor/...` for cleanups.

## Code style

- **TypeScript** with strict types. Avoid `any`.
- **React function components** and hooks. State for the main screen lives in `src/App.tsx`.
- **Tailwind CSS** classes for styling. Reuse the existing colours, spacing and components (`btn-gold`, `card`, the gold accent) so new screens look like the rest.
- **Storage code lives only in `src/lib/db.ts`.** Components never touch `localStorage` for the watchlist directly.
- File endings use LF line endings. The `.editorconfig` and `.gitattributes` files handle this if your editor supports them.
- Add a short comment only when the reason for the code is not obvious.

## Touching storage, import or export

Extra rules for `db.ts`, `backup.ts`, `storageUsage.ts` and `SettingsData.tsx`:

- Never overwrite data you could not read. Keep a copy first.
- Validate every imported value. Do not trust a file just because it is "our" format.
- Any change to the saved data shape needs a plan for old data (describe it in the pull request).
- Test with a large list (500+ items) and with a deliberately damaged value in `localStorage`.

## Check your work

There are no automated tests yet (adding them is a very welcome contribution). Until then, please check by hand:

```bash
npx tsc -b        # no type errors
npm run build     # build succeeds
npm run preview   # try the built site
```

Then in the browser:

- [ ] Add, edit, delete and tick a title as watched
- [ ] Search (try a partial word and a typo), then clear the search
- [ ] Use the Filter menu: genre, content type, release year, rating, Reset
- [ ] Refresh on `/movies` and `/settings/data`, and use Back and Forward
- [ ] Export, then import the file
- [ ] Check the browser console for errors
- [ ] Resize to phone, tablet and desktop widths

## Commit messages

Use short, clear messages in this style (called Conventional Commits):

```
feat: add storage usage bar to the Data page
fix: keep list position after ticking a title as watched
docs: explain how to restore from a safety copy
refactor: move date checks into a helper
chore: update dependencies
```

## Pull requests

1. Keep each pull request focused on one thing.
2. Fill in the pull request template.
3. Add before and after screenshots for any visible change.
4. Update `CHANGELOG.md` (under **Unreleased**) and the docs if behaviour changes.
5. Be patient and kind in the review. Changes may be requested; that is normal.

The maintainer merges once the checks above are done and the change fits the project principles.

## AI-assisted contributions

Using an AI assistant is fine. Parts of CineQueue were written with help from Claude. The rules are the same as for any code:

- You must understand every line you submit and have tested it yourself.
- Say in the pull request that AI helped.
- Do not paste generated code you cannot explain.

## License

By contributing you agree that your work is released under the [MIT License](LICENSE) like the rest of the project.

## Questions?

Open an issue with your question, or reach the maintainer on [Instagram](https://www.instagram.com/deadbolt_61/). Thank you for helping!
