---
description: Refactor fat files into cohesive modules (SRP, DRY, KISS, DIP) backed by metrics
agent: refactorer
subagent: false
---

Refactor the target below into cohesive, testable modules.

Target and constraints (file, directory or module, plus optional scope limits): $ARGUMENTS

If the target is empty, pick the largest source files in the repository and state the selection criteria before starting.
When the request carries review findings, treat them as constraints and re-measure the target; do not turn the work
into a general audit.
Run the build and tests once before changing anything, and rerun them after every extraction stage.
