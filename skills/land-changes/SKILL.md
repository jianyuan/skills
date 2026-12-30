---
name: land-changes
description: Use when finished work should go onto main without a new PR - "land this", "finish changes", "finish this branch", "wrap this up and commit", "squash into main", "squash and merge locally", "merge it and delete the branch" - whether the work is on a branch or uncommitted on main. Not for a plain "commit" on a feature branch, opening a PR, or merging someone else's PR.
argument-hint: "[push]"
---

# Land changes

Put finished work on main as one well-described commit, only when nothing has happened elsewhere that the user hasn't seen.

Being asked to land is the go-ahead for every step here, including deleting the branch. It is not the go-ahead to get past a stop.

`<main>` is the default branch (`git symbolic-ref --short refs/remotes/origin/HEAD`, else whichever of `main` or `master` exists). `origin` stands for the branch's own remote.

**Argument:** `push` (`/land-changes push`, or the user asking to push as well) means main is pushed in every case. It doesn't get past a stop. "Land" or "end to end" alone is not a request to push.

## 1. Check for stops

Run `git fetch --prune origin` if there is a remote, then check every row before changing anything:

| Stop if | Check |
| --- | --- |
| The fetch fails | exit status |
| HEAD is detached, or a merge, rebase or cherry-pick is in progress | `git status` |
| Remote main has commits local main lacks | `git log --oneline <main>..origin/<main>` |
| The remote branch has commits the local one lacks | `git log --oneline <branch>..origin/<branch>`, if `origin/<branch>` exists |
| The branch has an open PR | `gh pr list --head <branch> --state open` |

**To stop:** leave the repo as it is, with no commit, pull, merge or push. Still read the change as in step 2, so one reply is enough to finish. Then report:

- what you found, listing the commits or the PR
- the command you suggest, from the table below
- uncommitted work that belongs in. With an open PR it has to be committed and pushed to the branch first, or the merge leaves it out
- what you would leave out

| Situation | Suggest |
| --- | --- |
| Main is behind, and you are on a branch | `git fetch origin <main>:<main>` |
| Main is behind, and you are on it | `git pull --ff-only origin <main>` |
| Main is behind and also has unpushed commits | Commit the work that belongs in, `git switch <main>` if you are on a branch, then `git pull --rebase origin <main>`. The unpushed commits get new hashes. |
| The branch is behind | `git pull --ff-only` |
| The branch has an open PR | `gh pr merge --squash --delete-branch` |

When main is behind, also suggest installing dependencies if a manifest or lock file changed, then running the project's checks: the work was tested without those commits.

Once the user answers, do what they chose, after running these checks again. A stop they have answered no longer blocks; anything new does.

Stop even when the fix looks safe or the user can't be reached. A stopped landing loses nothing and takes one reply to resume.

| Thought | Reality |
| --- | --- |
| "It fast-forwards with no conflicts" | The user tested without those commits. They choose whether to land on top of them. |
| "I'll include the teammate's commit so it isn't lost" | The user hasn't seen it. Show it to them. |
| "They said end to end and they're away" | They said that without knowing about this. |
| "`gh pr merge` isn't working, so I'll squash and push" | That closes the PR as unmerged. Stop. |

If `gh` isn't available, carry on and say in the report that PRs weren't checked.

## 2. Choose what goes in

Read the whole change: `git diff HEAD`, the untracked files and, on a branch, `git diff <main>...HEAD`. If there is nothing to land, say so and finish; with `push`, first push any commits main is ahead by.

- **Uncommitted or untracked, and part of this work** (its code, tests, docs): include it.
- **Secrets, local databases, build output:** leave out and report. Stage files by name.
- **Unrelated to this work:** leave out and report.

## 3. Write the message

One Conventional Commits message, `<type>(<optional scope>): <description>`, describing the end result rather than the steps on the branch. Add a body if the change needs explaining.

**REQUIRED SUB-SKILL:** run the draft through humanizer:humanizer every time, even for one line. Keep the `type(scope):` prefix, add any attribution trailers afterwards, then carry on here. If it isn't installed, say so in the report.

## 4. Land

| Work is on | Do | Push main without `push`? |
| --- | --- | --- |
| `<main>` | Commit there. No branch, no PR. | No |
| A branch with no remote copy | Squash, delete the local branch | No |
| A branch with a remote copy | Squash, push main, delete both copies | Yes, before deleting |

On `<main>` with `push`, run `git push origin <main>` after the commit. If there is no remote, say so in the report.

For a branch, commit any included changes on it first, so its tip holds everything. That commit is squashed away, so its message can be anything. Then:

```bash
tip=$(git rev-parse HEAD)                 # goes in the report
git switch <main>
git merge --squash <branch>
git commit -F <message-file>              # or -F - to read stdin
git diff --exit-code <branch> <main>      # must be empty before deleting; if not, stop

git push origin <main>                    # if the branch has a remote copy, or with `push`

# only if the branch has a remote copy
git push --force-with-lease=<branch>:<sha of origin/<branch>> origin :<branch>

git branch -D <branch>                    # -d always refuses after a squash
```

If local main already had commits the branch lacks, that diff won't be empty; check instead that it shows only those commits' changes.

When something goes wrong:

- **Merge conflict:** `git reset --merge`, switch back to the branch, stop.
- **Commit hook fails:** fix the cause or stop. Never `--no-verify`.
- **Push to main rejected:** stop and keep both copies of the branch.
- **`<main>` is checked out in another worktree:** squash there with `git -C <path>`, only if it is clean.
- **The branch is checked out in another worktree:** leave it, and tell the user how to remove both.

## 5. Report

- commit hash and subject on main
- whether main was pushed, naming any earlier unpushed commits that went with it; if not, say so first, with how many commits it is ahead and `git push origin <main>`
- what was deleted, and the undo: `git branch <branch> <tip>`
- anything left out or not checked
