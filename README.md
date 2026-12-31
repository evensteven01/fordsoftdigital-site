# fordsoftdigital-site

The Fordsoft Digital LLC website, [fordsoftdigital.com](https://fordsoftdigital.com). It is the company's only website: every public page for every app lives here.

Static HTML served by GitHub Pages from `main`. No build step and no dependencies.

| Path | Page |
|---|---|
| `/` | Company home page and contact |
| `/budget/` | Beta-recruitment page for the budget app ([budget-app-mobile#67](https://github.com/evensteven01/budget-app-mobile/issues/67)). Its "Apply" button links out to a Google Form. |

Planned: privacy policy ([#52](https://github.com/evensteven01/budget-app-mobile/issues/52)) and support page ([#53](https://github.com/evensteven01/budget-app-mobile/issues/53)). Site scope and decisions: [budget-app-mobile#114](https://github.com/evensteven01/budget-app-mobile/issues/114).

## Working here

- Issues are filed on the app's main repo (for example `budget-app-mobile`), not here. A PR here closes one with `Fixes evensteven01/budget-app-mobile#<n>`.
- Board: [Fordsoft Development](https://github.com/users/evensteven01/projects/5).
- Branch and open a PR for every change; never push straight to `main`. Merging to `main` redeploys the site.
- The domain is registered at Squarespace Domains, with DNS pointed at GitHub Pages (see `CNAME`). Leave the Google Workspace email records alone when changing DNS.
- The budget app's name isn't final ([#47](https://github.com/evensteven01/budget-app-mobile/issues/47)), so the pages call it "a pay-period budgeting app" and never show the working name. When the name is locked, add it in `budget/index.html` (`<title>`, `og:title`, the footer) and on the home page's app card.
- Every page links `/favicon.svg` and has link-preview (`og:`) tags, so links posted on Reddit, Discord or Facebook show a proper title and description. Keep them in sync when the page's headline changes.
