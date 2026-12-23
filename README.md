# zenget recipe registry

Central, CI-tested recipe registry for [zenget](../zenget). A *recipe* is a
strict JSON document that tells zenget how to pick, verify, and install the
single binary of a GitHub release. The authoritative contract is the strict Go
decoder in the zenget repository
(`internal/recipe/recipe.go`); the JSON Schema mirror lives at
[`schemas/recipe-v1.schema.json`](schemas/recipe-v1.schema.json) and is copied
verbatim from the zenget repository.

## Layout

```text
registry.json                     canonical index over all recipes
registry-state.json               last smoke-tested upstream tag per recipe
schemas/recipe-v1.schema.json     JSON Schema mirror of the recipe contract
recipes/<owner>/<repo>.json       one recipe per repository
scripts/validate.py               stdlib-only recipe + index validator
scripts/smoke.sh                  downloads the selected asset and runs the binary
Taskfile.yml, .tasks/             task registry:validate, task registry:smoke, task dev:verify
.github/workflows/                validate / smoke / update pipelines
```

`registry.json` entries pin the exact bytes of each recipe via a lowercase
SHA-256 digest, so the index is only consistent when the recipe files are
byte-identical to what was reviewed.

## Trust model

- The registry is **CI-tested but not provenance-attested**. The smoke matrix
  proves that each recipe currently resolves a real release asset and that the
  extracted binary actually runs on the tested platforms. It proves nothing
  about build provenance, upstream account compromise, or malicious releases.
- zenget keeps its own security boundaries when consuming recipes: checksum
  policy (TASK-0025) and the policy gates still apply, and a recipe is a
  selection rule, not a provenance proof.
- Consumed state is **commit-SHA pinned**: consumers point zenget at an exact
  immutable commit of this registry, never a moving branch or tag.
- This repository is a **local pilot**. Per
  [decision-0002](../zenget/.backlog/decisions/), the current state is
  **NO-GO for production launch**: an owner-reviewed operating model, a
  two-person review process (Registry Steward + Security/Release Reviewer), a
  license review, and a budget decision are required before this registry can
  become a supported supply-chain component. Do not treat the CI status as a
  product promise until those gates are met.

## How zenget consumes this registry

```sh
# Allow the recipe for one repository through the policy gate.
zenget policy recipe allow github.com/<owner>/<repo>

# Register the registry source pinned to a full 40-hex commit SHA.
zenget registry add default github:<owner>/<repo>@<full-40-hex-commit>:

# Fetch the pinned snapshot and refresh local state.
zenget registry sync default
```

Unknown repositories fall back to zenget's built-in heuristics (platform /
libc / archive-format rules), so a missing recipe is a degradation, not a
failure. Registry recipes override heuristics only for the repositories that
are explicitly covered.

## Contribution workflow

1. Fork, add `recipes/<owner>/<repo>.json` (see
   [CONTRIBUTING.md](CONTRIBUTING.md) for authoring rules), and run
   `python3 scripts/validate.py` locally.
2. Recompute the index digest:
   `sha256sum recipes/<owner>/<repo>.json` and update `registry.json`
   (validated canonically by `scripts/validate.py`, which fails on drift).
3. Open a PR. The PR runs `validate` on every push and the `smoke` matrix
   (debian glibc amd64, alpine musl amd64, debian glibc arm64 via QEMU) on
   every recipe the PR touches.
4. Merge requires the smoke matrix to be green.

## Smoke matrix and its limits

| Leg | Platform | Native? |
|-----|----------|---------|
| debian:stable-slim | linux/amd64, glibc | yes |
| alpine:latest | linux/amd64, musl (busybox tar) | yes |
| debian:stable-slim via `docker run --platform linux/arm64` | linux/arm64, glibc | no — QEMU emulated |

Limits:

- **QEMU arm64 is weaker than native.** It verifies correctness, not
  performance, and shares the host kernel; treat it as a smoke signal, not a
  platform guarantee.
- **No native macOS or Windows leg** exists in the matrix. Recipes list such
  platforms only when their asset names and archive layout make the selector
  unambiguous.
- Recipes should prefer **statically linked or musl builds** so the same
  recipe works on both glibc and musl hosts (e.g. the `sharkdp/fd` recipe
  selects the `*-unknown-linux-musl` tarball, which also runs on glibc).

## Scheduled updater

`.github/workflows/update.yml` runs daily (and on demand): it compares each
indexed repository's latest upstream release tag against
`registry-state.json`, re-runs the shared smoke matrix via `workflow_call`
for the changed or never-tested recipes, and then opens a PR refreshing the
tested tags and squash-merges it through auto-merge, without human review, once
the required `verify` check passes. The PR changes only `registry-state.json`.

The PR is opened with the token of a dedicated GitHub App, because GitHub holds
the `verify.yml` run of a PR opened with the `GITHUB_TOKEN` for manual approval.
The updater needs:

- a GitHub App with the repository permissions **Contents: read and write** and
  **Pull requests: read and write**, installed only on this repository;
- the Actions secrets `UPDATER_APP_ID` (the App's client ID) and
  `UPDATER_APP_PRIVATE_KEY` (its private key in PEM format).

Without them the run fails before it pushes a branch or opens a PR. The `verify`
check validates the recipes and the index; it does not inspect
`registry-state.json`.

The job records as tested only the recipes the smoke job ran for, and it opens
the PR only when the workflow runs from `main`.

If the PR is not merged within about ten minutes, the run fails and the PR stays
open; check its `verify` run.

**Pilot caveat:** the unreviewed merge is a pilot convenience. Revisit it
against the review model of decision-0002 before any production launch.

## Workflow security policy

- Third-party actions are limited to `actions/checkout@v4`,
  `docker/setup-qemu-action@v3`, and `docker/setup-buildx-action@v3`
  (documented exceptions; everything else is bash, python3 stdlib, and the
  docker CLI). Any future third-party action must be pinned to a full commit
  SHA and justified in the PR. `actions/create-github-app-token` is pinned this
  way; it creates the updater's App token.
- Workflows run with the `GITHUB_TOKEN` restricted to `contents: read`.
- The GitHub API is called with `curl`/urllib and `GITHUB_TOKEN`; no
  third-party API clients and no personal access tokens are used.
- The only repository secrets are `UPDATER_APP_ID` and
  `UPDATER_APP_PRIVATE_KEY`. Only the updater's PR job reads them, after
  validation; the smoke jobs, which run upstream binaries, never receive them.

## License

MIT, see [LICENSE](LICENSE). Recipes describe upstream projects owned by their
respective authors; each upstream tool keeps its own license.
