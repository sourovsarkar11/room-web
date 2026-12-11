# ROOMVERSE — YKSG 3 · Room 1107

Interactive 3D model of Room 1107 with roommate profiles and a live roommate simulation, built with Three.js in a single HTML file.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole website (HTML, CSS and JavaScript in one file) |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |
| `README.md` | This guide |

Three.js loads from the unpkg CDN, so the live site needs an internet connection.

## Publish on GitHub Pages

1. Create a new **public** repository on GitHub (for example `roomverse`).
2. Upload `index.html`, `.nojekyll` and `README.md` to the root of the repository (not inside a folder) and commit.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to *Deploy from a branch*, choose the `main` branch and the `/ (root)` folder, then **Save**.
5. Wait one or two minutes. The site will be live at:
   `https://<your-username>.github.io/<repository-name>/`

## Updating the site

Replace `index.html` in the repository with the new version and commit. GitHub Pages redeploys automatically within a minute or two. If the old version still shows, hard-refresh the page (Ctrl + Shift + R).
