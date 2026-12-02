# Ben's Claude instructions

Generic, reusable [Claude Code](https://claude.com/claude-code) configuration: preference files, auxiliary instruction documents, and skills.

This repo is a distillation of my Claude instructions, evolved over the last ~2 years. Some of it was hand-written, and some written by Claude itself (prompted by me, in response to various mistakes I wanted to not repeat).

As always, Claude's handling of these instructions differs by model, effort level, etc and is constantly changing.

Everything here is deliberately **free of employer, project, and machine specifics** — those belong in whatever private repo layers on top.

## Layout

| Path | Loaded |
|---|---|
| [`AGENTS.md`](AGENTS.md) | by agents that look for that name; it points at `CLAUDE.md` |
| [`claude--voice.md`](claude--voice.md) | always |
| [`claude--workflow-preferences.md`](claude--workflow-preferences.md) | always |
| [`claude--working-with-code.md`](claude--working-with-code.md) | on demand |
| [`claude--working-with-git.md`](claude--working-with-git.md) | on demand |
| [`claude--working-with-tmux.md`](claude--working-with-tmux.md) | on demand |
| [`claude--working-with-artifacts.md`](claude--working-with-artifacts.md) | always, because a session building an artifact may not think to open it |
| [`scripts/cmux-snapshot.sh`](scripts/cmux-snapshot.sh) | not loaded; run by hand, as `claude--working-with-tmux.md` describes |
| [`scripts/artifact-footer`](scripts/artifact-footer) | not loaded; run before every artifact publish, as `claude--working-with-artifacts.md` describes. Python 3, no packages. |
| [`scripts/artifact-table-check`](scripts/artifact-table-check) | not loaded; run before publishing a page with a table, as `claude--working-with-artifacts.md` describes. Needs Node, Google Chrome, and `playwright-core` in `~/.local/share/artifact-table-check/`. It prints the install command when that's missing. |
| [`scripts/tmux-open-fork-pane`](scripts/tmux-open-fork-pane) | by a `SessionStart` hook you add; its header has the hook. Opens a `/fork` session in a pane beside the one that ran it, in tmux or cmux. |
| [`skills/`](skills) | per Claude Code's skill discovery, once installed. See "Skills" below. |

## Always-loaded vs on-demand

Claude Code auto-imports any path written as `@path/to/file.md`, pulling it into context at the start of every session. That is right for preferences that always apply, and wasteful for reference material that matters only when a topic comes up. Splitting into imports helps organization but does not reduce context — imported files load at launch either way.

So this repo distinguishes the two, and `CLAUDE.md` is the manifest that does it. Always-loaded files are `@`-imported; on-demand ones are named in backticks, which Claude Code treats as literal text rather than an import. That is the only part of the arrangement that actually reclaims context.

## Consuming this repo

Import the manifest from your own `CLAUDE.md` and layer your own context on top:

```markdown
@~/path/to/benbuckman-claude-shared/CLAUDE.md

<!-- machine- and project-specific instructions below -->
```

Imports inside this repo are relative, and Claude Code resolves a relative import against the file containing it, so nothing here assumes where you cloned it.

Two limits worth knowing:

- **Imports nest four deep at most.** The manifest is one hop from your file and its imports are two, leaving room for one more level in your own config.
- **Target under 200 lines per file.** Adherence drops as files grow. The always-loaded set here is about 225 lines including the manifest.

Prefer `~/.claude/CLAUDE.md` over `~/CLAUDE.md` in your home directory. The former is a documented user-scope location whose imports load without an approval prompt, regardless of your working directory. The latter is picked up only because Claude Code walks up the directory tree, which makes it conditional on where you started.

## Skills

| Skill | What it does |
|---|---|
| [`new-tmux-agent`](skills/new-tmux-agent) | Starts an independent Claude Code session in a pane next to this one, in tmux or cmux, from a prompt file, optionally set to work in a worktree. |
| [`persist-memories`](skills/persist-memories) | Reviews Claude Code's auto memories one at a time, and promotes the ones worth keeping into a personal, shared, or project instruction file. Run it as `/persist-memories`. |
| [`recap-last`](skills/recap-last) | Recaps the last N turns of a session, one sentence each, then the session's topic, goal, and next step. |
| [`review-branch-status`](skills/review-branch-status) | Reports a branch's PR, remote, commits, and whether its changes already reached the default branch. |
| [`export-md`](skills/export-md) | Exports the current conversation to Markdown or Slack-formatted text, from its transcript. Run it as `/export-md`. Its parser has a smoke test for Claude Code format changes. |
| [`find-past-conversations`](skills/find-past-conversations) | Searches the text of past Claude Code sessions, names each match with its title and fork parent, and gives the command to resume it. Needs `export-md` installed next to it. |
| [`linking-to-code`](skills/linking-to-code) | Formats durable GitHub links to files, lines, directories, diffs, and lines inside a PR, for Markdown, Slack, and plain text. Its `gh-link` script builds the URLs without calling GitHub. |
| [`slack-dump-threads`](skills/slack-dump-threads) | Copies a Slack conversation word for word into a Markdown file, with each thread's replies nested under its parent. Uses the Slack connector. |
| [`track-slack-thread`](skills/track-slack-thread) | Keeps that copy current in a file on a local git branch, committing only when the conversation changed, optionally on a schedule. Builds on `slack-dump-threads`. |
| [`tmux-synthesize`](skills/tmux-synthesize) | Asks the Claude sessions in your tmux or cmux panes for status reports, tracks who has reported, then checks and combines the reports into one summary of overlaps, conflicts, and decisions. Has an incremental mode. |
| [`sitrep`](skills/sitrep) | Prints a situation report: time, git state, PR, branch stack, tasks, and sub-agents. Run it as `/sitrep`. |

To install one, link its directory into your user skills directory:

```bash
ln -s ~/path/to/benbuckman-claude-shared/skills/<name> ~/.claude/skills/<name>
```

Use an absolute path for the link's target. A relative target is resolved from the directory the link sits in, which breaks if `~/.claude/skills` is itself a symlink. Skills that bundle a script refer to it through `${CLAUDE_SKILL_DIR}`, so they work from any install location.

## Tests

Three skills bundle scripts with tests, which [`.github/workflows/tests.yml`](.github/workflows/tests.yml) runs on every push. To run them locally:

```bash
python3 -m unittest discover -s skills/export-md/tests
python3 -m unittest discover -s skills/find-past-conversations/tests
node --test skills/linking-to-code/tests/gh-link.test.ts   # Node 22.18 or later
```

The first two include a live check that reads your own Claude Code transcripts, because the transcript format is internal to Claude Code and changes between versions. Run them after a Claude Code update. In CI they skip that check.

## A note on HTML comments

Block-level `<!-- -->` comments are stripped from CLAUDE.md files before they reach Claude, and stay visible to anyone reading the file. Use them for notes to human maintainers — anything Claude cannot act on is otherwise paying rent in every session. This repo keeps its own explanation in this README for the same reason.

## No personal data

This repo is public and deliberately carries none: no names, email addresses, employers, locations, account handles, or machine identifiers, in the content or in the examples. Identity and environment belong in the private `CLAUDE.md` that imports this one, where they are also more useful — that file can say what is true of a particular person, machine, and job.

The one exception is the copyright line in [LICENSE-CODE](LICENSE-CODE), which names the author because an MIT license needs a copyright holder.

## Why a separate repo

Personal dotfiles carry machine paths, employer tooling, and private preferences. Prising the genuinely general guidance out into its own public repo means one canonical copy, shareable, with the private layers importing it rather than duplicating it.

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — see [LICENSE](LICENSE) for the full legal text.

You may share and adapt anything here, for any purpose including commercially. The one condition is attribution: give credit, link the license, and say if you changed things. Unlike a code license that only asks for a notice when you copy a substantial portion, this applies to reuse of any size — lifting a handful of rules into your own `CLAUDE.md` counts.

Something like this is plenty:

> Adapted from [benbuckman-claude-shared](https://github.com/benbuckman/benbuckman-claude-shared), licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

Attribution can be given in any reasonable manner, so long as it doesn't imply I endorse you or what you built.

`SPDX-License-Identifier: CC-BY-4.0`

### Scripts

The scripts bundled with skills, such as [`skills/sitrep/sitrep.sh`](skills/sitrep/sitrep.sh), are under the [MIT License](LICENSE-CODE) instead, because CC BY 4.0 isn't designed for software. Each script names its license in an `SPDX-License-Identifier: MIT` line. The prose in a skill's `SKILL.md` stays under CC BY 4.0.
