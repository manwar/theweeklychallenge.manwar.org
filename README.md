# The Weekly Challenge app website

Site for the Android app of [The Weekly Challenge](https://theweeklychallenge.org).

Live at <https://theweeklychallenge.manwar.org> · [Get the app](https://play.google.com/store/apps/details?id=org.theweeklychallenge.app)

| File | Purpose |
|---|---|
| `index.html` | Home page |
| `privacy.html` | Privacy policy page |
| `style.css` | Shared styles |
| `images/` | App screenshots |
| `CNAME` | Custom domain for GitHub Pages |

Plain HTML and CSS. No build step.

## Hosting

- **GitHub:** Settings > Pages, deploy from `main`, `/ (root)`, custom domain
  `theweeklychallenge.manwar.org`, Enforce HTTPS.
- **Cloudflare DNS:** `CNAME` record `theweeklychallenge` pointing to
  `manwar.github.io`, set to **DNS only**.
