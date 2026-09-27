# mozeworks.com — GitHub Pages setup

## 1. Push this to a repo
```
git init
git add .
git commit -m "New site"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```

## 2. Turn on GitHub Pages
In the repo: Settings → Pages → Source → Deploy from branch → `main` / `root`. Save.
Your site will be live at `https://<your-username>.github.io/<repo-name>/` within a couple minutes.

## 3. Point mozeworks.com at it
The `CNAME` file in this repo already has `mozeworks.com` in it, that's what tells GitHub Pages which custom domain to serve.

At your DNS provider (wherever mozeworks.com is currently registered/managed):
- For the root domain (`mozeworks.com`), add four **A records** pointing to GitHub's IPs:
  ```
  185.199.108.153
  185.199.109.153
  185.199.110.153
  185.199.111.153
  ```
- For `www.mozeworks.com`, add a **CNAME record** pointing to `<your-username>.github.io`.

Then in the repo's Settings → Pages, enter `mozeworks.com` as the custom domain and check "Enforce HTTPS" once it's available (can take a few minutes to a few hours after DNS propagates).

## 4. If the domain is currently pointed at Duda
You'll need to remove/release it from Duda's side first (site Settings → Site Domain), or the DNS change alone may not fully take since Duda's records would still be in place. No need to touch anything else in Duda, your old site there can just sit unpublished or stay as a backup.

## Notes
- This is a single self-contained `index.html` — no build step, no dependencies to install.
- Fonts load from Google Fonts (Space Grotesk, Inter, JetBrains Mono) via CDN link in the `<head>`.
- Edit copy or colors directly in `index.html` — CSS variables at the top of the `<style>` block control the palette.
