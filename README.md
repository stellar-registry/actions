# stellar-registry/actions

Reusable GitHub workflows for releasing Soroban contracts: version detection,
release PRs, attested builds, and on-chain publishes to a
[Stellar Registry](https://github.com/stellar-registry/contracts).

Together they form a full pipeline that needs **no GitHub App, no crates.io,
and no manual steps** after merging a PR:

```
merge a feature PR
      │
      ▼
release-pr ──────────► opens/updates one "chore: release" PR
      │                (git-cliff semver bumps + changelogs)
      ▼  merge it
detect-releases ─────► tags <contract>-v<version> (pure git, no cargo package)
      │
      ▼  same run, via `needs:`
contract-release ────► scaffold build + optimize + GitHub release + attestation
      │
      ▼
registry-publish / registry-publish-assets
                 ────► verify provenance, publish on-chain, attach receipt
```

The build/publish halves hang off `detect-releases` outputs with `needs:` in
the **same run** — tags pushed with the default `GITHUB_TOKEN` don't retrigger
workflows, so a tag-triggered pipeline would need a GitHub App token; this
shape needs nothing.

Live consumers: [perch](https://github.com/stellar-registry/perch)
(smart-account authors, per-contract crate versions) and
[oz-combined-wasms](https://github.com/stellar-registry/oz-combined-wasms)
(classic-key author, single workspace version, 31 wasms per release).

## Workflows

### `detect-releases.yml`

Tag-on-manifest-bump release detection. A contract is "released" when its
manifest `version` has no matching `<tag_prefix><version>` tag yet; the job
tags it and emits `releases` (`[{package_name, tag, version}]`) +
`releases_created` for downstream jobs. Pure git — built for repos whose
releases are on-chain wasm publishes, where `cargo package`-based detection
(release-plz) can't resolve git-only / intra-workspace deps.

```yaml
detect-releases:
  if: github.event_name == 'push'
  permissions:
    contents: write
  uses: stellar-registry/actions/.github/workflows/detect-releases.yml@<sha>
  with:
    # Per-crate versions (defaults: manifest crates/<name>/Cargo.toml, tag <name>-v<ver>):
    contracts: '[{"name": "my-contract"}, {"name": "my-other-contract"}]'
    # …or a single workspace version tagged v<ver>:
    # contracts: '[{"name": "my-repo", "manifest": "Cargo.toml", "tag_prefix": "v", "version_from": "workspace"}]'
```

### `release-pr.yml`

git-cliff-driven version bumps + changelogs, maintained as a single release
PR — release-plz's UX rebuilt on git history. Scope each contract with
`include_paths` covering the intra-workspace libs it embeds, so a lib fix
re-releases the contract that ships it. The caller repo must have a
**complete** git-cliff config (partial configs silently merge with defaults).

```yaml
release-pr:
  if: github.event_name == 'push'
  permissions:
    contents: write
    pull-requests: write
  uses: stellar-registry/actions/.github/workflows/release-pr.yml@<sha>
  with:
    contracts: >-
      [{"name": "my-contract",
        "include_paths": ["crates/my-contract/**", "crates/my-lib/**"]}]
```

### `contract-release.yml`

Attested build: `stellar scaffold build` with `source_repo` metadata,
`stellar contract optimize`, a GitHub release holding
`<package>_v<version>.wasm`, the hash submitted to stellar.expert
contract-validation, and a GitHub build-provenance attestation for the asset.

```yaml
build:
  permissions:
    id-token: write
    contents: write
    attestations: write
  uses: stellar-registry/actions/.github/workflows/contract-release.yml@<sha>
  with:
    package: my-contract
    release_name: my-contract-v1.2.3
  secrets:
    release_token: ${{ secrets.GITHUB_TOKEN }}
```

The toolchain is pinned, so the same commit built through the same workflow
sha gives the same bytes (on the same host platform: x86_64 Linux, which this
workflow runs on; a macOS arm64 build of the same inputs can differ):

| Tool | Version used | Default |
| --- | --- | --- |
| rustc | the repo's `rust-toolchain.toml` / `rust-toolchain` channel if it is concrete (`1.99.0`, `nightly-2026-01-01`), else the `rust_toolchain` input | `1.99.1` |
| stellar-scaffold-cli (`stellar scaffold build`) | `scaffold_version` | `0.0.34` |
| stellar-cli (`stellar contract optimize`) | `stellar_cli_version` | `30.1.0` |

A floating channel in the toolchain file (`stable`, `1.99`) doesn't fail the
build: it's overridden by `rust_toolchain` with a warning. Pin the file to a
concrete version so local builds use the same compiler as CI. rustc and
scaffold versions are embedded in the wasm's meta (`rsver`,
`scaffold_version`, plus the `cliver` of the stellar-cli library scaffold
links), so any change to them changes the hash. The job summary lists the
versions each build used.

#### Contracts scaffold can't build: `builder: stellar`

- soroban-sdk 29 or older: use the default, `builder: scaffold`.
- soroban-sdk 30 or newer: use `builder: stellar`.

soroban-sdk 30 added a build check that requires stellar-cli 30 or later, and
scaffold reports the stellar-cli library it links (28.1.0 in scaffold 0.0.31
to 0.0.34). `builder: stellar` builds with `stellar contract build` from
`stellar_cli_version`, installed from the release's x86_64 Linux archive and
checked against `stellar_cli_sha256`. It adds the meta scaffold would: `binver`
(which registry-publish checks), `name`, and with `cargo_inherit = true`, the
package's `authors` and anything else in `[package.metadata.stellar]`.

```yaml
  with:
    package: my-sdk30-contract
    release_name: my-sdk30-contract-v1.0.0
    builder: stellar
    stellar_cli_version: "30.1.0"
    stellar_cli_sha256: 3b63e324c205273d06bced9a629b8b797b39bd160c75badfc261cebf0fcba67b
```

The wasm has no `scaffold_version` meta, and its `cliver` is the stellar-cli
that built it.

`dry_run: true` builds without the release, the stellar.expert notice or the
attestation, and uploads the wasm as a workflow artifact named after
`release_name`. With it, `dry_run_repository` and `dry_run_ref` (a full commit
sha) build another repository's commit. `test-contract-release.yml` uses them
to rebuild released stellar-registry/perch contracts on each change to this
workflow and to check that the bytes match the released assets.

### `registry-publish.yml`

On-chain publish of a **single** wasm to an **explicit registry contract id**,
authored by a **smart account** (C…): downloads the release asset, verifies
its provenance (`gh attestation verify --signer-workflow`), cross-checks the
wasm's `binver` metadata, then publishes with a smart-account-signed
`publish` (the author's signature covers the wasm bytes) via the
CAP-71-signing [theahaco/stellar-cli](https://github.com/theahaco/stellar-cli)
fork. A wasm over `publish_max_wasm_bytes` (default 61440) doesn't fit in one
transaction that way, so it falls back to `contract upload` + a
smart-account-signed `publish_hash`; the author's policy must allow `publish`,
plus `publish_hash` if any wasm can exceed the limit. Optionally
`deploy_stateless`s the result (content-addressed registries). Attaches a
publish receipt, which records the method used, to the release.

```yaml
publish:
  needs: build
  permissions:
    contents: write
    id-token: write
  uses: stellar-registry/actions/.github/workflows/registry-publish.yml@<sha>
  with:
    registry: ${{ vars.REGISTRY_CONTRACT_ID }}
    author: ${{ vars.AUTHOR_ADDRESS }}          # smart account (C…)
    wasm_name: my-contract
    version: "1.2.3"
    release_tag: my-contract-v1.2.3
    wasm_asset: my-contract_v1.2.3.wasm
    network: testnet
  secrets:
    signing_key: ${{ secrets.CI_PUBLISH_SECRET_KEY }}  # CAP-71 delegate key
    release_token: ${{ secrets.GITHUB_TOKEN }}
```

#### Signing key from an environment

A job that calls a reusable workflow can't set `environment:`, so pass the
environment name as the `environment` input; the publish job runs in it.
Store the key as an **environment** secret and pass it by name, exactly as
for a repo secret:

```yaml
  with:
    # …as above…
    environment: testnet
  secrets:
    signing_key: ${{ secrets.CI_PUBLISH_SECRET_KEY }}  # lives in the testnet environment
    release_token: ${{ secrets.GITHUB_TOKEN }}
```

How GitHub resolves this ([reuse-workflows docs](https://docs.github.com/en/actions/how-tos/reuse-automations/reuse-workflows#using-inputs-and-secrets-in-a-reusable-workflow)):

- The `${{ secrets.CI_PUBLISH_SECRET_KEY }}` reference is resolved in the
  called job that sets `environment`, so it works even when the secret
  exists **only** in the environment.
- If a repo or org secret has the same name, the environment secret wins.
- A name that resolves nowhere arrives as an empty string with no error;
  the workflow checks for that and fails before doing anything else.
- The docs only cover the case where the caller-side and callee-side names
  match. Don't create secrets literally named `SIGNING_KEY` or `RELEASE_TOKEN`
  (this workflow's parameter names), so the environment's key is the only
  thing `signing_key` can resolve to.

Leave `environment` unset (the default, empty) to keep the old behavior:
no environment, so the key must be a repo or org secret.

### `registry-publish-assets.yml`

Batch publish of **the wasms on a GitHub release** via the
[stellar-registry CLI](https://github.com/stellar-registry/cli) — the
classic-key path: the author is a G… account (default: the signing key
itself), and names resolve through the network's verified registry, including
`<channel>/<name>` sub-registry names via `name_prefix`. Verifies each
asset's provenance first. Idempotent: already-published (same-hash) versions
are skipped so reruns after partial failures are safe; a same-version
different-hash asset refuses. A wasm identical to its name's latest version
is skipped as unchanged, since the registry rejects a hash it already holds. One failing asset doesn't abort the batch, and a
run with no publishable asset fails. A wasm over `publish_max_wasm_bytes`
(default 61440) is installed with `stellar contract upload` and then named
with `publish-hash`, the same fallback `registry-publish.yml` uses; the
receipt records which `method` each wasm took.

```yaml
publish:
  needs: build
  permissions:
    contents: write
  uses: stellar-registry/actions/.github/workflows/registry-publish-assets.yml@<sha>
  with:
    release_tag: v0.7.3
    name_prefix: "oz/"        # publishes oz/<package> per <package>_v<ver>.wasm asset
    network: mainnet
  secrets:
    signing_key: ${{ secrets.REGISTRY_PUBLISH_SECRET_KEY }}
    release_token: ${{ secrets.GITHUB_TOKEN }}
```

It takes the same optional `environment` input as `registry-publish.yml`, with
the same secret rules.

#### Releases from your own pipeline

A repo that builds and attests its Wasms with its own release workflow can
publish them with this one, as long as each Wasm is a release asset with a
build-provenance attestation. If the assets are named `<package>.wasm`
without a version, pass the version separately. Use `packages` to pick the
deployable Wasms out of a release that also carries other assets:

```yaml
publish:
  needs: release
  permissions:
    contents: write
  uses: stellar-registry/actions/.github/workflows/registry-publish-assets.yml@<sha>
  with:
    release_tag: ${{ github.ref_name }}           # v1.2.3
    version: ${{ github.ref_name }}               # leading v is dropped
    packages: controller pool governance price_aggregator
    name_prefix: "my-org/"
    network: mainnet
  secrets:
    signing_key: ${{ secrets.REGISTRY_PUBLISH_SECRET_KEY }}
    release_token: ${{ secrets.GITHUB_TOKEN }}
```

Underscores in package names become hyphens on-chain
(`price_aggregator` → `my-org/price-aggregator`). Leave
`attestation_signer_workflow` empty: verification then accepts attestations
made by any workflow in the caller repo.

The job fails if a listed package has no asset.

### `registry-upgrade.yml`

Upgrades a contract **registered under a name** to a Wasm version already
published in the same registry, by calling
`upgrade_contract(name, wasm_name, version, upgrade_fn)` on the registry. The
registry then calls the contract's `upgrade(wasm_hash)`. If the contract
already runs that Wasm, the job skips the call, so reruns are safe. After an
upgrade, it checks that the contract now runs the expected hash.

It's a separate workflow from the publish ones so that an upgrade is never a
side effect of a release. Trigger it by hand, or run it in an `environment`
with required reviewers:

```yaml
on:
  workflow_dispatch:
    inputs:
      version: { description: "Wasm version to upgrade to", required: true }

jobs:
  upgrade:
    uses: stellar-registry/actions/.github/workflows/registry-upgrade.yml@<sha>
    with:
      registry: ${{ vars.REGISTRY_CONTRACT_ID }}
      contract_name: my-contract
      wasm_name: my-contract
      version: ${{ inputs.version }}   # empty = latest published version
      network: testnet
      environment: testnet-upgrade     # e.g. with required reviewers
    secrets:
      signing_key: ${{ secrets.CI_UPGRADE_SECRET_KEY }}
```

The contract's admin has to authorize the upgrade. The admin can be the
signing key's own G… account, or a smart account whose CAP-71 delegate is the
signing key (signed through the theahaco/stellar-cli fork, as in
`registry-publish.yml`). In the second case, the smart account's policy must
allow the contract's upgrade call. Set `upgrade_fn` if that function isn't
named `upgrade`; it must take the new Wasm hash as its only argument.

This workflow doesn't run migrations. If a new version needs one, run it
yourself after the upgrade.

`environment` and `signing_key` follow the same rules as in
`registry-publish.yml`. Set `dry_run: true` to resolve and simulate the
upgrade without submitting it.

## Publishing to mainnet

Nothing in these workflows publishes to mainnet unless a caller asks it to.
The recommended shape is a separate workflow that a person dispatches by hand
for a version that the testnet pipeline already released:

- **Same bytes as testnet.** Set `promote_from_network: testnet` on
  `registry-publish` or `registry-publish-assets`. Each Wasm must already be
  published on testnet under the same name and version with the same hash, or
  the job refuses it. Mainnet only ever gets bytes that were released and
  published on testnet first. `registry-publish` also needs
  `promote_from_registry` (the testnet registry id). `registry-publish-assets`
  uses testnet's verified registry unless you override it.
- **A person approves it.** Run the job in a `mainnet` environment with
  required reviewers and a `main`-only deployment branch rule, and keep the
  mainnet key there. Whoever can merge to `main` and publish to testnet can
  then only *request* a mainnet publish. A reviewer has to approve it.
- **Dry run first.** Make `dry_run` default to `true`, so the first dispatch
  runs every check and simulates every transaction without submitting
  anything.

```yaml
name: Release (mainnet)

on:
  workflow_dispatch:
    inputs:
      version:
        description: "Released version of my-contract to publish to mainnet, e.g. 1.2.3"
        required: true
      dry_run:
        description: "Simulate only. Clear to publish."
        type: boolean
        default: true

permissions: {}

concurrency:
  group: release-mainnet
  cancel-in-progress: false

jobs:
  publish:
    if: github.ref == 'refs/heads/main'
    permissions:
      contents: write
      id-token: write
    uses: stellar-registry/actions/.github/workflows/registry-publish.yml@<sha> # vX.Y.Z
    with:
      registry: ${{ vars.MAINNET_REGISTRY_CONTRACT_ID }}
      author: ${{ vars.MAINNET_AUTHOR_ADDRESS }}
      wasm_name: my-contract
      version: ${{ inputs.version }}
      release_tag: my-contract-v${{ inputs.version }}
      wasm_asset: my-contract_v${{ inputs.version }}.wasm
      network: mainnet
      promote_from_network: testnet
      promote_from_registry: ${{ vars.REGISTRY_CONTRACT_ID }}
      dry_run: ${{ inputs.dry_run }}
      environment: mainnet              # required reviewers, main only
    secrets:
      signing_key: ${{ secrets.CI_PUBLISH_MAINNET_SECRET_KEY }}
      release_token: ${{ secrets.GITHUB_TOKEN }}
```

A mainnet upgrade works the same way with `registry-upgrade.yml`: dispatch it
by hand, in the `mainnet` environment, with `dry_run` on first.

These workflows keep the mainnet key in GitHub. If your threat model doesn't
allow that, for example because you sign with a hardware wallet, use the
testnet pipeline as it is and run the mainnet publish from a machine you
trust with the `stellar registry` CLI.

## Pinning

Pin `uses:` references to a commit sha, not a branch — these workflows sign
attestations and submit transactions; a branch ref would let a later change to
this repo alter what your release run executes.
