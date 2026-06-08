# Cataclysm-DDA Guides

This GitHub Wiki authoring repository publishes wiki content from `wiki/`.

Branch-based version authoring is supported on branches such as `0.H-stable` and `0.I-stable`. The published wiki exposes branch-specific copies of `wiki/` under `versions/<branch>/`.

The repository's primary deliverable is this wiki. The source code located under `references/source/**` serves as read-only reference material to support documentation efforts and is **not modified** by this wiki or its agents.

Use the reference source only as evidence for documentation. Do not copy large source blocks into wiki pages.

## How Versioned Wiki Publishing Works

- Push changes to a version branch like `0.H-stable` or `0.I-stable`.
- GitHub Actions publishes the branch's `wiki/` files into the public wiki.
- A versioned copy is also created under `versions/<branch>/` in the published wiki.

## Navigation

- [Source Map](Source-Map)
- [Architecture Overview](Architecture-Overview)
- [Components Index](Components)
- [Getting Started Guide](Guides-Getting-Started)
- [Troubleshooting Guide](Guides-Troubleshooting)
- [Configuration Reference](Reference-Configuration)
- [Data Models Reference](Reference-Data-Models)
- [Glossary](Glossary)
- [Open Questions](Open-Questions)
