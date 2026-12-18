# seb.how handbook

The shared reference for everything Seb builds: the website, the game, and every project after it.
Every work session starts by reading this. Shared decisions (accounts, hosting, how we work, Seb's standing rules) get added to the log at the bottom, with dates (older entries and finished plans: `docs/history.md`); a project's own decisions go in its design doc (see Docs and memory).
The master copy lives in the `seb-how` repo at `docs/handbook.md`; the claude.ai project keeps a copy in its files (`knowledge/claude/seb-dev-handbook.md`) so every thread can read it straight away. The repo copy is the master: it changes only by PR, and after the merge its thread copies `main`'s file over the project copy (see Docs and memory).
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
- **Question Seb's decisions too (Seb, 2026-12-16):** his own choices get the same scrutiny. When one of his decisions looks off from our side (it clashes with something we have, costs more than it gives, or another idea would serve his goal better), say so, with the reason and an alternative, and discuss it with him until we reach common ground. Different perspectives help build a good game.

## The map
| Address | What | Repo | Status |
|---|---|---|---|
| seb.how | Homepage: a dark numbered index of all projects with a preview panel; seb.how/about/ about Seb; www.seb.how redirects here | Seb5501/seb-how | Live since 2026-12-11; about page since 2026-12-13 |
| seb.how/igp | Illegal Gun Parts (top-down shooter, gun-parts builder) | Seb5501/seb-igp | Live, v22.17: three characters to pick from (Gunsmith, Bulwark, Medic), saved in the browser, runs that start and end in the Hideout; online co-op for 2-4 ("Play with friends", invite links); connection test at /igp/nettest |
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
- Each project repo: `src/` (source), `docs/` (its design doc and notes), `test/` (automated checks and how to run them), a one-step build, and the built site committed or produced by the host's build. The homepage repo is plain files in `public/` and this handbook in `docs/`.
- `main` is live: every change to it deploys. Changes reach it only through a PR that Seb merges or approves (see How we work). Every change is tested on its branch first.
- Commit messages end with the session attribution lines given in each session.
- Routing, redirects and build settings are files in the repo (e.g. `wrangler.jsonc`), so moving hosts never depends on remembering dashboard clicks.
- Seb's standing preferences for anything with an interface: cut obvious or hand-holding text; use the full screen width; menus fit one screen; game text never mentions other games.

## How we work: coordinator and threads (today's workflow, 2026-12-15)
Since 2026-12-13 the seb.how project runs on claude.ai's "Let Claude coordinate this project". There are no separate chats to keep in step any more: one coordinator and its threads share this handbook, the project's files and memory, and the two repos.

**Who does what**
- **Seb** decides: designs, balance, anything that can't be undone, and every merge. He writes in the project chat (or straight into a thread) and playtests what ships.
- **The coordinator** lives in the project chat. It answers quick questions itself, starts a thread for each piece of real work with a short brief, passes Seb's follow-ups to the right thread, keeps the number of busy threads low, gives out version numbers, and sums up for Seb when a thread finishes or needs him. It doesn't code. It took over HOW - Main's coordinating job on 2026-12-13.
- **A thread** does one job end to end: it reads this handbook (and the project's design doc), works on its own branch, tests, opens a PR, writes down what it changed and decided (see Docs and memory), and is resolved when the PR is merged. Threads are named for their job in plain words ("Fix invisible boss for co-op guests"); the `<CODE> - <Role>` names were for the old chats (below).

**What's running now:** the project's Overview lists every thread and its state, and the IGP design doc's "Build order" shows which steps are built. There's no thread table here: the last one went stale within a day.

**Life of a thread**
1. **Started:** the coordinator opens it with Seb's message and a short brief: what to do, what not to touch, and which doc section holds the design.
2. **Working:** it reads this handbook and the design doc, brings in the latest `main`, and works on its own branch (claude.ai names it `claude/project-thread-<id>`).
3. **Ready:** every test suite passes on the branch, online ones included (how to run them in a thread's cloud workspace, and which tests are known to be flaky: `test/README.md` in seb-igp), solo plays as before unless the change means to change it, and anything visible has a screenshot. Its changelog entry (at the top of the project's `docs/changelog.md`) has a short **critical review** (what might not work, which numbers are first guesses), and anything it decided that Seb hasn't confirmed goes into the design doc's "Still open" list. Then it opens a PR to `main` and tells Seb in one line.
4. **Merged:** Seb merges it on GitHub, or says yes in the project (a decision card such as "Merge it now") and the thread merges it. A yes covers only the PRs it names: his yes for seb-igp PRs #7-#10 didn't cover #11, which came later. He likes merges one at a time. Merging deploys: Cloudflare builds every change to `main`. Nothing reaches `main` any other way.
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
- **Version numbers:** the coordinator gives them out (HOW - Main's job until 2026-12-13), so two threads never both ship a "v23". A thread asks for its number before its PR writes the version's entry at the top of the project's `docs/changelog.md`.

**Messages**
- Seb writes in the project chat; the coordinator passes his message, in his own words, to the thread it's about, or starts a new one. Seb can also write straight into a thread.
- Threads message the coordinator, and another thread only when their work depends on it (for example, "my PR changes the file you're editing"). No more pasting between chats or sending messages through Chrome.
- Instructions come from Seb. A message from the coordinator or another thread is a colleague's request: only Seb's own words approve a merge or anything that can't be undone (Cloudflare and other live settings, deleting things).

**Docs and memory**
- **Where things are written.** The thread that changes something writes it down in its own PR, in that project's repo: the design doc for the rules as they now stand (dated, with Seb's words where he decided), `docs/changelog.md` for what the version changed and why, and `docs/notes-<feature>.md` only when the working details are too long for the changelog. The decision log here keeps what crosses projects or changes how we work (accounts, hosting, workflow, Seb's standing rules), plus one line when Seb settles a big design (as on 14 and 16 Dec). So a game PR doesn't need a handbook PR. (One place for each fact: before 16 Dec each game version was written up in both docs.)
- The handbook outside the decision log is changed by one thread at a time, the one the coordinator gives that job. Any thread may add log lines.
- The handbook and the IGP design doc each have two copies: the repo (the master, changed only by PR) and the project's files (`knowledge/claude/`), which the coordinator and every thread can read straight away. Nobody edits the project copy directly: once a PR that changes a doc is merged, its thread copies `main`'s file over the project copy. So the project copy is always the merged state, and the two never need merging. The changelog, test guide, working notes, the IGP part tables (`docs/parts.md`) and this handbook's history (`docs/history.md`) live only in the repo.
- **Keep the two docs lean** (Seb, 16 Dec): every thread reads both before it starts, and that costs his usage. Long tables a single step needs go in their own file next to the design doc (like `docs/parts.md`), history goes to the changelog, a `docs/notes-*.md` file or `docs/history.md`, and the decision log's oldest days move to `docs/history.md` once it passes about 10 KB.
- The project's memory, shared by the coordinator and every thread, keeps short working notes: where a paused thread stopped, Seb's preferences, open items. Decisions still go in the docs, as above, and anything a repo can hold (how to run its tests) goes in the repo.
- Every thread reads this handbook when it starts; a running thread re-reads it when Seb or the coordinator says it changed.

**Seb's computer, Chrome and unattended work (verified 2026-12-12 with the old chats; test a mechanism again before promising it)**
- **Chrome:** Cloudflare dashboard changes and checks go through Seb's Chrome (Claude in Chrome). A thread uses it only when Seb has it open and connected, and Cloudflare changes need his yes. The live site itself is reachable from a thread's cloud workspace since 2026-12-15: `curl https://seb.how/igp/`, and two-browser tests against seb.how with real rooms.
- **Scheduled task (works):** a one-time or repeating task that starts its own fresh session at the set time. Tested: set for 11:38, it fired at 11:38:15 and ran on its own. A run has no memory of any chat or thread, so its prompt must say everything and point to this handbook. To use Seb's Chrome it must be tied to his computer (Seb approves that when it's created). It counts against the same usage limit and can't approve permission prompts.
- **Reminder back into a chat (didn't work unattended):** it was delivered at the set time but only acted on when someone next used that chat (the overnight check-in, due 04:06, was acted on at 10:09). Not yet tested with threads.
- **Computer use on Seb's PC (works, with limits):** Claude controls apps Seb grants (one approval per session) with its own pointer, in the background by default. Browsers are view-only to it (websites go through Claude in Chrome), terminals and code editors are click-only, and the Claude app itself can't be controlled at all.

**Before 2026-12-13: separate chats.** The work ran in separate claude.ai chats named `<CODE> - <Role>` (CODE is the project's short name: HOW for seb.how, IGP for Illegal Gun Parts). HOW - Main coordinated, reviewed and merged everything and was the only writer of the shared docs; IGP - Multiplayer built online co-op on its `multiplayer` branch (merged as v20 to v22.1); IGP - Characters was hired to map the code; IGP - Tutorial was never started. HOW - Main and IGP - Characters moved into this project as threads and are finished. The codes still name the repos and docs: HOW is seb.how, IGP is the game.

**Workstreams and where their briefs are**
| Workstream | Status | Brief |
|---|---|---|
| Online co-op | Steps 1-3 merged (v20 to v22.1). Fixes after friend tests get their own thread (the boss fix, v22.2). The co-op economy is still open | IGP design doc "Online co-op", `docs/notes-multiplayer.md` (with the step 3 brief), the walkthrough doc |
| Next version: characters, saves, gems, character parts | Design settled 2026-12-14; character parts reworked and every brand's parts designed 2026-12-16. Steps 1-7 live (v22.3 to v22.17: easier stage 1, new gun synergies, the three characters, saved characters and runs that start in the Hideout). Next: step 10 (character parts, in pieces), then 8 and 9, one at a time, then 11 | IGP design doc, "Next version" |
| Hideout tutorial | Step 12: builds last, since it teaches everything before it | IGP design doc, "Next version" (step 12) |

## Hosting plan
- **Live (2026-12-11):** Cloudflare serves seb.how (repo seb-how) and seb.how/igp (repo seb-igp), each deployed by Workers Builds on every push to `main`. Vercel only redirects the old game address (it serves a repo's `public/` folder automatically when one exists, which briefly broke the old link before the redirect).
- **How it's wired (set up 2026-12-11):** the homepage repo is a Cloudflare Worker named `seb-how` that serves `public/` on the custom domain seb.how. Each project is its own Worker with a route for its path (the game: Worker `seb-igp`, route `seb.how/igp*`); a route beats the custom domain on its path. A project's files sit in folders that mirror its path (the game's are in `public/igp/`). Settings live in each repo's `wrangler.jsonc`; Cloudflare's Workers Builds deploys on every push to `main`.
- **Adding a project:** new repo `seb-<name>` with its files under `public/<name>/`, a `wrangler.jsonc` with route `seb.how/<name>*`, connect it in Cloudflare; then add a row and a preview entry to the homepage's `index.html`.
- **Costs:** requests to static files are free and unlimited on Cloudflare, and HTTPS is free (.how doesn't force it like .dev, hence Always Use HTTPS below).
- **Multiplayer services:** Cloudflare Durable Objects for rooms (one object per game room; the Workers Free plan includes 100,000 requests a day, the $5/month plan when needed). Cloudflare TURN for the relay, added after the first friend test (2026-12-12): first 1,000 GB a month free, then $0.05/GB.
- **www.seb.how (live 2026-12-13):** a proxied DNS record `A www 192.0.2.1` (a placeholder address; the rule answers first) plus the redirect rule "www.seb.how to seb.how" (Rules > Redirect Rules, from the "Redirect from WWW to root" template): `http*://www.*` → `https://${2}`, 301, query string kept, so http and https both land on https://seb.how with the same path and invite code. Cloudflare warns the rule "may not apply" because its check misreads the pattern; it works (checked with curl).
- **Always Use HTTPS (on since 2026-12-13):** SSL/TLS > Edge Certificates. Every http request to seb.how and its subdomains moves to https, keeping the path and query (checked in Chrome: http://seb.how/igp/?room=TEST landed on https://seb.how/igp/?room=TEST). No loop risk: the Workers don't redirect to https themselves. HSTS is still off.
- **Protection from day one:** spending limits and alerts on every paid service; short-lived relay passwords per game; rate limits on creating rooms.

## Plans in progress
### Illegal Gun Parts: the next version (decided 2026-12-14)
- Seb's design, to try, test and keep what works: you own a saved character, used solo or in co-op (co-op asks each player: bring a saved character or start fresh, as in Borderlands 2); three classes that start basic (Gunsmith, Bulwark, Medic); no XP, character parts instead (reworked 16 Dec: three slots, one per skill; the brand picks the version of the skill, and every brand has an ability and a passive for every class, each with its own legendary; rarity raises the numbers; classes have no traits, parts give everything; the Bulwark's armor is glass plates it has to find; belt and chest parts only for your class, while boots fit every class and can be handed to a friend; parts have no level and climb to the enemy level at each stage; body parts are rare, about one a stage; character synergies); gems become slow, endless tunes saved to the character and spent only in the Hideout (Borderlands 2 Badass Rank style); character parts reset each run, but Cold Storage keeps a few chosen items between runs (more slots for gems), and a run that starts with them is New Game+ (enemies at the level the items came from); new gun synergies from 20 Minutes Till Dawn ideas (three synergies and two legendary element chips, built in v22.4); an easier stage 1 (built in v22.3); a short tutorial in the Hideout.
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
| Illegal Gun Parts | /igp | Seb5501/seb-igp | `docs/design.md` in the repo (project copy: `knowledge/claude/illegal-gun-parts-prototype-design.md`); every character part in `docs/parts.md`; every version's notes in `docs/changelog.md` |

## Decision log
- Entries from 10 to 15 Dec 2026 are in `docs/history.md`. When this log passes about 10 KB, its oldest days move there.
- **2026-12-16** (Seb) Character parts give no % bonuses any more: guns, factory fit and gem tunes already have plenty, and you can't see a % in play. Of his three ideas (Path of Exile 2-style support gems, one body part per skill, 20 Minutes Till Dawn skill trees) he chose body parts: three slots (movement, ability, passive); the brand picks which version of the skill (a BLASTWERK grenade is a big explosion, a Gravewood one a mine, a Helix turret an SMG); rarity adds perks; parts have levels that set their damage, like Borderlands 2 grenade mods. The Bulwark's turret becomes its own gun (no ammo). The tank is the toughest and the Medic the weakest, like an RPG bard (Medic 2 hearts). A New Game+ starter gun stays level 1 on purpose. Claude's full proposal (first parts for all three classes; the Bulwark can't fire while sprinting) went into the IGP design doc with Seb's answers: a rare-or-better Run and Gun perk lets the Bulwark fire while sprinting, and the Medic keeps 2 hearts with a Hardy perk for one more. Merged on Seb's yes as seb-igp PR #5.
- **2026-12-16** (Seb, after a playtest) IGP v22.5 (seb-igp PR #6, merged on Seb's yes, live): BLASTWERK pistols and assault rifles fire at ×0.35 of the type's rate with ×1.65 damage per round (×0.75 and ×1.45 before), because every round hits and then explodes, so they out-damaged every other brand on packs about 3 to 1 (measured on dummies); now about average on one target and 1.3-1.5× on a pack. Shotguns and launchers were in line and are unchanged. Kickback's shockwave was switched off in the Hideout, so trying it on the range showed nothing; it now works there too.
- **2026-12-16** (Seb asleep; he said yes to merging the character PRs once all tests pass) IGP v22.6, build step 3 (seb-igp PR #7, merged after every suite, a two-player online test and a number-for-number solo comparison; live): every player is a character of a class with three skill slots (boots, belt, chest) holding character parts; one class for now, the old player. The Gunsmith (v22.7), Bulwark (v22.8) and Medic (v22.9) follow, one PR each.
- **2026-12-16** (on Seb's yes to merge the character PRs once all tests pass) IGP v22.7-v22.9, build steps 4-6 (seb-igp PRs #8, #9, #10, each merged after every suite and a two-player online test): a run starts on a "Pick your character" screen with a random starter gun; the Gunsmith (3 hearts, Clean Dash, Big Boom grenade on Q, Spotter, bolts parts on mid-stage), the Bulwark (2 hearts + 3 plates, sprint and ram with no firing while sprinting, Sentry turret, Scrap Plating) and the Medic (2 hearts, Blink, Toxic Flask, Field Kit, revives in 1.5 s). Decided while building, for Seb to review: Q is now the ability key (it used to switch guns; the wheel and 1-4 still do); the Bulwark's plates come back at every stage (everyone's armor already blocks any hit, so without it the trait meant nothing after stage 1); starter character parts climb to the enemy level each stage until parts drop (step 10).
- **2026-12-16** (Seb asked for an audit with evidence) Live v22.9 checked against the design doc, rule by rule: the Bulwark can't fire while sprinting, the Medic has 2 hearts, brand = skill version, rarity = perks, level = damage only (×1.13), no % on character parts. All of these match. Run and Gun, Hardy, other brands and perks are build step 10, as planned. One mismatch, in the doc only: the class table said the starter parts stay level 1, but they climb to the enemy level each stage (since v22.6). The doc fix is seb-igp PR #11. Every suite passes (31 solo, relay, 9 online, and 3 online against the live site); leg.py's element-chip check fails on v22.5 just as often (measured fight by fight). Stage 1: Gunsmith 6 hits to go down, Bulwark 7, Medic 4; against a 5-enemy pack, one grenade or flask kills 4, and the turret kills all 5 in about 14 s.
- **2026-12-16** (Seb asked for a reread of both docs) The handbook and the IGP design doc were checked against live v22.9. Fixed what had gone stale (the live version, the thread table, next steps, and the claim that threads can't reach seb.how) and added what threads were missing: how to run the tests in a cloud thread (`test/README.md` in seb-igp, moved there from project memory), that a merge yes covers only the PRs it names, and that every PR carries a short critical review and adds its unconfirmed choices to the design doc's "Still open". Found while checking: gun items that only work on a dash (Dash Fan, Smoke & Mirrors, bayonets) do nothing for the Bulwark and the Medic; it's in "Still open" for Seb. Slimmed down on Seb's pick, because every thread reads both docs before it starts and that costs his usage: the IGP changelog moved to `docs/changelog.md` and the co-op build history to `docs/notes-multiplayer.md` (the design doc went from 131 KB to 78 KB, nothing deleted); a project's own decisions now go in its design doc and changelog, and this log keeps the shared ones, so a game PR no longer needs a handbook PR; the project copies are refreshed from `main` after each merge and never edited first.
- **2026-12-16** (Seb, after a v22.9 playtest) IGP v22.10 (seb-igp PR #13, merged on Seb's yes, live): a stage has one built gun, the boss's; gun boxes, elites and Lady Lux give bare bodies with no parts, so you build your guns in the Hideout (Seb: with another gun drop always coming, nobody builds one). Harder difficulty makes enemies tougher, not more: the cap stops at 15 solo. The next wave waits until a quarter of the cap is left, then a quiet break; back-to-back waves only from Insane. The Medic's blink goes 220 px the way you walk. Drops in the portal slide out so E can take them. The UI rework from the same playtest is v22.11.
- **2026-12-16** (Seb) Standing rule added to About Seb: question his decisions too. When one looks off, Claude says so with the reason and an alternative, and they discuss it until they reach common ground, because different perspectives help build a good game.
- **2026-12-16** (Seb, evening) Body parts are rare (about one a stage; a stage with none is fine), so they have no level: skill damage climbs with the enemy level at each stage (v22.17, seb-igp PR #20, merged on Seb's yes; level 1 in v22.15-v22.16). Boots become universal: the movement skill belongs to the class, and boots any class can wear add one effect by brand (speed, a sooner dash or blink, an element trail, a blast, a mine), with rarity raising the number. Belt and chest parts stay per class. The Bulwark's ram no longer knocks down elites (Seb picked this over a wait between knock-downs). Details and Claude's fill-ins: the IGP design doc, "Character parts".
- **2026-12-16** (Seb, night) IGP character parts settled before build step 10 (design only, seb-igp PR #22): every brand has an ability (Belt) and a passive (Chest) for every class, 24 + 24, each with its own legendary; rarity raises numbers instead of adding random perks; classes have no traits (mid-stage bolting, the ram and fast revives become parts); the Bulwark's plates become Glass Guon style (stop bullets, all shatter on a hit, found, never regrow) with 4 hearts; one kind of mark. Standing design rule: never "once a wave", because players can't see waves.
- **2026-12-16** (night, Seb asked for a reread of every doc before the next big step) The handbook, the IGP design doc, both READMEs, the working notes and the project's memory were checked against `main` (v22.17). Fixed what had gone stale: the handbook still told threads to update both copies of a doc together and to write changelogs into the design doc, and the design doc still gave character parts a level and co-op a cap of 40. The step 10 questions it found (the heartbeat with glass plates, armor for the Gunsmith and the Medic, two names used twice) are in the design doc's "Still open" with Claude's readings, and the build order proposes shipping step 10 in five pieces. Seb then picked the order: step 10 next, then 8 (gems) and 9 (Cold Storage), because the gem tunes and Cold Storage both build on the finished character parts.
- **2026-12-16** (night, Seb said yes to slimming the docs again) The two docs had grown from 128 KB to 174 KB in a day. The IGP part tables moved to seb-igp `docs/parts.md` and the v17-v18 bot notes to `docs/notes-playtests.md` (design doc 120 KB to about 103 KB); this log's entries from 10 to 15 Dec and the finished multiplayer plan moved to `docs/history.md` (handbook 54 KB to about 35 KB). Nothing was deleted. The rule for keeping them lean is under Docs and memory.
- **2026-12-18** (Seb asked how to put the game on itch.io) Illegal Gun Parts gets a copy on itch.io as well. Seb uploads it by hand, using the zip that seb-igp's `build.py` makes (`dist/igp-itch-<version>.zip`, since v22.43, seb-igp PR #49). seb.how/igp stays the main home and the link we share. itch plays the game from its own address (`html-classic.itch.zone`) in a frame, so the copy's rooms and relay stay at seb.how, which lets `https://*.itch.zone` pages in. Any itch game could use them too, and the rate limits still hold. Saves don't carry over between seb.how and itch. This fits "If it ever makes money": a free copy on a portal, with no exclusive deal.

## Open questions and small to-dos
- Buy Me a Coffee link in the about section, once Seb has one.
- "How I made it" pages (seb.how/<name>/how), starting with the game.

## Next steps
1. Seb: playtest v22.17 (saved characters, runs that start and end in the Hideout, the ram on elites) and look over the IGP design doc's "Still open": the step 10 thread builds Claude's readings listed there unless Seb says otherwise.
2. The next version's step 10 (character parts, in pieces, see the design doc's "Build order"), then steps 8 and 9, one at a time, then 11 and 12: about 2 or 3 steps a day fits the usage limit.
3. Play a whole run online with a friend from two homes (online co-op's finish line). The co-op economy is still open.
4. Optional: the relay secrets on the Previews Base (Seb, at his PC), only if friends should test future rounds before they go live.
