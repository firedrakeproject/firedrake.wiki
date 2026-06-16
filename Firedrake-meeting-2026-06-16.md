Date and time 2026-06-16 1600 UTC+1

# Action Items
1. **Pick Chair and Minuter** (LC to pick)
1. ALL: (ongoing) **triage the open issues and confirm if they are indeed still open** (and perhaps provide labels)
1. ALL: do things with SV's branches
1. DH: Email to Andreas to have 2 (+ others!!!) loopy PRs merged **TODO: FIND OUT WHICH PRS THESE ARE**
1. DH: Talk to GregVernon about [PR#2116](https://github.com/firedrakeproject/firedrake/pull/2116).
1. JHC: New manual release

# Agenda

Present:

Apologies:

## LC/DH: Need someone to cover on 29th/30th June

We have a summer student starting and we're both away for these days - can CW/JHC meet and help her get set up with Firedrake.

## SG: PRs

pyadjoint [#248](https://github.com/dolfin-adjoint/pyadjoint/pull/248) + firedrake [#5168](https://github.com/firedrakeproject/firedrake/pull/5168): fixes the SingleMemoryStorageSchedule clearing bugs from [#211](https://github.com/dolfin-adjoint/pyadjoint/issues/211) and [#260](https://github.com/dolfin-adjoint/pyadjoint/issues/260) by keeping checkpoints until a reverse pass revises the adjoint dependencies. The red CI isn't from this PR; it's the pre-existing [#257](https://github.com/dolfin-adjoint/pyadjoint/pull/257) breakage where the is_control guard stops controls being cleared, so the firedrake test helpers need to skip controls (folding into #5168).

## Merge PRs

* CW: https://github.com/firedrakeproject/firedrake/pull/5182

## Date of next meeting

1600 UTC+0100 [2026-06-23](./Firedrake-meeting-2026-06-23)
