# seb.how handbook

The shared reference for everything Seb builds: the website, the game, and every project after it.
Every work session starts by reading this. Decisions get added to the log at the bottom, with dates.
The master copy lives in the `seb-how` repo at `docs/handbook.md`; the claude.ai project keeps a copy in its files (`knowledge/claude/seb-dev-handbook.md`) so every thread can read it straight away. Update both together (see Docs and memory).
Project-specific details live in each project's own design doc (see Projects).

## Principles
- **Build for later, ship for now.** Each choice should still work with more projects, more players, more people working on it, and things being shared publicly. When a cheap choice now would be expensive to undo later (a URL people share, an account owner, a data format), take the durable option.
- **One place for each fact.** Shared things (accounts, domains, hosting, conventions, decisions) live here. Project things live in that project's doc. Code lives in GitHub.
- **Everything reproducible.** Settings that can live in a repo (routing, build config, redirects) live in the repo, not only in a dashboard.
- **Write decisions down** with the date and the reason, so nobody has to rediscover why.

## About Seb, and how we work together (from Seb, 2026-12-11)
- **Goals, in order:** learn, have fun, share what he makes with his friends. Money is welcome if it happens, but it is not the aim. So: prefer free tiers and simple setups, make things easy to share (links, invites), and favour what's fun to build and play over what would monetise best.
- **Open-minded:** always recommend a better way when there is one, even if it changes his plan, and say why. Point out Claude features that would do something better.
- **Learning:** explain the why behind choices as we go, not only the what. New concepts get a short plain explanation the first time they come up.
- **Transparency:** say what's certain and what's a guess, what something costs, what Claude can't do or can't see, and the trade-offs of each option.
- **Conversation and questions:** ask when a decision is his to make; questions are welcome, not a nuisance. Keep notes (this handbook, the decision log, design docs) up to date as we go.
- **Critical thinking, all the way through (Seb, 2026-12-15):** nothing gets added just because it was planned or asked for: everything needs a meaning. Question each piece (does it fit, does it repeat something we have, would it work better as something else) and say so when something seems off; Seb is always open to changes. No lazy shortcuts: we're doing this for love of the game.

## The map
| Address | What | Repo | Status |
|---|---|---|---|
| seb.how | Homepage: a dark numbered index of all projects with a preview panel; seb.how/about/ about Seb; www.seb.how redirects here | Seb5501/seb-how | Live since 2026-12-11; about page since 2026-12-13 |
| seb.how/igp | Illegal Gun Parts (top-down shooter, gun-parts builder) | Seb5501/seb-igp | Live, v22.3: online co-op for 2-4 ("Play with friends", invite links); connection test at /igp/nettest |
| seb.how/<name> | Each future project at its own short path | seb-<name> | |
| seb.how/<name>/how (idea) | Optional "how I made it" page per project: what was tried, learned, broken | in the project's repo | Idea, fits the name |
| seb.how/igp/room/<CODE> | Multiplayer rooms (signaling only), inside the game's Worker | Seb5501/seb-igp | Live since 2026-12-12 |

Old addresses keep working through redirects: seb-igp.vercel.app → seb.how/igp (permanent, via `vercel.json`).
The claude.ai artifact copy of the game is an old development preview, not the address to share; it's no longer updated each round unless Seb asks.

## Accounts and ownership
Everything is owned by Seb's own accounts, with two-factor login turned on, on an email he'll keep for years.
| Service | Used for | Plan | Notes |
|---|---|---|---|
| GitHub (Seb5501) | All code, one repo per project | Free | Pushing to `main` deploys |
| Cloudflare | Domain, hosting, multiplayer rooms, relay | Free → paid when needed | Target home for everything |
| Vercel | Only redirects the old game address to seb.how/igp | Hobby (free) | Keep the project so old links keep working |
| Domain seb.how | The one link we share | $20.20/yr at Cloudflare (at cost, same every year) | Bought 2026-12-11; auto-renew on; DNSSEC on (pending → active by itself) |

## Repos and conventions
- Repo names: `seb-<project>` (seb-igp, seb-how for the homepage, …).
- Each repo: `src/` (source), `docs/` (its design doc and notes), `test/` (automated checks), a one-step build, and the built site committed or produced by the host's build.
- `main` is live: every change to it deploys. Changes reach it only through a PR that Seb merges or approves (see How we work). Every change is tested on its branch first.
- Commit messages end with the session attribution lines given in each session.
- Routing, redirects and build settings are files in the repo (e.g. `wrangler.jsonc`), so moving hosts never depends on remembering dashboard clicks.
- Seb's standing preferences for anything with an interface: cut obvious or hand-holding text; use the full screen width; menus fit one screen; game text never mentions other games.

