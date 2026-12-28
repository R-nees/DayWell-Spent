# DayWell

A lightweight daily planner for building focus and making progress on personal projects. It runs as a static website; no build step or server-side code is needed.

## Run locally

Open `index.html` in a browser. Tasks, focus notes, reflections, appearance choices, and the “Things I won't do” list are saved in that browser's local storage. They do not sync between browsers or devices.

## Publish

### GitHub Pages

1. Create a GitHub repository and upload `index.html`, `favicon.svg`, and this README.
2. In the repository, open **Settings → Pages**.
3. Choose **Deploy from a branch**, select the `main` branch and `/ (root)`, then save.
4. Open the public Pages URL shown in the Pages settings.

### Netlify

1. Import the GitHub repository in Netlify, or use **Add new site → Deploy manually** to upload the project files.
2. Set the publish directory to the project root (`.`). There is no build command.
3. Open the public site URL Netlify provides.

### Google Search Console

Search Console verifies and monitors a site; it does not host or publish it.

1. Publish the site first and open its public URL.
2. Add that URL as a **URL-prefix property** in Search Console, or add your domain as a **Domain property**.
3. Complete Google's ownership verification (DNS verification for a Domain property, or one of Google's offered verification methods for a URL-prefix property).
4. Use **URL Inspection** to request indexing of the published homepage. Indexing is not guaranteed or immediate.

For a single-page site, submitting a sitemap is optional. If you later add more pages, create and submit a sitemap using the final public domain.

## Current scope

This is a front-end MVP. Plans are stored only in the current browser profile; there are no user accounts, cloud backups, or cross-device sync.
