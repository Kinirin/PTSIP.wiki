# FAQ

## Is a Community Mode an official PTSIP feature?

No.

A Community Mode is a user-authored reusable policy pattern published for community evaluation and reuse.

## Can a widely used Community Mode become official?

Yes, potentially.

Repeated independent use is a strong promotion signal, but official adoption also requires maintainability, deterministic semantics, compatibility with PTSIP authority boundaries, tests, and deliberate repository/release integration.

## How many users are required before promotion?

There is no fixed threshold.

A rigid popularity number would reward visibility rather than policy quality. Maintainers should evaluate the evidence and generality of the need.

## Can my Community Mode be hard-coded for my environment?

Yes.

Project-specific or environment-specific assumptions are acceptable for a Community Mode if they are documented clearly.

For official promotion, maintainers will evaluate whether the useful part can be generalized without importing one project's accidental assumptions into PTSIP.

## Does publishing a mode on the Wiki make it trusted?

No.

Users should review source, permissions, external commands, dependencies, network behavior, secret handling, and compatibility before using community code or configuration.

## Can a Community Mode change PTSIP classifications?

It can help express or apply project-owned policy only within the authority allowed by PTSIP.

It must not invent project intent or convert weak observations into architecture authority.

## Is “Community Mode” the same thing as PTSIP `explicit`, `template`, or `hybrid` source mode?

No.

Community Mode is an incubation/distribution concept for user-authored reusable patterns.

Canonical source declaration modes are defined by the authoritative PTSIP repository.

## What happens when a Community Mode becomes official?

The official capability is established in the PTSIP repository and supported release process. The community page should then point users to the official replacement and explain migration.

## Can the official implementation differ from the community implementation?

Yes.

PTSIP maintainers may redesign, split, combine, narrow, or generalize a community idea before adopting it officially.

## Where should discussion happen?

Use the repository's Discussions or Issues for conversation and evidence gathering. Use the Wiki for stable explanatory pages, indexes, and Community Mode documentation.
