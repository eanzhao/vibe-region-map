# AGENTS.md

Conventions for AI agents working on vibe-map.

## Build & test

- `moon build` / `moon test` — needs the MoonBit toolchain.
- The renderer `src/render/html.mbt` emits a self-contained `vibe-map.html`.
  `examples/dag.html` is a committed sample — regenerate it whenever
  `html.mbt` changes so the example stays in sync.

## Releases — always publish to BOTH GitHub and mooncakes.io

Every release ships to two places. Never do one without the other:

1. **GitHub Releases** — cross-platform `vmap` binaries, for `install.sh` users.
2. **[mooncakes.io](https://mooncakes.io/docs/eanzhao/vibe-map)** — the MoonBit
   package registry.

### Release checklist (`vX.Y.Z`)

1. Bump `version` in `moon.mod.json` to `X.Y.Z`.
   Leave `src/core/version.mbt` as `"dev"` — `scripts/release-build.sh` bakes the tag in at build time and restores the file afterwards.
2. Add a row to the **Shipped** release table in `README.md` and `README_zh.md`.
3. Commit everything, push to `master`.
4. `git tag vX.Y.Z && git push origin vX.Y.Z`, then build the binaries
   locally (there is no release CI): run `scripts/release-build.sh vX.Y.Z` on
   each target platform (darwin-arm64, linux-x86_64, linux-arm64), gather
   `dist/` in one place and finish with `scripts/release-build.sh vX.Y.Z --publish`
   to upload the **GitHub Release**.
5. `moon publish` → publishes to **mooncakes.io**
   (needs the MoonBit toolchain + a one-time `moon login`).

A release is not done until step 5 has run. If the working machine has no
MoonBit toolchain, hand step 5 to the maintainer explicitly — do not silently
skip mooncakes.io.

## Verification does not depend on GitHub CI

Since 2026-11-25 this repository does not use GitHub Actions for verification, nor for building, releasing or deploying (publishing GitHub Pages is the only exception). `.github/workflows/` may only hold a workflow that publishes GitHub Pages; do not add any other workflow.

- Run tests, checks and builds locally (or on a verification host through calltable `ct`) before pushing.
- Commit and push notes state the commands actually run and where; never write "CI passed" and do not wait for CI results.
- Release binaries are built locally with `scripts/release-build.sh` (see the release checklist above).
