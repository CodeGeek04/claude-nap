# claude-nap

Closes Claude Code sessions that have sat idle for hours, so they stop holding
memory (about 150 to 500 MB each). Nothing is lost: the conversation stays on
disk, and `claude-nap resume` brings it back where it left off.

macOS only. One Python file, no dependencies.

## Install

You need macOS, Claude Code, and the Python 3 that ships with macOS
(`/usr/bin/python3`; if macOS offers to install the Command Line Tools the first
time, accept).

```sh
git clone https://github.com/CodeGeek04/claude-nap.git
cd claude-nap
./claude-nap status     # look first: what is running, and what would be closed
./claude-nap install    # turn on auto-close
```

After `install`, every 15 minutes, any session idle for 4 hours or more gets
closed. It also runs once right away, so check `status` first if you have
sessions you want to keep open.

`install` copies the script to `~/.local/bin/claude-nap`, so you can move or
delete the cloned folder afterwards. To use the command from anywhere, put
`~/.local/bin` on your PATH. A short alias for resuming helps too. In `~/.zshrc`:

```sh
export PATH="$HOME/.local/bin:$PATH"
alias cres='claude-nap resume'
```

Other thresholds: `claude-nap install --hours 8`. Running `install` again
replaces the previous settings.

To update: `git pull` in the clone, then `./claude-nap install` again.

## Use

```
claude-nap status              what is running, and what would be closed
claude-nap run --dry-run       what would be closed right now
claude-nap run                 close idle sessions now
claude-nap resume              reopen a closed session (see below)
claude-nap install --hours 4   close them automatically (checks every 15 minutes)
claude-nap uninstall           stop the automatic closing
claude-nap log                 sessions closed so far
```

When a session is closed you get a macOS notification with its folder, and the
terminal it ran in gets a one-line note:

```
~/code/my-app $
[claude-nap] closed after 6.2h idle to free ~310 MB. Bring it back with: claude-nap resume
~/code/my-app $
```

Type `claude-nap resume` (or `cres`) right there and the conversation is back.

## Resuming

`claude-nap resume` picks, newest first:

1. the session that was closed in this terminal
2. else the last one closed in the current folder
3. else the last one closed anywhere

It skips sessions that are already running again. Then it starts
`claude --resume <id>` in the session's own folder, with the same Claude profile
(`CLAUDE_CONFIG_DIR`) and the same `--dangerously-skip-permissions`,
`--permission-mode` or `--model` flags it was started with. `claude` comes from
your PATH, so terminal wrappers (like cmux's) still apply. The history it reads
is `~/.local/state/claude-nap/closed.jsonl`.

## When a session gets closed

All of these must hold, otherwise it is left alone:

- Claude Code reports it as idle (waiting for you) for at least `--hours`
- its transcript is on disk, so `claude --resume` can restore it
- it is not running a shell command or background task (like a dev server)
- it is an interactive terminal session, and the PID still belongs to it

Claude Code writes `<profile>/sessions/<pid>.json` with each session's idle or
busy status, and that file is how idleness is judged. A Claude process with no
such file is listed by `status` but never closed. If all your sessions show
`no session status file found`, update Claude Code.

Closing sends SIGTERM, which Claude Code handles as a normal exit (about a
second). If a session is still running after 15 seconds, it gets SIGKILL; the
transcript is written as the conversation goes, so that loses nothing either.

If the shell under the closed session is sitting at its prompt, it gets the same
SIGINT that Ctrl+C sends, so it draws a fresh prompt under the note. A shell
that is busy is never touched. The shell left behind costs about 1 MB.

## Several Claude profiles

If you run more than one Claude account with `CLAUDE_CONFIG_DIR`, all of them
are covered: every `~/.claude*` folder that has a `sessions` folder in it (for
example `~/.claude2`), plus whatever `CLAUDE_CONFIG_DIR` was set to when you ran
`install`. `status` tags sessions from other profiles, e.g. `[claude2]`.

## Files

| What | Where |
| --- | --- |
| the command | `~/.local/bin/claude-nap` |
| launchd agent | `~/Library/LaunchAgents/local.claude-nap.plist` |
| log of automatic runs | `~/Library/Logs/claude-nap.log` |
| history of closed sessions | `~/.local/state/claude-nap/closed.jsonl` |

Notifications are sent with `osascript`, which macOS shows as coming from Script
Editor. If none show up, allow notifications for Script Editor in System
Settings > Notifications.

## Uninstall

```sh
claude-nap uninstall              # stop auto-close
rm ~/.local/bin/claude-nap        # remove the command
rm -r ~/.local/state/claude-nap   # remove the history
rm ~/Library/Logs/claude-nap.log  # remove the log
```

## License

MIT
