# Changelog

All notable changes to Nightjar lite. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and versions follow [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.2.0] - 2026-12-13

### Added
- A Claude Code plugin. `/nightjar-lite:morning-brief` writes the same morning brief from inside a session, and `/nightjar-lite:morning-brief dry` writes it to `Digests/_dryrun/` instead. The notes folder comes from the plugin's "Notes folder" setting, an argument, or the folder Claude Code starts in. It reads only the notes the brief needs and writes only today's daily note.
- `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json`, so `claude plugin marketplace add nightjarkit-rgb/nightjar-lite` and `claude plugin install nightjar-lite@nightjarkit` work.
- README: "Use it as a Claude Code plugin", with the install commands and what the plugin reads, writes and sends.

## [0.1.1] - 2026-12-11

### Fixed
- Every Read was denied when the notes folder sat in the Windows Temp folder, which Git Bash calls `/tmp`. The runner now turns `VAULT` into its Windows form before building the prompt and the permission rules, so both always name the same path, whether `VAULT` is written as `C:/...`, `/c/...` or `/tmp/...`. Nothing to change in config.sh.
- NOTES.md now says the morning brief edits `Daily/` only; `Digests/_dryrun/` is for dry runs. Its note 3 also shows the rules built from the Windows path, as the runner now does. Its opening line no longer claims an owner approval.

## [0.1.0] - 2026-12-09

First tagged release. Everything that was on `main` before it is part of this version.

### Added
- A runner, `run-job.sh`, that runs one job headless with Claude Code, with a narrow per-job tool allowlist, a timeout, a log and a dry-run mode.
- One job, the morning brief, plus the rules put in front of every job (`jobs/_rules.md`).
- A vault template: Memory, Now, Journal, Daily/ and Digests/.
- README "Try it" steps and a sample brief image.
- NOTES.md: seven things to get right when running Claude Code headless from Windows Task Scheduler.
- This changelog, CONTRIBUTING.md and a bug report template for issues.

### Changed
- The morning brief now writes four bullets, one per part (Today, Open threads, Yesterday, One suggestion), the same layout as the sample image. Open threads is a numbered list under its bullet.
- "Try it" step 2 now says to put your notes folder outside the `nightjar-lite` folder (jobs can't edit inside it) and to delete the example items in Now.md first, or your first brief will be about them.