## How we work: coordinator and threads (today's workflow, 2026-12-15)
Since 2026-12-13 the seb.how project runs on claude.ai's "Let Claude coordinate this project". There are no separate chats to keep in step any more: one coordinator and its threads share this handbook, the project's files and memory, and the two repos.

**Who does what**
- **Seb** decides: designs, balance, anything that can't be undone, and every merge. He writes in the project chat (or straight into a thread) and playtests what ships.
- **The coordinator** lives in the project chat. It answers quick questions itself, starts a thread for each piece of real work with a short brief, passes Seb's follow-ups to the right thread, keeps the number of busy threads low, gives out version numbers, and sums up for Seb when a thread finishes or needs him. It doesn't code. It took over HOW - Main's coordinating job on 2026-12-13.
- **A thread** does one job end to end: it reads this handbook (and the project's design doc), works on its own branch, tests, opens a PR, writes its notes and its decision-log line, and is resolved when the PR is merged. Threads are named for their job in plain words ("Fix invisible boss for co-op guests"); the `<CODE> - <Role>` names were for the old chats (below).

**Threads today (2026-12-15)**
| Thread | Job | Repo and branch | State |
|---|---|---|---|
| Fix invisible boss for co-op guests | A friend who joined online couldn't see the boss: their page dropped it, because bosses live in BOSSES, not ENEMIES | seb-igp, `claude/project-thread-xhknfd`, PR #1 | Merged on Seb's yes as v22.2; live, checked with two browsers |
| Make stage 1 easier after playtest | Build step 1 of the next version, with Seb's 15 Dec asks: stage 1's enemy cap halved, the vault down to 2 lock minigames, a red pulse at the screen edge on low health | seb-igp, `claude/project-thread-86dedx`, PR #3 | Merged on Seb's yes as v22.3; live |
| Update handbook with today's workflow | This section | seb-how, `claude/project-thread-4t8476`, PR #2 | Merged on Seb's yes, with PR #1 |

Still waiting for Seb's merge, from 2026-12-14: seb-igp PR #2 (the design doc's "Next version").

**Life of a thread**
1. **Started:** the coordinator opens it with Seb's message and a short brief: what to do, what not to touch, and which doc section holds the design.
2. **Working:** it reads this handbook and the design doc, brings in the latest `main`, and works on its own branch (claude.ai names it `claude/project-thread-<id>`).
3. **Ready:** every test suite passes on the branch (the online tests run through `test/fake_room.py`), solo plays as before unless the change means to change it, anything visible has a screenshot, its notes are folded into the design doc, and its decision-log line is written. Then it opens a PR to `main` and tells Seb in one line.
4. **Merged:** Seb merges it on GitHub, or says yes in the project (a decision card such as "Merge it now") and the thread merges it. Merging deploys: Cloudflare builds every change to `main`. Nothing reaches `main` any other way.
5. **Resolved:** once the PR is merged and nothing is left for Seb. New work on the same feature gets a new thread with a fresh brief, because long threads get slow and lose details.

**Feature threads, not department threads.** One thread owns one feature end to end (its gameplay, its screens, its look, and making it work online) on one branch. Not standing UI / Gameplay / Graphics threads: a character needs stats and abilities, a pick screen, a look and network sync, so departments would split every feature across three threads and three branches, each waiting on the others, and nobody would own whether it's fun. A department-style job is fine as a job of its own when it's the whole job and has an end, e.g. an art pass (redraw the sprites) or a UI pass (make every menu consistent).

**How many at once:** one or two threads building at a time, two only if they touch different systems. Every thread and the coordinator share Seb's weekly usage limit (it went from 66% to 87% within minutes on 2026-12-13), and two threads changing the same files make painful merges. A short job, such as a docs update or a check in Chrome, can run alongside. When usage runs low Seb pauses the work: a paused thread keeps its branch and a note of where it stopped, and picks up from there.

**Where work goes**
- Every fix or feature gets its own thread and branch, even a small one: there's no main chat fixing things on `main` any more.
- **One rework of a shared system at a time** (players, enemies, guns and parts, the Hideout, saving). The next version's steps 3-10 rework the player system, so they go one after another with nothing else changing players meanwhile. Self-contained work (a new mission, boss, legendary, synergy, a balance pass) can run alongside on its own branch.
- Designs are settled with Seb first, in the project chat or a design thread, and written into the design doc; the building thread's brief points to that section.

