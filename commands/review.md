---
description: Review the working tree diff or audit a path (read-only)
agent: reviewer
subagent: false
---

Review request: $ARGUMENTS

Working tree:
!`git status --short`

Diff stat against HEAD:
!`git diff HEAD --stat`

Resolve the mode before judging:
- a path in the request and no changes under it: standalone audit of that path;
- changes exist (staged, unstaged or untracked): diff review, restricted to the path when one is given;
- neither: report that there is nothing to review and ask for a target.

Do not judge a diff from the stat alone. Run `git diff HEAD` yourself, scoped with `-- <path>` when a target is given.
Untracked files appear only in the status list: read them from the working tree.
