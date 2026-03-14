# Peter Fork Notes

This repository is a clean, non-fork rebuild for Peter's GB10 deployment work.

## Upstream Base

- Source project: `openclaw/openclaw`
- Imported tree: `v2026.3.8`
- Import style: clean snapshot import, not full upstream commit ancestry

## Why This Repo Exists

The earlier public fork `peterramsw/openclaw` was contaminated by GitHub secret-scanning alerts tied to leaked Google OAuth material in historical commits. Reusing the full upstream-derived ancestry would have kept those leaked commits reachable.

This repository intentionally severs reachability to that contaminated history while preserving the safe source tree needed for ongoing GB10 integration work.

## Peter-Specific Carry Patches

At creation time this repository adds one carry patch on top of the imported `v2026.3.8` tree:

- `fix(pi-embedded): forward top_p/presence_penalty`
  - source commit in local canonical repo: `e768b2559`
  - purpose: preserve GB10-required vLLM sampling passthrough behavior

## Policy

- Treat `openclaw/openclaw` as the upstream source of truth for future rebases or upgrades.
- Keep Peter-only deltas small, explicit, and reviewable.
- Do not commit secrets, OAuth client credentials, `.serena` cache artifacts, or local runtime state.
