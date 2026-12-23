# FORK.md

This fork of [dani-garcia/vaultwarden](https://github.com/dani-garcia/vaultwarden) carries a small, fixed set of changes on top of upstream stable releases. This file records what those changes are, what we expect to maintain, and how the fork's release process works.

## Scope of the fork

Everything in this fork is one of:

1. **Prometheus metrics patch** (functional). Maintained by us.
2. **CI customization** for building and publishing fork images. Maintained by us.

Anything else that differs from upstream is a mistake and should be removed. Changes to upstream-owned code should go upstream first.

## 1. Prometheus metrics patch

Adds an optional `/metrics` endpoint, disabled by default.

**Feature flag and dependency**
- `Cargo.toml`: feature `enable_metrics = ["dep:prometheus"]`, dependency `prometheus 0.13.1` (`default-features = false`).
- `Cargo.lock`: lockfile entries for the above.

**Configuration** (`src/config.rs`, `metrics` group)
- `ENABLE_METRICS` (bool, default `false`)
- `METRICS_TOKEN` (optional; plain text or Argon2 PHC, validated at startup)
- `METRICS_BUSINESS_CACHE_SECONDS` (default `300`)

**Code**
- `src/metrics.rs`, `src/metrics_test.rs`: metric definitions and tests (tests are gated on `enable_metrics`).
- `src/api/metrics.rs`: the `/metrics` route and token check.
- `src/api/middleware.rs`: `MetricsFairing` for HTTP metrics. Uses the matched route template as the path label to avoid cardinality blow-up.
- `src/db/metrics.rs`, `src/db/mod.rs`: database pool metrics (`DbPool::connections_in_use`).
- `src/db/models/{cipher,organization,user}.rs`: count helpers for business metrics.
- `src/api/identity.rs`: authentication attempt counter.
- `src/api/web.rs`: `/alive` updates health metrics.
- `src/api/mod.rs`, `src/main.rs`: wiring (mounting the route, attaching the fairing, build info at startup).

**Docker and docs**
- `docker/Dockerfile.{alpine,debian,j2}`: add `enable_metrics` to the `DB` build argument.
- `README.md`: "Metrics and Monitoring" section.
- `examples/metrics-config.env`: sample configuration.
- `to-be-added-to-wiki/`: wiki pages staged for upload to the upstream wiki.

### Maintenance expectations

- Every upstream release may conflict with this patch. Conflicts are expected mainly in `Cargo.toml`, `Cargo.lock`, `src/main.rs`, `src/api/*.rs` and `src/db/*`.
- Keep the patch as a small number of commits so it can be rebased cleanly. Prefer squashing fixes into the patch commits over stacking new ones.
- When upstream changes an API the patch touches (Rocket, r2d2, Diesel, the `DbConn` pool, `db_run!`), update the patch, not the upstream code.

## 2. CI customization

### `.github/workflows/release.yml`
- Adds a tag filter for fork tags `X.Y.Z-*` (for example `1.37.5-metrics.1`), so tags push image builds.
- Extends the build gate to `github.repository == 'dani-garcia/vaultwarden' || vars.GHCR_REPO != ''`, so the fork can publish to its own GHCR repository.
- Builds only `amd64` and `arm64`, and only the `debian` base image. The upstream `arm/v6`, `arm/v7` and `alpine` matrix entries are removed.

### `.github/workflows/upstream-sync.yml`
Automates rebasing the metrics patch onto new upstream stable tags. See "Upstream sync workflow" below.

## Fork release tags

- Format: `<upstream-version>-metrics.<N>`, for example `1.37.5-metrics.1`.
- Each tag points at a commit on `metrics/<upstream-version>`, which is the rebased patch on top of the upstream tag.
- Pushing the tag triggers `release.yml`, which builds and pushes the images.

## Upstream sync workflow

**How upstream releases are detected**
- The workflow has no schedule. GitHub has no event for a new tag in another repository, and upstream cannot dispatch events to this fork, so a schedule would be polling.
- Trigger: the maintainer's systems send a `repository_dispatch` event of type `upstream-release` with `client_payload.tag` when the upstream release announcement e-mail arrives. A person can also start it with `workflow_dispatch` (inputs: `tag`, `force`).
- With no `tag` input, the run lists upstream tags with `git ls-remote` and picks the highest `X.Y.Z` tag.
- If the fork already has a `<tag>-metrics.N` tag, the run does nothing unless `force` is set.

**What a run does**
1. `sync` job (holds the GitHub App token):
   - Fetches the upstream tag and `main`.
   - Rebases the fork's `main` patch commits onto the upstream tag, on a branch `metrics/<tag>`.
   - Auto-resolves a conflict only if the sole conflicting file is `Cargo.lock`, by taking upstream's lockfile and running `cargo metadata`. Any other conflict fails the run.
   - Bundles the result and uploads it as an artifact.
   - On failure: force-pushes the conflicted tree to `metrics/<tag>-conflict` and opens or comments on an issue in this repo.
2. `verify` job (no token, read-only):
   - Clones the bundle and runs `cargo test --locked --profile ci --features sqlite,mysql,postgresql,enable_mimalloc,s3`.
3. `publish` job (`release` environment, App token):
   - Force-pushes `metrics/<tag>` and `main` to the fork (with lease checks), then pushes the next `<tag>-metrics.N` tag.

**Status**
- Scheduled runs failed on 2026-12-21 and 2026-12-22 because upstream 1.38.0 conflicts in `Cargo.toml` as well as `Cargo.lock`. Issue #8125 on upstream was created in error; the target repo is now pinned to this fork (commit `572dd8e6`).

### Open questions for the maintainer
- Who approves a sync before its images are published? Currently nothing does: a green `verify` leads straight to `publish`, and `release.yml` builds and signs images from the tag.
- The `release` environment has no protection rules and admins can bypass it.
- `verify` does not enable the `enable_metrics` feature, so the metrics tests in `src/metrics_test.rs` are not run by the sync.
- The `sync` job runs `cargo metadata` while holding the App token. The job comment says it runs "git only".
- The GitHub App (`vaultwarden-forkherder`) has `contents: write` and `workflows: write` on this repo. Nothing in the repo documents the App or how its private key is handled yet.
