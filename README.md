## Hi, I’m Maya

When I review a coding agent’s work, I want to know what changed, what still needs testing, and how to undo it.

**[Vigla](https://github.com/Kilbex/Vigla)** runs agents in separate Git worktrees. You can review their changes together and revert the merge in one commit. [Watch the 16-second replay](https://kilbex.github.io/Vigla/demo/) or [inspect the recovery tests](https://github.com/Kilbex/Vigla/blob/main/docs/evidence/recovery-receipt.md).

**[Herdway](https://github.com/Kilbex/Herdway)** helps you find the session that changed a file. The [Claude Code to Codex walkthrough](https://github.com/Kilbex/Herdway#try-a-handoff) shows how to pass along unfinished work and flag the tests that still need to run.

I also [fixed a tensor broadcasting bug in PyTorch ExecuTorch](https://github.com/pytorch/executorch/pull/21052) and added regression tests for addition and multiplication.
