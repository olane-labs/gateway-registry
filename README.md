# Olane Gateway Registry

Public-good registry of olane gateway operators.

> **Status: bootstrap.** This repository hosts the registry data only — the resolver code that consumes it lives in [`@olane/o-gateway-registry`](https://github.com/olane-labs/olane/tree/main/packages/o-gateway-registry). The architectural contract is [ADR 0025](https://github.com/olane-labs/o-twin-data-pipeline/blob/staging/docs/adr/0025-public-good-gateway-registry.md).

## What this is

`o://` addresses have a first path segment — the **gateway namespace** —
that resolves to a libp2p multiaddr. This repository is the source of
truth for the mapping. One signed JSON entry per gateway, served as a
pinned snapshot at `https://registry.olane.network/v0/snapshot.json`
and at any number of mirrors.

```
o://copass/brendon/shell
   └──┘  ← the registry resolves this segment
```

The registry is **public-good**, not vendor-owned: Olane Inc. operates
v0 but does not own the namespace. Trust comes from the operator's
verifiable DID, not from a centralized authority. v3 spins out the
directory to a neutral foundation (Swiss-Association precedent — see
ADR 0025 §"Phasing").

## What lives here

| Path | What it holds |
|---|---|
| `gateways/<name>.json` | One signed entry per registered gateway operator. |
| `schema/gateway.json` | JSON Schema validating an individual entry. |
| `snapshots/<commit>.json` | Pinned snapshots — the file the resolver actually fetches. Signed by the registry maintainer. |
| `scripts/` | Snapshot build + validation tooling (added in a follow-up). |
| `DISPUTES.md` | Process for trademark / squatting / takedown claims (placeholder for v1). |

## How to register a gateway

> **Pre-requisites:** an Ed25519 keypair, a domain you control, and a
> published [`did:web` document](https://w3c-ccg.github.io/did-method-web/)
> at `https://<your-domain>/.well-known/did.json` referencing your key.

Open a pull request against `main` adding `gateways/<your-name>.json`.
The CI validates against `schema/gateway.json`; a CODEOWNER reviews
that the namespace is well-formed and not reserved; on merge, the next
snapshot release picks the entry up.

A minimal entry:

```json
{
  "name": "your-name",
  "operatorDid": "did:web:gateway.your-domain.example",
  "transports": [
    "/dns4/leader.your-domain.example/tcp/4000/tls/ws"
  ],
  "description": "What this gateway hosts",
  "logo": "",
  "website": "https://your-domain.example",
  "defaultCapabilityClass": "side-effecting",
  "publishedAt": "2026-05-09T00:00:00Z",
  "signature": {
    "keyId": "did:web:gateway.your-domain.example#key-1",
    "algorithm": "Ed25519",
    "value": "<base64 signature over canonicalized entry>"
  }
}
```

The signature is computed over the entry MINUS the `signature` field,
canonicalized per RFC 8785. The `@olane/o-gateway-registry` package
exports `entrySigningPayload()` — use it to produce the bytes you sign,
to keep signers and verifiers byte-identical.

## Naming policy (locked by ADR 0025)

- Lowercase ASCII letters, digits, and hyphens.
- 2–63 characters (DNS-label compatible — keeps `did:web` upgrades cheap).
- No leading or trailing hyphen.
- Not a reserved name.

Reserved: `olane`, `localhost`, `local`, `leader`, `lane`, `registry`,
`internal`, plus all single-character names.

## Snapshots and consumers

Resolvers (e.g. `@olane/o-gateway-registry`) fetch a **pinned snapshot**,
not the raw `gateways/` directory. Pinning means:

1. The maintainer assembles entries at a specific commit.
2. The maintainer signs the assembled snapshot.
3. The signed snapshot is published at a stable URL — `https://registry.olane.network/v0/snapshot.json` for the production directory; mirrors at separate URLs.
4. Clients fetch the snapshot, verify the maintainer signature, and verify each entry's operator signature before trusting any individual entry.

The snapshot file format is documented in `@olane/o-gateway-registry`
(`RegistrySnapshot` in the published types).

## Dispute / takedown

See `DISPUTES.md`. Until v1 lands the formal process, urgent issues —
trademark conflict, compromised operator key, malicious entry — should
go to security@olane.com with `[gateway-registry]` in the subject.

## License

MIT OR Apache-2.0 (matches the rest of the olane org).
