# libimg.github.io

Static landing page for the [libimg](https://github.com/libimg) GitHub organization, served at <https://libimg.github.io/>.

## Structure

Pure static HTML, CSS, and SVG with no build step, JavaScript, or external dependencies:

- `index.html` — landing page linking `libimg`, `mudroom`, and `camera`
- `styles.css` — responsive light/dark styles matching `libimg`
- `favicon.svg` — site icon
- `.github/workflows/pages.yml` — stages the public files into `_site/` and deploys via GitHub Pages on pushes to `main`

## Custom domain

Configure a verified custom domain under **Settings → Pages → Custom domain** (and update `og:url` in `index.html` to match). If a `CNAME` file is added at the repository root, the Pages workflow copies it into `_site/` automatically.
