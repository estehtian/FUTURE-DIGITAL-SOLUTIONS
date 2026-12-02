# FUTURE DIGITAL SOLUTIONS

**Digital Solutions to Grow Your Business.**  
**Solusi Digital untuk Mengembangkan Bisnis Anda.**

Starter website bilingual (Indonesia/English), responsive, futuristic neon styling, lightweight animations, and GitHub Pages-compatible static files.

## 1. Project structure

```text
FUTURE-DIGITAL-SOLUTIONS/
├── index.html
├── pages/
│   ├── about.html
│   ├── services.html
│   ├── pricing.html
│   ├── portfolio.html
│   ├── contact.html
│   ├── privacy.html
│   └── terms.html
├── assets/
│   ├── css/style.css
│   ├── js/config.js
│   ├── js/main.js
│   └── img/favicon.svg
├── docs/
│   ├── SECURITY.md
│   ├── DEPLOYMENT.md
│   └── LAUNCH-CHECKLIST.md
└── .github/workflows/pages.yml
```

## 2. Import to GitHub

1. Create a public repository, for example `future-digital-solutions`.
2. Extract this ZIP on your computer.
3. Open the repository on GitHub → **Add file** → **Upload files**.
4. Upload the contents of this folder (upload `index.html` and the folders, not the outer ZIP).
5. Commit to `main`.
6. Open **Settings → Pages**. Select **Deploy from a branch**, branch `main`, folder `/ (root)`, then Save.
7. Wait for the Pages deployment to finish. Open the URL shown in Settings → Pages.

The included GitHub Actions workflow can also deploy Pages. If you use that workflow, enable **Settings → Pages → Build and deployment → Source: GitHub Actions**.

## 3. Configure contact details

Edit `assets/js/config.js` in GitHub's web editor:

- `whatsappNumber`: international format digits only, e.g. `62812...` (no plus sign).
- `contactEmail`: a public business email address.
- `orderWebhookUrl`: optional HTTPS endpoint you own and have secured.

Do not add private API keys, passwords, access tokens, or database credentials to this file. It is public to every site visitor.

## 4. Important current limitations

This is a static website package. It does **not** include a real database, private customer dashboard, user authentication, payment processing, AI model connection, or automatic TikTok publishing. The contact form only routes to the configured WhatsApp/email or an explicitly configured HTTPS webhook. A static front end cannot safely protect private secrets or enforce user permissions.

See `docs/SECURITY.md` before collecting customer data or enabling integrations.
