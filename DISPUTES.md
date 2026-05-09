# Disputes

Process for trademark conflicts, namespace squatting, compromised
operator keys, and malicious entries.

> **Status: placeholder for v1.** ADR 0025 §"Out-of-scope follow-ups"
> tracks the formal dispute / takedown process as a non-engineering
> follow-up (it is a legal artifact, not a code change). Until that
> lands, urgent issues should go to the channel below.

## Urgent / security

- Compromised operator key
- Malicious entry actively serving traffic
- Trademark holder asserting rights against a registered name

→ Email **security@olane.com** with `[gateway-registry]` in the subject
line. The maintainer team will respond within 1 business day; an
emergency revocation can be published as a snapshot delta within hours
of triage.

## Non-urgent / category

- Two parties claiming the same name
- A name that "looks like" a trademark but is not actively in conflict
- Concerns about a gateway's behavior that don't constitute an active
  threat

→ Open an issue on this repository tagged `dispute`. The maintainer
team will route it through the v1 process when that ships, or
mediate manually in the interim.

## What v1 will look like

Modeled on UDRP (Uniform Domain-Name Dispute-Resolution Policy) but
scoped to this directory. The v1 follow-up ADR will cover:

- Eligibility — who can file, what evidence is required.
- Triage path — fast vs. standard track.
- Decision criteria — bad-faith registration, prior use, trademark
  precedence.
- Outcomes — name release, transfer, reservation, or denial.
- Appeals.
- Public log — every dispute outcome is documented in this repository
  so the policy stays accountable.

## Revocation as a substrate primitive

Per ADR 0025 §"Trust & Governance", revocation is a first-class
substrate operation. Once v2 ships the transparency-log infrastructure,
revoked entries propagate via signed log deltas and clients see them
within bounded latency. v0 / v1 use a simpler shape: the next signed
snapshot omits the revoked entry and carries a `revoked` companion
list naming what was removed and why.
