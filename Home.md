# PTSIP Wiki

Welcome to the PTSIP community wiki.

PTSIP is a project-defined architecture policy for separating project responsibilities by **primary lifecycle ownership** while preserving explicit architecture intent, lifecycle isolation, reproducible conformance, verification-purpose separation, and multi-environment decision consistency.

> **Purpose precedes reuse.**

## What this wiki is for

This wiki is the human-facing knowledge and community layer for PTSIP.

Use it to:

- learn PTSIP concepts and common usage patterns;
- share practical examples and deployment experience;
- discover community-created policy patterns;
- publish and discuss **Community Modes**;
- document recurring questions and troubleshooting knowledge;
- identify community patterns that may deserve official support.

## Authority boundary

> **The wiki is explanatory and community-facing documentation. It is not PTSIP architecture authority.**

Normative requirements and official machine contracts live in the PTSIP repository, including the Specification, designated ADRs, registries, schemas, and other explicitly authoritative records.

A wiki page, community example, popularity signal, or maintainer comment does **not** silently change PTSIP policy.

Official repository: https://github.com/Kinirin/PTSIP

## Community Modes

Projects often need environment-specific policy behavior before that behavior is suitable for general PTSIP support.

PTSIP therefore treats community innovation and official policy as separate stages:

```text
Local / project-specific custom policy
            |
            v
      Community Mode
            |
            | real-world use, feedback, evidence
            v
   Promotion Candidate
            |
            | maintainer review + repository implementation
            v
       Official Mode
```

A **Community Mode** is a user-authored reusable policy pattern shared for other PTSIP users.

Community Modes:

- may intentionally contain environment-specific or hard-coded assumptions;
- are maintained by their authors or community;
- may evolve faster than official PTSIP contracts;
- must clearly identify compatibility, assumptions, and limitations;
- are **not official PTSIP policy** merely because they appear in this wiki.

If a Community Mode becomes broadly useful, repeatedly adopted, and suitable for stable machine-readable support, PTSIP maintainers may evaluate it for official promotion.

See:

- [Community Modes](Community-Modes)
- [Publishing a Community Mode](Publishing-a-Community-Mode)
- [Community Mode Template](Community-Mode-Template)
- [Official Mode Promotion](Official-Mode-Promotion)

## Community Mode is not a canonical source mode

PTSIP already has canonical source-declaration concepts defined by the repository and Specification. The repository currently describes `explicit`, `template`, and `hybrid` source declaration modes.

The **Community Mode** program is a community distribution and incubation concept. It does not create a new canonical PTSIP source mode by appearing in this wiki.

Always consult the repository for current normative definitions:

- https://github.com/Kinirin/PTSIP
- https://github.com/Kinirin/PTSIP/tree/main/spec
- https://github.com/Kinirin/PTSIP/tree/main/decisions
- https://github.com/Kinirin/PTSIP/tree/main/registry
- https://github.com/Kinirin/PTSIP/tree/main/schemas

## Start here

- [Getting Started](Getting-Started)
- [Community Modes](Community-Modes)
- [Publishing a Community Mode](Publishing-a-Community-Mode)
- [Official Mode Promotion](Official-Mode-Promotion)
- [Wiki Governance](Wiki-Governance)
- [FAQ](FAQ)

## Community feedback loop

```text
User need
   |
   v
Custom policy / Community Mode
   |
   v
Real project usage
   |
   +--> feedback
   +--> fixes
   +--> compatibility evidence
   +--> repeated adoption
   |
   v
Official evaluation
   |
   v
Specification / registry / implementation / tests / release
```

Community innovation should be easy. Official authority should remain explicit.
