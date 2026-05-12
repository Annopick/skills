# Issue tracker: Gitea

Issues and PRDs for this repo live as Gitea issues. Use the [`tea`](https://gitea.com/gitea/tea) CLI for all operations.

## Conventions

- **Create an issue**: `tea issues create --title "..." --description "..."`. Use a heredoc for multi-line descriptions.
- **Read an issue**: `tea issues <index> --comments`. Use `-o json` for machine-readable output.
- **List issues**: `tea issues list --state open -o json` with appropriate `--labels` and `--state` filters. Use `--fields` to control output columns.
- **Comment on an issue**: `tea comment <index> <text>`. Gitea comments are managed separately from the issue itself.
- **Apply / remove labels**: `tea issues edit <index> --add-labels "..."` / `--remove-labels "..."`. Multiple labels are comma-separated.
- **Close**: `tea issues close <index>`. `tea issues close` does not accept a closing comment, so post the explanation first with `tea comment <index> <text>`, then close.
- **Pull requests**: Gitea calls PRs "pull requests". Use `tea pulls create`, `tea pulls list`, `tea pulls merge`, etc. — similar shape to `gh pr ...` with `pulls` in place of `pr`.

Infer the repo from `git remote -v` — `tea` does this automatically when run inside a clone.

## When a skill says "publish to the issue tracker"

Create a Gitea issue.

## When a skill says "fetch the relevant ticket"

Run `tea issues <index> --comments`.
