# seb.how

The homepage of [seb.how](https://seb.how): an index of everything Seb makes.

- `public/` is the whole site: plain HTML and CSS, no build step. `index.html` is the homepage; adding a project means one row in its list and one entry in the small `P` table at the bottom.
- `wrangler.jsonc` tells Cloudflare how to serve it. Pushing to `main` deploys it.
- Each project lives in its own repo and claims its own path (Illegal Gun Parts: [Seb5501/seb-igp](https://github.com/Seb5501/seb-igp) at `seb.how/igp`).
- `docs/handbook.md` is the shared handbook for all of Seb's projects, written mostly for the Claude threads that build them: where to start, how we work, where everything is, accounts, conventions and the decision log. `docs/history.md` keeps its older log entries and finished plans.

Fonts: Space Grotesk and JetBrains Mono, served from this site (SIL Open Font License; licences in `public/fonts/`).
