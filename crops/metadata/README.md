# Crop metadata

Schema descriptions and controlled vocabularies for the crop data.

## Controlled vocabularies

- `use-types.json` — the controlled vocabulary of crop **end-use types**.
  Every end use recorded in a research doc (`crops/raw-data/<category>/<crop>.md`,
  "Uses and processing") maps to one id here.
- `activities.json` — the controlled vocabulary of crop **operations**: field
  operations, post-harvest handling and processing steps. Every operation a
  research doc describes maps to one id here.

Both are **engine-agnostic**: a downstream consumer (a game or simulation
catalogue that builds commodities, processes, use-trees and use-types from the
research docs) maps these ids onto its own tables. No downstream-engine bindings
are kept here.

Each entry has a `status`:

- `accepted` — part of the established vocabulary.
- `proposed` — newly surfaced by research and not yet accepted. It names the
  crop(s) that surfaced it in `seenIn` and says why no accepted id fit in `note`.

When a research run finds a use or operation that no accepted id covers, the
crop-research skill adds a `proposed` entry rather than forcing a poor fit — the
use/activity analogue of a `PROPOSED` status-table row. See
`skills/crop-research/SKILL.md` step 8. Accepting, merging or renaming a proposed
entry is a maintainer decision (see "Accepting a proposed use-type or activity"
in that skill).

The seeded `accepted` entries mirror the baseline vocabulary a downstream
consumer already uses; their `seenIn` lists are filled in as crops are mapped and
are not yet a complete audit.
