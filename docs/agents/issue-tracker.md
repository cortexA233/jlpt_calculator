# Issue tracker: GitHub

Issues and PRDs for this repo live as GitHub issues in `cortexA233/jlpt_calculator`.

Repository URL: https://github.com/cortexA233/jlpt_calculator

Use the `gh` CLI for issue operations when it is available and authenticated.

## Conventions

- Create an issue: `gh issue create --title "..." --body "..."`
- Read an issue: `gh issue view <number> --comments`
- List issues: `gh issue list --state open --json number,title,body,labels,comments`
- Comment on an issue: `gh issue comment <number> --body "..."`
- Apply or remove labels: `gh issue edit <number> --add-label "..."` / `--remove-label "..."`
- Close an issue: `gh issue close <number> --comment "..."`

Infer the repo from `git remote -v`; the expected `origin` remote is `https://github.com/cortexA233/jlpt_calculator.git`.

## Pull requests as a triage surface

PRs as a request surface: no.

When a skill says "publish to the issue tracker", create a GitHub issue.
When a skill says "fetch the relevant ticket", run `gh issue view <number> --comments`.
