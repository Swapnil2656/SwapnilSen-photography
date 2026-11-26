# Swapnil Sen — Photography Portfolio

Static website: `index.html`, `data/photos.json`, `images/`, `og.jpg`, `favicon.svg`. No build step.

## How the photos work

All photo details (title, category, image file, shot data, order) live in **`data/photos.json`**.
`index.html` loads that file when the page opens, so adding or removing photos never means editing the page code.

## Managing photos: the Darkroom (private)

`darkroom.html` is a private admin page. It is not linked from the site and asks search engines not to index it.
It shows nothing until you unlock it with a GitHub token that can push to this repo, so anyone else who finds it only sees a locked box.

From the Darkroom you can:
- add photos (drag and drop). They are resized to 1600 px and re-saved as JPEG, which **removes location (GPS) data**; ISO, shutter, aperture, phone and date are kept for the hover info.
- remove photos, rename them, change their category and reorder them.
- publish everything as **one commit** to `main`. Your host then redeploys the site.

### One-time setup: create your token
1. GitHub → Settings → Developer settings → Personal access tokens → **Fine-grained tokens** → Generate new token.
2. Repository access: **Only select repositories** → `swapnilsen-photography`.
3. Permissions → Repository permissions → **Contents: Read and write**. Nothing else.
4. Set an expiry (e.g. 90 days), generate, and copy the token.

### Using it
1. Open `https://<your-site>/darkroom.html`.
2. Paste the token and click **Unlock**. Tick "Remember on this device" only on your own computer.
3. Make your changes, then click **Publish changes**.
4. Click **Lock** when you're done on a shared computer.

Never commit the token or share it. If it leaks, delete it in GitHub settings and create a new one.

Notes:
- iPhone HEIC files only open in Safari; in other browsers export them as JPEG first.
- The Darkroom edits the Contact sheet photos. The hero slideshow and the Fest nights strip are set in the `hero` and `story` lists in `data/photos.json`.
- If the site files live at the repo root instead of `swapnil-portfolio/`, clear the "Site folder" box on the unlock screen.

## Preview locally
Because the page loads `data/photos.json`, open it through a small local server rather than double-clicking:

```
cd swapnil-portfolio
python3 -m http.server 8000
```
Then visit http://localhost:8000.

## Deploy
- **Netlify:** connect this repo, set the base directory to `swapnil-portfolio`. It redeploys on every push, including Darkroom commits.
- **Vercel:** import the repo, set the root directory to `swapnil-portfolio`, framework preset "Other".
- **GitHub Pages:** Pages can only publish from the repo root or `/docs`, so move these files to the root (or into `docs/`) first.
