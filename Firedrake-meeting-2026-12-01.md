Date and time 2026-12-01 1600 UTC

# Action Items
1. **Pick Chair and Minuter** (CW to pick)
1. ALL: (ongoing) **triage the open issues and confirm if they are indeed still open** (and perhaps provide labels)
1. DH: Talk to GregVernon about [PR#2116](https://github.com/firedrakeproject/firedrake/pull/2116).
1. JHC: New manual release
1. DH/CW: Documentation hackathon (w/c December 14th) ([minutes](https://github.com/firedrakeproject/firedrake/wiki/Firedrake-meeting-2026-08-25#documentation-hackathon-in-december))
1. ANY: Migrate ngsPETSc code into Firedrake ([minutes](https://github.com/firedrakeproject/firedrake/wiki/Firedrake-meeting-2026-10-13#uz-ngspetsc-dependency-status))
1. ANY: Create a deprecation GitHub project so we remember to go back and remove old deprecation warnings.
1. PB: draft or close PRs (limit of 10 non-draft PRs)

# Agenda

Present:

Apologies:

## Update on recent merges

What has been merged into Firedrake (`main` and `release`), FIAT, pyadjoint etc since the last meeting?

* [Firedrake `main`](https://github.com/firedrakeproject/firedrake/commits/main/)
* [Firedrake `release`](https://github.com/firedrakeproject/firedrake/commits/release/)

## PB: move meeting time to Thursday 4PM?

From January onwards

## Mesh-independent scalar spaces in UFL and Firedrake (AF)

- Should UFL move geometric dimensions from `AbstractDomain` to `AbstractGeometricDomain`? All 1,490 UFL tests passed, including using one coefficient on both 1D and 2D meshes. [UFL prototype](https://github.com/adofarsi/ufl/commit/7278d87c16d94a1fe4d063365065704d571e6917)
- Should Firedrake use explicit transfers between MPI groups? Tests passed for both 1+2 and 2+2 ranks. The adjoint counted each group’s gradient once. [Transfer implementation](https://github.com/adofarsi/firedrake/commit/c98d23b3265874eb8d96caeb33724bedbacf4b0e)
- Is matrix-free application sufficient initially when a trial or test function belongs to the scalar space? Forward and Hermitian-transpose tests passed on one and two ranks in real and complex builds. [Matrix implementation](https://github.com/adofarsi/firedrake/commit/a6b64e038d777035ca004d859e3d7b2a558f3bef) · [Test results](https://github.com/adofarsi/firedrake/actions/runs/45698178643)
- Should the Real element for this space live in FInAT? Scalar, vector and tensor tests passed with the element in Firedrake. Moving it to FInAT remains untested. [Commit that introduced the Real element](https://github.com/adofarsi/firedrake/commit/05b45cdba2a4318c17133c7eb3d064a702f39b00)

## CW: -O1 instead of -O2

In https://github.com/firedrakeproject/firedrake/pull/5731 I moved from -O3 -ffast-math to -O2. This isn't enough for CI to pass (complex mode). Can/should we go to -O1?


## Merge PRs

## Team catch up

## Date of next meeting

1600 UTC [2026-12-08](./Firedrake-meeting-2026-12-08)