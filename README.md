# Fab City Constellation

A standalone HTML app that digests an Obsidian vault and renders it as a
walkable 3D globe → constellation-graph visualization, with WebXR support
for Quest VR/AR. Seeded with real Fab City / Fab Lab Network data for FAB26 (Boston,
July 27–31, 2026) and built to outlive the conference as community
infrastructure.

The thesis: directories of the network already exist (fablabs.io, fab.city).
This shows what's currently *alive* — needs and asks are the most perishable
signal, and rank highest on purpose.

## Try it

Open `index.html` directly in a browser — no build step, no server, no
CDN calls at runtime. Works offline. Drag a `.zip` export of an Obsidian
vault (or the included `fab-city-vault/` folder) onto the page, or use the
in-app file/folder picker.

For WebXR (Quest VR/AR passthrough), the page must be served over HTTPS —
`file://` won't grant an XR session. See "Hosting" below.

## Hosting (GitHub Pages)

1. Push this repo to GitHub.
2. Repo **Settings → Pages → Build and deployment → Deploy from a branch**,
   branch `main`, folder `/ (root)`.
3. The app is served at `https://<user>.github.io/<repo>/` since
   `index.html` lives at repo root.

## The vault

`fab-city-vault/` is an Obsidian-compatible vault. Every `.md` file is a
node; every `[[wikilink]]` in the body is an edge. Full schema:
[`fab-city-vault/README.md`](fab-city-vault/README.md).

Note: `needs/*.md` are currently **sample placeholders** (`sample: true`
in frontmatter) — real asks collected in person replace these over time.

## Contributing

Fork the repo, add or edit a note under `fab-city-vault/`, open a pull
request. The map is the merge history. Files named `README*` or
`TEMPLATE*` are ignored by the app's parser.

The vault schema is duplicated in two places that must stay in sync:
`fab-city-vault/README.md` (human-readable spec) and the inline parser in
`index.html` (`parseFrontmatter()`, `extractWikilinks()`, `noteToNode()`,
`buildGraphFromNotes()`).

## License

- **App code** (`index.html` and any future source outside the vault):
  [GNU AGPL-3.0](LICENSE). Any hosted fork or modification must also be
  open-sourced.
- **Vault content** (`fab-city-vault/`): [CC BY 4.0](fab-city-vault/LICENSE) —
  free to reuse and adapt, including commercially, with attribution.
