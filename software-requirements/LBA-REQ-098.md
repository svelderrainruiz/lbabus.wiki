# LBA-REQ-098: Signed autonomous actor protocol

## Requirement

The system shall gate autonomous actor benchmark execution through an enrolled-signer protocol that
binds freshness, target plane, allowlisted workload, exact candidate identity, replay state, plus an actor-signed
outcome to one request digest.

## Rationale

Existing live mesh runners depend on host SSH or hypervisor control. A production actor must decide
locally whether one bus-delivered task is authorized, current, intended for its plane, and bound to exact code.

## Acceptance Criteria

- Requests carry an enrolled requester signature, dispatch/task identity, target plane, nonce, issued/expiry
  timestamps, an allowlisted workload, and candidate source commit/tree/bundle SHA-256.
- Validation rejects an un-enrolled or forged signer, wrong plane, expiry, a lifetime over 15 minutes, replayed
  requester/nonce, candidate mutation, or workload outside the local allowlist.
- Responses bind the request digest, actor identity, plane, status, timestamps, bounded artifact metadata, and an
  enrolled actor signature.
- Success requires a result with no failure; rejection, busy, or failure requires a bounded failure code.
- The protocol stays dependency-free and fits within the existing one-MiB `bus-msg@1` TCP frame.

## Change Guidance



## Area

Deployment / security / operation (ADR-0081)

## Source

Allocated from LBA's SRS at `3534e4b`: [LBA-REQ-098](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/3534e4b/docs/requirements/srs.md). 1 of its 6 code references are lbabus's; LBA's traceability matrix lists the rest.

## TestID

[[T-098]]

## CodeRef

- `tools/collab-cli/Net.cs`

## Status

Proven
