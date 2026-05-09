# `gateways/`

One signed entry per registered gateway operator. Filename is
`<name>.json` matching the entry's `name` field.

## Adding an entry

1. Generate an Ed25519 keypair (`openssl genpkey -algorithm ed25519`).
2. Publish a `did:web` document at `https://<your-domain>/.well-known/did.json` referencing your public key as an `Ed25519VerificationKey2020`.
3. Compose your entry per the example in [`../README.md`](../README.md) and validate it against [`../schema/gateway.json`](../schema/gateway.json).
4. Sign the canonicalized entry with the helpers in `@olane/o-gateway-registry` (`entrySigningPayload()` produces the bytes; sign with your private key).
5. Open a PR adding `gateways/<your-name>.json`. CODEOWNERS reviews; CI validates against the schema.

The first concrete entry — `gateways/olane.json`, the legacy operator
— lands in a follow-up PR once Olane Inc.'s maintainer key is
generated and the registry maintainer DID document is published. This
directory is intentionally empty at bootstrap so the schema, CI, and
PR workflow can be reviewed and merged before any signed data lands.

## Signature canonicalization (RFC 8785)

The signature covers the entry MINUS the `signature` and `verifiedAt`
fields, serialized per RFC 8785 (sorted keys, no whitespace). Use
`entrySigningPayload()` from `@olane/o-gateway-registry` — signers and
verifiers must produce byte-identical canonicalizations or the
signature will not verify.
