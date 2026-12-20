# Common Bash and Linux terminal commands

[Back to the field guide](README.md) · [GNU Bash manual](https://www.gnu.org/software/bash/manual/) · [Linux signals](https://man7.org/linux/man-pages/man7/signal.7.html)

Examples work in Bash on Linux unless noted. Most also work in macOS Terminal, but options can differ on macOS’s BSD utilities.

## Find and stop running processes

| Goal | Command |
| --- | --- |
| Show running processes with PID, parent PID, owner and arguments | `ps -eo pid,ppid,user,args` |
| Watch CPU and memory use live (press `q` to exit) | `top` |
| Find PIDs named exactly Node | `pgrep -x node` |
| Inspect one PID before acting | `ps -p 12345 -o pid,ppid,user,etime,args` |
| Find what is listening on port 3000 (requires `lsof`) | `lsof -nP -iTCP:3000 -sTCP:LISTEN` |
| See jobs launched from the current shell | `jobs -l` |
| Bring shell job 1 to the foreground | `fg %1` |

**Example: stop a dev server holding port 3000.**

~~~bash
lsof -nP -iTCP:3000 -sTCP:LISTEN  # read the actual PID
ps -p 12345 -o pid,ppid,user,etime,args
kill -TERM 12345
ps -p 12345 -o pid,user,args
~~~

Replace `12345` with the verified PID. For a server still running in your foreground terminal, try **Ctrl+C** first. `kill` sends a signal; the default is TERM, which lets a cooperative process clean up. Give it time to exit. If it’s still stuck, recheck that the PID is still the same process before using `kill -KILL 12345` (also written `kill -9 12345`). KILL skips cleanup. If a supervisor keeps restarting the process, stop it via that supervisor (e.g. `docker compose stop web`), not a repeated kill.

## Everyday commands

| Task | Example |
| --- | --- |
| Print the current path | `pwd` |
| Copy, rename, or delete with a confirmation prompt | `cp -i notes.md notes.bak`, `mv -i old.md new.md`, `rm -i old.md` |
| Create an empty file or update its timestamp | `touch notes.md` |
| Read or page through a file | `cat notes.md`, `less app.log` |
| Read the beginning or tail of a log | `head -n 20 app.log`, `tail -n 50 app.log`, `tail -f app.log` |
| Search within files / find matching paths | `grep -n 'ERROR' app.log`, `find . -type f -name '*.ts'` |
| Count lines | `wc -l app.log` |
| Sort and count adjacent duplicates | `sort names.txt \| uniq -c` |
| Check disk space / total size of a folder | `df -h`, `du -sh ./src` |
| Make a script executable | `chmod u+x ./run.sh` |
| See where a command is resolved | `command -v node` |
| Read a manual / see command history | `man grep`, `history` |
| Inspect HTTP response headers | `curl -I https://example.com` |
| Package files / inspect an archive | `tar -czf notes.tar.gz notes.md`, `tar -tzf notes.tar.gz` |

## Pipes, output, and exit status

- `grep -i 'error' app.log | tail -n 10` sends matching lines to `tail`.
- `command > output.txt` replaces a file; `>>` appends. `2> error.log` redirects standard error separately.
- `npm test && npm run build` only builds after tests exit successfully. Use `echo $?` immediately after a command to see its exit status; zero means success.
- Quote paths and variables that may contain spaces: `grep -n 'ERROR' "$logfile"`. Quote wildcard patterns passed to `find` so the shell doesn’t expand them first.
