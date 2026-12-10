# Changelog

All notable changes to Nightjar lite. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and versions follow [Semantic Versioning](https://semver.org/).

## [Unreleased]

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
