---
name: git-branch-push-rule
description: "In the jotunheim repo, push freely to the work branch Andreas created for the task; never push to master unless asked."
metadata:
  node_type: memory
  type: feedback
  originSessionId: bc882d4b-e8f7-461b-b2dc-5315def662c0
  modified: 2026-10-20T12:44:15.157Z
---

Andreas creates a branch per piece of work (first one: `SetupHomeAssistant`, 2026-10-20) and said Claude may push to it freely. The `master` branch stays his: push there only when explicitly asked - he merges himself. (Remote is also named `master`, so `git push master <branch>`.)

**Why:** he wants work visible on GitHub without approving every push, but keeps control of what lands on master.
**How to apply:** commit + push to the current non-master branch as work progresses; if the current branch is `master`, ask before pushing (or ask him to cut a branch).
