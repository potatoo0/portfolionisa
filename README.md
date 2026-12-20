# portfolionisa

A video editing portfolio of short-form vertical videos made for PUSOKO × GIRI.

Live site: https://potatoo0.github.io/portfolionisa/

## Adding or changing videos
Open `index.html` and edit the `VIDEOS` list near the bottom. Each entry needs:
- `id`: the Google Drive file ID (the part after `/file/d/` in the share link)
- `title`, `tag` (used for the filter buttons), `date`, `desc`

To play on the site, a video must be shared in Drive as **Anyone with the link → Viewer**.

## Thumbnails
Each video has a cover image at `thumbnails/<drive-file-id>.jpg` (540×960). If one is missing, the site falls back to Drive's automatic thumbnail.

## Publishing with GitHub Pages
1. Upload `index.html`, `README.md` and the `thumbnails` folder to the root of this repo.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, then select `main` and `/ (root)`. Click **Save**.
4. After about a minute, the site will be live at https://potatoo0.github.io/portfolionisa/
