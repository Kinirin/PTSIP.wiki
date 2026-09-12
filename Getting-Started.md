# Getting Started

This page is the shortest path into PTSIP and its community resources.

## 1. Understand the core rule

PTSIP classifies coherent project responsibility by **primary lifecycle ownership**.

The repository is the normative source for the current classification model, schemas, Specification, ADRs, registries, and CLI behavior.

Start with:

- Repository: https://github.com/Kinirin/PTSIP
- README: https://github.com/Kinirin/PTSIP/blob/main/README.md
- Specification directory: https://github.com/Kinirin/PTSIP/tree/main/spec
- Decisions / ADRs: https://github.com/Kinirin/PTSIP/tree/main/decisions

## 2. Use official PTSIP contracts first

Before creating a custom policy pattern, check whether the official project already covers the need.

Community customization should solve a real project requirement, not duplicate an existing official contract under a different name.

## 3. Create a project-specific custom policy when necessary

A local custom policy may be narrow, opinionated, or even intentionally hard-coded for one environment.

That is acceptable when the assumptions are explicit.

A local custom policy becomes a good **Community Mode** candidate when other projects can understand and reuse the same pattern.

## 4. Publish reusable patterns

Use the [Community Mode Template](Community-Mode-Template) and follow [Publishing a Community Mode](Publishing-a-Community-Mode).

Publishing is not the same as official endorsement.

## 5. Improve through real usage

Useful evidence includes:

- adoption by independent projects;
- repeated reports of the same need;
- compatibility experience across PTSIP versions;
- reproducible examples;
- bug reports and limitations;
- evidence that the pattern reduces repeated project-local policy work.

## 6. Official promotion is a separate step

A popular Community Mode may become a [Promotion Candidate](Official-Mode-Promotion), but popularity alone does not make it official.

Official support exists only after PTSIP maintainers deliberately adopt the behavior into the authoritative repository contracts and release process.
