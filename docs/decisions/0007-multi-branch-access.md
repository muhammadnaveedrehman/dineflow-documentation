# 0007. Multi-Branch access

- Status: Accepted
- Date: 2026-12-30
- Decider: Project owner

## Context

A restaurant may have branches and later lose the Multi-Branch module.

## Approved decision

- The Multi-Branch module controls creating new branches and multi-branch-specific features.
- Branches that already exist stay accessible.
- Managers and employees see only their assigned branches, with or without the module.

## Consequences

- An owner without the module can still see all existing branches.
- The Dashboard branch comparison is hidden without the module in the interface only.

## Related

[0005](0005-module-dependencies.md). Plan phase 11.
