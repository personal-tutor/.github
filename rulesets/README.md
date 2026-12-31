# Rulesets

Rules of the organization repos, kept as files. GitHub does not apply them by itself.

`claude-review.json`: the merge into the default branch waits for the Claude review. Add it to `claude-kit`, the backend and the frontend: Settings, Rules, Rulesets, New ruleset, Import a ruleset. To turn it off, set its enforcement status to Disabled.

The jobs are `review / Review` and `review / Comment`. Both are required: when the first one fails, the second is skipped, and GitHub counts a skipped job as passed.
