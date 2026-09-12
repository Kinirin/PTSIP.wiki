# Wiki Governance

The PTSIP Wiki exists to make policy understandable and to let community practice become visible without weakening PTSIP's authority model.

## 1. Wiki content is non-normative

The Wiki explains, teaches, indexes, and records community practice.

It does not replace the repository's designated normative or machine-readable authority.

When Wiki text conflicts with the authoritative repository contracts, the repository governs.

## 2. Community content must identify its status

Pages describing user-created behavior should identify themselves as one of:

- `COMMUNITY`
- `PROMOTION_CANDIDATE`
- `ARCHIVED`

Only maintainers may represent a capability as officially supported, and only after the repository/release boundary actually establishes that support.

## 3. Preserve provenance

Community pages should retain author/maintainer and source links.

If official PTSIP later adopts the underlying idea, the project should preserve attribution where appropriate while retaining freedom to redesign the official contract.

## 4. No popularity-based policy mutation

Stars, reactions, page views, downloads, comments, or user counts are useful adoption signals.

They do not directly mutate PTSIP architecture policy.

## 5. No hidden project decisions

Community examples and modes must not silently convert repository evidence into project intent.

PTSIP's authority boundaries remain applicable to community tooling.

## 6. Editing model

The safest operating model is:

```text
Community proposal / discussion
        |
        v
Community Mode page
        |
        v
Wiki registry/index
        |
        v
Maintainer promotion review
        |
        v
Authoritative repository change
```

GitHub Wiki permissions are repository-level rather than fine-grained page authority. Therefore the PTSIP project should treat every Wiki page as non-authoritative even when maintainers wrote it.

## 7. Moderation

Pages may be corrected, archived, or removed when they:

- impersonate official PTSIP support;
- contain malicious or misleading instructions;
- hide important security/trust behavior;
- are spam;
- are materially incompatible with stated PTSIP semantics without disclosure;
- lose their implementation/source and can no longer be meaningfully evaluated.

## 8. Stable official references

When explaining normative behavior, prefer links to immutable or clearly versioned repository records where practical.

Avoid copying large normative contracts into the Wiki when a stable repository link is sufficient.
