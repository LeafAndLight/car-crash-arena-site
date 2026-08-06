# Car Crash Arena — GitHub Pages site

Static landing page, Privacy Policy, Data Deletion instructions, and security contact for **Car Crash Arena** by **Leaf and Light Studio**.

## Public URLs

- Site: `https://leafandlight.github.io/car-crash-arena-site/`
- Privacy Policy: `https://leafandlight.github.io/car-crash-arena-site/privacy/`
- Data Deletion: `https://leafandlight.github.io/car-crash-arena-site/data-deletion/`
- Security contact: `https://leafandlight.github.io/car-crash-arena-site/.well-known/security.txt`

## Important alignment assumptions

This version matches the August 6, 2026 static code audit and assumes the companion project fix has been applied:

- Global and Friends leaderboards remain enabled.
- The Game uses Meta Horizon User ID and display name, but not profile images.
- The log containing the raw Meta Horizon User ID has been removed or masked.
- Any `SystemInfo.deviceUniqueIdentifier` identity fallback has been replaced with a random local installation ID stored only in app data.
- No app secret or user access token is embedded in the client.

Do not publish this site before confirming those code changes.

## Publish with GitHub Pages

1. Replace the contents of the `car-crash-arena-site` repository with the contents of this folder.
2. Commit and push to the repository's `main` branch.
3. In GitHub, open **Settings → Pages** and confirm **Deploy from a branch**, branch `main`, folder `/ (root)`.
4. Wait for deployment, then open the public Site, Privacy Policy, Data Deletion page, and security.txt in a private/signed-out browser.
5. Confirm the privacy URL remains exactly `https://leafandlight.github.io/car-crash-arena-site/privacy/`.
6. If the URL did not change, no Meta metadata URL change is needed; publish the updated site first, then resubmit the DUC.

## DUC features that match this site and implementation

- User ID
- User Profile — used for the Meta Horizon display name, not a profile image
- Followers — required by Meta for the Friends/followers leaderboard use case

Contact: `leafandlightstudio@gmail.com`

Last updated: 2026-08-06