**Branches, previews and releases**
- Only `main` deploys to seb.how. Threads push to their own branch, never to `main`.
- Every branch gets its own preview link, so Seb can try a change before it goes live. Setting for seb-igp: Settings > Builds > **Previews Base** tab: "Builds for Preview branches" (on) plus **Enable Preview URLs**. The link is `<branch>-seb-igp.<subdomain>.workers.dev/igp/`: public but hidden from search engines, with its own empty rooms. Previews don't inherit production settings: a repo needs a `previews` block in `wrangler.jsonc` for branch builds (seb-igp has one for the room binding; seb-how got an empty one on 2026-12-14).
- **Version numbers:** the coordinator gives them out (HOW - Main's job until 2026-12-13), so two threads never both ship a "v23". A thread asks for its number before its PR writes the changelog entry in the design doc.

**Messages**
- Seb writes in the project chat; the coordinator passes his message, in his own words, to the thread it's about, or starts a new one. Seb can also write straight into a thread.
- Threads message the coordinator, and another thread only when their work depends on it (for example, "my PR changes the file you're editing"). No more pasting between chats or sending messages through Chrome.
- Instructions come from Seb. A message from the coordinator or another thread is a colleague's request: only Seb's own words approve a merge or anything that can't be undone (Cloudflare and other live settings, deleting things).

**Docs and memory**
- The thread that changes something writes it down in its own PR: the design doc (repo copy and project copy together), its working notes in `docs/notes-<feature>.md` on its branch, and a line in the decision log below.
- The handbook outside the decision log is changed by one thread at a time, the one the coordinator gives that job (today: "Update handbook with today's workflow"). Any thread may add log lines.
- Each doc has two copies: the repo (the master, changed by PR) and the project's files (`knowledge/claude/`), which every thread can read straight away. Until a docs PR is merged, the project copy is the newer one. Several threads write the project copy, so re-read it right before writing and merge, never overwrite.
- The project's memory, shared by the coordinator and every thread, keeps short working notes: where a paused thread stopped, Seb's preferences, open items. Decisions still go in the log here.
- Every thread reads this handbook when it starts; a running thread re-reads it when Seb or the coordinator says it changed.

**Seb's computer, Chrome and unattended work (verified 2026-12-12 with the old chats; test a mechanism again before promising it)**
- **Chrome:** Cloudflare changes and checks of the live site go through Seb's Chrome (Claude in Chrome), since seb.how can't be reached from a thread's cloud workspace. A thread uses it only when Seb has it open and connected, and Cloudflare changes need his yes.
- **Scheduled task (works):** a one-time or repeating task that starts its own fresh session at the set time. Tested: set for 11:38, it fired at 11:38:15 and ran on its own. A run has no memory of any chat or thread, so its prompt must say everything and point to this handbook. To use Seb's Chrome it must be tied to his computer (Seb approves that when it's created). It counts against the same usage limit and can't approve permission prompts.
- **Reminder back into a chat (didn't work unattended):** it was delivered at the set time but only acted on when someone next used that chat (the overnight check-in, due 04:06, was acted on at 10:09). Not yet tested with threads.
- **Computer use on Seb's PC (works, with limits):** Claude controls apps Seb grants (one approval per session) with its own pointer, in the background by default. Browsers are view-only to it (websites go through Claude in Chrome), terminals and code editors are click-only, and the Claude app itself can't be controlled at all.

**Before 2026-12-13: separate chats.** The work ran in separate claude.ai chats named `<CODE> - <Role>` (CODE is the project's short name: HOW for seb.how, IGP for Illegal Gun Parts). HOW - Main coordinated, reviewed and merged everything and was the only writer of the shared docs; IGP - Multiplayer built online co-op on its `multiplayer` branch (merged as v20 to v22.1); IGP - Characters was hired to map the code; IGP - Tutorial was never started. HOW - Main and IGP - Characters moved into this project as threads and are finished. The codes still name the repos and docs: HOW is seb.how, IGP is the game.

**Workstreams and where their briefs are**
| Workstream | Status | Brief |
|---|---|---|
| Online co-op | Steps 1-3 merged (v20 to v22.1). Fixes after friend tests get their own thread (the boss fix today). The co-op economy is still open | Design doc "Step 3 brief", the walkthrough doc, `docs/notes-multiplayer.md` |
| Next version: characters, saves, gems, character parts | Design settled 2026-12-14. Step 1 (easier stage 1) live as v22.3 on 2026-12-15; step 2 (new gun synergies) next, and it can run alongside another step; steps 3-10 one at a time, then 11 | IGP design doc, "Next version" |
| Hideout tutorial | Step 12: builds last, since it teaches everything before it | IGP design doc, "Next version" (step 12) |

## Hosting plan
- **Live (2026-12-11):** Cloudflare serves seb.how (repo seb-how) and seb.how/igp (repo seb-igp), each deployed by Workers Builds on every push to `main`. Vercel only redirects the old game address (it serves a repo's `public/` folder automatically when one exists, which briefly broke the old link before the redirect).
- **How it's wired (set up 2026-12-11):** the homepage repo is a Cloudflare Worker named `seb-how` that serves `public/` on the custom domain seb.how. Each project is its own Worker with a route for its path (the game: Worker `seb-igp`, route `seb.how/igp*`); a route beats the custom domain on its path. A project's files sit in folders that mirror its path (the game's are in `public/igp/`). Settings live in each repo's `wrangler.jsonc`; Cloudflare's Workers Builds deploys on every push to `main`.
- **Adding a project:** new repo `seb-<name>` with its files under `public/<name>/`, a `wrangler.jsonc` with route `seb.how/<name>*`, connect it in Cloudflare; then add a row and a preview entry to the homepage's `index.html`.
- **Next:** Cloudflare hosts everything under seb.how. Each project is its own Cloudflare Worker deployed from its repo; path rules send seb.how/<name>* to that project and everything else to the homepage. Requests to static files are free and unlimited there. HTTPS comes free from Cloudflare (.how doesn't force it like .dev, so we turn on "Always use HTTPS").
- **Multiplayer services:** Cloudflare Durable Objects for rooms (one object per game room; the Workers Free plan includes 100,000 requests a day, the $5/month plan when needed). Cloudflare TURN for the relay, added after the first friend test (2026-12-12): first 1,000 GB a month free, then $0.05/GB.
- **www.seb.how (live 2026-12-13):** a proxied DNS record `A www 192.0.2.1` (a placeholder address; the rule answers first) plus the redirect rule "www.seb.how to seb.how" (Rules > Redirect Rules, from the "Redirect from WWW to root" template): `http*://www.*` → `https://${2}`, 301, query string kept, so http and https both land on https://seb.how with the same path and invite code. Cloudflare warns the rule "may not apply" because its check misreads the pattern; it works (checked with curl).
- **Always Use HTTPS (on since 2026-12-13):** SSL/TLS > Edge Certificates. Every http request to seb.how and its subdomains moves to https, keeping the path and query (checked in Chrome: http://seb.how/igp/?room=TEST landed on https://seb.how/igp/?room=TEST). No loop risk: the Workers don't redirect to https themselves. HSTS is still off.
- **Protection from day one:** spending limits and alerts on every paid service; short-lived relay passwords per game; rate limits on creating rooms.

## Plans in progress
### Multiplayer for Illegal Gun Parts (decided 2026-12-10)
- Real online co-op, 2–4 players, peer to peer: one player's browser hosts and runs the game, the others send inputs and get the world back.
- Built for up to 4 from the start, tested mostly with 2.
- Steps: (1) investigation + throwaway prototype + design decisions; (2) rework the game for several players, single-player kept working; (3) online play: sync, invite links, reconnects, non-pausing menus, scaling.
- **Decided (Seb, 2026-12-12):** loot personal for now (Seb is asking friends; drops carry an owner tag so first-to-grab stays a small switch); gold and gems: everyone gets the same amount, spends their own (as in Risk of Rain 2); ammo personal; mission rewards follow those rules, but the data drives give the whole group one shared synergy recipe so they team up to build it; downed and revive; join at the start or at the Hideout; shops personal; friendly fire off; Risk of Rain 2 player scaling. Agreed with the game-changes table as written.
- **No relay for now (Seb, 2026-12-12):** players who can't connect directly try another network. Rooms (signaling) and Cloudflare's free STUN are still needed. Step 1 will show whether any of Seb's friends need the relay; adding it later is small.
- **Relay goes in (2026-12-12, night):** in the first real test Seb's friend couldn't open a direct link (a strict network on one side, likely an internet provider sharing one public address among many customers). Seb had said "if you think it's essential we could make it anyways"; the main chat judged it essential for sharing with friends. Plan: the multiplayer chat builds it in one small round on its branch (direct link first, relay only as a fallback; short-lived relay passwords handed out only to seb.how pages, with a rate limit); Seb creates a Cloudflare TURN key and adds its two values as Worker secrets (about 5 minutes, the multiplayer chat gives the clicks); the main chat reviews and merges it, since it doesn't touch the game, so it can be tested on seb.how/igp/nettest with production's secrets only. Cost: first 1,000 GB a month free, then $0.05/GB, only for players whose direct link fails; a billing alert in Cloudflare is recommended.
- **Walkthrough (2026-12-12):** https://claude.ai/artifact/8tw8Do6mS1dGbrJcrqgr7Q — who does what, how players find each other, network traffic and smoothing, game changes, costs and risks, and a table of design decisions with recommendations (personal loot and gold, downed-and-revive, join at start or Hideout, friendly fire off, Risk of Rain 2 player scaling). Seb's choices are in its decisions table.

### Illegal Gun Parts: the next version (decided 2026-12-14)
- Seb's design, to try, test and keep what works: you own a saved character, used solo or in co-op (co-op asks each player: bring a saved character or start fresh, as in Borderlands 2); three classes that start basic (Gunsmith, Bulwark, Medic); no XP, character parts instead (five body slots, only for your class, the same brands and rarities as gun parts, character synergies); gems become slow, endless tunes saved to the character and spent only in the Hideout (Borderlands 2 Badass Rank style); character parts reset each run, but Cold Storage keeps a few chosen items between runs (more slots for gems), and a run that starts with them is New Game+ (enemies at the level the items came from); six new gun synergies from 20 Minutes Till Dawn ideas; an easier stage 1; a short tutorial in the Hideout.
- The full design, what's still open and the build order (twelve small steps, one thread and PR each): the IGP design doc, section "Next version". Steps 3-10 rework the player system, so they go one at a time.

### If it ever makes money (direction agreed 2026-12-11; not a goal, see About Seb)
- Free web version on seb.how to build an audience; ads or a game portal for reach later.
- A paid Steam version with more content once the game is solid; the web version becomes its demo. Online co-op is a selling point.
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
- Dark index, picked by Seb from three directions on 2026-12-11 (design canvas: https://claude.ai/artifact/BBQWaWcWqA8LN54ET46fpd). Seb's edits: no intro line under the wordmark; each project's description sits in the preview panel under its screenshot; the meta line (number · version · controls) sits above the screenshot.
- Colours: background #0E0F12, text #EDEEF0, muted #A3A7B0, lines #2A2D34, accent yellow #F3C544, "playable" green #7FD69B.
- Fonts: Space Grotesk (headings, text) and JetBrains Mono (labels), both served from seb.how itself (SIL Open Font License), not from Google: faster, and visitors' browsers don't contact Google.
- Every page has a share preview (title, line, 1200×630 picture) so links look good in chats.
- A project's "How" button stays dimmed until its "how I made it" page exists.

## Projects
| Project | Path | Repo | Design doc |
|---|---|---|---|
| Homepage | / | Seb5501/seb-how | this handbook (`docs/handbook.md` in that repo) |
| Illegal Gun Parts | /igp | Seb5501/seb-igp | claude/illegal-gun-parts-prototype-design.md (also `docs/design.md` in the repo) |

## Decision log
- **2026-12-10** Multiplayer will be real online co-op (not same-screen), peer to peer, up to 4 players. Groundwork starts before more big features, because every feature added first makes the switch more expensive (code grew 40% from v8 to v18).
- **2026-12-10** Peer to peer keeps hosting cheap: players' own computers run the games; we only run the page, room handshakes and a relay for blocked networks.
- **2026-12-11** Cloudflare becomes the home for the site and the multiplayer services; Vercel stays only until the move. Reason: free static hosting at any traffic, and rooms + relay live there anyway.
- **2026-12-11** One personal domain for everything, neal.fun style (projects as paths). Seb first chose **seb.dev** because the site won't only hold games (taken; became seb.how, see below). Share only that address from now on, so hosts can change without breaking links.
- **2026-12-11** Notes are kept in this handbook (shared) and per-project design docs, both in the claude.ai Project (renamed "seb.dev") and in the repos.
- **2026-12-11** Seb's goals and working style recorded (About Seb). Priorities: learning, fun, sharing with friends; money secondary.
- **2026-12-11** Cloudflare account created, two-factor login on.
- **2026-12-11** seb.dev and seb.com were taken; seb.me showed in search but wasn't actually available. Reviewed the rest: skipped .io (uncertain future of the ending), .co (people type .com), the $4-5 endings and .work (spam reputations), and first-year-discount endings.
- **2026-12-11** **Bought seb.how** ($20.20/yr, same every year): 3 letters, cheap, and "how" fits the learning goal (optional "how I made it" pages). Auto-renew on, DNSSEC on. Trademark notice for SEB (bank) accepted; rules recorded above.
- **2026-12-11** Homepage repo will be `seb-how`. Claude can't create GitHub repos from its workspace, so Seb creates it empty and attaches it.

- **2026-12-11** Seb connected both repos in Cloudflare; seb.how and seb.how/igp are live. The old Vercel address redirects permanently to seb.how/igp; the game repo no longer keeps a root copy of the game (the built game is `public/igp/index.html`). Releasing a game round is now: build, test, push (Cloudflare deploys), update the design doc here and in the repo.
- **2026-12-11** Homepage: Seb picked the dark index and edited it; built as plain HTML/CSS in `seb-how` (no build step), fonts self-hosted, share previews for the homepage and the game, a 404 page. The game repo got its Cloudflare settings (`wrangler.jsonc`, `worker.js`, `public/igp/`) and share tags; Vercel keeps serving it until the move is checked.

- **2026-12-12** Game rounds ship straight to seb.how/igp: build, test, push. No more claude.ai game artifact (Seb: "lets not waste time in the artifact"). The design doc's artifact link stays only as the v18 snapshot.
- **2026-12-12** IGP v19 shipped (uplink easier, supply drop fairer, vault as three lock puzzles in a non-pausing panel). Seb's uplink note asked for draining at half the charging speed, but it already drained slower than that, so the literal change would have made it harder; we halved the existing drain instead and flagged it to Seb.
- **2026-12-12** Multiplayer walkthrough written as a Claude doc (link under Plans in progress), so Seb can comment and choose inline.
- **2026-12-12** Multiplayer design decisions made by Seb (see Plans in progress), and no relay for now: Seb would rather friends who can't connect directly try another network. Claude's view: fine for testing with friends; roughly one connection in five needs a relay on the wider internet, so revisit before sharing widely.
- **2026-12-12** This chat is the main chat and coordinator; multiplayer runs in its own chat. Work across chats follows "How we work across chats": big or shared-system work gets its own chat and branch, designed here first; only `main` deploys and only the main chat merges into it; one writer per shared doc.
- **2026-12-12** (multiplayer chat) The multiplayer rooms live inside the game's own Worker at `seb.how/igp/room/<CODE>`, not on a `play.seb.how` subdomain: same address as the page (no cross-site rules), nothing extra to set up in Cloudflare, and they deploy with the game. The room class can move to a shared Worker if another project ever needs rooms. The `multiplayer` branch already adds the `previews` block for the room binding, so branch previews get working rooms.
- **2026-12-12** Main chat reviewed the multiplayer branch and the live room service (no blocking issues; two notes for step 3 in the design doc) and merged it with v19.1 (data drives fix, steadier tests). Seb gave the main chat access to his PC overnight to check on the multiplayer chat while he sleeps.
- **2026-12-12** (night, main chat; Seb asleep and had asked it to check on the multiplayer chat) First friend test of step 1: no direct link between the two homes. The multiplayer chat recommended the relay and asked Seb. The main chat decided yes, under Seb's earlier condition (essential → add it anyway): see Plans in progress. The main chat couldn't pass this to the multiplayer chat overnight (Claude in Chrome not connected, the Claude app can't be driven), so Seb relays it in the morning.
- **2026-12-12** (morning) Overnight, the multiplayer chat built step 2 rounds 1 and 2 on its branch, then stopped at about 05:00 on the plan's usage limit. The main chat's hourly check-ins never ran: a message scheduled back into a chat (send_later) only arrives when that chat is in use again, so nothing was reviewed until Seb woke. Lessons: for unattended work, a scheduled task (a fresh session that reads this handbook) is the reliable way to check in; and two chats working hard at once share one usage allowance, so plan big overnight jobs for one chat at a time. Rounds 1-2 reviewed in the morning (every suite, solo identical over four seeded runs, about 8% slower game logic) and merged as v20.
- **2026-12-12** Seb asked for an hourly check of the multiplayer chat for the rest of today: a scheduled task tied to Seb's computer (runs about :03 past each hour, 12:03-23:03), which looks at the chat in Chrome and gives it its next task from the plan only if it's idle and the work doesn't need Seb. It never approves prompts, merges or touches Cloudflare; reviews and merges stay with the main chat. The relay round was reviewed and merged the same morning.
- **2026-12-12** (afternoon) Step 2 complete: the main chat reviewed rounds 3 and 4 (every suite, solo identical over four seeded runs, frame time unchanged) and merged them as v21 while Seb was away. Step 3 (online play) waits for Seb's go.
- **2026-12-12** (15:30, Seb from his phone) Step 3 (online play) goes ahead now. Seb's decisions: the shooter's screen decides player hits on enemies, the host everything else; the van waits until every player is ready; a friend joining in the Hideout starts with the group's lowest gold and gems. Still open: relay secrets on branch previews (needs Seb's PC). Details in the design doc's step 3 brief.
- **2026-12-12** (afternoon, Seb away from his PC) The game's fonts are now self-hosted like the homepage's (IGP v21.1): opening the game no longer contacts Google. WOFF instead of WOFF2 because the workspace can't install the compressor; same look, about 95 KB in all. The multiplayer branch should merge `main` before its next round (two small file changes).
- **2026-12-12** (evening) Step 3 (online play) reviewed and merged as IGP v22. Every game suite passes, solo identical over four seeded runs, frame time unchanged; the online tests ran in the main chat's workspace for the first time through a stand-in for the room server (`test/fake_room.py`, since that workspace has no wrangler), and a live two-page check on seb.how worked. Two fixes at the merge: the lobby's starter guns from the host now get the same check as every other item (a tampered host page could have put markup on a friend's screen), and a v19 test no longer depends on where lockers fall. Known and accepted for friends: each screen decides its own movement and hits, so a tampered page could cheat.
- **2026-12-12** (19:24, Seb) The portal doesn't wait for every player: whoever uses it after the boss takes the group through. Only the van has a ready check.
- **2026-12-12** (evening) The hourly check on the multiplayer chat was turned off at Seb's request: step 3 was merged and nothing was left for it to hand out (its last run had also failed).
- **2026-12-13** (Seb) Answers to the co-op decisions: personal loot; the economy needs more testing; one shared map (built, IGP v22.1); keep the non-pausing menus, revive, difficulty scaling and shared Hideout floor; the start waits for every player (no "start without them"); first-stage tips stay host-only until a tutorial overhaul, later, in its own chat.
- **2026-12-13** Seb's first two-browser test showed the host's shots looking far too fast on the friend's screen. Not an illusion: the friend's screen sometimes took the host's bullets for its own and flew them twice; shots also hung ~80 ms where they appeared. Fixed in IGP v22.1 (the host stamps each shot's firing time) and measured before and after.
- **2026-12-13** Homepage about section, from Seb's words: a line about him, his likes (Pokémon, indie games, curiosity, learning), "That's how I do it.", GitHub and Discord (a button that copies the username, since Discord has no link to a username). It sits under the projects, so the top stays as Seb designed it (no line under the wordmark). A Buy Me a Coffee link comes later: fine as a small link to that site (the trademark rules are about pages on seb.how that take money, not a tip jar elsewhere), never a payment page on seb.how.
- **2026-12-13** www.seb.how will redirect to seb.how with a Cloudflare redirect rule (free; Seb clicks it in, or Claude in Chrome when it's connected). Not in the homepage's Worker: that would run the Worker on every homepage visit, which counts against the account's free daily Worker requests that the game's rooms also use. The rule's setup is recorded under Hosting plan, since it can't live in a repo.
- **2026-12-13** Characters (a big update Seb is planning: several characters with their own traits) will be built in a new workstream chat on its own branch, after Seb and the main chat settle the design here. Reason: it reworks the player system and must work online, which is exactly what the cross-chat rules give its own chat; it would also crowd the coordinator's context. The tutorial overhaul gets the same treatment later.
- **2026-12-13** (afternoon, Seb) The about page is its own page, seb.how/about/, in the index's style (the big line, numbered rows for likes, GitHub and Discord, the motto); the index's about link goes there and the bottom section is gone.
- **2026-12-13** www.seb.how redirects to seb.how, done by HOW - Main through Seb's Chrome (record and rule under Hosting plan). The template only covered https, so the rule was widened to http too.
- **2026-12-13** (Seb) Loot ownership stays as it is: personal drops, with the Assembler's own gun, effect drops and anything a player drops open to anyone.
- **2026-12-13** (Seb) Chats get names `<CODE> - <Role>` (HOW for seb.how, IGP for the game), and this chat is **HOW - Main**, coordinator for all of seb.how, not only IGP. Seb asked whether chats should be UI / Gameplay / Graphics or more specific: HOW - Main recommended feature chats (one feature end to end, one branch, a beginning and an end) over standing departments, which would split every feature across several chats; a department-style job only as a time-boxed feature of its own (e.g. an art pass). Rules under How we work across chats.
- **2026-12-13** (Seb) HOW - Main hires IGP - Characters and IGP - Tutorial: a first-day message each (who we are, how we work, their job, the code they'll touch), no code until Seb and HOW - Main have settled the design and sent a start message. Characters builds first; the tutorial has to teach the characters, so it builds after.
- **2026-12-13** IGP - Characters hired (its first day: read, map the code, ask). IGP - Tutorial's message was typed but not sent: Seb's weekly usage went from 66% to 87% within minutes as Characters started and HOW - Main worked, so hiring a third busy chat could have stopped every chat for the rest of the week. Seb decides when to send it. Lesson: check the usage banner before starting a chat, and keep onboarding light.
- **2026-12-13** (Seb) The seb.how project now uses claude.ai's built-in "Let Claude coordinate this project": one coordinator in the project chat, work in threads. HOW - Main continues as a thread there.
- **2026-12-13** (Seb) "Always Use HTTPS" turned on for seb.how by HOW - Main through Seb's Chrome (Hosting plan).
- **2026-12-14** (Seb, after his brother's playtest) Stage 1 gets easier: fewer enemies and fewer kinds, plenty of ammo, then a slow ramp. Runs will start in the Hideout with a short tutorial before the van. His brother played 15-20 minutes and was hooked, but met about 7 kinds of enemy at once with no ammo near the boss.
- **2026-12-14** First friend test from two homes (friend hosting, Seb joining stage 1): connection and delay were fine, but the boss was invisible on the joiner's screen. Cause: a friend's page looked up enemy kinds only in ENEMIES, and bosses live in BOSSES, so it dropped the boss (its hits came from nowhere and the joiner's shots passed through it). Fixed on branch `claude/project-thread-xhknfd`, seb-igp PR #1, with checks for every boss in test/online2.py; merged by Seb's yes on 15 Dec as v22.2, live on seb.how/igp (checked with two browsers on the live site: the friend sees the King).
- **2026-12-14** (Seb) The next IGP version, to try and test: you own a saved character, used solo or in co-op, where each player brings a saved character or starts fresh; no XP: character parts on five body slots give each class its abilities and passives, with the same brands and rarities as gun parts and synergies of their own (Seb accepts the risk of too many items to read); gems become slow, endless tunes saved to the character, spent only in the Hideout, tiny steps with no cap (Borderlands 2 Badass Rank), replacing the 14 brand and gun-type tracks; 20 Minutes Till Dawn ideas (kill clip, fan fire, ...) become new gun synergies. This replaces the 13 Dec ideas of level-up cards during a run and a rune board for gems. The characters stay as settled on 13 Dec (Gunsmith, Bulwark, Medic, all starting basic).
- **2026-12-14** The next version is written into the IGP design doc ("Next version") as eleven small steps, each its own thread and PR: easier stage 1, six new gun synergies, character groundwork, the three characters one at a time, saved characters, the gem rework, character parts, character synergies, the Hideout tutorial.
- **2026-12-14** (Seb) Character parts reset each run, like guns, rather than staying on the saved character: each run's build stays fresh and stage 1 only has to be balanced for the starting kit, while gems carry the endless progress.
- **2026-12-14** (Seb) Cold Storage (his "vault or locker"; those names are taken in the game): each saved character has its own (Seb confirmed) and keeps a few chosen items between runs, picked when a run ends, with more slots bought with gems. Taking any out makes the run New Game+, so it's harder and the gear isn't too strong: enemies start at the level the items came from. Added to the design doc as build step 9 (now twelve steps).
- **2026-12-14** The homepage's `wrangler.jsonc` gets an empty `previews` block. Cloudflare's branch builds run `wrangler preview`, which stops without one: the first seb-how branch ever pushed failed on it (seen in the build log through Seb's Chrome). Production deploys ignore it (checked with a dry run).
- **2026-12-15** (Seb, start of the Tuesday workday) Today's workflow written into "How we work": one coordinator in the project chat; one thread per workstream, each on its own branch (today: the co-op boss fix, and the easier stage 1 with Seb's 15 Dec asks: half the stage-1 enemy cap, 2 vault minigames instead of 3, a red pulse on low health); every PR reviewed and merged by Seb, or by its thread once Seb says yes. It replaces the 12-13 Dec rules for separate chats (HOW - Main merging and writing every shared doc, messages between chats through Chrome). Giving out version numbers, which HOW - Main did, moves to the coordinator.
- **2026-12-15** (Seb, after three friend tests where everyone died before the stage 1 boss) IGP v22.3: stage 1's enemy cap is halved (5 at once solo, 7 for two players), on top of the planned easier stage 1 (only scavs, rats and gunners; smaller waves; half the elites; more ammo; stage 2 halfway, stage 3 as before). The vault needs 2 lock minigames instead of 3. At 1 heart or less with no armor, the screen's edges glow red and beat with a soft heartbeat, because players didn't notice their hearts and every death surprised them. The heartbeat is Claude's addition to Seb's red border; it follows the sound toggle (M).
- **2026-12-15** IGP v22.4 (build step 2 of the next version, seb-igp PR #4, waiting for Seb's yes). Before merging, Seb asked for a critical review of the six planned synergies: do the parts fit the effect, and would some be better as legendary parts? Outcome: Quick Change moves to snipers with a Helix magazine (on an SMG it would always be maxed); Dug In takes a Scrapjaw stock (Toss-Co's is a movement part); Short Fuse stays; Last Gasp is cut (Scrapjaw's full factory fit already does it); Flashpoint and Thermal Shock become legendary element chips that alternate their own two elements (a synergy can't choose its chip's element, so the recipe would mostly do nothing). The book goes from 24 to 27. Details in the IGP design doc, "New gun synergies".
- **2026-12-15** (Seb, after that review) Standing rule, added to About Seb: keep this critical thinking through the whole project. Nothing gets added just because; everything needs a meaning, and anything that seems off gets raised. He's always open to changes.

## Open questions and small to-dos
- Buy Me a Coffee link in the about section, once Seb has one.
- "How I made it" pages (seb.how/<name>/how), starting with the game.

## Next steps
1. Seb: merge seb-igp PR #2 (the design doc's "Next version"), so the game repo's copy catches up.
2. Play v22.2 and v22.3 with a friend from two homes: the boss shows for whoever joins, and stage 1 is easier. Finish a whole run online (step 3's finish line). The co-op economy is still open.
3. The next version's step 2 (new gun synergies), then steps 3-12 one at a time: about 2 or 3 steps a day fits the usage limit.
4. Optional: the relay secrets on the Previews Base (Seb, at his PC), only if friends should test future rounds before they go live.
