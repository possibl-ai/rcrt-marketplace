# RCRT Marketplace

Tools, agents, services, knowledge, and bundle definitions for the [RCRT platform](https://github.com/possibl-ai/rcrt-v2).

## Structure

```
items/          # Single pool of truth — one file per item, filed by type
  tools/        # Executable tools (memory-search, think, file-read, etc.)
  agents/       # Promptable agent definitions
  services/     # External service integrations (OpenRouter, GitHub, Gmail, etc.)
  knowledge/    # Reference knowledge articles
  configs/      # Engine configurations (prompt layers, LOD defaults, etc.)
  bees/         # Busy Bee processors (intent enrichment, routing, etc.)
  segments/     # SAPL tool composition segments
  templates/    # Schedule and message templates
  widgets/      # UI widget definitions
  renderables/  # SAPL renderable page definitions
  schedules/    # Scheduled task definitions
  output-formats/ # LLM output format specifications

bundles/        # Bundle manifests — compose items into installable packages
  core.json     # Platform-required items (auto-installs on every workspace)
  ...

data/           # Non-breadcrumb assets (benchmark datasets, etc.)
schema/         # JSON Schema for validation
```

## Key Principles

- **One file per item.** No duplication. If multiple bundles need `memory-search`, they all reference the same `items/tools/memory-search.json`.
- **Bundles are manifests, not containers.** A bundle JSON lists item references — it contains no item content itself.
- **Items are referenced as `{type}/{name}`** (e.g. `tools/memory-search` resolves to `items/tools/memory-search.json`).
- **`core` bundle auto-installs** on every workspace. It contains platform-level tools, services, and configs.

## Bundle Manifest Format

```json
{
  "name": "example-bundle",
  "version": "1.0.0",
  "title": "Example Bundle",
  "description": "What this bundle provides",
  "scope": "workspace",
  "auto_install": false,
  "tags": ["category"],
  "dependencies": [
    {"bundle": "core", "version": ">=1.0.0"}
  ],
  "items": [
    "tools/example-tool",
    "agents/example-agent",
    "services/example-service"
  ]
}
```

## Deployment

On merge to `main`, GitHub Actions validates all items and bundles, then syncs to GCS. The RCRT API gateway reads bundles from GCS at runtime.

## Contributing

1. Add or update item JSON files under `items/{type}/`
2. Reference new items in the appropriate bundle under `bundles/`
3. Open a PR — CI validates schema, referential integrity, and no circular dependencies
