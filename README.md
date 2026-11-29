# Cost Calc

A server pricing calculator: pick cores, RAM, storage type and size,
bandwidth, backups and extras, set a profit margin and annual discount, and it
shows the raw monthly cost, each line item, and a client-ready monthly and
annual price. It's a single static page (`index.html` with its CSS and
JavaScript inline, no build step).

This repository was split out of
[coolguy1333/WebDesign](https://github.com/coolguy1333/WebDesign) (its
`CostCalc` folder) with its history.

## Deploy with WebManager

The site can be hosted by [WebManager](https://github.com/coolguy1333/WebManager):

1. In WebManager, press **New site** and paste
   `https://github.com/coolguy1333/Cost-Calc.git` (branch `main`).
2. WebManager finds `index.html` at the repository root; keep that as the
   folder to deploy.
3. Name the site and pick its subdomain and domain (**More options** has the
   bare domain and extra domains).
4. Deploy.
5. Under **Sources**, choose whether new commits on `main` wait for
   **Approve update** or install automatically.

To preview locally, open `index.html` in a browser.

## Releases

Versions (`vMAJOR.MINOR.PATCH`) and GitHub releases are made automatically by
[release-please](https://github.com/googleapis/release-please):

- Start every commit message and PR title with `fix:` (raises PATCH) or `feat:`
  (raises MINOR); use `feat!:` or a `BREAKING CHANGE:` footer for a breaking
  change (raises MAJOR). `docs:`, `chore:`, `refactor:`, `test:`, `ci:`,
  `perf:` and `build:` are allowed too but don't make a release. Start the text
  after the colon with a lowercase letter.
- Merge PRs with a merge commit, not squash (squash merging is turned off).
  Every commit on the branch reaches main as written, so a check makes sure
  each one follows the rules above.
- After each merge to main, release-please opens or updates one release PR
  with the next version and changelog. Merge that PR when you want to ship: it
  updates `VERSION` and `CHANGELOG.md`, tags `vX.Y.Z` and publishes the GitHub
  release. Don't push tags or create releases by hand.

## License

[PolyForm Noncommercial 1.0.0](LICENSE). Selling this site or using it for any
commercial purpose needs prior written permission; see the Required Notice at
the top of `LICENSE`.
