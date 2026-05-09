<!--
Thanks for opening a PR against the public-good gateway registry.

If this PR adds or changes a `gateways/<name>.json` entry, please fill
in the registration checklist below. If it touches anything else
(README, schema, scripts, workflows), delete the checklist and
describe the change in your own words.
-->

## What does this change

<!-- One or two sentences. -->

## Registration checklist (entries only)

- [ ] The filename matches the `name` field exactly (`gateways/<name>.json`).
- [ ] `name` matches the policy: lowercase ASCII, 2–63 chars, no leading/trailing hyphen, not reserved.
- [ ] `operatorDid` is a `did:web` (or `did:plc`) URI I control.
- [ ] My DID document is published and reachable at the URL `did:web` resolves to (e.g. `https://<host>/.well-known/did.json`), and references the public key matching `signature.keyId` as an `Ed25519VerificationKey2020`.
- [ ] The signature in `signature.value` was produced over `entrySigningPayload(entry)` (RFC 8785-canonicalized entry minus `signature`/`verifiedAt`) using the corresponding private key.
- [ ] At least one transport in `transports` is reachable from the public internet (or via a libp2p relay we operate).
- [ ] `defaultCapabilityClass` reflects the highest-risk operation any tool I publish under this gateway can perform.
- [ ] I have read [`DISPUTES.md`](../DISPUTES.md) and accept that the maintainer team can revoke this entry under the documented process.

## Tested locally

- [ ] Schema validation: `npx ajv-cli validate -s schema/gateway.json -d gateways/<name>.json`
- [ ] (Recommended) Signature self-verification with `@olane/o-gateway-registry`'s `DidWebSnapshotVerifier` against my own DID document.
