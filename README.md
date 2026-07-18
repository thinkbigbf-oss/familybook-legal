# familybook-legal

Legal pages for the **Family Budget / 家庭账本** iOS app (`com.douhouse.familybook`), hosted on GitHub Pages.

## Pages

| File | URL (after Pages is enabled) |
|---|---|
| `docs/privacy.html` | `https://familybook.douhouse.com/privacy.html` |
| `docs/privacy.zh.html` | `https://familybook.douhouse.com/privacy.zh.html` |
| `docs/terms.html` | `https://familybook.douhouse.com/terms.html` |
| `docs/terms.zh.html` | `https://familybook.douhouse.com/terms.zh.html` |
| `docs/index.html` | `https://familybook.douhouse.com/` |

English is the primary language (overseas-first market); each page links to its Chinese counterpart.

These URLs are what `EXPO_PUBLIC_LEGAL_PRIVACY_URL` / `EXPO_PUBLIC_LEGAL_TERMS_URL` in the app already expect.

## GitHub Pages setup

1. Create a **public** repo `familybook-legal`, then push (see below).
2. Repo → Settings → Pages → Source: `main` branch, `/docs` folder.
3. Optional custom domain `familybook.douhouse.com` (Cloudflare CNAME → `<user>.github.io`); add a `docs/CNAME` file containing the domain.
4. **Wait ~60s after pushing before verifying the URL** — App Store review rejects on a 404.

## Notes

- Contact email `support@douhouse.com` is real and monitored — App Store reviewers do test it.
- Account deletion is handled by email request; see §10 of the Privacy Policy.
- Content is fact-checked against the app source as of 2026-07-17. **If the app's data handling changes, update these pages and the "Last updated" date.**
