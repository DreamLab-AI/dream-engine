<div align="center">

# dream-engine

### Measured repository improvement, with a deterministic acceptance gate

[![Licence](https://img.shields.io/badge/Licence-MIT%20OR%20Apache--2.0-blue?style=flat-square)](#licence)
[![Rust](https://img.shields.io/badge/Rust-1.89%2B-orange?style=flat-square)](Cargo.toml)
[![crates.io](https://img.shields.io/crates/v/pairwise-gate?style=flat-square&label=pairwise-gate)](https://crates.io/crates/pairwise-gate)
[![crates.io](https://img.shields.io/crates/v/failure-fingerprint?style=flat-square&label=failure-fingerprint)](https://crates.io/crates/failure-fingerprint)
[![Status](https://img.shields.io/badge/status-pre--1.0-yellow?style=flat-square)](docs/adr/README.md)

**Compare a proposed patch against its baseline using the repository’s own evaluators.**

[Start](#quickstart) · [Workflow](#how-a-night-runs) · [Crates](#crates) · [VisionFlow](#where-it-sits-in-visionflow) · [Status](#working-status) · [Docs](docs/README.md)

</div>

---

## What is dream-engine?

dream-engine is a Rust library workspace and offline command line for evidence-gated repository improvement. A host freezes an experiment, asks a model for a patch and evaluates the baseline and candidate on the same testbed. The gate returns a verdict from measured evidence without calling a model. The host owns scheduling, model access, notifications and publication.

Use it to build nightly maintenance, compare candidate implementations, replay an experiment or enforce protected paths before applying a patch. An accepted result can become a draft pull request. Acceptance does not establish deployment readiness: that depends on the evaluators you configured and the behaviour they cover.

The design is deliberately cautious about what counts as evidence. An
evaluator that is missing, silent, blocked, timed out or failing vetoes the
change. A broken testbed is reported as `BLOCKED-ENV`, which is a different
verdict from a bad patch, so infrastructure trouble is never read as a verdict
on the model. A candidate may not touch the files that decide whether it
passes ([ADR-DE-003](docs/adr/ADR-DE-003-protected-path-guard.md)).

## How a night runs

```mermaid
sequenceDiagram
    participant H as Host driver
    participant S as Source reader
    participant M as Model adapter
    participant E as Evaluator runner
    participant G as Pure gate
    participant F as Forge adapter
    H->>H: Freeze manifest and experiment identity
    H->>E: Evaluate baseline
    H->>S: Read tracked source at the selected revision
    S-->>H: Bounded source packet and refusal record
    H->>M: Request one candidate patch
    M-->>H: Patch
    H->>H: Check protected paths before applying
    H->>E: Evaluate candidate on the same testbed
    H->>G: Paired results and bound receipts
    G-->>H: ACCEPT / REJECT / INCONCLUSIVE / BLOCKED-ENV
    opt Accepted and publication configured
        H->>F: Publish through the configured policy
    end
```

The engine freezes an experiment manifest (baseline revision, tree hash, the
sha256 of each evaluator command, model identity and a digest of the config)
atomically before any model call. The run id is a pure function of that
manifest, so a restart resumes the same experiment, and a baseline that has
diverged is archived rather than overwritten. It then evaluates the baseline,
calls the model once, applies the patch, evaluates the candidate on the same
testbed, and gates the pair. A run moves through `ManifestFrozen`,
`BaselineEvaluated`, `ModelCalled`, `CandidateEvaluated`, `Gated`, `Persisted` and `Complete`. A finished night is terminal: a restart or a changed HEAD never repeats it
([ADR-DE-007](docs/adr/ADR-DE-007-a-night-is-identified-by-its-directory.md)). The gate
returns `ACCEPT`, `REJECT`, `INCONCLUSIVE` or `BLOCKED-ENV`. The full account
is in [docs/concepts.md](docs/concepts.md).

## Crates

| Crate | What it does |
|---|---|
| [`pairwise-gate`](crates/pairwise-gate) | Selection policies over paired candidate and baseline results: `Margin`, `Floor`, `SignTest`, `WilsonLower`, `NoRegression`, `TrainDev`. Faults never count as losses. |
| [`failure-fingerprint`](crates/failure-fingerprint) | A 16-hex-character SHA-256 identity for a failure mode, and a `New` / `Persisting` / `Fixed` classification across steps. |
| [`dream-gate`](crates/dream-gate) | The pure gate: manifest freezing, typed evaluator receipts, the protected-path guard, config-digest binding and the veto classes that turn evidence into a verdict. |
| [`dream-core`](crates/dream-core) | Evaluator runners, the candidate worktree (guard before apply), the ledger and its signals, per-test output parsers, harness-stall and dry-streak tracking, replay, source reading, night idempotency, automerge policy and the five seams (`Llm`, `MemorySink`, `EvaluatorRunner`, `Notifier`, `Forge`). The nightly driver that sequences them belongs to the host. |
| [`dream-cli`](crates/dream-cli) | The `dream` command: offline checks (`validate`, `ledger verify`, `witness`, `replay verify`, `guard check`). No network, no model. |

The statistics are checked against reference values computed independently in
exact arithmetic: nine wins out of ten gives an exact one-sided binomial p of
11/1024, and a Wilson lower bound for eight of ten at z = 1.96 is 0.4902.

## Quickstart

Add a library:

```sh
cargo add pairwise-gate
cargo add failure-fingerprint
```

Install the command line and run its checks in a clone:

```sh
cargo install dream-cli          # installs the `dream` binary
git clone https://github.com/DreamLab-AI/dream-engine
cd dream-engine
dream validate                   # checks ./dream.config.json
dream guard check --patch my.diff --config dream.config.json
dream witness stamp --report README.md --commit "$(git rev-parse HEAD)"
```

`dream guard check` exits `0` when the patch is clear, `1` when it touches a
protected path and `2` when it could not run. `dream replay verify RUN_DIR`
re-judges a recorded night and `dream ledger verify PATH` checks a ledger.
There is no `dream run`: the nightly driver is the host's, built from
`dream-core`.

To build and test from source:

```sh
cargo test --workspace --locked
```

Configuration for a Rust repository is in
[docs/guide/configuring-a-repo.md](docs/guide/configuring-a-repo.md).

## Working status

**Latest release tag: `v0.5.1` (workspace crate baseline `0.4.0`).** Individual crate versions and consumer pins are tracked in their manifests and [CHANGELOG.md](CHANGELOG.md). The engine provides deterministic manifest freezing, paired gating, failure fingerprinting, protected-path guards and requested-source budgets (`GatherInput::with_requested`, [ADR-DE-008](docs/adr/ADR-DE-008-requested-sources-are-honoured-first.md)).

<details>
<summary><strong>Integration boundaries and unfinished behaviour</strong></summary>

What is not here yet: the nightly driver itself (a host supplies it by
implementing the seams), `TrainDev` with held-out dev evaluators wired into the
nightly path, and post-publish recheck with ledger-driven rollback. The forge
step of automerge is unit-tested against a stub but has not been exercised
against real GitHub, and `dream_core::persist::publish` is the only entry point
that applies the automerge policy: a host that opens its pull requests through
`Forge::publish_draft` directly never merges anything, whatever `autoMerge` says.

A finished night is terminal, but publishing is not an exactly-once distributed transaction: crash recovery does not reconcile every external forge outcome. Read [ADR-DE-007](docs/adr/ADR-DE-007-a-night-is-identified-by-its-directory.md) before designing retry policy.

</details>

## Where it sits in VisionFlow

| Sibling | Relationship |
|---|---|
| [VisionFlow](https://github.com/DreamLab-AI/VisionFlow) | Ecosystem canon, `dream.config.json` evaluators and master diagrams (`docs/diagrams/dream-engine/`) |
| [Stratum](https://github.com/DreamLab-AI/stratum) (`0.1.0-alpha.31`) | Sovereign agent runtime and scheduled calendar jobs (replaced retired `agentbox`, which supplied the earlier nightly host adapter) |
| [VisionCraft](https://github.com/DreamLab-AI/visioncraft) (`0.3.0`) & [Sealmap](https://github.com/DreamLab-AI/sealmap) (`0.4.0`) | Expectation contracts and revision-bound review receipts complementing paired nightly experiments |

This is an independent Rust implementation; the former TypeScript tracking fork is historical lineage only.

<details>
<summary><strong>Jev option (opt-in hypothesis screening, off by default)</strong></summary>

`dream_core::screen` lets a host order or defer candidate hypotheses via a typed-decision service (`Score` + `Noul`, question set `dream-engine.de-01-s1-01.v1`, plus repo-discipline checks `VF-04-S1-01`) before spending evaluation budget. The pairwise gate, protected-path guard and human landing gate remain unchanged. This workspace links no HTTP client; `NotScreened` is the off-by-default fallback, and `ScreenPolicy::default()` annotates without reordering until tuned on labelled data.

</details>

## Documentation

[docs/README.md](docs/README.md) is the index. The decisions are in
[docs/adr/](docs/adr/README.md). If you are coming from the TypeScript fork,
start with [the migration note](docs/guide/migrating-from-the-ts-fork.md). A
comparison with a related system is in [docs/COMPARISON.md](docs/COMPARISON.md).

## Origin and credit

The nightly, evidence-gated, config-driven design descends from
[ruvnet/dream-machine](https://github.com/ruvnet/dream-machine) by rUv. This
repository is an independent Rust implementation of that design lineage. No
source text from that project is copied. Its MIT licence is reproduced in
[NOTICE](NOTICE) as credit and as a precaution.

## Licence

`MIT OR Apache-2.0`, at your option: [LICENSE-MIT](LICENSE-MIT) and
[LICENSE-APACHE](LICENSE-APACHE). The adapter that connects the engine to a
private forum and Nostr deployment is AGPL-3.0-only, lives in the product that
consumes the engine, and is not part of this repository
([ADR-DE-002](docs/adr/ADR-DE-002-licence-and-provenance.md)).

Diagram corpus (citation-verified): the `dream-engine` area of the estate master record, [VisionFlow `docs/diagrams/dream-engine`](https://github.com/DreamLab-AI/VisionFlow/tree/main/docs/diagrams/dream-engine) (moved from this repository on 2026-11-05; [id map](docs/diagrams/README.md)).
