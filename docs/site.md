# seb.how: hosting, domain, money, look

Part of the handbook (`docs/handbook.md`), in a file of its own since 26 Dec 2026 because only work on the site needs it. Accounts and costs a year: the handbook, "Accounts and ownership".

## Hosting plan
- **Live (2026-12-11):** Cloudflare serves seb.how (repo seb-how) and seb.how/igp (repo seb-igp), each deployed by Workers Builds on every push to `main`. Vercel only redirects the old game address (it serves a repo's `public/` folder automatically when one exists, which briefly broke the old link before the redirect).
- **How it's wired (set up 2026-12-11):** the homepage repo is a Cloudflare Worker named `seb-how` that serves `public/` on the custom domain seb.how. Each project is its own Worker with a route for its path (the game: Worker `seb-igp`, route `seb.how/igp*`); a route beats the custom domain on its path. A project's files sit in folders that mirror its path (the game's are in `public/igp/`). Settings live in each repo's `wrangler.jsonc`; Cloudflare's Workers Builds deploys on every push to `main`.
- **Adding a project:** new repo `seb-<name>` with its files under `public/<name>/`, a `wrangler.jsonc` with route `seb.how/<name>*`, connect it in Cloudflare; then add a row and a preview entry to the homepage's `index.html`.
- **Costs:** requests to static files are free and unlimited on Cloudflare, and HTTPS is free (.how doesn't force it like .dev, hence Always Use HTTPS below).
- **Multiplayer services:** Cloudflare Durable Objects for rooms (one object per game room; the Workers Free plan includes 100,000 requests a day, the $5/month plan when needed). The game's leaderboards are one more Durable Object (`Board`, SQLite), on the same plan: one for the demo (seb.how and itch.io together), one for the first daily, one for tries in the lab. Cloudflare TURN for the relay, added after the first friend test (2026-12-12): first 1,000 GB a month free, then $0.05/GB.
- **www.seb.how (live 2026-12-13):** a proxied DNS record `A www 192.0.2.1` (a placeholder address; the rule answers first) plus the redirect rule "www.seb.how to seb.how" (Rules > Redirect Rules, from the "Redirect from WWW to root" template): `http*://www.*` → `https://${2}`, 301, query string kept, so http and https both land on https://seb.how with the same path and invite code. Cloudflare warns the rule "may not apply" because its check misreads the pattern; it works (checked with curl).
- **Always Use HTTPS (on since 2026-12-13):** SSL/TLS > Edge Certificates. Every http request to seb.how and its subdomains moves to https, keeping the path and query (checked in Chrome: http://seb.how/igp/?room=TEST landed on https://seb.how/igp/?room=TEST). No loop risk: the Workers don't redirect to https themselves. HSTS is still off.
- **Protection from day one:** spending limits and alerts on every paid service; short-lived relay passwords per game; rate limits on creating rooms.

## If it ever makes money (direction agreed 2026-12-11; not a goal, see the handbook's About Seb)
- Free web version on seb.how to build an audience; ads or a game portal for reach later. The demo is made for itch.io too.
- A paid Steam version with more content once the game is solid; the web version becomes its demo. Online co-op is a selling point. (Seb's direction since 22 Dec: a proper full game for Steam, today's public page as its free demo; the plan is seb-igp's `docs/design/full-game.md`.)
- Avoid deals that would make the web version exclusive to one portal while seb.how is the main home.

## Domain and trademark rules (seb.how)
"SEB" is a trademark of Skandinaviska Enskilda Banken (Swedish bank), registered for insurance and financial services (class 36) and for scientific/technological services including design and development of computer hardware and software (class 42). Registering seb.how showed the standard Trademark Clearinghouse notice; Seb accepted it on 2026-12-11, and the bank's brand-protection agent (CSC) gets notified of the registration. That alone changes nothing.
Under the domain dispute rules (UDRP) a brand must prove all three: same/confusingly similar name, no rights or legitimate interest on our side, and bad-faith registration and use. Being commonly known as Seb and making legitimate, noncommercial or fair use are recognised legitimate interests. Risk judged low, not zero; worst realistic case is losing the domain (and its links), not money. To keep it that way:
- Nothing to do with money, banking or insurance; no pages asking for passwords or payments; no `/login`, `/account`, `/pay`, `/bank` paths.
- Nothing resembling the bank's logo or look.
- Make it obviously personal: the homepage says who Seb is; use "Seb" consistently (GitHub, social accounts).
- Never offer to sell the domain to them; never park it with ads.
- If they ever get in touch: reply politely, don't ignore it, bring the message to a session, consider a lawyer if it gets serious.

## Look and feel (seb.how)
- Dark index, picked by Seb from three directions on 2026-12-11 (design canvas: https://claude.ai/artifact/BBQWaWcWqA8LN54ET46fpd). Seb's edits: no intro line under the wordmark; each project's description sits in the preview panel under its screenshot; the meta line (number · demo or version · controls) sits above the screenshot. The game's picture (`public/img/igp.webp`) shows its three characters under the neon name, like the itch.io cover, because a real screenshot is too small to read there. `make_front_page.py`, beside `make_cover.py` in the project's files (`igp-itch/demo/cover-tools/`), makes it again after a change of looks. Its text stands twice in `index.html`, in the page and in the script, and both must say the same.
- Colours: background #0E0F12, text #EDEEF0, muted #A3A7B0, lines #2A2D34, accent yellow #F3C544, "playable" green #7FD69B.
- Fonts: Space Grotesk (headings, text) and JetBrains Mono (labels), both served from seb.how itself (SIL Open Font License), not from Google: faster, and visitors' browsers don't contact Google.
- Every page has a share preview (title, line, 1200×630 picture) so links look good in chats.
- A project's "How" button stays dimmed until its "how I made it" page exists.
