# LBA-REQ-012: Version-pinned agent base instructions

## Requirement

The system shall embed a canonical agent base-instructions document
(`AGENTS.md`) in the `lbabus` binary and expose it via `lbabus agents`
(print / `--out <path>` / `--check <path>`), so that every session using a
given `lbabus` version shares byte-identical base instructions that can be
hardened version-over-version.

## Rationale



## Acceptance Criteria

- The instructions are embedded in the versioned binary; `lbabus agents`
  prints them with a `sha256`-stamped, version-tagged header.
- `--out <path>` materializes them to a known file location; `--check <path>`
  exits non-zero when a local copy has drifted from the embedded canonical.
- The `ci-agents` release-harness stage gates the embed round-trip and the
  drift detection, so every published version's instructions are verified.

## Change Guidance

Iterate the source in `tools/collab-cli/agents/AGENTS.md` and
cut a new release; do not hand-edit materialized copies.

## Area

Agentic infrastructure (extends LBA-REQ-001, LBA-REQ-003)

## Source

Allocated from LBA's SRS at `3534e4b`: [LBA-REQ-012](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/3534e4b/docs/requirements/srs.md). All of its code references are lbabus's.

## TestID

[[T-012]]

## CodeRef

- `tools/collab-cli/agents/AGENTS.md`
- `tools/collab-cli/Agents.cs`
- `tools/collab-cli/ci/Dockerfile (ci-agents)`
- `tools/collab-cli/ci/verify-linux.sh`
- `tools/collab-cli/ci/verify-windows.ps1`

## Status

Proven
