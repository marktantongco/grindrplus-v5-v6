# Diagrams

Mermaid sources for the end-to-end flow of each version, from install to a running
patched app.

- `v5-flow.mmd` — self-contained clone: base + splits, embedded module, no manager step.
- `v6-flow.mmd` — standalone module: stock Grindr patched by LSPatch on device.

Render with `mmdc -i v5-flow.mmd -o v5-flow.svg` (or paste into any Mermaid viewer).

The two flows diverge at install time only. From `GrindrPlus.init` onward they are the
same pipeline: bridge, config, version check, hook registration, per-hook enable check.
Everything after that point is what the comparison in the top-level README is about.
