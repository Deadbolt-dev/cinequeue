# Security Policy

CineQueue is a static web app. It has no server, no database, no accounts and no secrets. Your list is stored in your own browser. That keeps the attack surface small, but security reports are still welcome and taken seriously.

## Supported versions

Only the latest release receives security fixes.

| Version | Supported |
|---|---|
| 1.x (latest) | Yes |
| Below 1.0 | No |

## How to report a vulnerability

**Please do not open a public issue for a security problem.**

1. Open the repository's **Security** tab.
2. Choose **Report a vulnerability** (GitHub private vulnerability reporting).
3. Describe the problem with these details:
   - What you found and where (file, page or feature)
   - Steps to reproduce it, or a short proof of concept
   - What an attacker could do with it
   - Browser, version and device you used

If the Security tab is not available, send a direct message on [Instagram @deadbolt_61](https://www.instagram.com/deadbolt_61/) asking for a private way to share the report. Do not put details in the message itself.

## What to expect

- A first reply within **7 days**.
- A fix or a clear plan within **30 days** for confirmed problems, sooner for serious ones.
- Credit in the release notes if you want it. Tell us how you would like to be named.
- This is a personal open-source project run by one person, so please be patient.

## Security & Performance

CineQueue is regularly tested with HTTP Observatory, PageSpeed Insights, SSL Labs, VirusTotal, Sucuri SiteCheck, and SecurityHeaders.

For full scores, test results, and extra security checks, see the [CineQueue Security & Performance Report](https://github.com/Deadbolt-dev/cinequeue/blob/main/CineQueue%20Security%20%26%20Performance%20Report.md).

## Scope

**In scope**
- Cross-site scripting (XSS) or code injection through titles, imported files or the URL
- Problems in how imported JSON files are checked
- Bypasses of the Content Security Policy or the other headers in `public/_headers`
- Bugs that can silently destroy or corrupt a user's saved list
- Known vulnerabilities in a dependency that affect the built site

**Out of scope**
- Anything that needs physical access to the device, or access to the browser's developer tools (data in `localStorage` is not encrypted by design)
- Self-XSS, where the user pastes code into their own console
- Denial-of-service against Cloudflare's network
- Social engineering, phishing, or spam
- Reports from automated scanners without a working proof of concept
- Missing features such as accounts or password protection (CineQueue has none)

## Security measures in place

- **Security headers** in `public/_headers`: Content Security Policy (own scripts and styles only, no external fonts or images, no framing), `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, `Permissions-Policy` and HSTS.
- **No third-party requests.** Fonts are bundled. There are no analytics or ad scripts.
- **Safe rendering.** React escapes text. The code does not use `innerHTML`, `eval` or `dangerouslySetInnerHTML`.
- **Import checks.** Backup files are limited in size and item count, every field is checked, unknown fields are dropped, and a safety copy is kept so an import can be undone.
- **Storage care.** Damaged data is copied aside before anything can overwrite it.
- **No secrets.** The app has no server, accounts or API keys, so there is nothing secret to leak. Secrets must never be committed (see `.gitignore`).

## Safe harbor

If you follow this policy and act in good faith (no data theft, no harm to other people, no public disclosure before a fix), the maintainer will not take legal action against you for your research.

## For users

- Export a backup regularly. See [docs/STORAGE.md](docs/STORAGE.md).
- Backup files are plain text. Do not share yours if it contains anything private.
- Use an up-to-date browser.
