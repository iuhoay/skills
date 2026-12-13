# iuhoay/skills

A collection of development workflow skills for coding agents.

[![skills.sh](https://skills.sh/b/iuhoay/skills)](https://skills.sh/iuhoay/skills)

## Available Skills

### Vanilla Rails

Default architecture when writing Rails, from Vanilla Rails / 37signals/Basecamp.

**Agent skill:** `vanilla-rails` (auto-loaded on Rails implementation)

Based on [Fizzy](https://github.com/basecamp/fizzy): thin controllers, rich domain models, no service layers unless genuinely justified. "Vanilla Rails is plenty" - DHH.

### Rails Dependencies

Configure recommended Rails development dependencies for better developer experience.

**Agent skill:** `rails-deps`

Recommended gems: strong_migrations, herb, bullet, letter_opener.

### Linear

Manage Linear issues through Linear's hosted MCP. Before creating an issue, the skill applies local git-origin team and project defaults.

**Agent skill:** `linear`

Connect `https://mcp.linear.app/mcp`. The mapping file stays on the machine at `~/.config/linear-cli/repository-mappings.json` and is not committed.

### Question It

Automatically challenges your plans and decision-laden questions — question the question, verify against facts from the codebase, and give a better alternative.

**Agent skill:** `question-it` (auto-triggered)

Every question carries hidden assumptions, so it questions the question first. Every challenge is grounded in facts from the environment (code, git history, configs) — never hollow "have you considered X" — and comes with a concrete better alternative and its cost. One point at a time; nothing is acted on without your confirmation. Adapted from [mattpocock/skills](https://github.com/mattpocock/skills).

### Stop Spam PR

Stop spam PRs: only the change required for the request to be correct and green. Commit messages follow the written spec and say why; PR text uses the repo's PR template or reuses the commit message.

**Agent skill:** `not-spam-pr` (auto-triggered on implement/fix and on commit/PR text)

No drive-by refactors, extra files, or templated "This PR" bodies. On the request path, change or delete existing code rather than wrapping it. A commit message follows the written spec and says why the change exists. Do not sample `git log` for style. Before a PR title or body, hand off to vanilla-rails review and do not edit. A review asked for on its own is vanilla-rails. Skip planning, gh-stack mechanics, and extras the user explicitly asked for.

### GitHub Stacked PRs

Manage stacked pull requests with the official `gh stack` extension — split a large change into a chain of dependent PRs.

**Agent skill:** `gh-stack`

Create stacks (`init`/`add`), submit PR chains (`submit`), keep them in sync (`sync`), land them (`merge`), and navigate (`bottom`/`top`/`up`/`down`/`trunk`). Agent-friendly details: `submit --auto` skips the interactive editor, `view --json` gives machine-readable state, exit codes 0-10 drive recovery, and `link` works without local tracking for external tools like jj or Sapling. Ships references on layer design, per-command behavior, and troubleshooting.

### Herdr Subagents

Spawn and coordinate subagents as **real herdr panes** — visible, detachable, state-tracked delegation. Each subagent is a separate `pi` process in its own pane, orchestrated through the `herdr` CLI.

**Agent skill:** `herdr-subagents`

Requires [herdr](https://herdr.dev) with the agent running inside a herdr-managed pane (`HERDR_ENV=1`). Supports single, parallel, and chained subagent workflows; the guardrail prevents using the skill outside herdr.

The callback bridge (`extensions/herdr-callbacks.ts`) is pi-only: it watches `~/.pi/agent/callbacks/<pane>/` and injects subagent completion files into the parent session via `sendUserMessage`. Copy the extension to `~/.pi/agent/extensions/` and `/reload` in pi.

### Chrome DevTools

Inspect the Chrome tab the user already has open — screenshot, evaluate, attach through Pi's `chrome-devtools` MCP server with `--autoConnect`. Does not launch a second browser.

**Agent skill:** `chrome-devtools`

The server entry lives in user-level `~/.pi/agent/mcp.json` (`npx -y chrome-devtools-mcp@1.10.1 --autoConnect`), not a project file and not the old CLI daemon. After a short page snapshot, batches TypeSafe/Jev questions (`typesafe_evaluate`) instead of dumping the DOM. Requires Chrome remote debugging (`chrome://inspect/#remote-debugging`) and Full Disk Access for the terminal running pi.

## Installation

### skills CLI (skills.sh)

Install via the [skills CLI](https://github.com/vercel-labs/skills) from the [skills.sh](https://skills.sh/iuhoay/skills) directory — no GitHub CLI preview feature required:

```bash
# Install all skills (interactive — auto-detects your installed agents)
npx skills add iuhoay/skills

# Install one skill
npx skills add iuhoay/skills --skill linear
```

Run `npx skills list` to verify. This installs `vanilla-rails`, `rails-deps`, `question-it`, `linear`, `gh-stack`, `herdr-subagents`, `not-spam-pr`, and `chrome-devtools` using the cross-agent [Agent Skills specification](https://agentskills.io/specification).

### Agent Skills

Use the GitHub CLI to install all compatible skills at user scope for Amp, Claude Code, Pi, Codex, Cursor, Gemini CLI, and [other supported agents](https://cli.github.com/manual/gh_skill_install):

```bash
gh skill install iuhoay/skills --all --agent amp --scope user
gh skill install iuhoay/skills --all --agent claude-code --scope user
gh skill install iuhoay/skills --all --agent pi --scope user
gh skill install iuhoay/skills --all --agent codex --scope user
```

Replace `--agent` with the desired host. To install one skill instead of all of them, replace `--all` with its name, such as `linear`.

This installs `vanilla-rails`, `rails-deps`, `question-it`, `linear`, `gh-stack`, `herdr-subagents`, `not-spam-pr`, and `chrome-devtools`. The `gh skill` command is currently a preview feature.

After installing for Amp, start a new session and use `skill: list` from the command palette to verify the skills are available.

### Pi Package

Alternatively, install the repository as a native [Pi package](https://pi.dev/docs/latest/packages):

```bash
pi install git:github.com/iuhoay/skills
```

Then start a new Pi session, or run `/reload` in the current session. The package provides:

- `/skill:vanilla-rails`
- `/skill:rails-deps`
- `/skill:linear`
- `/skill:question-it`
- `/skill:gh-stack`
- `/skill:not-spam-pr`
- `/skill:herdr-subagents`
- `/skill:chrome-devtools`

## Linear

Connect the hosted server in user-level Pi config, then sign in. Do not commit that file.

```bash
pi mcp add linear --url https://mcp.linear.app/mcp --exposure deferred --description "Find, create, and update Linear issues, projects, and comments."
pi mcp login linear
```

## License

MIT
