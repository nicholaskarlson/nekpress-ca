# nekpress-ca: the NEKpress site at nekpress.ca

This repository owns the domain **nekpress.ca** on GitHub Pages. It shows a copy of the NEKpress
site, whose permanent home is **https://nicholaskarlson.github.io/** (repository
`nicholaskarlson/nicholaskarlson.github.io`).

## The two branches

- **`site`** is what GitHub Pages serves at nekpress.ca. Nobody edits it by hand.
  - It is a copy of the built site, pushed by the `mirror` job of the site repository's "Site"
    workflow every time github.io is published.
  - Each push replaces the whole branch.
  - The copy's `CNAME` holds nekpress.ca, and its `404.html` is the forwarding page from `main`.
    So an address the site has no page for, such as a project site
    (nekpress.ca/nekpress-history-series/...), opens the same path on github.io.
- **`main`** holds this README and the forwarding pages:
  - `404.html` is used by every copy.
  - `index.html` and `CNAME` are the fallback. Set Settings → Pages → Branch to `main`, and
    nekpress.ca forwards every address to the same path on github.io instead of showing a copy.

Both forwarding pages use a line of JavaScript that keeps the path. Seen at this repository's own
github.io address, they go to the site's home page, so they never forward to themselves. Without
JavaScript they go to the home page after a second and show a link to it.

## Why the domain is here and not on the site's repository

The site's own repository must never have a custom domain. If it did, every nicholaskarlson.github.io
link would redirect to nekpress.ca, and a lapsed domain would break the addresses printed in the
books, on Zenodo and on Amazon. With the domain here, a lapsed nekpress.ca only stops the copy.

## Setup (December 10, 2026)

- **DNS at Namecheap** (Advanced DNS):
  - four A records for `@`: 185.199.108.153, 185.199.109.153, 185.199.110.153 and 185.199.111.153;
  - a CNAME for `www` to `nicholaskarlson.github.io`;
  - the TXT record `_github-pages-challenge-nicholaskarlson`, which keeps the domain verified on
    the GitHub account. Keep it.
- **This repository, Settings → Pages:**
  - Source: "Deploy from a branch", `site`, `/ (root)`;
  - Custom domain: `nekpress.ca`;
  - Enforce HTTPS: on.
- **This repository, Settings → Deploy keys:** "Mirror from nicholaskarlson.github.io", with write
  access. Its private half is the site repository's Actions secret `NEKPRESS_CA_DEPLOY_KEY`.
- **The domain:** paid to February 22, 2030, with auto-renew on.

Nothing here changes when the site changes: edit `catalog.toml` in the site repository, and the
next run updates both addresses.
