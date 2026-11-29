# Contributing to NYX

NYX is a self-hosted data platform split across repositories: one ships the stack that runs
(`nyx`), the others ship the services it runs (`nyx_rest`, `nyx_ui`, `nyx_containers`,
`nyx_ws_server`, `nyx_logs`, `nyx_jasper_creator`). Each repository has its own README, its own
test suite and its own release cycle; there is no monorepo and no shared build.

## Where to report something

| You have | Open it on |
| --- | --- |
| A bug in a service | that service's repository |
| A bug in the deployment — routing, a container that will not start, an upgrade that broke | [`nyx`](https://github.com/Indian-Runners/nyx) |
| A security problem | **not a public issue** — see [SECURITY.md](SECURITY.md) |
| A question about how something works | the repository's discussions or an issue, whichever it has enabled |

## Sending a change

The default branch of every repository is **protected**, and the rule is the same everywhere:

- changes land through a **pull request**, never a direct push;
- **one approval** is required to merge, and a new commit after the approval needs a new one;
- **force-pushes and branch deletion are blocked**;
- maintainers keep the ability to push directly, which is why a bypass can appear in a push's
  output — it is expected on a hotfix, not a way around review.

Small, focused pull requests get reviewed quickly. A pull request that changes behaviour should
say **how it was verified**: the command you ran and what it answered.

## Before you open one

1. **Run the tests.** Every repository has a `CI - …` workflow; it must be green. If a test is
   flaky, say so in the pull request rather than rerunning it silently — a red build nobody
   understands is worse than a known flake.
2. **Run the linter** the repository configures (`eslint`, `flake8`, whatever its `package.json`
   or CI runs). Do not disable a rule to get a build through.
3. **Update the documentation** the change invalidates. In `nyx`, the pages under
   [`docs/`](https://github.com/Indian-Runners/nyx/tree/master/docs) describe the stack: a change
   that moves a service, a port or a route belongs there, in the same pull request.
4. **Never commit a secret.** Secret scanning and push protection are enabled on every
   repository: a provider token is refused at push time. `.env`, `*.key`, `*.pem` and the
   generated `nyx/certs` pair are ignored — keep them out of the tree, and out of the diff.

## Commit and version conventions

These repositories follow one convention, and it is not decorative: the build workflows **read the
version out of the commit message**.

- A release commit carries the version in three places: the version file (`package.json`, module
  `VERSION`), that repository's changelog, and the **first word of the commit message** —
  `v3.29.32 Fix the export filename`. A commit without `vX.Y.Z` fails the image workflow and
  publishes nothing.
- **The third digit moves on every release**, features included; the first two change only when
  the platform itself does. `v3.30.0` for a feature makes the deployed version jump and breaks
  the sequence operators read in the console.
- Everything else is free-form: a prose subject with `docs:`, `ci:`, `api:` or no prefix at all is
  fine where the repository's history uses it. Read `git log -5` before writing yours.

The deployment repository is the exception: it carries its own tags, on the state of the compose
file — see
[Tagging this repository](https://github.com/Indian-Runners/nyx/blob/master/docs/operations.md#tagging-this-repository).

## Licensing

Each repository carries its own licence file; `nyx` is BSD 2-Clause. There is no CLA: by opening a
pull request you agree your contribution is published under that repository's licence.
