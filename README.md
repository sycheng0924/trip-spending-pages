# Trip Spending pages

Support, privacy and invite-join pages for the Trip Spending app, served by GitHub Pages at
https://trip.jsvk.co.uk/. Edit the pages here.

- `.well-known/apple-app-site-association` and `.well-known/assetlinks.json` let invite links open the app.
  Keep them, and keep `.nojekyll` so GitHub Pages serves that folder.
- `join/` is the page an invite link shows when the app isn't installed (or is older than 1.5.1).

The old address https://trip.sycheng.com/ is the frozen repo `trip-spending-app`: it keeps the same `.well-known`
files for older app versions and redirects everything else here. Don't edit pages there.
