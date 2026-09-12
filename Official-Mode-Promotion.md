# Official Mode Promotion

Community Modes are an incubation mechanism. Official PTSIP support is a separate governance and implementation decision.

## Promotion lifecycle

```text
PROJECT-SPECIFIC CUSTOM POLICY
            |
            v
        COMMUNITY
            |
            | independent use + evidence
            v
   PROMOTION_CANDIDATE
            |
            | architecture review
            | contract design
            | implementation
            | tests
            | documentation
            | release
            v
         OFFICIAL
```

## Popularity is evidence, not authority

A Community Mode that many people use deserves attention, but usage count alone cannot define PTSIP policy.

The maintainers should evaluate whether the mode is:

- solving a repeated and meaningful problem;
- useful across independent projects rather than one private convention;
- compatible with PTSIP's lifecycle-ownership model;
- deterministic enough for machine-readable support;
- explicit about project authority and owner decisions;
- compatible or composable with existing official behavior;
- testable and maintainable;
- safe enough for its expected execution/trust boundary;
- supportable across future PTSIP versions;
- licensable/provenanced for official inclusion or clean-room reimplementation.

## Promotion Candidate

`PROMOTION_CANDIDATE` means:

> PTSIP maintainers consider the problem important enough for formal evaluation.

It does **not** mean the current Community Mode implementation will be copied into PTSIP unchanged.

Maintainers may:

- redesign the interface;
- narrow or broaden the supported scope;
- split one Community Mode into multiple official capabilities;
- combine several Community Modes into one official capability;
- reject implementation details while accepting the underlying use case.

## Required evidence

There is deliberately no fixed “N users = official” threshold.

Useful evidence includes:

- independent projects adopting the same pattern;
- recurring requests from unrelated users;
- compatibility reports;
- reproducible examples;
- failure reports and known limitations;
- evidence that the pattern reduces repeated project-local policy work;
- evidence that current official mechanisms cannot express the need cleanly.

## Officialization boundary

A capability becomes **official** only when the PTSIP project deliberately establishes support through the authoritative repository process.

Depending on the capability, this may require changes to:

- Specification;
- ADR/governance records;
- schemas;
- registries;
- implementation;
- conformance/validation behavior;
- tests and verification evidence;
- migration behavior;
- documentation;
- release notes and supported package release.

A Wiki status change by itself cannot make a mode official.

## After promotion

Once an official replacement exists, the original Community Mode page should:

1. link to the official capability;
2. explain the migration path;
3. stop presenting itself as the preferred implementation;
4. preserve attribution and historical context where appropriate.

The community version may remain available if it intentionally supports behavior outside the official scope, but that difference must be explicit.
