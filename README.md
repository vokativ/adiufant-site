# adiufant.com

Adiufant marketing site and legal pages. Plain HTML, inline CSS and browser JavaScript; no build step, framework or production dependencies.

## Local preview

```sh
python3 -m http.server 4173 --bind 127.0.0.1
```

Open http://127.0.0.1:4173/.

## Homepage experience

The homepage includes three interactive examples: the app’s actual Willow Park flyer, a birthday invitation and a lunch chat. Visitors can reveal a sample event, check preparation tasks, inspect the source and simulate saving. All examples are authored locally; the site does not process uploads, call AI services or connect to a calendar. Demo state resets on reload.

The app download links, beta testing page and legal pages remain available. Motion is user-triggered and respects reduced-motion settings.

## Hosting

The site works on GitHub Pages as-is: serve the repository root through the existing Pages workflow. No hosting migration is needed for these interactions. Local changes are published only when pushed through the configured deployment workflow.

Cloudflare Pages remains an alternative: connect the repository, leave the build command empty and use `/` as the output directory. Custom domains and mail DNS records should be managed through the existing domain configuration.

## Design and examples

Orchard Club is the selected site theme.

The logo is the existing Adiufant elephant asset copied from the app’s Google Play release assets. It is used in the header, footer, favicon and structured organization metadata.

On mobile, a compact introduction leads directly into the example. Privacy Policy, Terms, Account Deletion and Beta Testers appear first in the footer. Existing support and privacy emails are secondary below the legal links.

The school flyer reveals two events from one of the app’s 60 verified extraction variants. Birthday and lunch examples demonstrate implicit preparation, with source and suggestion labels. See [example provenance](docs/design/example-sources.md). All legal and beta subpages use the selected Orchard theme.
