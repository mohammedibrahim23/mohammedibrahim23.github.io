# Ibrahim Uddin Mohammed — Portfolio

Static site (HTML/CSS/JS, no build step) for **https://mohammedibrahim23.github.io/**.

## Files
| File | What it is |
|---|---|
| `index.html` | All page content (edit text here) |
| `styles.css` | Colors, layout, animations. Theme colors are at the top under `:root` |
| `script.js` | Splash, typing roles, theme toggle, scroll effects, contact form |
| `assets/headshot.jpg` | **Add your photo here** (square, ~600×600px). Until it exists, an "IM" monogram shows |
| `assets/favicon.svg` | Browser-tab icon |
| `Ibrahim_Uddin_Mohammed_Resume.pdf` | Résumé linked from the nav (phone number removed) |

## Deploy at the root address (no `/PUBLIC/`)
GitHub serves `https://<username>.github.io/` from a repo named exactly `<username>.github.io`.

1. On GitHub, create a new **public** repo named **`mohammedibrahim23.github.io`**.
2. Upload everything **inside** this `site/` folder (not the folder itself) to the repo root,
   either with **Add file → Upload files**, or from a terminal:
   ```bash
   cd /Users/Resume/site
   git init -b main
   git add .
   git commit -m "New portfolio site"
   git remote add origin https://github.com/mohammedibrahim23/mohammedibrahim23.github.io.git
   git push -u origin main
   ```
3. Repo **Settings → Pages** → Source: *Deploy from a branch* → Branch: `main`, folder `/ (root)` → Save.
4. Wait 1–2 minutes and open https://mohammedibrahim23.github.io/

## Old `/PUBLIC/` link
Anyone with the old link can be forwarded automatically. Replace `PUBLIC/index.html` in the old repo with:
```html
<!DOCTYPE html><meta http-equiv="refresh" content="0; url=https://mohammedibrahim23.github.io/"><link rel="canonical" href="https://mohammedibrahim23.github.io/">
```
(Or delete the old repo once you no longer need it.)

## Preview locally
```bash
python3 -m http.server 8765 --directory /Users/Resume/site
```
Then open http://localhost:8765
