# Car Crash Arena — GitHub Pages site

This folder contains a simple landing page and privacy policy for **Car Crash Arena** by **Leaf and Light Studio**.

## Files

- `index.html` — landing page
- `privacy.html` — privacy policy backup URL (`/privacy.html`)
- `privacy/index.html` — privacy policy clean URL (`/privacy`)
- `assets/` — screenshot/render placeholders

## Correct GitHub Pages URLs

Use this repository name to keep the game name correct in the link:

- Repository name: `car-crash-arena-site`
- Site URL: `https://leafandlight.github.io/car-crash-arena-site/`
- Privacy Policy URL: `https://leafandlight.github.io/car-crash-arena-site/privacy`

## How to publish on GitHub Pages

1. Create or rename the GitHub repository to `car-crash-arena-site`.
2. Upload all files from this folder to the repository root.
3. Go to **Settings → Pages**.
4. Under **Build and deployment**, select:
   - Source: `Deploy from a branch`
   - Branch: `main` / `(root)`
5. Save and wait for GitHub Pages to deploy.
6. Test the URLs above before submitting them in Meta.

## Update screenshots

The landing page currently uses placeholder slots. When you have official images:

1. Add the images to the `assets/` folder.
2. Suggested names:
   - `screenshot_00.png`
   - `screenshot_01.png`
   - `screenshot_02.png`
   - `screenshot_03.png`
   - `screenshot_04.png`
   - `screenshot_05.png`
3. Replace each placeholder block in `index.html` with an `<img>` tag, or ask ChatGPT to update the site after you upload the images.

Example:

```html
<img src="assets/screenshot_00.png" alt="Car Crash Arena gameplay screenshot" />
```

## Meta Store link

The site currently says **Coming soon on Meta Quest**. When the official Meta Store page is available, replace the hero button URL and the Links section text.

## Contact

leafandlightstudio@gmail.com

Last updated: 2026-05-17
