# Fab City Constellation — Vault

This folder is an Obsidian-compatible vault that the Fab City Constellation app can digest.
Every `.md` file is a node. Every `[[wikilink]]` is an edge. That's the whole schema.

## Frontmatter
```yaml
---
name: Display Name          # optional, defaults to filename
type: need | project | lab | city | region | country | island | org | person | event
lat: 42.33                  # optional — pins the node to the globe
lon: -83.04
status: open | active | done
year: 2016
tags: [circular, textiles]
links: [https://example.org]
sample: true                # marks demo/template content
---
Body text. First paragraph becomes the description.
Link other notes like [[Barcelona]] or [[Fab Foundation]] to create edges.
```

## Contributing
Fork the repo, add or edit a note, open a pull request. The map is the merge history.
Files named README* or TEMPLATE* are ignored by the app.

## Provenance
The 56 network member notes were generated from the official dataset embedded at fab.city/network
(Airtable export, extracted July 2026). Needs marked `sample: true` are placeholders — replace them with real asks.
