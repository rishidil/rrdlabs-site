# RRD Labs site

Two static pages, no build tools. Pushing to `main` deploys `public/` to GitHub Pages
at <https://rishidil.github.io/rrdlabs-site/>, until `rrdlabs.com` is registered.

## Add "LLC" once it's filed

Change `LEGAL_NAME` in `.github/workflows/pages.yml`. The deploy puts it in the About
section, the privacy policy and both footers.

## Once the domain and mailbox exist

- Change both `rel="canonical"` links to `https://rrdlabs.com/`.
- Put `hello@rrdlabs.com` back: Contact and footer in `index.html`, "Your choices" and
  footer in `privacy.html` (and its date).

## Domain

In Settings → Pages, set the custom domain to `rrdlabs.com`. Turn on "Enforce HTTPS"
once the certificate is ready.

Cloudflare DNS records, all set to **DNS only** (grey cloud):

| Type | Name | Content |
|---|---|---|
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |
| AAAA | `@` | `2606:50c0:8000::153` |
| AAAA | `@` | `2606:50c0:8001::153` |
| AAAA | `@` | `2606:50c0:8002::153` |
| AAAA | `@` | `2606:50c0:8003::153` |
| CNAME | `www` | `rishidil.github.io` |

`hello@rrdlabs.com` also needs a mailbox or forwarding, which adds its own MX and TXT records.
