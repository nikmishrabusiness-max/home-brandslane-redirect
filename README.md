# home.brandslane.co → www.brandslane.co

home.brandslane.co was the Framer site (plan cancelled, expired 25 Nov 2026). The site now lives at
www.brandslane.co (repo `brandslane-www`). This repo only redirects old home.brandslane.co links, keeping the
path, query string and #anchor.

- `/`, `/book-a-call`, `/thank-you`, `/v2` → 200 page with canonical + instant meta refresh + JS redirect
  (Google treats an instant meta refresh as a permanent redirect).
- Any other path → `404.html`, same JS redirect to the same path on www.

DNS (GoDaddy): `home` CNAME → `nikmishrabusiness-max.github.io`.
