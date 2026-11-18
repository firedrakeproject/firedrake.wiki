Firedrake will accept AI contributions subject to the following conditions:

1. Contributions assisted by AI must state which tool was used and apply the `LLM used` pull request label.
1. The contributor must be in a position to license the code under our licences. This means for example that 'mechanical work' (e.g. search and replace) is *likely* to be acceptable, but code with a substantive creative/scientific element is unlikely to be so because of the risk of code from other projects being reproduced verbatim in breach of their licences.
1. The PR must be led by an informed human. We will not accept having reviewer questions answered by the AI tool. The contributor must fully understand the changes that they are proposing and be able to explain and justify them.
1. We will not accept AI-written PRs that fix issues labelled 'good first issue'. These issues are good entry points for newcomers to Firedrake and open source software so having them be closed by an AI tool is not beneficial.

The repository root has an [AGENTS.md](https://github.com/firedrakeproject/firedrake/blob/main/AGENTS.md) file describing Firedrake's architecture, coding conventions, and testing/PR expectations for AI coding agents. Before using an AI tool to contribute, make sure it has read and is actually following it.

It is also worth stating some critical requirements for all PRs that would be easy to miss if using an AI tool:

1. The code must have first been run locally to verify that it works.
1. Submissions should be targeted and well designed with good abstractions. We will not accept PRs with diffs that are far larger than necessary for the contribution they provide.

To mitigate the reviewer burden of having to deal with many AI-generated pull requests, there is a per-contributor, per-repository limit of 10 PRs that can be 'ready for review' (i.e. not a draft) at any one time. Contributors exceeding this limit will be asked to mark some of them as draft, or they will be closed.