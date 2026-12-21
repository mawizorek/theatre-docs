# Theatre Notes

Michael Wizorek's theatre craft site: general practice, technical reference, and venue records, rendered as a public site.

**Owner:** Michael Wizorek. Always.
**Live site:** https://mawizorek.github.io/theatre-docs/
**Engine instance:** `theatre` in `doc-render-engine`.

---

## What lives here

- **Practice:** how a thing is generally done (`practice/`). Example: paper tech.
- **Reference:** craft reference that is not tied to one building (Vectorworks, lighting, rigging, and the like).
- **Venues:** what is true of one building (`venues/`). Each venue is a folder with its own `index.md`. Ogunquit Playhouse is one venue (`venues/ogunquit-playhouse/`), currently electrics only.

A venue page links to the practice page instead of restating it.

## What does not live here

URITP material. Inventory and program docs stay in `uritp-docs`. The two sites are separate IP and do not forward to each other.

## Architecture

Renderer, frontmatter contract, object types and build rules live in the engine, not here:

- https://github.com/mawizorek/doc-render-engine/blob/main/README.md
- https://github.com/mawizorek/doc-render-engine/blob/main/objects/_base.yml
- Authoring contract: https://github.com/mawizorek/template-docs/blob/main/authoring/index.md

This README covers only what is true of this site.

## Working in here

- Branch, commit, PR, self-merge.
- The doc tree holds markdown plus the TSV data sidecars a page declares in its `data:` slot. A sidecar sits beside its page and shares its filename stem.
- Site decisions are logged here. Architecture decisions are logged in the engine.
- Theme is local to this site and deliberately not URITP's.
