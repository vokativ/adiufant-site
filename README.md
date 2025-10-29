# chronifant.com

Chronifant marketing site + legal pages.

## Deploying to Cloudflare Pages with GitHub

1. Push this repo to GitHub (public or private is fine).
2. In the Cloudflare dashboard:
   - Pages → Create a project → Connect to Git.
   - Pick this repo.
   - Build command: leave empty.
   - Build output directory: `/` (root).
3. After first deploy, go to Pages → Custom domains:
   - Add `chronifant.com` and `www.chronifant.com`.
   - Cloudflare will offer to create the DNS records automatically.
4. In the DNS tab for `chronifant.com`:
   - Make sure MX, SPF (`v=spf1 include:_spf.google.com ~all`), DKIM, DMARC TXT are all present and **DNS only** (no proxy).
5. In SSL/TLS:
   - Set mode to "Full (strict)" once certs are active.
   - Turn on "Always Use HTTPS" and "Automatic HTTPS Rewrites".

When you update HTML and push to `main`, Cloudflare Pages will redeploy automatically.
