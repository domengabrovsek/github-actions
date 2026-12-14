# github-actions

Shared composite actions and reusable workflows. Callers use `@main`, so a merge is a release to every caller. `docs/architecture.md` explains how to change one safely.

## Knowledge base

`~/dev/personal/knowledge-base` explains how Domen's personal repos and services work together ([repo](https://github.com/domengabrovsek/knowledge-base), private).

- Read its `repos/github-actions.md` and `System map.md` before work that touches another repo, a deploy, shared data or secrets.
- Follow its citations into the code before you rely on a fact.
- When a change here makes one of its notes wrong, fix the note there on a branch with its own pull request. Its `AGENTS.md` has the rules.
- Skip this section when the folder does not exist, such as in CI or on the Pi hosts.
