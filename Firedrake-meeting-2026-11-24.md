Date and time 2026-11-24 1600 UTC

# Action Items
1. **Pick Chair and Minuter** (PB to pick)
1. ALL: (ongoing) **triage the open issues and confirm if they are indeed still open** (and perhaps provide labels)
1. DH: Talk to GregVernon about [PR#2116](https://github.com/firedrakeproject/firedrake/pull/2116).
1. JHC: New manual release (needs patch release from CW first)
1. DH/CW: Documentation hackathon (w/c December 14th) ([minutes](https://github.com/firedrakeproject/firedrake/wiki/Firedrake-meeting-2026-08-25#documentation-hackathon-in-december))
1. ANY: Migrate ngsPETSc code into Firedrake ([minutes](https://github.com/firedrakeproject/firedrake/wiki/Firedrake-meeting-2026-10-13#uz-ngspetsc-dependency-status))
1. ANY: Create a deprecation GitHub project so we remember to go back and remove old deprecation warnings.
1. PB: draft or close PRs (limit of 10 non-draft PRs)

# Minutes

Present: CW (minuter), PB, IM, DH, AC

Apologies:

## Hackathon

* ACTION POINT CW: Prod Leo, Jemma (+minions), Chris Richardson, Colin, Ado

## Update on recent merges

What has been merged into Firedrake (`main` and `release`), FIAT, pyadjoint etc since the last meeting?

* [Firedrake `main`](https://github.com/firedrakeproject/firedrake/commits/main/)
* [Firedrake `release`](https://github.com/firedrakeproject/firedrake/commits/release/)

## CW adjoint help

https://github.com/dolfin-adjoint/pyadjoint/pull/285

* Approved

## Bugs in VectorElement(ZanyElement) [5687](https://github.com/firedrakeproject/firedrake/issues/5687), [5687](https://github.com/firedrakeproject/firedrake/issues/5686), [5690](https://github.com/firedrakeproject/firedrake/issues/5690):

Pre-existing, not regressions

[Firedrake #5688](https://github.com/firedrakeproject/firedrake/pull/5688)

[UFL #571](https://github.com/FEniCS/ufl/pull/571)

* base form operator `_function_space` should be the thing that is mapped into - fix that bug instead

[FInAT #316](https://github.com/firedrakeproject/fiat/pull/316)

* changes requested

[GEM #317](https://github.com/firedrakeproject/fiat/pull/317) -> harder, FactorizationError with ListTensor 5690 

* No time to review

## PB Fieldsplit, Function.sub() and FunctionSpace.sub()

[VectorFunctionSpace](https://github.com/firedrakeproject/firedrake/pull/5652) Make Function.sub() always return a Function in FunctionSpace.sub()

[Fieldsplit](https://github.com/firedrakeproject/firedrake/pull/5645) Support sub(tuple) for fielsplit and adjoint

[Slate](https://github.com/firedrakeproject/firedrake/pull/5648) Use sub(tuple) for multifield hybridisation

No time to review.

## AF https://github.com/firedrakeproject/firedrake/pull/5709

* Interesting proposal, raises a lot of questions, especially regarding parallel semantics.
* CW: Is concerned about Function(R), Constant(), RealSpace() as nearly equivalent concepts. In particular Constant and RealSpace are basically the same and should be combined.

## Merge PRs

## Team catch up

## Date of next meeting

1600 UTC [2026-12-01](./Firedrake-meeting-2026-12-01)
