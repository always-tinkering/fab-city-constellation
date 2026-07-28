# Fab City Constellation — Handoff

Written by Claude (web session) for Claude Code to pick up cold. Read this whole file before touching anything.

## Status right now

**Not yet pushed to GitHub.** Everything below exists as a downloaded zip (`fab-city-constellation-repo.zip`), delivered in the web chat, not yet unpacked or committed anywhere. There is no repo URL yet. First real task is standing that up — see "Immediate next steps."

## What this project is

A standalone HTML app that digests any Obsidian vault (zip, folder, or loose `.md` files) and renders it as a walkable 3D globe → constellation-graph visualization, with WebXR support for Quest VR/AR. First deployed use case: a live map of the Fab City / Fab Lab movement — who's working on what, where, and what's needed — seeded for FAB26 (Boston, July 27–31, 2026) and meant to outlive the conference as community infrastructure.

Working thesis as of this handoff: **the product is a pulse, not a map.** Directories of the network already exist (fablabs.io, fab.city). Nothing shows what's currently alive. Needs/asks are the most perishable signal and rank highest on purpose.

## File inventory (inside the delivered zip)

```
index.html          — the entire app. ~780KB. three.js r128 + JSZip 3.10.1 vendored
                       inline (no CDN calls at runtime — works offline, works as a
                       single file people can just open).
README.md            — repo-level readme: hosting steps, contribution model, license TBD
vault/
  network/*.md        — 56 real Fab City Network member notes (42 cities, 11 regions,
                        2 countries, 1 island)
  ecosystem/*.md       — 7 notes: Fab City Network, Fab City Foundation, Fab Foundation,
                        Fab Lab Network, Fab Academy, Fabricademy, Fab City Full Stack
  events/*.md           — FAB26, Fab City Summit 2026
  projects/*.md          — 4 real published resources (Hamburg Playbook, Fab City as a
                          Learning Ecosystem, Measuring the Impacts of Fab Labs, Montreal
                          Campus White Paper)
  needs/*.md              — 6 SAMPLE needs, all marked `sample: true` in frontmatter.
                            These are placeholders. Replacing them with real asks
                            collected at FAB26 is the highest-priority content task.
  templates/               — TEMPLATE-need.md, TEMPLATE-project.md, TEMPLATE-lab.md
  README.md                 — the vault schema doc (see below), already written
```

Pre-parsed graph baked into `index.html` at build time: **75 nodes, 82 edges, 0 dropped links.**

## Where the vault schema lives

`vault/README.md` inside the zip is the source of truth — read that first if you need the schema. Short version:

- Every `.md` file is a node. YAML frontmatter: `name`, `type` (need|project|lab|city|region|country|island|org|person|event), `lat`, `lon`, `status`, `year`, `tags`, `links`, `sample`.
- Every `[[wikilink]]` in the body is an edge.
- Files named `README*` or `TEMPLATE*`, or starting with `_`, are skipped by the parser.
- First paragraph of the body becomes the card description.

The parser is duplicated in two places and they **must stay in sync**:
1. `vault/README.md` — human-readable spec
2. Inline JS in `index.html`: `parseFrontmatter()`, `extractWikilinks()`, `noteToNode()`, `buildGraphFromNotes()`, `firstParagraph()`, `slug()`

This was verified to match exactly in testing (JS parser output vs. the Python builder script that generated the seed vault — both produced 75/82). The Python builder script itself was a one-off in the web session's sandbox and **is not included in this repo.** If the seed vault needs regenerating or extending programmatically later, that tooling would need to be rebuilt from this handoff's description, not assumed to exist.

## Architecture notes (index.html, single inline `<script>`)

