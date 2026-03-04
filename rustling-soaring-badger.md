# Plan: Merge codex-rewrite-1 → main via GitHub PR

## Context
The `codex-rewrite-1` branch has 6 commits ahead of `main` with 0 behind (clean fast-forward). No merge conflicts exist. No PR currently exists for this branch. The user wants to follow proper git practices.

## Steps

1. **Create a Pull Request** on GitHub using `gh pr create`
   - Base: `main`, Head: `codex-rewrite-1`
   - Title summarizing the branch's work
   - Body with a summary of all 6 commits and what they deliver

2. **Merge the PR** using `gh pr merge` with `--merge` strategy (merge commit)
   - This creates a merge commit on `main` preserving the full commit history
   - Alternative: `--squash` would collapse 6 commits into 1 (less preferred since commits are already well-structured and meaningful)

3. **Update local main** by checking out `main` and pulling the merged result

4. **Verify** the merge succeeded by confirming `main` contains the branch commits

## Verification
- `gh pr view` confirms PR is merged
- `git log main` shows the merge commit + all 6 branch commits
- `git branch -a` confirms remote state is consistent
