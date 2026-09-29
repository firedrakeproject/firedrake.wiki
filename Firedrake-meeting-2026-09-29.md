Date and time 2026-09-29 1500 UTC+1

# Action Items
1. **Pick Chair and Minuter** (CW to pick)
1. ALL: (ongoing) **triage the open issues and confirm if they are indeed still open** (and perhaps provide labels)
1. ALL: do things with SV's branches
1. DH: Email to Andreas to have 2 (+ others!!!) loopy PRs merged **TODO: FIND OUT WHICH PRS THESE ARE**
1. DH: Talk to GregVernon about [PR#2116](https://github.com/firedrakeproject/firedrake/pull/2116).
1. JHC: New manual release (needs patch release from CW first)
1. DH/PB/CW: Organise online training event (CCP) in November (tentative) ([minutes](https://github.com/firedrakeproject/firedrake/wiki/Firedrake-meeting-2026-08-25#training-event))
1. DH/CW: Documentation hackathon (w/c December 14th) ([minutes](https://github.com/firedrakeproject/firedrake/wiki/Firedrake-meeting-2026-08-25#documentation-hackathon-in-december))
1. CW: Create CCP pages for the two events and announce.
1. ALL: Review notebooks in advance of training.

# Agenda

Present:DH, LC, CW, DG, IM, PB

Apologies:

Discussion on Release:
* PETSc has release
* PB has a interpolation PR, but perhaps too ambitious to merge at this stage. Leave until we have released. 
* Therefore do the release.

## CW: pyop3 update

Minutes: 
* Close to passing all tests in reasonable time! 
* Slower in the code gen phase but the generated code is comparable.
* Few more tests to fix but familiar errors
* Then linting, docs, etc.

## CW: appctx refactor

https://github.com/firedrakeproject/firedrake/pull/5428 (post release)

Note that I cannot entirely kill the appctx. It raises an interesting software design question. I have a proof of concept for review.

Minutes:
* Can use python objects in the solver parameters
* Need a way to modify as solving proceeds, for example coarsening, splitting. 
* Added `dmhooks.Hooked` object to handle these cases. This is where the solver needs context.
* Discussion on context naming - leave for now.
* Agreed that this is the right approach generally, document well. 

## LC: form splitter: handle BaseForms

https://github.com/firedrakeproject/firedrake/pull/5484

Minutes:
* Lots of code moved around, using DAG traversal meaning caching is handled, rather than doing it explicitly. 
* Some unpleasant bits about handling zeros, but handled correctly.
* This should go in after release. 
* Preapproved for merge later.

## Discussion on https://github.com/firedrakeproject/firedrake/issues/5490
* Should be reviewed after a pyop3 merge as it will likely be simplified and reduce conflicts.

## https://github.com/dolfin-adjoint/pyadjoint/pull/248
Agreed. Comment clear. Passes tests in Firedrake #5454, ensure that pyadjoint-ad is released during the release process.
Approved.

To discuss next time/in future (ran out of time):

## PB: Slate + adjoint

Slate became a BaseForm in https://github.com/firedrakeproject/firedrake/pull/4093

https://github.com/danshapero/firedrake/pull/1

## Merge PRs

## Team catch up (if time)

## Date of next meeting

1600 UTC+0100 [2026-10-06](./Firedrake-meeting-2026-10-06)
