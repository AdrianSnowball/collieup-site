# collieup.com

The website for Collie Up!, as plain HTML and CSS for GitHub Pages. There is no build step.

- Preview: `npx serve .` in this folder. Opening the files directly does not work, because links start at `/`.
- Publish: push to a public GitHub repository, then Settings > Pages > Deploy from a branch > `main`, `/ (root)`.
  `CNAME` sets the domain to collieup.com. Turn on Enforce HTTPS once it is offered.
- The header and footer are repeated in every page, so change them in all five.
- The support email address is on the support, privacy and terms pages. Change it in all three.
- Art comes from the game's repository. Fonts are Lilita One and Nunito, under the licences in `fonts/`.

## When the game changes

- On release, swap "Coming soon" in `index.html` for the store link in the comment beside it.
- Update `privacy/index.html` before releasing anything that collects or sends data, such as adverts, analytics,
  accounts, or cloud saves. It must also match the Data safety form in Play Console.
