Date and time 2026-10-27 1600 UTC

# Action Items
1. **Pick Chair and Minuter** (AC to pick)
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

Present: JHC, DG, DH, EB, AC, IM, PB, DRS

Apologies: LC, CW

Minutes:
On the TODO:
- AC to advertise training event
- Next week(CW returns) we need to start reviewing notebooks

## AC: Cache cell-facet data on meshes - Which strategy to adopt?

Firedrake PR [PR#5298](https://github.com/firedrakeproject/firedrake/pull/5298)

FIAT PR [PR#303](https://github.com/firedrakeproject/fiat/pull/303)

Minutes:
 - General discussion, make facet embedding maps should be a cached property of the reference cell
 - Question if its worth going via facet coordinates or should we reengineer to not do that.
     - In general, this is fine as everything is on reference cells and therefore nice.
 - Approved pending final few changes.


## Merge PRs

PB: DirichletBC on a different space (reviewed in July) [#5127](https://github.com/firedrakeproject/firedrake/pull/5127)

Minutes:
 - Key comment about keeping the bcs from previous review has been addressed, with test.
 - Request to add the second order taylor test.

PB: Automated Goal adaptivity [#5273](https://github.com/firedrakeproject/firedrake/pull/5273)
Minutes:
 - Change to how options naming works as suggested by Josh.

DRS: Fix for restricted elements [fiat#306](https://github.com/firedrakeproject/fiat/pull/306)
Minutes:
 - uncontroversial
 - Other than following the UFL typing.
 - Approved, merged

Other:
[#5568](https://github.com/firedrakeproject/firedrake/pull/5568)
- Wrap Reduced Functional in External operator
- We love composability
- Comment about using the space of the control as the norm to check updates.

[#5565](https://github.com/firedrakeproject/firedrake/pull/5565)
- Add Tom Bendall to authors

## Team catch up (if time)

## Date of next meeting

1600 UTC [2026-11-03](./Firedrake-meeting-2026-11-03)