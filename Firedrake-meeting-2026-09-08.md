Date and time 2026-09-08 1600 UTC+1

# Action Items
1. **Pick Chair and Minuter**
1. ALL: (ongoing) **triage the open issues and confirm if they are indeed still open** (and perhaps provide labels)
1. ALL: do things with SV's branches
1. DH: Email to Andreas to have 2 (+ others!!!) loopy PRs merged **TODO: FIND OUT WHICH PRS THESE ARE**
1. DH: Talk to GregVernon about [PR#2116](https://github.com/firedrakeproject/firedrake/pull/2116).
1. JHC: New manual release (needs patch release from CW first)
1. DH/PB/CW: Organise online training event (CCP) in November (tentative) ([minutes](https://github.com/firedrakeproject/firedrake/wiki/Firedrake-meeting-2026-08-25#training-event))
1. DH/CW: Documentation hackathon (w/c December 11th) ([minutes](https://github.com/firedrakeproject/firedrake/wiki/Firedrake-meeting-2026-08-25#documentation-hackathon-in-december))

# Agenda

Present: PB LC JHC CW IM AC AT AF

Apologies:

## Anil Tuncel (Corintis)

- Q: How stable are CheckpointFiles? Can we guarantee the stability of the files and backward compatibility?
- We don't have a specific policy for this. We try to keep backward compatibility as far as possible but this is Hard in general.
- We test that we can still read previous files but HDF5 / PETSc may change things in future out of our control.

- Q: UFL and Firedrake are very interlinked. Can we have pure UFL without Firedrake and then build Firedrake solvers from this?
- Not currently. Would need being able to replace `ufl.Coefficient` and `firedrake.Function` type classes & similar.
- Maybe just `ufl.replace` would work?
- strip form data functionality does the reverse of this, it could be a good starting point.
- Would also need to use fiat/finat for a concrete finite element class.

## Ado Farsi:

- Want to make all of the examples for the machine learning interfaces from recent papers are runnable with the latest Firedrake version.
- Will be bringing a PR to the meeting in the next few weeks.

## CW: linkcheck

Policy proposal:

CI must be fully passing (including linkcheck) before anything is merged unless either of the following apply:
1. The fix is a critical bug
2. The code author is not a member of the core team - we don't want to put them off contributing by forcing them to think about this

The reasoning is that it looks bad to always have red crosses on CI and I am the only person who fixes it. I would like to distribute the responsibility.

- Yes. If we test it that means we care about it so we should make sure it's passing.

## CW: appctx changes

https://github.com/firedrakeproject/firedrake/pull/5428

Just to make everyone aware - it's a fairly substantial API change (but 99% backwards compatible).

- update on progress of recent petsctools developments.

## Merge PRs

- JHC: Covariance operator fixes https://github.com/firedrakeproject/firedrake/pull/5358 - approved.

## Team catch up (if time)

## Date of next meeting

1600 UTC+0100 [2026-09-15](./Firedrake-meeting-2026-09-15)
