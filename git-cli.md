# Git CLI workflows

[Back to the field guide](README.md) · [Git rebase](https://git-scm.com/docs/git-rebase) · [Git push](https://git-scm.com/docs/git-push)

## Commands you’ll use most

| Task | Command |
| --- | --- |
| Clone a repo | `git clone <repo-url>` |
| Check branch and working tree | `git status -sb` |
| Inspect unstaged / staged changes | `git diff` / `git diff --staged` |
| Update remote-tracking branches without merging | `git fetch origin --prune` |
| Update local main without creating a merge commit | On `main`: `git pull --ff-only origin main` |
| Create / switch a branch | `git switch -c feature/signup` / `git switch main` |
| Stage portions of changes | `git add -p` |
| Commit / first push | `git commit -m "Add event signup"` / `git push -u origin feature/signup` |
| View the branch graph | `git log --oneline --graph --decorate --all` |
| See changes introduced since branching from main | `git diff origin/main...HEAD` |
| Unstage a file, keeping edits | `git restore --staged -- path/to/file` |
| Temporarily save changes (including untracked files) | `git stash push -u -m "signup WIP"`; later `git stash apply` |
| Undo a pushed commit without rewriting history | `git revert <sha>` |
| Find a lost local branch tip | `git reflog`, then `git branch rescue/signup <sha>` |

## Rebase a feature branch onto latest main

Use this for your own feature branch. Coordinate before rewriting a branch other people use, and don’t force-push main. Commit or stash unfinished work first. If the feature branch is already on GitHub, inspect any incoming feature commits before rewriting.

~~~sh
git switch feature/signup
git status -sb
git fetch origin --prune
git log --left-right --oneline HEAD...origin/feature/signup  # only if already pushed
git branch backup/signup-before-rebase
git rebase origin/main
~~~

If the log shows remote-only changes, stop and coordinate before continuing. When a conflict occurs, open the files marked by `git status`, resolve the content, then:

~~~sh
git add path/to/resolved-file
git rebase --continue
# Repeat as needed. To abandon an in-progress rebase: git rebase --abort
~~~

| State | History |
| --- | --- |
| Before | `A → B → C` is main; feature split at `A → D → E`. |
| After | Feature is `A → B → C → D′ → E′`; main hasn’t moved. |

Check `git log --oneline origin/main..HEAD`, read `git diff origin/main...HEAD`, and run the project’s tests. Then push:

~~~sh
# First push if the branch has never been published:
git push -u origin feature/signup

# OR update your already-published, rebased branch:
git push --force-with-lease origin feature/signup
~~~

The lease rejects a push if the remote changed from what Git expects. If rejected, inspect what changed rather than switching to plain force. If tooling fetches in the background, use an explicit expected SHA from the remote tip you reviewed: `git push --force-with-lease=refs/heads/feature/signup:<reviewed-sha> origin feature/signup`.

## Squash commits on your feature branch

On the feature branch after the rebase, inspect what will be rewritten and edit the interactive list:

~~~sh
git log --oneline origin/main..HEAD
git rebase -i origin/main
~~~

The editor lists the **oldest commit first**. Keep the first as `pick`; use `squash` to combine messages or `fixup` to discard that line’s message.

~~~text
pick   a1b2c3d Add signup endpoint
squash b2c3d4e Add capacity validation
fixup  c3d4e5f Fix typo
~~~

Save the list, write a final commit message when prompted, inspect the diff, and run tests before pushing. For just the last three commits on a linear feature branch, use `git rebase -i HEAD~3` instead, after checking those are all yours.

## Squash into main instead

- **GitHub “Squash and merge”** adds one new commit to the PR’s base branch; it doesn’t rewrite the feature branch. Use the normal review and CI rules.
- **CLI `git merge --squash`** stages the combined change on the branch you’re on, without recording merge ancestry. A separate commit is required. To practice without touching main:

~~~sh
git fetch origin
git switch -c preview/signup-squash origin/main
git merge --squash feature/signup
git diff --staged
git commit -m "Add event signup"
~~~

After a squash merge, start later work from updated main rather than reusing the old feature history.
