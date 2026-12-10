# OSS source contract: zixcel/document-processing

Bounded format-neutral document structure and HTML/CommonMark adapters.

## Responsibility boundary

Language meaning, product roles and execution authorization are outside document parsing/rendering.

Same-function managed packages take priority when their actual capabilities fit. Do not add an unrelated dependency merely to connect organizations. Preserve upstream LICENSE/NOTICE and immutable release/history evidence; unused compatibility sources belong in Git history, not the supported API.

## Package ownership

| Manifest | Package | Distribution policy |
| --- | --- | --- |
| `crates/document-output/Cargo.toml` | `zixcel-document-output` | source-only; publish=false |
| `package.json` | `@zixcel/document-structure` | npm candidate; verify official version/provenance |
| `packages/document-html/package.json` | `@zixcel/document-html` | npm candidate; verify official version/provenance |
| `packages/document-markdown/package.json` | `@zixcel/document-markdown` | npm candidate; verify official version/provenance |

Manifest versions and publish flags are declarations, not proof of published availability. Public npm exports and Rust implementation/docs belong to the manifests above; generated dist and sibling checkouts are not source-of-truth implementations.

## Source completion criteria

1. The documented purpose, public exports, validators/schema and actual implementation agree. Remove only confirmed-unused aliases, schemas and compatibility adapters after checking consumers; a shared field name does not imply a shared trust responsibility.
2. Runtime and official dependency resolution work from an independent checkout with committed locks. No local sibling artifact, private registry or ambient owner credential is required for the OSS source path.
3. Supported behavior has reproducible examples/playground and functional tests, including invalid input and relevant failure/cancellation/replay/tenant boundaries. A policy-only CI or planning fixture does not prove external effects.
4. CI runs the declared functional acceptance without disguising skipped/unavailable checks as success. Changed public package bytes receive a new reviewed release; immutable old versions are never overwritten.
5. License/NOTICE, security reporting, usage and the actual supported/unsupported scope stay in the owning repository. The owner operates independently of a central private management checkout.
6. Source acceptance, artifact/registry acceptance and production deployment are separate records. This document defines the target; it does not declare unexecuted tests, unreleased APIs or live-account validation completed.

## Existing verification entrypoints

- [.github/workflows/oss-policy.yml](../.github/workflows/oss-policy.yml)
- [.github/workflows/prepare-npm-artifact.yml](../.github/workflows/prepare-npm-artifact.yml)
- [.github/workflows/publish-npm.yml](../.github/workflows/publish-npm.yml)
- [.github/workflows/verify-rust.yml](../.github/workflows/verify-rust.yml)

Use the package scripts/owner CI above and the repository README for exact commands. When schema files exist, their canonical validator and consumer must be checked together; deleting a definition on a text search alone is insufficient.

## Acceptance record

Inventory baseline source: `d155dc75169cf2279a4a0767b54df074d0461123`. This baseline records observed files and declared interfaces, not a completed audit. Subsequent source changes are accepted at their exact commit with test evidence. Production hosting, account login, secret custody installation and data migration remain outside source-only acceptance.

## Owned source and acceptance map

[oss-source-map.json](oss-source-map.json) is the tracked map of package
interfaces, declared commands, schemas, functional test sources, examples and CI
jobs. It keeps each responsibility attached to its actual physical source owner.
Public exports are supported only within this repository's responsibility boundary;
a filename or schema declaration does not grant product or cloud authority.

| Package | Canonical manifest | Responsibility/interface |
| --- | --- | --- |
| `zixcel-document-output` | [crates/document-output/Cargo.toml](../crates/document-output/Cargo.toml) | Bounded local document output boundary for Zixcel |
| `zixcel-json-structure` | [crates/json-structure/Cargo.toml](../crates/json-structure/Cargo.toml) | Bounded source-linked JSON structure without language meaning or authority |
| `@zixcel/document-structure` | [package.json](../package.json) | Bounded format-neutral structured surface document structure contract |
| `@zixcel/document-html` | [packages/document-html/package.json](../packages/document-html/package.json) | Bounded WHATWG HTML structured-surface adapter |
| `@zixcel/document-markdown` | [packages/document-markdown/package.json](../packages/document-markdown/package.json) | Bounded CommonMark structured-surface adapter |

For source acceptance, run each applicable functional CI job with the committed
locks from an independent checkout. Match public entrypoints to their test/example
sources in the map; test the relevant invalid input and failure boundary as well as
the normal path. Policy-only, skipped and credential-dependent jobs do not establish
functional coverage. Release jobs establish artifact acceptance only when actually
run at the reviewed commit. A source-only/example repository must not be presented
as a complete external service or a released package.

Schema definitions in the map remain owned by their canonical validator and
consumers. An absent schema file means no separate schema file is declared; it does
not mean the runtime interface has no validation. Do not introduce another common
schema solely to mirror an implementation type.


## Shared Rust OSS policy for Document Processing

