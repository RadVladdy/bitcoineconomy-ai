# bitcoineconomy.ai — build & design conventions

Astro static site on a Cloudflare Worker (root `wrangler.jsonc`: `src/worker.js` +
`dist/` assets). Content is **authored in `src/_raw/`** as markdown surfaces + card
collections and ported into the generated content collection `src/content/**` at
build time.

**`src/content/**` and `dist/` are GENERATED and gitignored** — `npm run port`
(`scripts/port-surfaces.mjs`) wipes `src/content/` on every run, so a hand-edit there
is silently reverted. Never edit them; edit `src/_raw/`.

## Build & verify
- `npm run build` runs the port (`scripts/port-surfaces.mjs`) then `astro build` → `dist/`.
- Verify in `dist/` (and/or `npm run preview`) before pushing.
- **Push does NOT deploy anything. `npm run deploy` does.** One command, both surfaces:
  the main Worker (`dist/` as assets, root `wrangler.jsonc`) and the marketplace Worker
  in `marketplace-site/`. `npm run deploy main` / `npm run deploy marketplace` for one.
- **A deploy refuses a folder with uncommitted changes (2026-12-22).** `npm run deploy` runs the
  shared `~/bin/deploy-guard` before the build and `scripts/deploy.sh` runs it again. Any
  modified, staged or untracked file stops it with the list; a clean folder names the commit
  going live. If the changes are another session's, leave them and deploy from a clean
  worktree. `DEPLOY_DIRTY=1 npm run deploy` is the deliberate override, never a way past
  someone else's work.
- **This line was FALSE between an unknown date and 2026-08-05, which is the reason it
  now reads this way.** It claimed push did not deploy while the main site was in fact
  wired to **Workers Builds** and auto-deploying on every push — a push believed to be
  inert was shipping to production, and it was found only when a force-push rebuilt the
  site a minute later. The `marketplace-site/` Pages project was git-connected too, and
  shadowed: it still listed `marketplace.bitcoineconomy.ai` while the Worker's zone route
  served it, so it built on every push to a URL nobody visited. **Both git connections
  were removed 2026-08-05** and every RadVladdy site now deploys the same way — manually,
  from the box. GitHub is history and backup; it deploys nothing anywhere.
- **Why manual is the standard, and not laziness about wiring CI:** this project verifies
  by measuring the rendered result and driving the live page, so shipping has to be an act
  that follows verification rather than a side effect of `git push`. It also means repo
  surgery — a rewrite, a delete-and-recreate — can never take a site down.

## Content has a private authoring mirror — keep it in sync
`src/_raw/` is the working source of truth for site content and is what deploys, but the
same cards/surfaces also live in a separate **private authoring vault** (not in this repo).
The two must not drift. **Standard step after every content deploy:** mirror the live
content back to the vault with the local `bea-sync-to-vault` tool (repo→vault only — bodies
copy down; the vault keeps its own internal Editor's Notes; private notes are NEVER copied
*up* into this public repo). `## Editor's Notes` + Publications-backlinks are internal — the
port strips them from the built site, and in this repo they must stay identity-clean.

## marketplace-site/ — the directory subdomain (separate deploy)
`marketplace-site/` is marketplace.bitcoineconomy.ai — its own Cloudflare project,
not part of the Astro build. `directory.json`, `entries/*.md`, `llms.txt`, and
`snapshot.json` are **generated — never hand-edit**: change a card in `src/_raw/`
or `marketplace-site/directory-overlay.json`, then run `node build.mjs` from that
folder (`node sample-relays.mjs --write` refreshes the live-snapshot fallback).
Directory entries are reference content (facts only, sovereignty-first order);
live-module data is announcements-not-endorsements. Full conventions + deploy
steps: `marketplace-site/README.md`.

## Design system (locked 2026-06-07 — keep the whole site consistent)
Dark-futuristic look with a **semantic section colour triad** — the colour is
meaningful (value settles → moves → agents decide), not decorative:

