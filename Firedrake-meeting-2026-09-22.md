Date and time 2026-09-22 1600 UTC+1

# Action Items
1. **Pick Chair and Minuter**
1. ALL: (ongoing) **triage the open issues and confirm if they are indeed still open** (and perhaps provide labels)
1. ALL: do things with SV's branches
1. DH: Email to Andreas to have 2 (+ others!!!) loopy PRs merged **TODO: FIND OUT WHICH PRS THESE ARE**
1. DH: Talk to GregVernon about [PR#2116](https://github.com/firedrakeproject/firedrake/pull/2116).
1. JHC: New manual release (needs patch release from CW first)
1. DH/PB/CW: Organise online training event (CCP) in November (tentative) ([minutes](https://github.com/firedrakeproject/firedrake/wiki/Firedrake-meeting-2026-08-25#training-event))
1. DH/CW: Documentation hackathon (w/c December 14th) ([minutes](https://github.com/firedrakeproject/firedrake/wiki/Firedrake-meeting-2026-08-25#documentation-hackathon-in-december))
1. ALL: Decide on policy for old checkpoint file compatibility ([link](https://github.com/firedrakeproject/firedrake/wiki/Firedrake-meeting-2026-09-08#anil-tuncel-corintis), when DH present)

# Agenda

Present: CW (minuter), DH, IM, JHC, LC, PB, DG

Apologies:

## November training event

* DH: One off afternoon event, online, Wednesday afternoon
* 11th November chosen.
* ACTION POINT CW: create a page on the CCP website advertising this, then announce in various channels.
* ACTION POINT ALL: review notebooks to see that they are still suitable.

## December documentation hackathon

* Hussam has already booked RAL for this - should make this really cheap, gives us funding for visitors
* Booked Monday-Wednesday.
* Type hinting would be a useful contribution - could be in UFL
* Could be a hybrid workshop
* ACTION POINT CW: Make CCP page for this too

## Backwards compatibility of checkpoint files

* DH: In principle they should be backwards compatible. We have CI that checks this.
* We have reasonable faith that backwards compatibility will continue to be supported into the future. We cannot provide a rock solid guarantee though.

## Lazy PETSc init

https://github.com/firedrakeproject/petsctools/issues/51

* We should use an environment variable to control this

## DH: Major release very soon

* main is currently on 'soft freeze', major features should no longer be getting merged

## Merge PRs

## Team catch up (if time)

## Date of next meeting

**NOTE THE CHANGE OF TIME**

1500 UTC+0100 [2026-09-29](./Firedrake-meeting-2026-09-29)
