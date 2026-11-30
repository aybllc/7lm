# 7lm — Seven-Layer Model (7LM)

The scaffold of the Seven-Layer Model research architecture: one canonical agnostic directory topology, one information sheet per directory.

This file is the start, not the documentation. The documentation is the sheets: every directory describes itself in its own `0.md`, and the controlling text is the Harmonized Authoritative Architecture Specification at `L8/L4/work/writing/7lm-harmonized-architecture-specification.md`. Where anything else in this repository differs from the specification, the specification controls.

Read in this order:

1. `L7/0.md` — the desk, the forward face: provenance, governance, peering, allications.
2. `L8/0.md` — the interior: the seven layers `L6/` down to `L0/`, the count rule, the dependency rules, the tree.
3. The `0.md` of every directory beneath them.

The root holds `README.md`, `L7/`, `L8/`, and `.github/` (repository infrastructure and not a layer: the one CI check, and the release script, which stays in the repository the public release is made from and is not carried in the public copy), and nothing else.

The first README, the working sketch, is retired at `L8/L6/retired/scaffold-2026-08-20/README.md`. The record of this repository's layout is `L8/L6/history/harmonization-2026-09-04.md`.
