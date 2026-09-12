# Community Mode: <name>

> **Status:** `COMMUNITY`  
> **Official PTSIP support:** No  
> **Author / Maintainer:** <GitHub user or team>  
> **Source / Implementation:** <link>  
> **PTSIP compatibility:** <tested version(s) or contract revision(s)>  
> **Last verified:** <date>

## Summary

Describe the mode in 2–4 sentences.

What recurring project need does it solve, and for what kind of environment?

## Problem

Describe the concrete problem that caused this mode to exist.

Avoid describing a preferred directory layout as an architecture requirement unless PTSIP actually defines it that way.

## Intended environment

Examples:

- language/runtime;
- packaging system;
- repository shape;
- CI/release environment;
- framework;
- organization-specific constraint.

State what is intentionally environment-specific or hard-coded.

## Behavior

Describe exactly what the mode does.

Separate:

- policy declarations;
- defaults;
- automation;
- validation behavior;
- generated configuration;
- user decisions that remain required.

## PTSIP authority boundary

Explain which decisions remain project-owned and how the mode avoids inventing architecture intent.

If the mode consumes PTSIP authority, identify the authoritative input it expects.

## Configuration / Activation

Provide the minimal setup or activation procedure.

If the exact PTSIP custom-mode interface is still experimental, say so explicitly and link to the current implementation.

## Example

Provide a minimal reproducible example.

```text
<example>
```

## Compatibility

| PTSIP version / revision | Status | Notes |
| --- | --- | --- |
| <version> | Tested / Expected / Unsupported | <notes> |

## Known limitations

List known unsupported cases and risks.

## Security / trust considerations

Describe any external code execution, network access, secrets, generated commands, or third-party dependencies.

If none, say so.

## Real-world adoption

List public projects, reports, Discussions, or other evidence when available.

Do not fabricate adoption counts.

## Why this may be useful beyond one project

Explain what part of the need is generalizable.

## Promotion notes

Optional: explain why this pattern might eventually deserve official support.

Popularity alone is not sufficient for official promotion.

## License / provenance

State the license and origin of reusable implementation or configuration.

## Discussion / support

Link to the preferred Discussion, Issue, or source repository support location.
