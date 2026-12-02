# Instructions for AI Agents

`access-log-exporter` is a Prometheus exporter written in Go. It receives access logs through the syslog protocol and exports metrics from them. [DEVELOPER.md](./DEVELOPER.md) describes how the project is structured and works.

Humans and agents follow the same rules. Read [CONTRIBUTING.md](./CONTRIBUTING.md) before making any change and follow it, in particular:

* [Pull Request Conventions](./CONTRIBUTING.md#pull-request-conventions)
* [Go Version](./CONTRIBUTING.md#go-version)
* [Programmatic Checks](./CONTRIBUTING.md#programmatic-checks)
* [AI Guidance](./CONTRIBUTING.md#ai-guidance)

## Agent-specific Notes

* If a programmatic check cannot run because of missing dependencies or network restrictions, say so in the PR description instead of claiming it passed.
* Do not add yourself as a co-author or add any assisted-by, co-developed-by or similar trailer to commits.
* Leave the commit message and replies to review comments to the human author, and remind them to disclose AI use in the PR description.
