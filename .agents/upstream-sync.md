# Upstream sync

Pull [sandwichlegend/skills](https://github.com/sandwichlegend/skills) into this repo while keeping it label-free. `mattpocock/skills` changes arrive through `skills`, never directly.

1. Add the remote once: `git remote add skills https://github.com/sandwichlegend/skills.git`.
2. On a new branch, `git fetch skills && git merge --no-commit skills/main`. Resolve conflicts by keeping "Titles, never labels" (AGENTS.md) and applying the new wording around it. Leave `triage-labels.md` and `.agents/sync.sh` deleted.
3. Audit, since label steps can merge in without a conflict: `grep -rnE "label|ready-for-|needs-(triage|info)|wontfix|wayfinder:" skills` hits only the no-labels rules and unrelated UI wording.
4. Commit, then land it with a **merge commit**, never squash or rebase. Git finds the next sync's starting point from that merge.
