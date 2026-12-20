# Git aliases

[Back to the field guide](README.md) · [Git CLI workflows](git-cli.md) · [Git config reference](https://git-scm.com/docs/git-config)

Based on the CS 471 Fall 2026 Git aliases notes. There are two ways to shorten `git status`. The difference is who expands the shortcut: your shell or Git.

## Option 1: Shell alias — type `gs`

Put this in `~/.bashrc` for interactive Bash, or in `~/.zshrc` if your Mac terminal uses Zsh:

~~~bash
alias gs='git status'
~~~

Open a new terminal that loads that file, or run `source ~/.bashrc` in Bash (use `source ~/.zshrc` in Zsh). If a Bash login shell doesn’t load `~/.bashrc`, have its login startup file (typically `~/.bash_profile`) source it. Check with `type gs`, then try `gs -sb` from a Git working tree. The shell expands it to `git status -sb`. Use `unalias gs` for this session and remove the startup-file line to stop loading it permanently.

## Option 2: Git alias — type `git s`

~~~bash
git config --global alias.s status
git s -sb
~~~

This saves `s = status` under the `[alias]` section of your global Git config, typically `~/.gitconfig`. It applies across repositories unless overridden. It doesn’t create a standalone shell command.

### Local settings override global settings

From one repo, make the same alias use short status:

~~~bash
git config --local alias.s 'status -sb'
git config --show-origin --show-scope --get-all alias.s
git s
~~~

The repository value (usually in `.git/config`) wins over the global value. Outside that repository the override does not apply. Use `git config --local --unset alias.s` to remove the override and fall back to the global alias. Use `git config --global --unset alias.s` if you want to remove the global setting too.

## Useful shortcuts

~~~bash
git config --global alias.st 'status -sb'
git config --global alias.staged 'diff --staged'
git config --global alias.graph 'log --oneline --graph --decorate --all'
git config --show-origin --get-regexp '^alias\.'
~~~

Keep destructive or history-rewriting actions explicit. A shortcut is most useful when it saves typing without hiding what a command does.
