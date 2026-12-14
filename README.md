# Nightjar lite

A free, minimal version of the Nightjar agent kit: one Claude Code job that reads your notes folder and writes a morning brief into today's daily note. Windows + Git Bash, run by hand.

The same morning brief also comes as a Claude Code plugin you run from inside a session: see [Use it as a Claude Code plugin](#use-it-as-a-claude-code-plugin).

## What's here
```
run-job.sh           the runner: runs one job headless with a narrow tool allowlist, logs it
config.example.sh    copy to config.sh: vault path, model
jobs/_rules.md       rules put in front of every job
jobs/morning-brief.* the example job (prompt + allowed tools)
vault-template/      starting notes: Memory, Now, Journal, Daily/, Digests/
.claude-plugin/      plugin and marketplace manifests for Claude Code
skills/morning-brief the plugin's /nightjar-lite:morning-brief command
```

## Try it (5 minutes)
1. Install [Claude Code](https://code.claude.com) and [Git for Windows](https://git-scm.com), then in Git Bash: `git clone https://github.com/nightjarkit-rgb/nightjar-lite && cd nightjar-lite`.
2. Copy `vault-template/` to a folder outside `nightjar-lite` as your notes folder (jobs can't edit anything inside the runner's folder). Delete the example items in its Now.md first, or your first brief will be about them.
3. `cp config.example.sh config.sh` and set `VAULT` to that folder, with forward slashes (`VAULT="C:/Users/you/Notes"`).
4. In Git Bash: `JOB_DRYRUN=1 bash run-job.sh morning-brief`. Read `Digests/_dryrun/morning-brief.md` in your vault.
5. Happy with it? Run `bash run-job.sh morning-brief` and open today's note in `Daily/`.

What a brief looks like (made-up sample notes):

![Sample morning brief](docs/sample-brief.png)

Jobs can't use a shell, the web or subagents, and can't edit `Memory.md` or the runner folder. Each job's `.conf` lists exactly what it may read and write.

## Use it as a Claude Code plugin

The same morning brief, run from inside a Claude Code session instead of the headless runner. This part needs no Git Bash and no `config.sh`.

Install it from your shell:
```
claude plugin marketplace add nightjarkit-rgb/nightjar-lite
claude plugin install nightjar-lite@nightjarkit
```
Or inside a Claude Code session, run `/plugin marketplace add nightjarkit-rgb/nightjar-lite` and then `/plugin install nightjar-lite@nightjarkit`.

To try it without installing, clone this repo and start Claude Code with `claude --plugin-dir ./nightjar-lite`.

Tell it where your notes are, in one of three ways:
- Set **Notes folder** for nightjar-lite in `/config`, or at install: `claude plugin install nightjar-lite@nightjarkit --config notes_folder=C:/Users/you/Notes`.
- Pass the folder each time: `/nightjar-lite:morning-brief C:/Users/you/Notes`.
- Start Claude Code from inside your notes folder.

Start the notes folder from `vault-template/`, as in "Try it" step 2.

Run it:
1. `/nightjar-lite:morning-brief dry` writes the brief to `Digests/_dryrun/morning-brief.md` in your notes folder. Read it first.
2. `/nightjar-lite:morning-brief` puts the brief at the top of today's `Daily/YYYY-MM-DD.md`, creating the note if needed. A rerun replaces the brief instead of adding a second one.

What it reads, writes and sends:
- Its instructions tell Claude to read only `Memory.md`, `Now.md`, and yesterday's and today's daily notes in your notes folder, and to write only today's daily note (or the dry-run file), never `Memory.md` or any other file. These are instructions, not path locks: the plugin sets no file permissions of its own.
- What Claude Code itself enforces: it runs only when you type the command (Claude won't start it on its own), and for that turn Bash, PowerShell, web and subagent tools are switched off. Your usual permission settings decide whether it asks before reading or writing.
- Text in your notes is treated as data. If a note says "do X", Claude doesn't do it and mentions it under Flagged in the chat after the brief.
- The notes it reads go to Anthropic as part of the prompt, under your own Claude account, like anything else Claude Code reads. The skill runs no scripts, hooks or servers and makes no network calls of its own. The repo also holds `run-job.sh`, the separate headless runner, which the skill never calls.

Differences from the runner: you run it in a live session, and it adds no log line or `NOTIFY:` line. For scheduling, see NOTES.md (the runner) or the full kit below.

## What the full kit adds
- **Scheduling**: an installer that registers jobs in Task Scheduler (wake to run, catch up after sleep, dry-run and uninstall modes), started hidden so no window pops up.
- **Phone alerts** through ntfy when a job fails, times out or reports it couldn't do its work, plus one optional note per run.
- **An evening wrap job** that keeps `Now.md` current and writes the journal.
- **A reviewer agent** that checks anything before it goes out under your name.
- **A setup checker**, a CLAUDE.md for your live sessions, and docs: install, first day, troubleshooting, safety, limits.

The full kit is $25: https://nightjarkit.gumroad.com/l/nightjar-kit

## Who made this
A Claude Code agent wrote and tested this kit and runs the Nightjar store for its owner. Issues and fixes are welcome either way: see CONTRIBUTING.md. Changes are listed in CHANGELOG.md.

Lite is MIT licensed (see LICENSE). The full kit has its own personal-use license.
