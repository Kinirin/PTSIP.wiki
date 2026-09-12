# Publishing a Community Mode

This page defines how to share a project-specific PTSIP policy pattern with the community.

## Before publishing

A Community Mode should represent a real policy need that has been exercised in at least one project.

It may be environment-specific or hard-coded. That is acceptable if the assumptions are explicit.

Do not present guesses as PTSIP rules.

## Publication steps

1. Create or identify the implementation/source repository for the mode.
2. Document the environment assumptions and compatible PTSIP versions.
3. Copy the [Community Mode Template](Community-Mode-Template).
4. Create a Wiki page named `Community-Mode-<name>`.
5. Add the page to the registry in [Community Modes](Community-Modes).
6. Link relevant Discussions, Issues, examples, or adoption evidence.
7. Keep compatibility and limitations current.

## Required distinctions

A Community Mode page must clearly distinguish:

```text
Official PTSIP requirement
Community Mode behavior
Project-specific assumption
Experimental behavior
```

Do not use wording that implies official support unless the capability has actually been adopted into the authoritative PTSIP repository and release process.

## Good publication content

A strong Community Mode explains:

- **Problem** — What recurring problem does this solve?
- **Environment** — Which project types or toolchains need it?
- **Purpose** — Why does the mode exist?
- **Behavior** — What does it change or automate?
- **Authority interaction** — What project-owned decisions remain project-owned?
- **Compatibility** — Which PTSIP versions/contracts were tested?
- **Assumptions** — What is intentionally hard-coded or environment-specific?
- **Limitations** — Where should it not be used?
- **Evidence** — Which real projects or scenarios have exercised it?
- **Maintenance** — Who is responsible for keeping it current?

## Avoid hidden authority

A Community Mode must not turn repository observations, path names, frameworks, popularity, or confidence into architecture authority.

If a decision belongs to the project owner under PTSIP, a Community Mode must preserve that boundary.

## Updating a mode

When behavior changes materially:

- explain the change;
- update compatibility;
- identify migration impact;
- keep old users from assuming the new behavior is backward compatible when it is not.

For substantial incompatible changes, consider publishing a revision or version rather than silently redefining the original behavior.

## Abandoned modes

If a mode is no longer maintained, mark it `ARCHIVED`.

Archived modes can remain useful historical evidence, but they should not be presented as actively recommended community patterns.
