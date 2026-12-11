# pr-issues

A [pi](https://github.com/badlogic/pi-mono) skill for handling GitHub issues, bug reproduction, pull requests, and Linux kernel patch submission (syzbot / lore / b4)

## What it covers

- Communication style and PR/issue wording rules (English only, no periods, no emoji, no AI attribution)
- Mandatory reproduction before proposing fixes, with an honest report of results
- Repo clone locations: `/Volumes/P600` first, falling back to `~/Desktop`
- Reading all related comments, reviews and review threads before changing code
- Minimal, targeted regression tests only
- Pre-PR checks: tests, format, lint, compatibility, final diff review
- CI failure triage instead of skipping or hand-waving failures
- ECA policy: issues and PRs in projects that require the Eclipse Contributor Agreement (ECA) are not handled
- Linux kernel workflow: b4 mbox/lore review, Colima + QEMU repro with KASAN and lockdep, `W=1` builds, checkpatch and `b4 prep --check`, `b4 send`, and vN reroll follow-up
- Delivery report format: commit SHAs, exact commands with results, local vs CI, and open blockers

## Install

Copy the skill directory into your pi skills folder

```sh
git clone https://github.com/akasakariko/pr-issues-skill.git
cp -r pr-issues-skill ~/.pi/agent/skills/pr-issues
```

pi loads `SKILL.md` from `~/.pi/agent/skills/<name>/`