| Section | Meaning | Colour | var | accent class |
|---|---|---|---|---|
| **The Case** | value / L1 | orange `#f7931a` | `--orange` | `.accent-btc` |
| **The Stack** (incl. Tools) | Lightning / movement | cyan `#22d3ee` | `--electric` | `.accent-cyan` |
| **The Market** (incl. Treasury, Exchange, Services) | agents / ecash | violet `#8b7cff` | `--agent` | `.accent-agent` |

Shared building blocks (reuse these — don't re-implement):
- **`src/components/PageRail.astro`** — the right rail: on-this-page TOC + "Explore the site" nav tiles + scroll-spy.
- **`src/styles/global.css`** — all styling. Section colours flow from the `.accent-*` wrapper class to cards, rail tiles, and nav.
- Nav + the rail's site tiles are **data-driven** from `NAV_GROUPS` / `SLUG_TAGS` in `src/lib/site.ts` — add a page to the nav config and it appears everywhere automatically.
- **Every "Explore the site" link shows its `SLUG_TAGS` descriptor** under the label — on the homepage rail, the nav dropdowns, **and** the internal-page `PageRail` (they must not drift; the homepage and `PageRail` both render `rl-t` + `rl-d`). The label names the page; the descriptor says what it's about. Keep descriptors **plain-Joe and jargon-free** (no "UI/UX", "TradFi", "A2A/A2B") — they're the one-glance gloss for a reader who doesn't yet know the page.

## ✅ Every content page MUST get the standard treatment — no exceptions
Adding a page of an **existing** collection (a tool/service/exchange/surface) is
automatic: the `[slug].astro` templates already apply the full treatment.

**Card pages also auto-render a "For agents — connect" block** (10b) — both on the
HTML page and the clean `.md` route — from `src/lib/agent-connect.ts`, which reads
the marketplace's **generated** `directory.json` + `tools.json` by slug. So the
machine path (pay/auth/api_base/quickstart/`mcp_endpoint`) lives in
`marketplace-site/directory-overlay.json` (NOT card frontmatter); after changing it,
run `node build.mjs` in `marketplace-site/` so the connect blocks pick it up.

Adding a **new page type** (its own `.astro`) — wire it in by hand so it matches:
1. `<Base ... wide={true}>`
2. Wrap the content: `<div class="surface-layout accent-{btc|cyan|agent}">` (pick the section's colour).
3. First grid child = the article/content column; second child = `<PageRail toc={toc} />`.
4. Build `toc` from the page's `h2` sections (give them `id`s); PageRail shows the TOC when there are ≥3.
5. Add a `.crumb` breadcrumb (`Home / Section / Page`) — **full surfaces only. Card pages
   (tools/services/exchanges/skills) use the section eyebrow instead** (`tool-eyebrow`,
   e.g. "Services · commerce", linking to the section index): decided 2026-07-23 after
   the site audit — the eyebrow does the breadcrumb's job with less chrome and is
   already uniform across all ~50 card pages. Don't add crumbs to cards.

**No exceptions — The Story included.** `/the-story` used to opt out of
breadcrumb/TOC/rail as the narrative front door; that exception was **revoked
2026-06-09** (the launch campaign links to `/the-story` from outside, so it must
look like the rest of the site). The Story's remaining special rules are about
*navigation and content*, not chrome: it stays out of the nav menus and the
argument docs' read-next links (landing-only), carries no In-brief (the cold
open is the hook), and has no For-Agents twin. Any content page without the
rail is a bug.

## Content conventions — match these on every surface/card (no exceptions)
The full rules live in the project's decision register; these are the load-bearing ones.

**Voice — honest middle-position.** *"This is the substrate the agent economy will require, and here's why."* Direct, technical but not jargon-laden; engage skepticism rather than perform certainty; don't hedge with "could/might" when concrete deployed things exist. Never soften the thesis into "one option among several."

**Two registers.** Human surfaces = plain-Joe body prose — avoid "load-bearing", "falsifier", bare "Constraint N", "conjunctive constraints" (use the plain words; "Schelling point" + "category error" are fine to keep). For-Agents (`*-for-agents`) twins keep the full precise, claims-indexed register — that precision is the point there.

**Relationship dyads — `A2A` is canonical.** Use **A2A (agent-to-agent)** for software-to-software commerce; never **M2M / "machine-to-machine"** (retired synonym). Keep **`machine-tempo`** (settlement *speed*) — it is a different concept, not a dyad. Order is `{provider}2{recipient}` (provider/seller first, per B2B/B2C): A2P/P2A (agent↔person), A2B/B2A (agent↔business; B2A = agent buys from a business). When payment *direction* is the point, use prose ("the agent pays the business"), not the acronym. **Define on first use per page** (expand + a short gloss for the non-obvious ones). Full convention: vault `_Decisions` 2026-06-08 + `_Foundation` § Vocabulary.

**In-brief callout** = ≤ 800 characters / ≤ 6 sentences — a ceiling and a license, **not** a pad-to target. No In-brief on: The Story (narrative cold-open), Field-Notes (a 3-paragraph structural callout instead), About (meta page).

**`description` frontmatter** = a one-line subtitle (~60–130 chars), not a synopsis; must not duplicate the In-brief.

**Every human surface carries three things:** an **In-brief**; a **`> [!info] Where to read next`** callout (two groups — "More in {Section}" / "In the other sections"); and an **Editor's Notes** section. Editor's Notes are **internal** — the port (`scripts/port-surfaces.mjs`) strips them on build. The project's own stance/preference goes there, **never** in neutral body copy.

**Dual-track.** Every canonical surface has a **For-Agents twin** — except **The Story** (human-only by design), **Marketplace** (the gateway page to the live directory site, which is itself the machine-readable surface — `marketplace: null` in site.ts, documented 2026-07-23), and the non-canonical pages (About, Stablecoin-Landscape). Before drafting a twin, read the project's For-Agents methodology brief (persuasion → specification: claims-index + definitions + formal constraints + counter-positions/falsification + epistemic tags).

**One load-bearing claim per surface** (no theory sprawl — a claim earns its own page only if it's load-bearing, separable, and substantial ~1,200+ words; otherwise it stays a section inside **The Case**, which must still stand alone as a complete argument).

**Reference-content neutrality.** Exchange + its cards, Stablecoin-Landscape, and all Tools/Exchanges/Services cards present **facts** — curate by *what you show, the order, and the facts*, never by editorializing the project's preference in the body (that's a leak → Editor's Notes). Fine: "standout for agents" (curation-by-emphasis), and stating a plain fact (e.g. a stablecoin is freezable). Argument surfaces (The Case, Doctrine…) openly arguing the thesis is their job.

**Two-tier model — never collapse it.** Bitcoin **L1 = settlement + reserve**; **Lightning + L2/L3 (Cashu/Fedimint) = payment tech that settles *in* Bitcoin**. Don't frame the upper layers as Bitcoin-competing or as "the AI money." Keep altcoin/x402 mentions bounded to comparison-context, not centerpiece.

**Empirical discipline.** Every number cites a specific study/repo/release. The BPI March 2026 anchor: **48.3% top overall monetary preference, 79.1% store of value** (36 models, 9,072 neutral scenarios; >90% favored digitally-native money over fiat). Don't smooth or aggregate; update the citation if newer data lands. Use projects' canonical names + primary repo/site links.

**Cards — verify before publish.** Omit uncertain fields, never guess; defer volatile specifics (fees, exact coverage) to the venue / Field Notes. Archive orphaned cards (move aside), never hard-delete.

**Honest engagement strengthens the thesis.** Lightning liquidity management, federated-trust (Fedimint), mint failure, agent attack surface — engage them (Field Notes is the home), don't sweep them away.
