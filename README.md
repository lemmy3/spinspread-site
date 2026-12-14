# SpinSpread — spinspread.com

Single-page English site for **SpinSpread**, the Japan growth studio of lemmy Inc.
(TikTok / UGC growth for overseas consumer apps entering Japan).

- Live: https://spinspread.com (GitHub Pages, custom domain via the `CNAME` file)
- Mirror: https://lemmy3.github.io/spinspread-site/ (redirects to the custom domain)
- Files: `index.html` (all markup, CSS and JS inline, no external requests), `404.html`
- DNS for spinspread.com is managed in InboxKit (Cloudflare nameservers): apex `A` → GitHub Pages IPs, `www` `CNAME` → `lemmy3.github.io`. Mail records (MX / SPF / DKIM / DMARC) are separate and must not be touched.

## Editing

Edit `index.html`, commit, and push to `main`; GitHub Pages redeploys in about a minute.

```bash
git clone https://github.com/lemmy3/spinspread-site.git
# edit index.html
git commit -am "Update copy" && git push
```

## Content rules

- No past agency work, client names or logos (Retro / NewMatch etc. are intentionally absent).
- No invented metrics, testimonials or client counts.
- Contact addresses: `ikuta.ysk@lemmyinc.com`, `ava@spinspread.com`.
