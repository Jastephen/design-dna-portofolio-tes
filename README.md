# Jason Jonathan — Product Design Portfolio

Static HTML portfolio exported from Google Stitch and prepared for GitHub + Vercel.

## Pages

- `index.html` — Home page
- `works.html` — Works page
- `design-dna.html` — Design DNA page
- `about.html` — About page

## Preview locally

Open `index.html` in a browser. For the most reliable local preview, run a simple static server from this folder, for example:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deploy with GitHub and Vercel

1. Extract this ZIP file.
2. Create a new repository on GitHub.
3. Upload the **contents** of this folder to the repository root (the four HTML files and this README).
4. In Vercel, choose **Add New → Project** and import that GitHub repository.
5. Select **Other** as the framework if Vercel asks. No build command is required for this static HTML site; leave the output directory at the default/root setting.
6. Click **Deploy**.

The site uses normal links between the four HTML files, so navigation works without a JavaScript router.

## Image note

The HTML files reference the image URLs exported by Google Stitch (`lh3.googleusercontent.com`). Those image assets are not embedded in the HTML files or included as local files in this ZIP. They should load while those source URLs remain publicly available and reachable. For a more reliable long-term deployment, download the original images, put them in an `assets` folder, and update the corresponding `img src` paths.

## Before publishing

Please review the wording in the About and Works pages for any generated descriptions or specifications that may need correction. The page content has been kept as supplied; only page navigation and document titles were adjusted for deployment.
