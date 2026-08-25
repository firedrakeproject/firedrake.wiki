Date and time 2026-08-25 1600 UTC+1

# Action Items
1. **Pick Chair and Minuter** (AC to pick)
2. ALL: (ongoing) **triage the open issues and confirm if they are indeed still open** (and perhaps provide labels)
3. ALL: do things with SV's branches
4. DH: Email to Andreas to have 2 (+ others!!!) loopy PRs merged **TODO: FIND OUT WHICH PRS THESE ARE**
5. DH: Talk to GregVernon about [PR#2116](https://github.com/firedrakeproject/firedrake/pull/2116).
6. JHC: New manual release


# Agenda

Present: DH, CW, JHC, LC, PB, AC, NW

Apologies:

## CCP extension till March 

### Training event

- Target audience: early for MSc, but good timing for PhD, incomming CCMI students.
- Chat with Colin, combine with other CDT training events.
- Fully online, zoom and breakout rooms.
- One wednesday afternoon, tentatively November.
- Annoucement, website, material, deliver it.

### Documentation Hackathon in December

- Term ends early (December 11) find a date that week?

## New manual release

JH: Can we just upload a new version?

DH: Spiral might not support versioning. 

CW: The owner might be Jack, he still exists in Imperial.

AC needs to add herself to the list of active team members.

## Team catch up (if time)


## Merge PRs

https://github.com/firedrakeproject/firedrake/pull/5358 changes requested

https://github.com/firedrakeproject/firedrake/pull/5346 sys.prefix might not be writeable, how do we know if we are running in a VENV?

If we can write to sys.prefix (`os.writeable()`), we write there. Otherwise default to Path.home()

Less disruptive: set environment variable to force cache clear on import "to enter debug mode".

## Date of next meeting

1600 UTC+0100 [2026-09-01](./Firedrake-meeting-2026-09-01)
