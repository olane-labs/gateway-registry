# `snapshots/`

Pinned, signed snapshots of the registry at specific commits.

The `@olane/o-gateway-registry` resolver fetches a snapshot, not the
raw `gateways/` directory. Snapshots are produced by the registry
maintainer (Olane Inc. for v0; rotated to a neutral foundation in v3)
and signed by the maintainer key.

Filename: `<commit-hash>.json`, matching the registry commit the
snapshot pins. The `latest.json` symlink (or, on platforms without
symlinks, a thin redirect document) points at the most recently
published snapshot.

The snapshot file format is `RegistrySnapshot` from
`@olane/o-gateway-registry`. v0 schemaVersion = 1.

## Production endpoint

```
https://registry.olane.network/v0/snapshot.json
```

Resolves to the latest published snapshot. Cached by the resolver per
its configured `maxCacheAgeMs` (default 1h).

## Snapshot build

A `scripts/build-snapshot.{ts,js}` tool — added in a follow-up PR —
walks `gateways/`, validates each entry against `schema/gateway.json`,
verifies each entry's per-operator signature (smoke check, not a hard
gate — entries with bad signatures are flagged but still included so
operators can self-diagnose), assembles the `RegistrySnapshot`, signs
it with the maintainer key (read from a KMS-backed env var — see ADR
0025 §"Out-of-scope follow-ups"), and writes the result here.

## Mirrors

The snapshot is content-addressable (committed bytes signed by a
known key). Mirrors are welcome — serve a verbatim copy of any
snapshot file from any URL, and clients can verify it independently.
A registry-mirror outside GitHub is its own follow-up ADR (ADR 0025
§"Out-of-scope").
