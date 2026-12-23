# TikTok Bulk Extractor — website starter

This folder contains a static front-end prototype. It can be hosted for free on GitHub Pages, Netlify, or Cloudflare Pages.

## Important
The page is **not a live TikTok scraper**. It validates profile URLs, estimates job size, and downloads a CSV template. Live extraction requires a server-side backend and a lawful/authorized data source. A static browser page cannot safely hold provider credentials or reliably fetch TikTok profile metrics by itself.

## Deploy for free (GitHub Pages)
1. Create a GitHub repository.
2. Upload `index.html` to the repository root.
3. Open Settings → Pages.
4. Under Build and deployment, select Deploy from a branch, choose `main` and `/ (root)`, then Save.
5. Open the Pages URL GitHub provides.

## To make extraction live
Add a backend endpoint that accepts profile URLs and video limit, retrieves permitted public metadata, and returns rows with:
`TikTok Profile URL, Video URL, Views, Comments, Likes, Shares, Upload Date`.
Do not put API keys in `index.html`. Add authentication, rate limits, error handling, and respect TikTok/provider terms.
