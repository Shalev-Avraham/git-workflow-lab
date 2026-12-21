# Git Workflow Lab: Branches, Merges, Conflicts and Pull Requests

A hands-on Git exercise. Every step is recorded in the commit history and in screenshots.

## What it covers

- **`.gitignore`**: excluding a specific file and a folder (`ExampleA.txt`, `temp/`) on top of a standard template.
- **Feature branches**: five branches (`Branch1` to `Branch5`), each changing the same file, `a.txt`.
- **Merge conflicts**: concurrent edits on GitHub and locally, resolved by hand (see the conflict-resolution screenshots).
- **Pull requests**: `Branch4` and `Branch5` merged through PRs (#1, #2), the same review-then-merge flow a team uses.
- **Syncing**: `fetch`/`pull`/`push`, merging `main` back into a branch before its PR.

## See it

```bash
git log --graph --oneline --all
```

Screenshots of every step are in [`proof/`](proof). For example, resolving a conflict in VS Code:

![Resolving a merge conflict](proof/14.png)
