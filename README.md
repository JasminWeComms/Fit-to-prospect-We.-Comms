# Fit to Pursue

Before you swipe: score a prospect with the We. Fit to Pursue methodology.

A small web app with no build step and no backend. It works on phones and laptops, can be installed to a home screen or desktop like a normal app, and keeps working offline once it has been opened.

## What's in this folder

| File | What it does |
|---|---|
| `index.html` | The whole app: scoring questions, chemistry meter, result card and HubSpot summary |
| `manifest.webmanifest` | Tells phones and browsers the app's name, colours and icon so it can be installed |
| `sw.js` | Lets the app open without a connection after the first visit |
| `icons/` | The We. app icons |

## Put it on GitHub and publish it

1. Sign in to GitHub and create a new repository, for example `fit-to-pursue`. If the methodology shouldn't be public, make it **Private** (see the note on visibility below).
2. On the new repository's page, click **uploading an existing file**. Drag in everything from this folder (`index.html`, `manifest.webmanifest`, `sw.js`, `README.md` and the `icons` folder), then click **Commit changes**.
3. Go to **Settings → Pages**. Under **Build and deployment**, set **Source** to *Deploy from a branch*, choose the `main` branch and the `/ (root)` folder, then click **Save**.
4. After a minute or two, the page shows your app's address, something like `https://your-org.github.io/fit-to-pursue/`. Share that link with the team.

### A note on visibility

On a free GitHub account, Pages only works with public repositories. Paid plans can publish a Pages site from a private repository, but the site itself is still public, so anyone with the link could open the app. Only organisations on GitHub Enterprise Cloud can restrict a Pages site to their own members (Settings → Pages → Visibility). If the scoring criteria need to stay internal, check this with whoever manages your GitHub before sharing the link.

## Install it as an app

Once the team has the link:

- **iPhone or iPad (Safari):** open the link, tap Share, then **Add to Home Screen**.
- **Android (Chrome):** open the link, tap the ⋮ menu, then **Install app** or **Add to Home screen**.
- **Laptop (Chrome or Edge):** open the link and click the install icon at the right of the address bar.

It then opens in its own window with the We. icon.

## Updating the app

1. Edit `index.html`, or upload a new version of it to the repository.
2. Open `sw.js`, change `ftp-v1` to `ftp-v2` (then `ftp-v3` next time, and so on), and commit.
3. People get the new version the next time they open the app while online.

## Privacy

Nothing is sent anywhere. A half-finished scorecard is saved only in the browser of the person using it. The heart button copies a summary to the clipboard so it can be pasted into HubSpot.
