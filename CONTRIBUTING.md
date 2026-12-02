# Contributing Guidelines

Contributions are welcome via GitHub pull requests. This document outlines the process to help get your contribution accepted.

These guidelines apply to everyone, whether a change is written by hand or with the help of AI tools. AI agents read the same rules through [AGENTS.md](./AGENTS.md).

Before you start, read [DEVELOPER.md](./DEVELOPER.md) for an overview of how the project is structured and works.

## Sign off Your Work

The Developer Certificate of Origin (DCO) is a lightweight way for contributors to certify that they wrote or otherwise have the right to submit the code they are contributing to the project. Here is the full text of the [DCO](http://developercertificate.org/). Contributors must sign off that they adhere to these requirements by adding a `Signed-off-by` line to commit messages.

```text
This is my commit message

Signed-off-by: Random J Developer <random@developer.example.org>
```

Git has a `-s` command line option to append this automatically to your commit message:

```console
$ git commit -s -m 'This is my commit message'
```

## How to Contribute

1. Fork this repository and develop your change on a branch.
2. Make sure the [programmatic checks](#programmatic-checks) pass.
3. Submit a pull request.

### Pull Request Conventions

* **PR title format**: Must start with `feat`, `fix`, `chore` or `docs`, following [Conventional Commits](https://www.conventionalcommits.org/), e.g. `fix: handle empty upstream field`. CI rejects other prefixes, and the title decides the PR label.
* **PR description**: Fill in the pull request template. Summarise the change, why it is needed, and any user-facing impact. Mention the result of the [programmatic checks](#programmatic-checks).
* **Review feedback**: Add new commits when addressing review feedback instead of squashing your history.
* **Dependencies**: Renovate manages all dependency updates.

## Development

### Go Version

Use the Go version specified in [`go.mod`](./go.mod). Do not update the Go version in `go.mod` as part of a change.

### Programmatic Checks

Before committing any change, run:

1. `make fmt` formats all Go code.
2. `make lint` runs the linter.
3. `make test` runs the test suite.

### Documentation

User-facing documentation lives in [`docs/`](./docs), for example [`docs/Configuration.md`](./docs/Configuration.md). Update it together with any change to configuration, metrics or behavior.

### AI Guidance

Using AI tools to help write your PR is acceptable, but as the author, you are responsible for understanding every change. If you used AI tools in preparing your PR, you must disclose this in the description of your PR. For example, including "This PR was written in part with the assistance of generative AI," in the PR description is sufficient.

Listing AI tooling as a co-author, co-signing commits using an AI tool, or using the assisted-by, co-developed or similar commit trailer is not allowed.

The commit message or the PR description is the primary way in which you communicate the intention of a pull request to maintainers and other contributors.

Please do not use AI to generate the commit message, as it can often turn into an unnecessary wall of text, with code-level details about the change, without capturing original motivations for it. If such a description is raised, it will be ignored for review until rectified.

Do not leave the first review of AI generated changes to the reviewers. Verify the changes (code review, testing, etc.) before submitting your PR. Reviewers may ask questions about your AI-assisted code, and if you cannot explain why a change was made, the PR will be closed.

When responding to review comments, you must do so without relying on AI tools. Reviewers want to engage directly with you, not with generated responses. If you do not engage directly with reviewers, the PR will be closed.

## Community Requirements

This project is released with a [Contributor Covenant](./CODE_OF_CONDUCT.md).
By participating in this project you agree to abide by its terms.
