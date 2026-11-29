# `.github`

Nothing in this repository runs, builds or ships. It holds only the files GitHub reads from it and
applies to every other repository of the organization — the "default community health files".

| Path | Shows up as |
| --- | --- |
| [`profile/README.md`](profile/README.md) | the page at <https://github.com/Indian-Runners>, above the repository list |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | the contributing guide of every repository that does not have its own |
| [`SECURITY.md`](SECURITY.md) | the security policy, and the private advisory link, of every repository that does not have its own |
| [`PULL_REQUEST_TEMPLATE.md`](PULL_REQUEST_TEMPLATE.md) | the prefilled body of a new pull request |
| [`.github/ISSUE_TEMPLATE/`](.github/ISSUE_TEMPLATE) | the issue chooser, with its config and contact links |

## The rule that decides which one wins

A repository that stores its own file of a given type overrides the one here — GitHub looks in
`.github/`, then the root, then `docs/`, inside the repository before falling back to this one.
Today only `nyx` does it, with its own `SECURITY.md` (the hardening checklist an operator needs).

## Editing

Changes here reach seven repositories at once. Keep a file about what to do, not about a version:
everything that ages — image tags, ports, dependency versions — belongs in the repository that owns
it, or it drifts here first.
