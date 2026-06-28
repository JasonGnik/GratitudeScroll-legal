# Gratitude Scroll — Legal Site (GitHub Pages)

Three static pages, no build step, branded to the app. Deploy free on GitHub Pages.

```
legal-site/
├── index.html     → landing + support email
├── privacy.html   → Privacy Policy
└── terms.html     → Terms of Service
```

## Deploy on GitHub Pages (5 minutes)

1. Create a new public repo, e.g. `gratitude-scroll-legal`.
2. Upload the three `.html` files to the repo root (drag-and-drop in the GitHub web UI is fine).
3. Repo **Settings → Pages**. Under "Build and deployment": Source = **Deploy from a branch**,
   Branch = **main**, Folder = **/ (root)**. Save.
4. Wait ~1 minute. Your site is live at:
   - `https://<username>.github.io/gratitude-scroll-legal/`
   - `.../privacy.html`
   - `.../terms.html`

## Use a custom domain (recommended — matches the App Store copy)

The ASO description references `https://gratitudescroll.app/privacy` and `/terms`. To use that:

1. Buy `gratitudescroll.app` (Cloudflare/Namecheap/etc.).
2. In the repo, **Settings → Pages → Custom domain** = `gratitudescroll.app`, save (this writes
   a `CNAME` file).
3. At your DNS provider, add the GitHub Pages records:
   - Four `A` records for the apex → `185.199.108.153`, `185.199.109.153`,
     `185.199.110.153`, `185.199.111.153`
   - (or a `CNAME` for `www` → `<username>.github.io`)
4. Enable **Enforce HTTPS** once the cert provisions.
5. **Rename the files** so the URLs are clean (no `.html`): either rename to
   `privacy/index.html` and `terms/index.html`, giving `/privacy` and `/terms`, **or** just
   update the App Store URLs to `.../privacy.html` and `.../terms.html` to match what you deploy.

   > If you don't buy the domain, simply put your real `github.io` URLs into the App Store
   > Connect Privacy Policy field and the description — they work fine for review.

## Before you submit — replace these placeholders

- [x] **Support email:** set to `jasonkingprod@gmail.com` across all three files.
- [x] **Governing law:** `terms.html` §11 set to the State of Wisconsin, United States.
- [ ] **Company name:** currently "Gratitude Scroll." If you have a registered LLC/business
      entity, swap it in for legal accuracy.
- [ ] Confirm the **Supabase onboarding data** description in `privacy.html` §3 matches what the
      build session actually sends (adjust the list of fields if needed).
