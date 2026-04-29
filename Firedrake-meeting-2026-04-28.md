Date and time 2026-04-28 1600 UTC+1

# Action Items
1. **Pick Chair and Minuter** (CW to pick)
1. ALL: (ongoing) **triage the open issues and confirm if they are indeed still open** (and perhaps provide labels)
1. ALL: do things with SV's branches
1. DH: Email to Andreas to have 2 (+ others!!!) loopy PRs merged **TODO: FIND OUT WHICH PRS THESE ARE**
1. DH: Talk to GregVernon about [PR#2116](https://github.com/firedrakeproject/firedrake/pull/2116).
1. CW: More testing configurations ([minutes](https://github.com/firedrakeproject/firedrake/wiki/Firedrake-meeting-2024-12-11))
1. ALL: Change the `MultiFunction` in `ufl2unicode` with a `DAGTraverser` (CW having a go)

# Agenda

Present: DG, JHC, LC, DH, CW, IM, AC

Apologies: PB

## Team catch up

## AC: Generalise FIAT's barycentric coordinates computation: https://github.com/firedrakeproject/fiat/pull/245

- The right approach is to implement the indexing in GEM
- Need to lower this into something that works with loopy. Do it this way because we don't want to invest time into loopy.

## DG 
`ParametrisedReducedFunctional` (https://github.com/dolfin-adjoint/pyadjoint/pull/241) and extending it to a `ParametrisedEnsembleReducedFunctional` in Firedrake adjoint.

- Do we need `ParametrisedReducedFunctional` at all? Should add parameters to ReducedFunctional and allow there to be zero of them. 
- ParametrisedReducedFunctional actually supersedes ReducedFunctional (derivative components)
- At the same deprecate in main

## Merge PRs

* CW: https://github.com/FEniCS/ufl/pull/481

## Date of next meeting

1600 UTC+0100 [2026-05-05](./Firedrake-meeting-2026-05-05)
