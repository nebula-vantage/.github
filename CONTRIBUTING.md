# Contributing to Vantage

Thanks for helping. These defaults apply to every repository in the
organization; a repository's own `CONTRIBUTING.md` adds the setup and checks
specific to it. For the product itself, start with the
[Vantage contributing guide](https://github.com/nebula-vantage/vantage/blob/main/CONTRIBUTING.md).

## Find or file an issue

Search the repository's issues first. Use the bug or feature form for anything
new, with the expected result, an acceptance check and, for a bug, the steps to
reproduce. Use synthetic or shareable footage and data only: recordings,
accounts and game libraries stay off GitHub.

Report security problems privately as the [security policy](SECURITY.md)
explains, never in a public issue.

## Make the change

1. Branch from the latest `main` with a short topic name that includes the issue,
   such as `fix/42-court-overlay`.
2. Keep each pull request to one change. Run the repository's checks locally
   before pushing; its README lists them.
3. Title the pull request with a [Conventional Commit](https://www.conventionalcommits.org)
   type and scope, for example `fix(ios): preserve court corners on rotation`.
   The squash-merge commit takes this title.
4. In the description, say what changed and why, list the commands you ran and
   their results, and link the issue (`Closes #42` only when merging completes it).
   Add a screenshot or a short recording for anything people see, and note
   material AI assistance.
5. Ask a teammate who knows the area to review. CI must pass before merging.

## Conduct

Everyone taking part follows the [code of conduct](CODE_OF_CONDUCT.md).
