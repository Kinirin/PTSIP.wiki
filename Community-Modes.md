# Community Modes

Community Modes are user-authored reusable policy patterns shared with other PTSIP users.

They are an **incubation layer**, not a second source of PTSIP authority.

## Status model

| Status | Meaning | Who can assign it? |
| --- | --- | --- |
| `COMMUNITY` | Published for community use. Not officially supported by PTSIP. | Author / community |
| `PROMOTION_CANDIDATE` | Maintainers have accepted the mode for formal evaluation. Still not official. | PTSIP maintainers |
| `ARCHIVED` | No longer actively recommended or maintained. | Author or maintainers |
| `OFFICIAL` | The capability has been adopted into authoritative PTSIP repository contracts and a supported release boundary. | PTSIP maintainers through repository/release process |

A wiki page must never self-assign `PROMOTION_CANDIDATE` or `OFFICIAL`.

## Community registry

Add one row per published Community Mode.

| Community Mode | Status | Author / Maintainer | Implementation / Source | PTSIP Compatibility | Primary Use Case |
| --- | --- | --- | --- | --- | --- |
| _No community modes published yet._ |  |  |  |  |  |

## Minimum publication information

Every listed mode should provide:

- a stable name;
- author or maintainer identity;
- implementation/source link;
- PTSIP compatibility information;
- environment and assumptions;
- purpose and use case;
- configuration or activation instructions;
- known limitations;
- security or trust considerations when relevant;
- license/provenance information for reusable implementation;
- a link to its detailed Community Mode page.

## Recommended page naming

Use:

```text
Community-Mode-<descriptive-name>
```

Example:

```text
Community-Mode-monorepo-python-release
```

This naming convention is for Wiki organization only. It does not define a machine-readable PTSIP identifier.

## What publication means

Publication means:

> “This pattern exists, its assumptions are documented, and other users may evaluate it.”

Publication does **not** mean:

> “PTSIP officially recommends, supports, or guarantees this pattern.”

## What makes a mode interesting for promotion?

Signals include:

- multiple independent projects use it successfully;
- the same problem appears repeatedly in Discussions or Issues;
- it addresses a gap not cleanly solved by existing official behavior;
- its semantics are understandable without relying on one repository's private conventions;
- it can be expressed deterministically;
- failures and limitations are known;
- users continue maintaining or requesting it.

See [Official Mode Promotion](Official-Mode-Promotion) for the full boundary.
