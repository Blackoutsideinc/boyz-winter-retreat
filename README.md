# Boyz Winter Retreat 2026

Static website for the Boyz Winter Retreat (Brothers with the Land, a program of Black Outside, Inc., with Boyz N The Wood), December 18–21, 2026 at Camp TexLake. Participants use it as their schedule, packing list and registration hub.

## Files
- `index.html`: the whole page (styles and scripts are inside it)
- `images/`: every photo and logo the page uses
- `.nojekyll`: tells GitHub Pages to serve the files as they are

## Publish on GitHub Pages
1. Go to Settings → Pages. Under "Build and deployment", set Source to "Deploy from a branch", choose the `main` branch and the `/ (root)` folder, then Save.
2. After a minute or two the site is live at `https://blackoutsideinc.github.io/boyz-winter-retreat/`.

## Editing
Open `index.html` on GitHub and click the pencil icon.

- **Registration links:** near the bottom of the file, look for `EDIT THESE`. Paste the participant form link into `PARTICIPANT_REGISTRATION_LINK` and the mentor form link into `MENTOR_SIGNUP_LINK`. Until they're filled in, the buttons open an email to kendall@blackoutside.org.
- **Colleges:** add or remove lines in the `COLLEGES` list in the same spot.
- **Everything else** (schedule, packing list, facilitators) is written straight into the page, so search for the text you want to change.
- **Photos:** upload a new file into `images/` and point the matching `<img src="images/...">` at it.

## Putting it on blackoutside.org
- **Link or button:** link to the GitHub Pages address from the Black Outside site.
- **Subdomain** (for example `retreat.blackoutside.org`): in Settings → Pages, enter the subdomain under "Custom domain", then add a CNAME record at your domain host pointing `retreat` to `blackoutsideinc.github.io`.
- **Embed:** paste the page into a page on your website builder with an embed block: `<iframe src="https://blackoutsideinc.github.io/boyz-winter-retreat/" style="width:100%;height:100vh;border:0"></iframe>`.
