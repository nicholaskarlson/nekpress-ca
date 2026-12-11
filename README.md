# nekpress-ca: forwarding for nekpress.ca

This repository owns the domain **nekpress.ca** on GitHub Pages and forwards every address to the
same path on the NEKpress site, **https://nicholaskarlson.github.io/**:

- `nekpress.ca` opens `https://nicholaskarlson.github.io/` (`index.html`);
- any other path, such as `nekpress.ca/history/`, opens the same path there (`404.html`, which
  GitHub Pages serves for every address this repository has no file for).

Both pages forward with a line of JavaScript that keeps the path. A browser without JavaScript
goes to the home page after a second and sees a link to it.

## Why the domain is here and not on the site's repository

The site's own repository (`nicholaskarlson/nicholaskarlson.github.io`) must never have a custom
domain. If it did, every nicholaskarlson.github.io link would redirect to nekpress.ca, and a lapsed
domain would break the addresses printed in the books, on Zenodo and on Amazon. With the domain
here, a lapsed nekpress.ca only stops this forwarding.

## Setup (December 10, 2026)

- **DNS at Namecheap** (Advanced DNS):
  - four A records for `@`: 185.199.108.153, 185.199.109.153, 185.199.110.153 and 185.199.111.153;
  - a CNAME for `www` to `nicholaskarlson.github.io`;
  - the TXT record `_github-pages-challenge-nicholaskarlson`, which keeps the domain verified on
    the GitHub account. Keep it.
- **GitHub, Settings → Pages:**
  - Source: "Deploy from a branch", `main`, `/ (root)`;
  - Custom domain: `nekpress.ca` (the `CNAME` file holds it);
  - Enforce HTTPS: on.
- **Domain:** paid to February 22, 2030, with auto-renew on.

Nothing here needs to change when the site changes. Never add a page that should live on the site
itself: put it in `nicholaskarlson.github.io`, and nekpress.ca will forward to it.
