# Provenance — Valkey (`9.2.1-CE-ubuntu24.04-r3`)

Every item below is copied from a record in this archive; the record is named in brackets.

## Source

- Upstream repository: https://github.com/valkey-io/valkey
- Revision built: `9.2.1` (commit `d1a551720f5feb1a2ff5b9a7b5e22520ae77eeef`)
- Source tree: `aae5cf5c8989548629d1f899727593a821cda5d8ddd8c4fb9b72b3fa1168476b` over 2061 files [`docs/provenance/SOURCE_TREE_HASH.json`]
- Community Edition only: enterprise code is removed or refused before the build (CE audit at acquire).

## Build

- Method: `source-rebuild-c`; base image `scratch + a chiselled Ubuntu 24.04 runtime (vendored/chisel/slices.txt, packages.tsv)`
- Compiled with `--network=none` from vendored source, dependencies and base images; BuildKit pinned to `moby/buildkit:v0.31.2` (shipped in `toolchain/`).
- SOURCE_DATE_EPOCH: `1796332976` [`SOURCE_DATE_EPOCH.txt`]
- Frozen inputs: [`docs/provenance/FREEZE_MANIFEST.json`], build recipe: [`docs/provenance/BUILD_RECIPE.json`].

## Output

- Published image: `readystack/valkey:9.2.1-CE-ubuntu24.04-r3` — index digest `sha256:2a5ca1a43e542db4cb708d761e20601ebc29d9c4eee4d573752630e4b9c2fc18` [`docs/provenance/LOCKED_DIGEST.txt`]
- linux/amd64 image digest `sha256:dbc37ec585fd372dbc72072aa8b857d8aa57f94e9d253e593d03ee269568a105` — reproduced from this archive before publishing [`docs/provenance/REPRO_VERIFICATION.json`].

## Attestations and signature

- SBOM + SLSA provenance attached to the image: attached: an SPDX SBOM and SLSA v1 provenance [`docs/provenance/SCOUT_VERDICT.json`]
- cosign signature by the ReadyStack release key: verified before publishing. Check it: `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/valkey:9.2.1-CE-ubuntu24.04-r3`

## Pinned inputs, and why

- 24 pinned inputs, each with where it came from, why this one, how it was checked and when it was decided: `docs/PINS.md` [`docs/provenance/PINS.json`] (upstream source 2, base and build images 3, image digests 2, dependency versions readystack sets 4, pins in the kit's dockerfiles 5, readystack's build engine 6, dependencies upstream chose 2).

## Build trail

- How this release passed through the ReadyStack harness, record by record (every chain, drive, stage, review round, defect and check, each naming the record it is copied from): `ReadyStack-valkey-9.2.1-CE-ubuntu24.04-r3.trail.json`, published beside this archive and signed with the release key (`ReadyStack-valkey-9.2.1-CE-ubuntu24.04-r3.trail.json.sigstore`), and readable at https://readystack.dev/products/valkey/trail/9.2.1-CE-ubuntu24.04-r3.

