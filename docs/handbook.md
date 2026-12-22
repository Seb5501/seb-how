# seb.how handbook

The shared reference for everything Seb builds: the website, the game, and every project after it. It's written mostly for Claude (the coordinator and every thread), so a thread can start work without asking Seb what an earlier thread already knew.

The master copy is `docs/handbook.md` in the `seb-how` repo, changed only by PR. The claude.ai project keeps a copy in its files (`knowledge/claude/seb-dev-handbook.md`) that every thread can read at once; after a merge, the thread copies `main`'s file over it (see "Docs and memory").

## Start here (every thread)
1. **Read this handbook,** at least "About Seb" and "How we work".
2. **Read the project's design doc start page,** then only the topic file your job touches. For Illegal Gun Parts: `docs/design.md` in seb-igp (it maps every other doc). For seb.how itself: this handbook.
3. **Read the project memory index** (`/channel_private/MEMORY.md`) and the notes that bear on your job: a paused thread may have left its state there.
4. **Work on your own branch from the latest `main`,** test everything (for the game: `test/README.md` in seb-igp), and open a PR. Nothing reaches `main` without Seb's yes.
5. **Write down what you changed and decided** in the same PR (the design doc's topic file and the changelog), and a short memory note for what a later thread would otherwise have to ask Seb again.
6. **After the merge,** copy the changed docs over the project copies (command under "Docs and memory") and resolve the thread.

## Principles
- **Build for later, ship for now.** Each choice should still work with more projects, more players, more people working on it, and things being shared publicly. When a cheap choice now would be expensive to undo later (a URL people share, an account owner, a data format), take the durable option.
- **One place for each fact.** Shared things (accounts, domains, hosting, conventions, decisions) live here. Project things live in that project's doc. Code lives in GitHub.
- **Everything reproducible.** Settings that can live in a repo (routing, build config, redirects) live in the repo, not only in a dashboard.
- **Write decisions down** with the date and the reason, so nobody has to rediscover why.

## About Seb, and how we work together (from Seb, 2026-12-11, with later rules)
- **Goals, in order:** learn, have fun, share what he makes with his friends. Money is welcome if it happens, but it is not the aim. So: prefer free tiers and simple setups, make things easy to share (links, invites), and favour what's fun to build and play over what would monetise best.
- **Open-minded:** always recommend a better way when there is one, even if it changes his plan, and say why. Point out Claude features that would do something better.
- **Learning:** explain the why behind choices as we go, not only the what. New concepts get a short plain explanation the first time they come up.
- **Transparency:** say what's certain and what's a guess, what something costs, what Claude can't do or can't see, and the trade-offs of each option.
- **Conversation and questions:** ask when a decision is his to make; questions are welcome, not a nuisance. Keep notes (this handbook, the decision log, design docs) up to date as we go.
- **Critical thinking, all the way through (Seb, 2026-12-15):** nothing gets added just because it was planned or asked for: everything needs a meaning. Question each piece (does it fit, does it repeat something we have, would it work better as something else) and say so when something seems off; Seb is always open to changes. No lazy shortcuts: we're doing this for love of the game. In practice: critique a design before building it, and again before the merge (the changelog entry's "critical review").
- **Question Seb's decisions too (Seb, 2026-12-16):** his own choices get the same scrutiny. When one of his decisions looks off from our side (it clashes with something we have, costs more than it gives, or another idea would serve his goal better), say so, with the reason and an alternative, and discuss it with him until we reach common ground. Different perspectives help build a good game.
- **Text rule (Seb, 2026-12-17):** text people see says only what a thing does, short and intuitive, so players read little. No clarifications in brackets (no "(passive)" on a chest part), no hand-holding, and game text never mentions other games.
- **Interfaces (Seb's taste, 11-18 Dec):** use the full screen width and fit menus on one screen; symmetry and cards of one size; colour over symbols; the most useful number first (damage per second on a gun); drag and drop over buttons; no repeated text; a brand tag on every item.
- **Merges:** Seb likes them one at a time, and a yes covers only the PRs it names.
- **His usage limit is shared** by the coordinator and every thread, so docs stay lean (every thread reads them) and only one or two threads build at once.

## Where everything is
| What | Where |
|---|---|
| seb.how, the homepage (a dark numbered index of all projects; /about/; www redirects here) | repo `Seb5501/seb-how`, files in `public/`. Live since 2026-12-11 |
| seb.how/igp, Illegal Gun Parts (top-down looter shooter, guns built from parts) | repo `Seb5501/seb-igp`. Live: **v22.49** (19 Dec). seb.how/igp is the public daily run; the full game (normal runs, co-op) is the lab at seb.how/igp/lab/, locked: it opens only after Seb's key link (the Worker secret `LAB_KEY`). Connection test at /igp/nettest; co-op rooms at seb.how/igp/room/<CODE> |
| seb.how/<name> | each future project at its own short path, repo `seb-<name>` |
| seb.how/<name>/how (idea) | an optional "how I made it" page per project |
| This handbook and its history | seb-how `docs/handbook.md`, `docs/history.md` (older log entries, finished plans, the old separate chats) |
| IGP design doc | seb-igp `docs/design.md` (start page with a map of the topic files in `docs/design/`), `docs/code-map.md`, `docs/changelog.md`, `test/README.md` |
| Project copies of the docs | project files `knowledge/claude/`: `seb-dev-handbook.md`, `illegal-gun-parts-prototype-design.md` (the IGP start page) and `igp-design/` (its topic files) |
| Project files (screenshots per version, mock-ups, the itch zip, Seb's uploads) | `/mnt/project-files/`, indexed in its `README.md` |
| Project memory (working notes) | `/channel_private/`, indexed in `MEMORY.md` |

Old addresses keep working through redirects: seb-igp.vercel.app → seb.how/igp (permanent, via `vercel.json`). The claude.ai artifact copy of the game is an old preview (it stopped at v18), not the address to share.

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
- Commit messages and PR descriptions end with the attribution lines given in each session.
- Routing, redirects and build settings are files in the repo (e.g. `wrangler.jsonc`), so moving hosts never depends on remembering dashboard clicks.
- **GitHub from a thread:** only `gh api` (REST) works. After opening a PR, add `Seb5501` as assignee (a review request is refused, since the PRs count as his). Merge with `gh api -X PUT repos/Seb5501/<repo>/pulls/<n>/merge -f merge_method=squash`, only after Seb's yes.
- **Gotcha (17 Dec):** the squash-merge API answers HTTP 500 ("unexpected end of JSON input") when the PR's head is a merge commit of `main`. Bring `main` in by restarting the branch from `main` or by flattening it to one commit with the same tree (`git checkout -b tmp origin/main && git merge --squash <branch>`, commit, force-with-lease to your own branch), not by a merge commit.

## How we work: coordinator and threads
Since 2026-12-13 the seb.how project runs on claude.ai's "Let Claude coordinate this project": one coordinator and its threads share this handbook, the project's files and memory, and the two repos. (Before that, work ran in separate chats: `docs/history.md`.)

**Who does what**
- **Seb** decides: designs, balance, anything that can't be undone, and every merge. He writes in the project chat (or straight into a thread) and playtests what ships.
- **The coordinator** lives in the project chat. It answers quick questions itself, starts a thread for each piece of real work with a short brief, passes Seb's follow-ups to the right thread, keeps the number of busy threads low, gives out version numbers, and sums up for Seb when a thread finishes or needs him. It doesn't code.
- **A thread** does one job end to end, named for its job in plain words ("Fix invisible boss for co-op guests"), and is resolved when its PR is merged.

**Life of a thread**
1. **Started:** the coordinator opens it with Seb's message and a short brief: what to do, what not to touch, and which doc holds the design.
2. **Working:** it follows "Start here" above, on its own branch (claude.ai names it `claude/project-thread-<id>`).
3. **Ready:** every test suite passes on the branch, online ones included (`test/README.md` in seb-igp), solo plays as before unless the change means to change it, and anything visible has a screenshot. The changelog entry has a short **critical review** (what might not work, which numbers are first guesses), and anything the thread decided that Seb hasn't confirmed goes in the design doc's "Still open". Then it opens a PR to `main` and tells Seb in one line.
4. **Merged:** Seb merges it on GitHub, or says yes in the project and the thread merges it. Merging deploys: Cloudflare builds every change to `main`. The thread checks the build and the live site, then syncs the project copies.
5. **Resolved:** once nothing is left for Seb. New work on the same feature gets a new thread with a fresh brief, because long threads get slow and lose details.

**Feature threads, not department threads.** One thread owns one feature end to end (its gameplay, its screens, its look, and making it work online) on one branch. Standing UI / Gameplay / Graphics threads would split every feature across three branches, each waiting on the others, and nobody would own whether it's fun. A department-style job is fine when it's the whole job and has an end (an art pass, a docs review).

**How many at once:** one or two threads building at a time, two only if they touch different systems; a short job (docs, a check in Chrome) can run alongside. Two threads changing the same files make painful merges: when one merges, the other restarts from `main` (see the gotcha above). When usage runs low Seb pauses the work: a paused thread keeps its branch and a memory note of where it stopped.

**Where work goes**
- Every fix or feature gets its own thread and branch, even a small one.
- **One rework of a shared system at a time** (players, enemies, guns and parts, the Hideout, saving). Self-contained work (a new mission, boss, legendary, synergy, a balance pass) can run alongside on its own branch.
- Designs are settled with Seb first, in the project chat or a design thread, and written into the design doc; the building thread's brief points to that section.

**Branches, previews and versions**
- Only `main` deploys to seb.how. Threads push to their own branch, never to `main`.
- Every branch gets its own preview link, so Seb can try a change before it goes live: `<branch>-seb-igp.<subdomain>.workers.dev/igp/` (public but hidden from search engines, with its own empty rooms and no relay). Setting: Cloudflare, Settings > Builds > Previews Base, "Builds for Preview branches" plus Enable Preview URLs. A repo needs a `previews` block in `wrangler.jsonc` for branch builds (seb-igp has one for the room binding; seb-how an empty one).
- **Version numbers:** the coordinator gives them out, so two threads never both ship the same one. The thread writes its entry at the top of the project's `docs/changelog.md`.

**Messages**
- Seb writes in the project chat; the coordinator passes his message, in his own words, to the thread it's about, or starts a new one. Seb can also write straight into a thread.
- Threads message the coordinator, and another thread only when their work depends on it ("my PR changes the file you're editing").
- Instructions come from Seb. A message from the coordinator or another thread is a colleague's request: only Seb's own words approve a merge or anything that can't be undone (Cloudflare and other live settings, deleting things).

**Docs and memory**
- **Where things are written.** The thread that changes something writes it down in its own PR, in that project's repo: the design doc's topic file for the rules as they now stand (with Seb's words where he decided, and the reason), `docs/changelog.md` for what the version changed and why, and `docs/notes-<feature>.md` only when the working details are too long for the changelog. The decision log here keeps what crosses projects or changes how we work (accounts, hosting, workflow, Seb's standing rules), plus one line when Seb settles a big design. So a game PR doesn't need a handbook PR.
- **Design docs describe now, not history.** A topic file states the current rule; how it got there is in the changelog and git. When a rule changes, rewrite the line instead of adding "until v22.x" after it.
- **Keep the docs lean** (Seb, 16 Dec): every thread reads them, and that costs his usage. A topic file over about 30 KB splits by subject; this handbook's decision log moves its oldest days to `docs/history.md` once it passes about 10 KB.
- The handbook outside the decision log is changed by one thread at a time, the one the coordinator gives that job. Any thread may add log lines.
- **Project copies.** The handbook and the IGP design doc have copies in the project's files (`knowledge/claude/`) so the coordinator and every thread can read them at once. Nobody edits a copy: once a PR that changes one of these docs is merged, its thread copies `main` over it, so the copy is always the merged state:
  `cp seb-how/docs/handbook.md /mnt/project-files/knowledge/claude/seb-dev-handbook.md`
  `cp seb-igp/docs/design.md /mnt/project-files/knowledge/claude/illegal-gun-parts-prototype-design.md && mkdir -p /mnt/project-files/knowledge/claude/igp-design && cp seb-igp/docs/design/*.md /mnt/project-files/knowledge/claude/igp-design/`
  The changelog, test guide, code map, working notes and `docs/history.md` live only in the repos.
- **Project memory** (`/channel_private/`, shared by the coordinator and every thread) keeps short working notes: what a running or paused thread is doing and where it stopped, Seb's answers that haven't reached a doc yet, open items. One note per subject, indexed in `MEMORY.md` (current notes first, finished threads' notes in their own list). Before writing a new note, look for the subject's note and update it. Anything a repo can hold (how to run its tests, a code gotcha) goes in the repo instead.

**Seb's computer, Chrome and unattended work (verified 2026-12-12; test a mechanism again before promising it)**
- **Chrome:** Cloudflare dashboard changes and checks go through Seb's Chrome (Claude in Chrome), only when he has it open and connected, and Cloudflare changes need his yes. The live site itself is reachable from a thread's cloud workspace since 2026-12-15: `curl https://seb.how/igp/`, and two-browser tests against seb.how with real rooms.
- **Scheduled task (works):** a one-time or repeating task that starts its own fresh session at the set time. A run has no memory of any chat or thread, so its prompt must say everything and point to this handbook. To use Seb's Chrome it must be tied to his computer. It counts against the same usage limit and can't approve permission prompts.
- **Computer use on Seb's PC (works, with limits):** Claude controls apps Seb grants (one approval per session). Browsers are view-only to it (websites go through Claude in Chrome), terminals and code editors are click-only, and the Claude app itself can't be controlled.
- **Seb's videos:** playtest videos can be transcribed in a cloud thread (project memory, `video-transcription.md`).

## Hosting plan
- **Live (2026-12-11):** Cloudflare serves seb.how (repo seb-how) and seb.how/igp (repo seb-igp), each deployed by Workers Builds on every push to `main`. Vercel only redirects the old game address (it serves a repo's `public/` folder automatically when one exists, which briefly broke the old link before the redirect).
- **How it's wired (set up 2026-12-11):** the homepage repo is a Cloudflare Worker named `seb-how` that serves `public/` on the custom domain seb.how. Each project is its own Worker with a route for its path (the game: Worker `seb-igp`, route `seb.how/igp*`); a route beats the custom domain on its path. A project's files sit in folders that mirror its path (the game's are in `public/igp/`). Settings live in each repo's `wrangler.jsonc`; Cloudflare's Workers Builds deploys on every push to `main`.
- **Adding a project:** new repo `seb-<name>` with its files under `public/<name>/`, a `wrangler.jsonc` with route `seb.how/<name>*`, connect it in Cloudflare; then add a row and a preview entry to the homepage's `index.html`.
- **Costs:** requests to static files are free and unlimited on Cloudflare, and HTTPS is free (.how doesn't force it like .dev, hence Always Use HTTPS below).
- **Multiplayer services:** Cloudflare Durable Objects for rooms (one object per game room; the Workers Free plan includes 100,000 requests a day, the $5/month plan when needed). The daily's leaderboard is one more Durable Object (`Board`, SQLite, since seb-igp v22.54), on the same plan. Cloudflare TURN for the relay, added after the first friend test (2026-12-12): first 1,000 GB a month free, then $0.05/GB.
- **www.seb.how (live 2026-12-13):** a proxied DNS record `A www 192.0.2.1` (a placeholder address; the rule answers first) plus the redirect rule "www.seb.how to seb.how" (Rules > Redirect Rules, from the "Redirect from WWW to root" template): `http*://www.*` → `https://${2}`, 301, query string kept, so http and https both land on https://seb.how with the same path and invite code. Cloudflare warns the rule "may not apply" because its check misreads the pattern; it works (checked with curl).
- **Always Use HTTPS (on since 2026-12-13):** SSL/TLS > Edge Certificates. Every http request to seb.how and its subdomains moves to https, keeping the path and query (checked in Chrome: http://seb.how/igp/?room=TEST landed on https://seb.how/igp/?room=TEST). No loop risk: the Workers don't redirect to https themselves. HSTS is still off.
- **Protection from day one:** spending limits and alerts on every paid service; short-lived relay passwords per game; rate limits on creating rooms.

## If it ever makes money (direction agreed 2026-12-11; not a goal, see About Seb)
- Free web version on seb.how to build an audience; ads or a game portal for reach later (since seb-igp v22.55 the daily has an itch.io copy that Seb uploads by hand).
- A paid Steam version with more content once the game is solid; the web version becomes its demo. Online co-op is a selling point. (Seb's direction since 22 Dec: a proper full game for Steam, the daily run as its free demo; the plan is seb-igp's `docs/design/full-game.md`.)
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

## Decision log
Entries before 17 Dec 2026 are in `docs/history.md`. When this log passes about 10 KB, its oldest days move there. A game's own decisions are in its design doc and changelog; this log keeps shared ones and one line per big design Seb settles.
- **2026-12-17** (Seb) Text rule: game text says only what a thing does, short and intuitive; no "(passive)" or other clarifications (now in About Seb).
- **2026-12-17** (Seb) IGP character parts: a belt or chest is one item per brand, and each class reads its own version of it. Step 10 (character parts) finished as v22.18-v22.27, with a new inventory (the character in the middle, one grid backpack, v22.23) and workbench (v22.25) from a redesign thread.
- **2026-12-17** (Seb) IGP Hideout shops redone around keepers who talk and an item of the day (v22.28). His order for the rest: gems and Violet's tunes (gems shared by every character, v22.30), Cold Storage kept simple (2 slots, v22.35), then the tutorial, "the most important" (v22.34 quiet stage screen, v22.40 first-time lesson and keepers' tips).
- **2026-12-17 to 18** (Seb, after playing each class and a 3-player co-op session) Playtest rounds shipped as v22.31-v22.46, one thread and PR each, merged one at a time on his yes. Big ones: boss shields come back once at half health and bosses enrage at 25%, touching an enemy hurts, all workbench changes are free, the van leaves when everyone stands in its bay.
- **2026-12-18** (Seb asked for every doc to be checked, reworded and better organized, "mostly for you and threads to work better") The IGP design doc (209 KB) became a 9 KB start page plus seven topic files in `docs/design/`, with a code map and a test guide table; this handbook got a "Start here" list, a map of every doc, and lost its stale status tables (the design doc's start page holds the build status); its 16 Dec log moved to `docs/history.md`; project memory's index now puts the notes a thread needs first and lists finished threads' notes apart.
- **2026-12-19** (Seb, after the "what's next" deck) IGP goes public as a daily-run demo: one seeded solo run a day for everyone (today's character, starter gun, 4 brands, 3 modifiers, a score; no co-op), with a global leaderboard next. The full game moved to a lab page locked by a key link (no password box, per the domain rules), and the game's repo goes private. Normal runs reopen with an unlock ladder if players ask (v22.49, seb-igp `docs/design/daily.md`).
- **2026-12-19** (Seb, before leaving for the evening) IGP's daily gets its global leaderboard (seb-igp v22.54: one ranked run a day, like Spelunky's daily, and practice runs after it that never count; the game's own Worker keeps each player's ranked run, nickname plus a hidden id, a word filter on names, Seb removes cheaters with his lab key) and an itch.io copy of the daily that posts to the same leaderboard (v22.55; Seb uploads the zip from `build.py` by hand). The older itch copy of the full game with co-op (seb-igp PR #49, seb-how PR #11) was closed unmerged: the public game is the daily now.
- **2026-12-19** (Seb made one) Buy Me a Coffee: buymeacoffee.com/sepastian, a link only (never a payment page on seb.how). It sits on the about page (row 04, "coffee"), and in IGP's title footer and the daily's run summary (v22.49).
- **2026-12-22** (Seb, after playing the Night Market look) IGP becomes a proper full game aimed at Steam: a choice of where to go after each stage, the Hideout only between runs, a campaign, meta progression and an unlock ladder. The daily run stays as its free demo, and the demo comes first, in the browser. After it the full game is built in Godot 4 with C# (Claude's pick after trying it, Seb's yes), and the workbench rides in a van between stages. What's decided, what's open and the build order: seb-igp `docs/design/full-game.md`.

## Open questions and small to-dos
- "How I made it" pages (seb.how/<name>/how), starting with the game.
- HSTS on seb.how (optional; Always Use HTTPS is on).
- The relay secrets on the Previews Base (Seb, at his PC), only if friends should test future rounds before they go live.
- Game work in progress and what's next: the IGP design doc's start page ("Build order", "Still open").
