# pages

Static pages hosted via **GitHub Pages** for zetbrush.ai apps (privacy policies,
terms, etc.). This repo is **public** (GitHub Pages requires it on the Free plan),
but it contains only published legal/informational pages — no app source code.

Live root: https://zetbrush.github.io/pages/

## Structure

One folder per page; each folder has an `index.html` and gets its own clean URL:

```
pages/
  index.html                  -> https://zetbrush.github.io/pages/
  popreef-privacy/index.html  -> https://zetbrush.github.io/pages/popreef-privacy/
```

## Add a new page

1. Create a folder, e.g. `myapp-privacy/`, with an `index.html` inside it.
2. (Optional) add a link to it in the root `index.html`.
3. Commit and push to `main`:
   ```bash
   git add . && git commit -m "add myapp privacy policy" && git push
   ```
4. It goes live at `https://zetbrush.github.io/pages/myapp-privacy/` within ~1 minute.

## Pages configuration

GitHub Pages → Source: **Deploy from a branch**, Branch **main**, Folder **/ (root)**.
