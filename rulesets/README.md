# Rulesets

Rules of the organization repos, kept as files. GitHub does not apply them by itself.

`claude-review.json`: the merge into the default branch waits for the Claude review. Add it to `claude-kit`, the backend and the frontend: Settings, Rules, Rulesets, New ruleset, Import a ruleset. To turn it off, set its enforcement status to Disabled.

The jobs are `review / Review` and `review / Comment`. Both are required: when the first one fails, the second is skipped, and GitHub counts a skipped job as passed.

The review is skipped for drafts, forks, Dependabot and when the variable `AI_REVIEW` is `off`. A skipped check counts as passed.

A pull request runs its own version of the workflow files. So check a change in `.github/workflows/` by hand: the green checks do not prove that Claude ran.
