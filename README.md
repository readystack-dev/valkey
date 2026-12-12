[![ReadyStack](https://readystack.dev/logo.svg)](https://readystack.dev)

**Stable, Open-source Releases, Automated** · [readystack.dev](https://readystack.dev)

[![Docker Hub](https://img.shields.io/badge/Docker%20Hub-readystack%2Fvalkey-2496ED?logo=docker&logoColor=white)](https://hub.docker.com/r/readystack/valkey) [![Docker pulls](https://img.shields.io/docker/pulls/readystack/valkey)](https://hub.docker.com/r/readystack/valkey)

# Valkey: ReadyStack build kit

The offline build kit for the Docker image `readystack/valkey:9.2.1-CE-ubuntu24.04-r5`. It holds what the image is built from (upstream source, base images, toolchain, pinned dependencies) and the documents, so the image can be rebuilt with no network access (`docker build --network=none`).

- Release: [9.2.1-CE-ubuntu24.04-r5](https://github.com/readystack-dev/valkey/releases/tag/9.2.1-CE-ubuntu24.04-r5)
- Image: [`docker.io/readystack/valkey:9.2.1-CE-ubuntu24.04-r5`](https://hub.docker.com/r/readystack/valkey/tags), manifest digest `sha256:5d97dd5c5104c8d0ef8e1271938025c34d6679f141dc3410afae7b6171b7c70a`
- Product page: https://readystack.dev/products/valkey
- Defects: this repository's Issues (defects recorded from 25 November 2026 on) and https://readystack.dev/defects.html?product=valkey

## The image

Single container, single self-contained C binary (valkey-server) compiled from source, foreground process (PID 1). An in-memory key-value data store; state persists to disk as an RDB snapshot (and optionally an AOF) under /data. NO relational/SQL database, NO external datastore, NO sidecar. Drop-in Redis-compatible (RESP protocol, reports redis_version 7.2.4 for client compat).

## Who uses Valkey and why

Developers who need a key-value data store for caching, message queues, sessions and other real-time workloads.

Valkey is an open-source key-value datastore and data structure server, used for caching, message queues and as a primary database, with a plugin system for new data structures.

A typical use: A web application computes the same expensive results again and again. It stores each result in Valkey under a key with a timeout; later requests read the stored value instead of recomputing it, and Valkey deletes the entries when their timeout expires.

From the upstream project's own description: https://github.com/valkey-io/valkey, https://valkey.io/, https://valkey.io/commands/expire/.

Valkey is distributed under its upstream licence (BSD-3-Clause); the kit contains upstream's source under that licence, and each vendored component under its own.

## Download

From the [9.2.1-CE-ubuntu24.04-r5 release](https://github.com/readystack-dev/valkey/releases/tag/9.2.1-CE-ubuntu24.04-r5): `ReadyStack-valkey-9.2.1-CE-ubuntu24.04-r5.tar.gz` (529.1 MB), SHA-256 `ee110500995460f2fdf0237bcf72a6e5243096bb5864e8d6d91db0469f948040`.

```sh
sha256sum --check --ignore-missing SHA256SUMS
```

## Verify and rebuild

The rebuild statement is signed with the ReadyStack release key. Check the signature before you rely on it:

```sh
cosign verify-blob --key https://readystack.dev/keys/cosign.pub \
  --bundle ReadyStack-valkey-9.2.1-CE-ubuntu24.04-r5.rebuild.json.sigstore ReadyStack-valkey-9.2.1-CE-ubuntu24.04-r5.rebuild.json
```

Unpack with `-p` so file modes are kept, then follow the kit's own README.md and docs/REBUILD.md:

```sh
tar -xpzf ReadyStack-valkey-9.2.1-CE-ubuntu24.04-r5.tar.gz
cd 9.2.1-CE-ubuntu24.04-r5
less README.md docs/REBUILD.md
```

The build trail (`ReadyStack-valkey-9.2.1-CE-ubuntu24.04-r5.trail.json`, signed the same way, and its Markdown copy) records how this release was built and checked.

## This repository

`recipe/` holds the kit's recipe files (Dockerfiles, build scripts, pins) as published at https://readystack.dev/products/valkey/recipe. The complete kit is the release download. Each release is a tag here. How to report a vulnerability: [SECURITY.md](SECURITY.md).

## About ReadyStack

**Stable, Open-source Releases, Automated.** ReadyStack releases popular open-source apps every week with every available critical and high security fix applied, plus full documentation, reference data, tests and a build recipe that recreates each release bit-for-bit. Each release is rebuilt from its pinned inputs with the network off, checked against its published digest, signed, and scanned and graded again every day. The images and build kits are free, and ReadyStack is soon to be a nonprofit.

[readystack.dev](https://readystack.dev) · [All products](https://readystack.dev/products.html) · [Build kits on GitHub](https://github.com/readystack-dev) · [Defect log](https://readystack.dev/defects.html) · contact@readystack.dev

— ReadyStack · https://readystack.dev
