# IHM fork strategy

This repository is IHM's public editing-engine fork of
[`diffusionstudio/editor`](https://github.com/diffusionstudio/editor). It is a
starting point for agent-assisted video editing, not a home for client media,
credentials, private brand information, or proprietary AdsMatrix services.

## Baseline

- Upstream repository: `diffusionstudio/editor`
- Fork repository: `coleharing1/ihm-video-editor`
- Initial upstream commit: `8b8d112f4038288fb0285054b1553a3eadfddcf5`
- Latest upstream release at initialization: `v0.201.0`
- Initialized: 2026-08-29

## Branch model

- `main` remains a clean, fast-forwardable mirror of `upstream/main`.
- `ihm/develop` is the integration branch for reviewed IHM changes.
- New work starts on focused branches created from `ihm/develop`.
- Upstream changes are synchronized into `main`, then merged into
  `ihm/develop` and validated before release.

Do not commit directly to `main` unless the commit already exists in upstream.

## Synchronizing upstream

```bash
git switch main
git fetch upstream --prune --tags
git merge --ff-only upstream/main
git push origin main

git switch ihm/develop
git merge main
```

If `main` cannot fast-forward, stop and resolve why it diverged instead of
forcing the update.

## Public-repository boundary

This is a public MPL-2.0 fork. Keep the following outside this repository:

- client footage and generated client deliverables;
- access tokens, credentials, signed URLs, and environment secrets;
- private product catalogs, customer information, and performance data;
- proprietary ingestion, retrieval, ranking, and AdsMatrix integration code;
- client-specific prompts, scripts, brand kits, and operating instructions.

Private adapters and client workspaces should consume this editing engine from
separate private repositories. Only generic, reusable editing capabilities
belong here.

## Initial validation gate

Before adopting a new upstream revision or merging an IHM feature:

1. Install exactly from the committed lockfile with `npm ci`.
2. Run `npm run lint`.
3. Run `npm run check`.
4. Run `npm run build`.
5. Exercise the changed editing path with non-confidential media.
6. Confirm project playback, capture, and export before using the revision for
   production work.

Cloud-backed transcription, media understanding, and generation must not
receive confidential client footage until the applicable processing terms and
client authorization have been reviewed.

## First implementation target

Prove the engine with a small, non-confidential pilot before building a deep
integration. The first bridge should accept an edit brief, script, approved
assets, and timestamped B-roll candidates, then produce a reviewable Diffusion
Studio project. Semantic retrieval and client asset management remain separate
systems.