`OSS policy / repository-policy` checks this repository through the adopted
shared source at [`72e9c2d502122903e8b273ecd0fd3307ff048e05`](https://github.com/zixcel/zixcel-repository-security/commit/72e9c2d502122903e8b273ecd0fd3307ff048e05).
The command is `check-oss-policy --topology-v1 --root ROOT`, with ROOT explicitly
selecting the Document Processing checkout. The flag names a compatible shared
legacy-policy profile and does not add a Topology product dependency.

The policy preserves this owner's required community files, Apache-2.0 root
manifest checks, tracked local/generated-data restrictions and exact vendor
archive exception behavior. Its root Cargo workspace has no package declaration;
the existing entry does not recursively reinterpret the document-output,
json-structure or npm adapter manifests. Product package CI remains responsible
for their own contracts. Declared-license/source-file overrides remain ignored
by this legacy entry; the migration does not broaden those exceptions.

The transition validation uses this repository's original Python entry against
the reviewed 87-case corpus, including Python optimization. Permit/deny, exit
codes and stdout must agree. Exactly three malformed JSON/TOML cases adopt
contextual fixed stderr (`Invalid package.json`, `Invalid OSS policy JSON`,
`Invalid manifest TOML`) while still rejecting with exit 1 and empty stdout;
the other 84 cases require identical output. See the same immutable shared
[diagnostic contract](https://github.com/zixcel/zixcel-repository-security/blob/72e9c2d502122903e8b273ecd0fd3307ff048e05/docs/topology-policy-diagnostics.md).

CI verifies the checksum-pinned official cargo-audit tool, denies warnings in
the exact shared dependency lock audit, tests the shared public CLI, runs Clippy
with warnings denied and builds with Rust 1.97.1 and `--locked`. Source checkout
uses a full immutable SHA with credentials not persisted. Triggers, concurrency,
check identity and contents-read permission remain; the policy timeout grows
from five to ten minutes for the Rust source build. GITHUB_ENV initializes the
external Cargo target at runner execution time.

Only the dedicated policy Python checker, modules, regression tests and mypy
requirements, plus their obsolete Dependabot pip entry, are replaced. The
separate release-plan, archive-binding and stage-notification Python, owner
provenance verification, Node 22/24 package matrix, version-tag/manual npm
publication, reconciliation and Rust product checks remain unchanged. Product
manifests and locks are not dependency-update candidates in this migration.

The source map is regenerated from Document Processing's own current workflow
files. Local tests, lock audits and package checks are separate from hosted CI
acceptance or registry publication. In particular, a new advisory against the
unchanged product lock is an independent baseline issue; the policy migration
does not suppress or repair it. Final hosted policy/source retrieval and the
product CI matrix must be checked on the exact reviewed commit before adoption.


### Local transition record

The revised private canary is based on public main
`301dacedd86adfee1be20d0860855ad28c2c5d10`, which includes the separate Serde
lock repair in #53. The product lock is byte-identical to that main; none of its
dependency changes are part of the policy diff. The legacy policy entry is
unchanged from `f6a87dd51a4b4186444a75bf0da21d7c03a3a0bd`.

The repository's original checker agrees on all 87 decisions (22 permit,
65 deny), including optimized Python: 84 exact outputs and only the three fixed
diagnostic changes. The seven legacy unittest methods, shared CLI regression,
strict Clippy and actual Rust policy entry passed. The regenerated map records
this repository's six workflows; release and product workflow files are unchanged.

Product Rust tests passed 23 cases with default features and 23 with all features;
strict workspace/all-target/all-feature Clippy passed. The unchanged npm product
sources were previously validated locally on Node 24.22.1 and Node 22.24.0, with
32 tests per runtime, build, typecheck, tooling, packed-consumer validation and
low-threshold package audits. New-main hosted evidence is Rust CI
[48470538827](https://github.com/zixcel/document-processing/actions/runs/48470538827),
Node 22/24 and actual npm artifact preparation
[48470538670](https://github.com/zixcel/document-processing/actions/runs/48470538670),
and legacy OSS policy
[48470538677](https://github.com/zixcel/document-processing/actions/runs/48470538677).
Those runs passed; artifact preparation did not publish npm packages. The
revised canary also repeated the local Node 24.22.1 build, typecheck, 32 tests,
tooling, packed-consumer check and audit successfully. Node 22 was not repeated
locally for this revision; its unchanged product paths are covered by the hosted
base matrix above. Existing Node 24 npm environment-configuration notices were
unchanged and are not repaired by this migration. There is no dedicated browser-execution job in the baseline.

The revised product lock uses serde_json 1.0.157 and the Serde trio 1.0.230.
Fresh strict RustSec audits passed for that exact product lock and both shared
locks with zero findings and warnings. The product hosted workflows do not run
RustSec audit: this is separate local evidence, not a claim of a hosted audit.
Hosted acceptance of this new policy commit, immutable source retrieval and the
ten-minute policy budget remains pending.
