# Elf Morning Report - 2026-12-09

**Days until Christmas: 16**

## Tip of the day

Git and branch hygiene: delete branches that already merged, so `git branch` shows only live work. Prune the local branch and the remote one in a single pass:

```bash
git branch -d old-feature && git push origin --delete old-feature
```

## Nice list task (15 minutes)

Find your oldest TODO and close it out today. Start with `git grep -n TODO | head -5`, then either fix it, file an issue, or delete the line.

## Holiday rhyme

Push the branch and watch it fly,
ship it by noon and wave goodbye.
