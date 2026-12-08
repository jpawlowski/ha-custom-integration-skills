# AI Agent Instructions

This repository is a plugin marketplace of agent skills for developers of Home Assistant custom integrations — in any
repository, whatever template or layout it started from. Short form: **haci** (Home Assistant Custom Integration).

## Layout

| Path                                     | Read by                                                            |
| ---------------------------------------- | ------------------------------------------------------------------ |
| `.claude-plugin/marketplace.json`        | Claude Code, Copilot CLI, VS Code                                  |
| `.agents/plugins/marketplace.json`       | Codex                                                              |
| `plugins/<p>/plugin.json`                | Copilot CLI, VS Code, Codex (Agent Plugins 1.0)                    |
| `plugins/<p>/.claude-plugin/plugin.json` | Claude Code — same content as `plugin.json` without `$schema`      |
| `plugins/<p>/skills/<s>/SKILL.md`        | every agent ([Agent Skills](https://agentskills.io/specification)) |

`script/check` verifies that these agree; CI runs it, and so does `script/push-gate` as git's pre-push hook (`prek install`
after cloning), which also refuses a dirty worktree and any ref other than the checked-out HEAD or a tag on it.
Install that hook with a prek installed for your user (`uv tool install prek`): every worktree shares the hook, and it
records the path of the prek that installed it, so one from a temporary virtualenv disappears under it.

## Rules for skills here

- **A skill runs in someone else's repository.** It knows no template, no script name and no directory layout. It links
  to nothing outside its own plugin, refers to the project's commands, files and procedures by what they do, takes them
  from the project's `AGENTS.md` (or `CLAUDE.md`, `CONTRIBUTING.md`), and says what to do where the project names none.
- **The project wins.** A skill states a default and defers wherever the project names its own gates, critical files,
  scratch directory, decision records or rules.
- **Every plugin and every skill name starts with `haci-`.** VS Code and Copilot do not prefix plugin skills and
  silently drop one of two skills with the same name, and `ha-` is taken by the skills projects keep in their own
  repositories.
- **A plugin is a unit someone turns off.** Group skills by what a developer would reject together, not by topic. A
  plugin that needs another names it and says what happens without it.
- **A skill's rules live in `references/rules.md`** (and `references/rules.<topic>.md` when one skill governs files of
  several kinds), which projects copy into their path-scoped instructions. It holds
  rules only, no procedure; its frontmatter is a `name` and a `description` and nothing else, and it has no relative
  link, because it is read outside the plugin. `script/check` enforces the format.
- **The installed source decides, then the current documentation, then this text.** The Home Assistant in the
  project's virtualenv is the version the integration is developed against; the documentation follows Core's
  development branch and can describe an API that has not shipped yet; a skill's own table is a lead. Write rules that
  survive that ordering — never one that tells an agent to trust this text over what it can import. `haci-modern-apis`
  holds the procedure for checking, including how to fetch an area of the documentation as Markdown; name it rather
  than restating it.
- **State what upstream cannot, and point for the rest.** A skill earns its lines with what the documentation
  structurally does not carry: which rules matter most here and which may be deferred, the trap, what a decision costs
  later, which of two documented approaches fits, and what older integrations do that must not be copied. An
  enumeration the upstream reference already gives — every member of a platform class, every field of a file format —
  is kept only where a custom integration's answer differs from it. Keep the identifiers an agent needs to walk a
  checklist; drop the prose that restates the page behind them.
- **A removal date lives in exactly one file.** An arrival version is durable — "available from 2026.12" never becomes
  false. A removal date is not: it moves, gets extended, and eventually passes. So removal dates belong in
  `deprecations.md` of `haci-modern-apis`, which names the Home Assistant release it was checked against; every other
  skill states the fact and says that file dates it. Re-check and re-stamp that file after each Home Assistant release.
- **A description is at most 450 characters** — what the skill covers, the phrases that should load it, and the one
  mistake it most prevents. Claude Code lists every skill's description within a budget of about 1% of the context
  window and drops the descriptions of the least-used skills first. A skill only the developer invokes is exempt.
- Never name anything so it suggests an official Home Assistant or HACS project.

## Releases

`main` is what is released; `develop` is where work lands. Pull requests target `develop` (`gh pr create --base
develop`) and are squash-merged; `main` takes only the pull request from `develop`, merged with a merge commit, so
`main` never needs merging back into `develop`. A marketplace entry without a ref installs `main`, and from 1.0.0 on
the major tag moves; `v0` never did, since every 0.x release could break.

One version for every plugin, in both manifests of each, bumped together; the tag is `vX.Y.Z`, and the major tag `vX`
moves with every release, so a project that pins `v1` gets every 1.x release. A release that changes what a skill
expects from a project — a new `AGENTS.md` entry it reads — says so in its notes, and one that would break a project
pinning `vX` is a new major version.

`script/release prepare X.Y.Z` commits the version bump on `develop`; after the merge into `main`, `script/release tag`
tags it and moves the major tag.

Commits follow [Conventional Commits](https://www.conventionalcommits.org/); never commit or push without an explicit
request.

A skill that grants autonomy — merging, posting, acting without asking — sets `disable-model-invocation: true` (Claude
Code), ships `agents/openai.yaml` with `policy: allow_implicit_invocation: false` (Codex), **and** says in its
description that it loads only when the developer invokes it, for agents that know neither. `script/check` holds the
first two together.
