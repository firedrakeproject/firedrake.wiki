Date and time 2026-11-03 1600 UTC

# Action Items
1. **Pick Chair and Minuter** (IM to pick)
1. ALL: (ongoing) **triage the open issues and confirm if they are indeed still open** (and perhaps provide labels)
1. ALL: do things with SV's branches
1. DH: Email to Andreas to have 2 (+ others!!!) loopy PRs merged **TODO: FIND OUT WHICH PRS THESE ARE**
1. DH: Talk to GregVernon about [PR#2116](https://github.com/firedrakeproject/firedrake/pull/2116).
1. JHC: New manual release (needs patch release from CW first)
1. DH/PB/CW: Organise online training event (CCP) in November (tentative) ([minutes](https://github.com/firedrakeproject/firedrake/wiki/Firedrake-meeting-2026-08-25#training-event))
1. DH/CW: Documentation hackathon (w/c December 14th) ([minutes](https://github.com/firedrakeproject/firedrake/wiki/Firedrake-meeting-2026-08-25#documentation-hackathon-in-december))
1. CW: Create CCP pages for the two events and announce. (https://github.com/ccp-dcm/ccp-dcm.github.io/pull/8)
1. ALL: Review notebooks in advance of training.
1. ANY: Migrate ngsPETSc code into Firedrake ([minutes](https://github.com/firedrakeproject/firedrake/wiki/Firedrake-meeting-2026-10-13#uz-ngspetsc-dependency-status))
1. ANY: Create a deprecation GitHub project so we remember to go back and remove old deprecation warnings.

# Agenda

Present: 

Apologies:

## PB: Charlie Parker

Charlie will be contributing to FIAT, mostly reviewing new element PRs.

## AF/PB/DH: BaseForm restructuring

Conflicts in

- Multipass workaround ⁠[Firedrake PR #5526](https://github.com/firedrakeproject/firedrake/pull/5526)

- Nested DAGTraverser ⁠[UFL PR #544](https://github.com/FEniCS/ufl/pull/544) + [Firedrake PR #5478](https://github.com/firedrakeproject/firedrake/pull/5478)

particularly whether the new UFL DAG traversal machinery can replace the proposed multi-pass tree restructuring in Firedrake while handling all relevant cases.

Restructuring for the relevant case is tested https://github.com/FEniCS/ufl/pull/544/changes/9695e2ce599046b311bba416548ab3d3ef0e26e6

## Merge PRs

PB: https://github.com/firedrakeproject/firedrake/pull/5273

## Team catch up (if time)

## Date of next meeting

1600 UTC [2026-11-03](./Firedrake-meeting-2026-11-03)