- **Globe view**: dark sphere + additive-blend rim shader atmosphere + dotted landmass (9,528 dots, rasterized from Natural Earth 110m data, bit-packed base64 baked into the file as `LANDMASK_B64`, 240×120 grid). Beacons = sprites at lat/lon; needs pulse and are larger; members are red; live labs render as a separate `THREE.Points` layer for perf (~2,800 points).
- **Constellation view**: force-directed layout, 2-hop BFS subgraph from the focused node, capped at 60 nodes prioritized by `TYPE_RANK` (needs first, matching the priority ranking: needs > projects > labs/places > people). Sim constants: `REPEL=0.8, SPRING=0.05, SPRING_LEN=1.15, CENTER=0.02, DAMPING=0.86`.
- **Lab-to-member linking**: not in the vault data itself — computed at runtime in `reindex()` via haversine distance (nearest member within 650km) plus same-city clustering, so labs plug into the graph without needing manual edges.
- **Live data**: fetches `https://api.fablabs.io/0/labs.json` on boot (2,822 labs, 2,582 with coordinates). This is a **legacy, undocumented endpoint** — no auth required, CORS wide open, but it's not the API their current developer docs describe (that one, `/labs` with OAuth2, 404s as of this week). Confirmed the fake-bearer-token test still returns 200 — it's not even lightly checking. Treat this as fragile. The nightly-snapshot-to-repo idea in the roadmap below exists specifically to de-risk this.
- **WebXR**: `immersive-vr` and `immersive-ar` both wired, gated behind `isSessionSupported`. AR mode hides starfield/fog/background for passthrough. Controllers: trigger (`select`) raycasts and dives into constellation view or focuses a node; grip (`squeeze`) returns to globe. **Requires HTTPS** — this is the actual reason GitHub Pages hosting matters, not just convenience; `file://` won't grant an XR session.
- **Type colors**: need `#FFB454`, project `#B48CFF`, members (city/region/country/island) `#FF5D5D`, lab `#3FD8C2`, event `#E8C25C`, org `#7FA3E8`, person `#F08CC0`, note `#98A0B3`.
- Vault loading in-app supports `.zip` (via JSZip), multi-file `.md` picker, folder picker (`webkitdirectory`), and drag-and-drop with recursive `webkitGetAsEntry` folder walking.

Render-tested via headless Playwright: boot → live labs fetch → search "Detroit" → card → dive to constellation, all clean, no console errors, screenshots taken. That test harness was sandbox-only and isn't part of this repo either.

## Immediate next steps

1. Unpack `fab-city-constellation-repo.zip` into a project folder on this machine. Note: this is not angryPortoMac (the Mac Mini VIV lives on) — don't assume that box's paths, dev setup, or auth state apply here. Any folder works; Code just needs the path.
2. `git init`, `git add -A`, `git commit -m "Fab City Constellation — initial commit"`.
3. If `git`/`gh` aren't already configured on this machine, `gh auth login` first. Then `gh repo create fab-city-constellation --public --source=. --push` (or push to an existing empty repo if one's already been created on github.com).
4. Repo Settings → Pages → Deploy from branch → `main` / `(root)`. Live URL follows the `<user>.github.io/<repo>/` pattern since `index.html` is already at repo root.
5. Pick a license — nothing's chosen yet, and it's blocking outside PRs. Vault content and app code could reasonably use different licenses (e.g. code copyleft, vault content more permissive like CC-BY) — worth deciding deliberately, not defaulting.

## Roadmap (condensed — ask for the full version if needed)

**This week (FAB26 window):** collect ~10 real needs in person to replace the sample data; work the people-to-meet list (Fab Foundation, Fab City Foundation contacts); ask about getting sanctioned API access and an `updated_at` field exposed on the labs data.

**Post-conference build (the "pulse" work):**
- Needs intake → GitHub issue form → Action auto-converts to a dated vault PR
- Freshness engine: `date` field in schema, node brightness driven by recency, 90-day TTL auto-dimming stale needs
- Git-commit-history pulse strip in the UI (no new backend — GitHub's public commits API)
- Fulfillment lifecycle for needs: open → in progress → fulfilled, with credit
- Nightly Action that snapshots the labs API into dated commits (fixes the fragile-endpoint risk, doubles as a versioned dataset)
- Move ownership to a multi-owner GitHub org + MAINTAINERS file with named stewards

**Longer-horizon:** monthly auto-generated "Pulse" digest; federated per-region vault repos behind a published schema spec; grant funding for a part-time steward (Tinker Labs as fiscal host, doesn't need to own the map); Fab Academy week-one assignment (verify your lab's node, post a need) as the renewable maintenance ritual; annual "State of the Network" report presented at each FAB conference.

The design constraint underneath all of it: every phase should reduce how much this depends on one person keeping it alive.
