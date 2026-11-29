# Reporting a security problem

**Do not open a public issue.** A public report tells everyone where to look before there is a
fix, and NYX is deployed by others.

## How to report

Use the repository's **Security** tab → **Report a vulnerability**
(`https://github.com/Indian-Runners/<repository>/security/advisories/new`). Private vulnerability
reporting is enabled on every repository of this organization, and it opens a private advisory
only the maintainers can see.

That channel is the only one: there is no security e-mail address, no bug bounty programme and no
PGP key to fetch. If the advisory form is unavailable, open a minimal public issue asking for a
private channel — with no technical detail in it — and a maintainer will open the advisory.

## What helps

- the repository and version concerned (the image tag, or the commit);
- a way to reproduce: a request, a payload, the configuration that makes it happen;
- what an attacker gains — a token, an account, read access to another tenant's data;
- whether the deployment you tested was yours or a public one. **Do not test against an instance
  you do not own.**

## What happens next

- an acknowledgement on the advisory, and a first assessment of severity;
- a fix on a branch, with the advisory used to coordinate the disclosure date;
- credit in the advisory once it is published, unless you ask otherwise.

## Scope

Anything that ships from this organization is in scope: the stack (`nyx`), the API (`nyx_rest`),
the console (`nyx_ui`), the workers (`nyx_containers`), the WebSocket bridge (`nyx_ws_server`),
the log browser (`nyx_logs`) and the Jasper service (`nyx_jasper_creator`).

Out of scope: findings that require access the attacker already has (a shell on the host, the
`.env` file, the Elasticsearch volume), and vulnerabilities in the pinned third-party images
(Elasticsearch, PostgreSQL, Node-RED, …) — report those upstream, and tell us only if the way this
stack configures them makes the issue exploitable.

An operator hardening an installation should also read the deployment checklist in
[`nyx/SECURITY.md`](https://github.com/Indian-Runners/nyx/blob/master/SECURITY.md): how to
replace the generated TLS pair, rotate the credentials the stack ships as placeholders, and close
the ports that must not face the internet.
