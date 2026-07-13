# git-changelog-generator

Zero-dependency Bash script + Claude Code / Hermes skill that generates a categorized `CHANGELOG.md` from your git history — commits since the last tag, grouped into **Added / Fixed / Changed / Removed** using conventional-commit prefixes.

## Why

Writing changelogs by hand is busywork. This drops into any repo and produces a clean, release-ready changelog in one command. No API key, no install, no Node — just `git` + `bash`.

## Install

Copy `changelog.sh` and `SKILL.md` into your repo (or clone this one). That's it.

## Usage

```bash
bash changelog.sh                       # commits since last tag -> CHANGELOG.md
bash changelog.sh --since v1.2.0        # commits since a specific ref
bash changelog.sh --out docs/CHANGELOG.md
```

In Claude Code / Hermes, use the slash command: `/generate-changelog`.

## How it works

- Range = `<last-tag>..HEAD`. No tags? Falls back to full history (works on shallow clones too).
- Categorizes by prefix: `feat:`/`add:` → Added · `fix:`/`bugfix:` → Fixed · `change:`/`refactor:`/`perf:` → Changed · `remove:`/`rm:`/`delete:` → Removed · else → Other.
- Output: `CHANGELOG.md` with date + section per release.

## Files

- `changelog.sh` — the script
- `SKILL.md` — Claude Code / Hermes agent skill
- `SAMPLE-CHANGELOG.md` — real output from a 3000+ commit repo (litestar)

## Need it bundled for your team?

Grab the ready-to-ship ZIP (script + skill + README + sample) on Gumroad:
👉 https://github.com/by-Kaimercer/git-changelog-generator (see Releases) — or DM for custom categories.

## License

MIT.
