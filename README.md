# The Art of Command Line for AI Coding Agents: Claude Code, Codex CLI, Gemini CLI and OpenCode on One Page

A one-page guide to working well with AI coding agents in the terminal: Claude Code, OpenAI Codex CLI, Gemini CLI and OpenCode. It covers installation, daily workflow, prompts that work, context and memory files (`CLAUDE.md`, `AGENTS.md`, `GEMINI.md`), permissions and sandboxing, headless mode for scripts and CI, parallel agents with git worktrees, MCP servers, hooks, cost control and safety. It is for developers who already live in the terminal and want terminal AI agents to make them faster without making their codebase or machine less safe.

> Last reviewed: December 2026. Commands and flags below were checked against each tool's official documentation at review time. These tools ship updates weekly, so run `--help` or `/help` when something does not match.

---

## Contents

- [The Short Version](#the-short-version)
- [Install and First Run](#install-and-first-run)
- [The Four Tools Side by Side](#the-four-tools-side-by-side)
- [The Core Loop: Explore, Plan, Build, Verify](#the-core-loop-explore-plan-build-verify)
- [Prompts That Work](#prompts-that-work)
- [Instruction Files: Teach the Agent Your Project Once](#instruction-files-teach-the-agent-your-project-once)
- [Managing Context](#managing-context)
- [Permissions, Approval Modes and Sandboxes](#permissions-approval-modes-and-sandboxes)
- [Safety: The Rules That Prevent Disasters](#safety-the-rules-that-prevent-disasters)
- [Headless Mode: Agents in Scripts, Pipes and CI](#headless-mode-agents-in-scripts-pipes-and-ci)
- [Parallel Agents with Git Worktrees and tmux](#parallel-agents-with-git-worktrees-and-tmux)
- [Connecting Tools with MCP](#connecting-tools-with-mcp)
- [Hooks and Guardrails](#hooks-and-guardrails)
- [Shell Tools That Make Agents Better](#shell-tools-that-make-agents-better)
- [Cost and Usage Control](#cost-and-usage-control)
- [Slash Command Cheat Sheet](#slash-command-cheat-sheet)
- [Troubleshooting](#troubleshooting)
- [Anti-Patterns](#anti-patterns)
- [Which Agent Should I Use?](#which-agent-should-i-use)
- [FAQ](#faq)
- [Where to Go Next](#where-to-go-next)
- [Contributing](#contributing)
- [License](#license)
- [More free resources](#more-free-resources)

---

## The Short Version

If you read nothing else:

1. **Commit before you start.** A clean `git status` is your undo button.
2. **Ask for a plan first** on anything bigger than a one-line fix. Read it, fix it, then let the agent build.
3. **Give the agent a way to check its own work:** a test command, a type checker, a linter, a script that reproduces the bug.
4. **Write an instruction file** (`CLAUDE.md` or `AGENTS.md`) with build, test and style commands. Keep it short.
5. **Keep context clean.** Start a new session for a new task. Compact or clear when a session gets long.
6. **Never run with all safety off outside a container or VM.** Approval prompts and sandboxes exist for good reasons.
7. **Review every diff** as if a new teammate wrote it. You are responsible for what you merge.
8. **Treat anything the agent reads as untrusted:** web pages, issues, dependencies and logs can contain instructions aimed at the agent.

---

## Install and First Run

Pick one install method per tool. Each also has an IDE integration and other install options; see the linked docs.

### Claude Code

```bash
# Native installer (macOS, Linux, WSL)
curl -fsSL https://claude.ai/install.sh | bash
# or Homebrew
brew install --cask claude-code
# or npm
npm install -g @anthropic-ai/claude-code

cd your-project
claude
```

Docs: [Claude Code overview](https://code.claude.com/docs/en/overview).

### OpenAI Codex CLI

```bash
# Standalone installer (macOS, Linux)
curl -fsSL https://chatgpt.com/codex/install.sh | sh
# or npm
npm install -g @openai/codex
# or Homebrew
brew install --cask codex

cd your-project
codex
```

Docs: [Codex CLI](https://learn.chatgpt.com/docs/codex/cli) and the [openai/codex repository](https://github.com/openai/codex).

### Gemini CLI

```bash
# Try without installing
npx @google/gemini-cli
# or install globally
npm install -g @google/gemini-cli
# or Homebrew
brew install gemini-cli

cd your-project
gemini
```

Docs: [Gemini CLI documentation](https://geminicli.com/docs/) and the [google-gemini/gemini-cli repository](https://github.com/google-gemini/gemini-cli).

### OpenCode

```bash
# Installer script
curl -fsSL https://opencode.ai/v2/install | bash
# or npm
npm install -g @opencode/cli
# or Homebrew
brew install anomalyco/tap/opencode

cd your-project
opencode
```

Docs: [OpenCode documentation](https://opencode.ai/docs) and the [anomalyco/opencode repository](https://github.com/anomalyco/opencode). OpenCode works with many model providers, including local models.

**First run checklist:** sign in or set an API key, run the agent inside a git repository, and start with a read-only question such as "Explain how this project is structured and how to run its tests."

---

## The Four Tools Side by Side

| | Claude Code | Codex CLI | Gemini CLI | OpenCode |
| --- | --- | --- | --- | --- |
| Start interactive | `claude` | `codex` | `gemini` | `opencode` |
| One-shot, non-interactive | `claude -p "task"` | `codex exec "task"` | `gemini -p "task"` | `opencode run "task"` |
| Continue last session | `claude -c` | `codex resume` | `gemini --resume latest` | `/sessions` in the TUI |
| Project instruction file | `CLAUDE.md` (can also use an existing `AGENTS.md`) | `AGENTS.md` | `GEMINI.md` | `AGENTS.md` |
| Generate the instruction file | `/init` | `/init` | `/init` | see [rules docs](https://opencode.ai/docs/rules) |
| Settings file | `.claude/settings.json`, `~/.claude/settings.json` | `~/.codex/config.toml` | `~/.gemini/settings.json` | `opencode.jsonc` |
| Plan-only mode | `--permission-mode plan` or Shift+Tab | read-only sandbox (`-s read-only`) | `--approval-mode plan` or `/plan` | built-in `plan` agent |
| Add an MCP server | `claude mcp add ...` | `codex mcp add ...` | `gemini mcp add ...` | config file |
| Machine-readable output | `--output-format json` or `stream-json` | `--json` | `--output-format json` or `stream-json` | see [CLI docs](https://opencode.ai/docs/cli) |

Notes on the table:

- Exact behavior depends on the version you run. Check each tool's `--help`.
- Many teams keep a single `AGENTS.md` as the source of truth and point other files at it (for example a one-line `CLAUDE.md` that imports `@AGENTS.md`), so every agent gets the same instructions. The open [AGENTS.md format](https://agents.md/) describes the convention.

---

## The Core Loop: Explore, Plan, Build, Verify

The single biggest improvement for most people is to stop asking for code immediately.

### 1. Explore

```text
Read the files involved in user signup (routes, service, database model, tests).
Don't change anything yet. Summarize how signup works and list anything surprising.
```

### 2. Plan

```text
Plan how to add email verification to signup. Include: files to change,
new database fields, the migration, how tokens expire, and which tests to add.
Ask me about anything ambiguous before writing code.
```

Use a plan or read-only mode here so nothing is edited by accident. Read the plan. Edit it. This is where you catch wrong assumptions cheaply.

### 3. Build

```text
Implement the plan. Work in small steps. After each step run `npm test -- signup`
and fix failures before moving on.
```

### 4. Verify

```text
Run the full test suite, the type checker and the linter. Then show me `git diff --stat`
and summarize every change in one line per file.
```

### 5. Commit

Review the diff yourself, then commit (or ask the agent to write the commit message):

```text
Write a conventional commit message for the staged changes. Don't commit; just print it.
```

**Why it works:** the agent spends tokens understanding before acting, you review a plan instead of 400 lines of code, and the agent has an objective "done" signal (tests pass).

---

## Prompts That Work

### Be specific about the goal, the constraints and the check

| Weak | Strong |
| --- | --- |
| "Fix the bug." | "Users get a 500 when the cart is empty. Reproduce it with a failing test in `tests/cart.test.ts`, then fix it. Don't change the public API." |
| "Add tests." | "Add tests for `parseDate` covering leap years, invalid input and time zones. Use the existing Vitest style in `tests/utils`." |
| "Make it faster." | "The `/search` endpoint takes about 2s. Profile it, tell me the top three causes, and propose fixes before changing code." |
| "Refactor this." | "Split `OrderService` into smaller services by responsibility. Keep behavior identical; all existing tests must still pass." |
| "Update the docs." | "Update `README.md` install steps to match `package.json` scripts. Keep the existing tone and headings." |

### Reusable prompt patterns

**Reproduce first**

```text
Before fixing anything, write a test or script that reproduces this bug and show me it failing.
```

**Ask clarifying questions**

```text
Ask me up to five questions about anything unclear before you start.
```

**Constrain the blast radius**

```text
Only modify files under src/billing/. If you think another file needs changing, stop and tell me why.
```

**Explain the diff**

```text
For each changed file, explain why the change was needed and what could break.
```

**Second opinion**

```text
Review the uncommitted changes as a strict senior reviewer. List bugs, missing tests and risky assumptions. Don't fix anything.
```

**Learn the codebase**

```text
I'm new to this repo. Give me a 10-minute tour: entry points, main modules, data flow, how to run and test, and the three files I should read first.
```

### Point at files instead of pasting them

All four tools let you reference files directly in a prompt (for example with `@path/to/file` in Claude Code, Gemini CLI and OpenCode), and can read files themselves. Pasting huge files wastes context; pointing lets the agent read only what it needs.

### Give it pictures

Screenshots of a broken layout, a design mockup or an error dialog are often clearer than words. Claude Code, Codex CLI (`-i path/to/image.png`) and Gemini CLI can take images as input in supported setups; check your OpenCode provider and model for image support.

---

## Instruction Files: Teach the Agent Your Project Once

Instruction files are loaded at the start of every session. Write them once; every session benefits.

### What to put in them

```markdown
# Project guide for coding agents

## Commands
- Install: `pnpm install`
- Dev server: `pnpm dev`
- Test everything: `pnpm test`
- Test one file: `pnpm test -- path/to/file.test.ts`
- Type check: `pnpm typecheck`
- Lint and format: `pnpm lint --fix`

## Rules
- TypeScript strict mode; no `any`.
- New code needs tests next to it (`*.test.ts`).
- Database changes need a migration in `db/migrations/`.
- Never edit files in `generated/`; run `pnpm codegen` instead.

## Architecture
- `apps/web` Next.js front end, `apps/api` Fastify API, `packages/db` Drizzle schema.
- Business logic lives in `apps/api/src/services`; routes stay thin.

## Before you finish
- Run `pnpm typecheck && pnpm test` and fix failures.
```

### Rules for good instruction files

- **Short beats complete.** Claude Code's docs recommend keeping each `CLAUDE.md` under about 200 lines; long files cost context and reduce adherence.
- **Commands first.** The most valuable lines are exact build, test and lint commands.
- **Write rules the agent can check.** "Use clear names" is vague; "Run `pnpm lint` before finishing" is checkable.
- **Use layers.** Personal preferences go in a user-level file (`~/.claude/CLAUDE.md`, `~/.codex/AGENTS.md`, `~/.gemini/GEMINI.md`); team rules go in the repository; folder-specific rules go in that folder's file.
- **Keep personal, machine-specific notes out of git** (Claude Code supports `CLAUDE.local.md` for this).
- **Update it when the agent makes the same mistake twice.** That is the file's whole purpose.

### Where each tool looks

| Tool | Global file | Project file | Notes |
| --- | --- | --- | --- |
| Claude Code | `~/.claude/CLAUDE.md` | `CLAUDE.md`, `CLAUDE.local.md` | Supports `@path` imports; subdirectory files load on demand ([memory docs](https://code.claude.com/docs/en/memory)) |
| Codex CLI | `~/.codex/AGENTS.md` (or `AGENTS.override.md`) | `AGENTS.md` from the repo root down to the current directory | Override files allow temporary changes ([AGENTS.md docs](https://learn.chatgpt.com/docs/agent-configuration/agents-md)) |
| Gemini CLI | `~/.gemini/GEMINI.md` | `GEMINI.md` | Manage with `/memory` ([GEMINI.md docs](https://www.geminicli.com/docs/cli/gemini-md)) |
| OpenCode | global rules file | `AGENTS.md` in each directory where it applies | See [rules docs](https://opencode.ai/docs/rules) |

---

## Managing Context

The context window is the agent's working memory. When it fills with old logs, failed attempts and irrelevant files, quality drops.

- **One task per session.** Start fresh (`/clear` or `/new`, depending on the tool) when you switch tasks.
- **Compact long sessions.** `/compact` (Claude Code, Codex CLI) or `/compress` (Gemini CLI) summarizes history. Claude Code lets you pass focus instructions: `/compact keep the API design decisions and the failing test names`.
- **Check usage.** Claude Code's `/context` shows what is filling the window; `/usage` shows cost and limits. Gemini CLI has `/stats`; Codex CLI has `/status`.
- **Use sub-agents for research.** Claude Code and OpenCode can delegate a search or investigation to a sub-agent that returns only a summary, keeping your main context clean.
- **Save decisions to files, not chat.** Ask the agent to write the plan to `PLAN.md` or notes to `NOTES.md`. Files survive a cleared session; chat does not.
- **Rewind instead of arguing.** If an attempt went wrong, rewind to before it (`/rewind` in Claude Code and Gemini CLI, `/undo` in OpenCode) rather than piling corrections on top.

---

## Permissions, Approval Modes and Sandboxes

Every tool lets you choose how much the agent can do without asking. Pick the least permissive mode that keeps you productive.

### Claude Code

Permission modes ([docs](https://code.claude.com/docs/en/permissions)): `default` (asks before edits and commands), `acceptEdits` (edits without asking), `plan` (read-only planning), `auto`, `dontAsk` and `bypassPermissions`. Cycle common modes with **Shift+Tab** or start with `--permission-mode`.

Fine-grained rules live in settings:

```json
{
  "permissions": {
    "allow": ["Bash(npm test:*)", "Bash(git status)", "Bash(git diff:*)"],
    "deny": ["Read(./.env)", "Read(./secrets/**)", "Bash(git push:*)"]
  }
}
```

Put team rules in `.claude/settings.json` (committed) and personal ones in `.claude/settings.local.json` (not committed). Use `/permissions` to view and edit rules interactively. Claude Code also offers OS-level [sandboxing](https://code.claude.com/docs/en/sandboxing) for shell commands.

### Codex CLI

Two separate controls ([docs](https://learn.chatgpt.com/docs/agent-approvals-security)):

- **Sandbox** (`--sandbox` / `-s`): `read-only`, `workspace-write` or `danger-full-access`.
- **Approvals** (`--ask-for-approval` / `-a`): when Codex pauses for you, for example `on-request` or `never`.

```bash
codex -s read-only                     # look but don't touch
codex -s workspace-write -a on-request # edit the repo, ask before anything else
```

`codex exec` runs in a read-only sandbox by default. The flag `--dangerously-bypass-approvals-and-sandbox` (alias `--yolo`) removes both protections; the docs say to use it only inside an externally hardened environment.

### Gemini CLI

`--approval-mode` accepts `default`, `auto_edit`, `yolo` or `plan` ([CLI reference](https://github.com/google-gemini/gemini-cli/blob/main/docs/cli/cli-reference.md)). `--sandbox` (`-s`) runs tools in a sandboxed environment. Use `/permissions` and policies to control tool access.

### OpenCode

Permissions are rules in `opencode.jsonc` with an action (such as `shell` or `read`), a resource pattern and an effect of `allow`, `ask` or `deny` ([docs](https://opencode.ai/docs/permissions)). For example, allow `git status *`, ask for everything else, and deny `git push *`. The built-in `plan` agent explores without editing normal project files.

### A sensible default policy for any tool

| Action | Policy |
| --- | --- |
| Read files in the repo | Allow |
| Run tests, linters, type checkers | Allow |
| Edit files in the repo | Allow, or ask while you are building trust |
| Install packages | Ask |
| Network access, `curl`, `ssh` | Ask |
| `git push`, deploy, publish, database migrations against real databases | Deny for the agent; you do it |
| Read `.env`, keys, credentials | Deny |
| Anything outside the project directory | Ask or deny |

---

## Safety: The Rules That Prevent Disasters

1. **Work in a git repository with a clean tree.** `git stash`, `git diff` and `git restore` undo most mistakes. Many agents also have their own checkpoints or undo, but git is the one you control.
2. **Never bypass all approvals on your main machine.** If you want full autonomy, use a container, a VM or a disposable cloud dev environment with no production credentials.
3. **Keep secrets out of reach.** Deny reads of `.env` and key files, use short-lived tokens, and never paste secrets into prompts.
4. **Beware the dangerous combination.** An agent that can (a) read private data, (b) read untrusted content such as web pages, issues or emails, and (c) send data out (network, git push, comments) can be tricked into leaking data by instructions hidden in that content. Remove at least one of the three. Simon Willison's write-up of [the lethal trifecta](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/) explains the risk well.
5. **Review dependency additions.** Agents sometimes add packages with similar names to real ones. Check every new dependency before installing it.
6. **Read before you run.** If the agent suggests a command you do not understand, ask it to explain first.
7. **Don't let agents push to protected branches or deploy.** Make them open a pull request; humans merge.
8. **Log what happened.** Keep transcripts or traces for anything run unattended, so you can audit it.

---

## Headless Mode: Agents in Scripts, Pipes and CI

Every tool has a non-interactive mode, which makes agents composable with normal Unix tools.

### One-liners

```bash
# Claude Code: explain a diff in plain English
git diff main | claude -p "Explain these changes for a release note. Bullet points, no code."

# Codex CLI: summarize risky areas, read-only by default
codex exec "Summarize the repository structure and list the top 5 risky areas"

# Gemini CLI: JSON output for scripts
gemini -p "List every TODO in src/ with file and line" --output-format json

# OpenCode
opencode run "Explain how authentication works in this repository"
```

### Pipe data in, get structured data out

```bash
# Triage a log file with Claude Code and get JSON back
tail -n 500 app.log | claude -p "Group these errors by root cause. Return JSON: [{cause, count, example}]" --output-format json

# Limit an unattended run (Claude Code, print mode only)
claude -p "Fix the failing test in tests/date.test.ts" --max-turns 10 --allowedTools "Read,Edit,Bash(npm test:*)"

# Codex: let it edit the workspace, save only the final message
codex exec --sandbox workspace-write --output-last-message result.md "Update the CHANGELOG for the last 10 commits"
```

### In CI

- Official integrations exist: [Claude Code GitHub Actions](https://code.claude.com/docs/en/github-actions), [openai/codex-action](https://github.com/openai/codex-action) and [run-gemini-cli](https://github.com/google-github-actions/run-gemini-cli).
- Give CI agents the **minimum permissions**: read-only checkout for reviews, a scoped token, no deploy secrets.
- Treat pull request content from forks as untrusted input; do not run write-capable agents on it automatically.
- Cap runtime and spend (turn limits, timeouts, budget flags such as Claude Code's `--max-budget-usd`).

### Good headless tasks

| Task | Why it suits headless mode |
| --- | --- |
| First-pass code review comments | Read-only, human reviews the result |
| Changelog and release notes from commits | Text in, text out |
| Lint-fix or type-fix on a branch | Objective success check |
| Flaky test investigation report | Read-only analysis |
| Translating docs or error messages | Easy to verify by spot checks |
| Bulk refactors across many repos | Scripted, but review each pull request |

---

## Parallel Agents with Git Worktrees and tmux

Running several agents at once is easy if each one has its own working directory. Git worktrees give you that without cloning again.

```bash
# Create two worktrees on new branches
git worktree add ../myapp-search -b feat/search
git worktree add ../myapp-billing -b fix/billing-rounding

# Run one agent in each (separate terminal panes or tmux windows)
cd ../myapp-search  && claude
cd ../myapp-billing && codex

# When done
git worktree list
git worktree remove ../myapp-search
```

Claude Code can also create a worktree for you with `--worktree` (`-w`), which places it under `.claude/worktrees/`.

A minimal tmux layout:

```bash
tmux new-session -d -s agents -c ../myapp-search
tmux split-window -h -t agents -c ../myapp-billing
tmux attach -t agents
```

Tips:

- **Independent tasks only.** Two agents editing the same files will conflict.
- **Install dependencies per worktree** (each has its own `node_modules` or virtual environment), and use different ports for dev servers.
- **Merge through pull requests** so CI checks each branch.
- See the [git worktree docs](https://git-scm.com/docs/git-worktree) and the [tmux wiki](https://github.com/tmux/tmux/wiki).

---

## Connecting Tools with MCP

The Model Context Protocol (MCP) lets agents use external tools: issue trackers, databases, browsers, documentation search and more.

```bash
# Claude Code: a remote HTTP server, and a local stdio server
claude mcp add --transport http docs https://example.com/mcp
claude mcp add --transport stdio files -- npx -y @modelcontextprotocol/server-filesystem ./docs

# Codex CLI: stdio server (stored in ~/.codex/config.toml)
codex mcp add files -- npx -y @modelcontextprotocol/server-filesystem ./docs

# Gemini CLI
gemini mcp add files npx -y @modelcontextprotocol/server-filesystem ./docs
```

OpenCode configures MCP servers in its config file; see the [OpenCode docs](https://opencode.ai/docs).

Replace `https://example.com/mcp` with a real server URL. Check status in a session with `/mcp` (Claude Code, Codex CLI, Gemini CLI).

MCP hygiene:

- **Install only servers you trust**; a server can see the data you send it and can return text that tries to steer the agent.
- **Prefer read-only tools** and scoped tokens.
- **Fewer tools is better.** Every tool's description takes up context and can confuse tool selection. Enable only what a task needs.
- The [MCP reference servers](https://github.com/modelcontextprotocol/servers) are good examples to learn from.

---

## Hooks and Guardrails

Hooks run your own scripts at points in the agent's lifecycle. They turn "please remember to" into "always happens".

Claude Code example: block destructive shell commands before they run ([hooks docs](https://code.claude.com/docs/en/hooks)). In `.claude/settings.json`:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          { "type": "command", "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/guard.sh" }
        ]
      }
    ]
  }
}
```

`.claude/hooks/guard.sh` (make it executable with `chmod +x`):

```bash
#!/usr/bin/env bash
# Reads the tool call as JSON on stdin. Exit code 2 blocks the call and shows stderr to the agent.
cmd=$(jq -r '.tool_input.command // empty')
if printf '%s' "$cmd" | grep -Eq '(rm -rf /|git push --force|DROP TABLE)'; then
  echo "Blocked by project guard: $cmd" >&2
  exit 2
fi
exit 0
```

More hook ideas:

| Event | Hook | Benefit |
| --- | --- | --- |
| After a file edit | Run the formatter on that file | Consistent style without asking |
| Before a shell command | Block dangerous patterns | Safety net |
| When the agent finishes | Run tests and report failures back | The agent cannot "finish" with red tests |
| On notification | Send a desktop notification | You can step away while it works |

Gemini CLI and Codex CLI also support hooks; see `/hooks` in Gemini CLI and the Codex configuration docs.

---

## Shell Tools That Make Agents Better

Agents use your shell. Faster, clearer tools mean better results and less wasted context.

| Tool | Why agents benefit |
| --- | --- |
| [ripgrep (`rg`)](https://github.com/BurntSushi/ripgrep) | Fast code search that respects `.gitignore` |
| [fd](https://github.com/sharkdp/fd) | Simple, fast file finding |
| [jq](https://jqlang.org/) | Slice JSON output instead of dumping it into context |
| [GitHub CLI (`gh`)](https://cli.github.com/) | Read issues and pull requests, check CI, open pull requests |
| [fzf](https://github.com/junegunn/fzf) | For you: pick files and sessions quickly |
| [direnv](https://direnv.net/) | Per-project environment variables without global pollution |

Also helpful: a `Makefile` or `package.json` scripts with obvious names (`test`, `lint`, `typecheck`, `dev`). Agents find and use them reliably, and so do new teammates.

Output tips:

- Make test commands quiet on success and loud on failure (for example a reporter that prints only failures).
- Add a `--json` or summary option to your own scripts so agents can parse results.
- Cap noisy output: `npm test 2>&1 | tail -n 80` in instructions keeps logs from flooding context.

---

## Cost and Usage Control

- **Pick the model per task.** Use a smaller, faster model for simple edits and exploration; switch to a stronger model for hard debugging or design (`/model` in all four tools, or `--model` / `-m` flags).
- **Short sessions are cheaper sessions.** Long histories are re-sent with every turn.
- **Watch the meters.** `/usage` (Claude Code), `/status` (Codex CLI), `/stats` (Gemini CLI).
- **Cap unattended runs** with turn limits, budgets and timeouts.
- **Cache-friendly habits:** stable instruction files and stable early context help providers reuse cached prompts.
- **Local models** through OpenCode (or other tools that support them) cost nothing per token but are usually weaker at long agentic tasks; test on your own work.

---

## Slash Command Cheat Sheet

Common in-session commands. Availability varies by version; type `/` to see the current list.

| Purpose | Claude Code | Codex CLI | Gemini CLI | OpenCode |
| --- | --- | --- | --- | --- |
| Help or command list | `/help` | type `/` | `/help` | type `/` |
| Create instruction file | `/init` | `/init` | `/init` | see rules docs |
| Clear or new conversation | `/clear` | `/new` | `/clear` | `/new` |
| Compress history | `/compact` | `/compact` | `/compress` | automatic compaction |
| Switch model | `/model` | `/model` | `/model` | `/models` |
| Permissions | `/permissions` | `/permissions` | `/permissions` | config file |
| MCP status | `/mcp` | `/mcp` | `/mcp` | config file |
| Resume a session | `/resume` | `codex resume` | `/resume` | `/sessions` |
| Undo or rewind | `/rewind` | git | `/rewind` or `/restore` | `/undo` |
| Usage and stats | `/usage` or `/context` | `/status` | `/stats` | in the TUI |
| Review changes | ask, or a review skill | `/review`, `/diff` | ask | ask |
| Memory and instructions | `/memory` | edit `AGENTS.md` | `/memory` | edit `AGENTS.md` |

Keyboard habits worth learning in Claude Code: **Shift+Tab** cycles permission modes, **Esc** interrupts the current action so you can redirect it.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Agent ignores your conventions | Instruction file missing, too long or vague | Add exact commands and checkable rules; trim the rest |
| Agent keeps "fixing" by editing tests | No rule against it | Say "Do not modify tests unless I ask" in the prompt and instruction file |
| Quality drops late in a session | Context full of old attempts | Save notes to a file, `/clear`, restart with a focused prompt |
| Agent loops on the same failing approach | Missing information | Stop it, give the actual error output, or ask for three alternative hypotheses |
| Huge, unfocused diffs | Task too big | Split into steps; ask for a plan; limit to a directory |
| Commands hang | Interactive prompts (pagers, `git` editors, watch mode) | Use non-interactive flags: `--no-pager`, `CI=1`, `--run` for test runners |
| MCP tool not available | Server failed to start or auth expired | Check `/mcp`; run the server command manually to see errors |
| Agent can't find the test command | Not documented | Add it to the instruction file and `package.json` or `Makefile` |
| Different results between team members | Personal settings differ | Commit shared settings and instruction files; keep personal ones local |

---

## Anti-Patterns

- **"Build me the whole app"** in one prompt. Agents are best at well-scoped tasks with a clear check.
- **Approving everything without reading.** You will eventually approve something destructive.
- **Fighting in one long session.** Restart with what you learned instead.
- **No tests, no types, no linter.** Without objective checks, the agent cannot tell whether it succeeded, and neither can you.
- **Copying secrets into prompts.** Prompts may be logged by tools and providers.
- **Letting the agent commit and push unattended** to shared branches.
- **Mega instruction files** with every rule anyone ever thought of. Keep them short and true.
- **Ignoring the agent's questions.** If it asks, the task was ambiguous; answer properly.

---

## Which Agent Should I Use?

They overlap heavily, and switching is cheap if you keep instructions in `AGENTS.md`. Things to compare on your own codebase:

| Question | What to test |
| --- | --- |
| Which models do you have access to and trust? | Each tool works best with its own provider's models; OpenCode supports many providers |
| How strict are your security needs? | Sandboxing options, permission rules, enterprise settings, where data is sent |
| Do you need CI integration? | Official GitHub Actions and headless flags |
| Do you want extensibility? | Hooks, MCP, skills, plugins, sub-agents |
| What does it cost for your usage pattern? | Plans versus pay-as-you-go; test with a week of real work |

Run the same three real tasks from your backlog through two tools and compare diffs, time and cost. That beats any benchmark.

Other open-source terminal agents worth knowing: [Aider](https://github.com/Aider-AI/aider), [OpenHands](https://github.com/All-Hands-AI/OpenHands), [Qwen Code](https://github.com/QwenLM/qwen-code), and the VS Code-based [Cline](https://github.com/cline/cline).

---

## FAQ

**What is a terminal AI coding agent?**
A program that runs in your terminal, reads your codebase, runs commands and edits files to complete tasks you describe in natural language, asking for approval according to rules you set.

**Is it safe to let an AI agent run commands on my computer?**
It can be, with guardrails: approval prompts or sandboxes, denied access to secrets, a clean git tree, and no unattended pushes or deploys. Full autonomy belongs in a container or VM.

**What is the difference between CLAUDE.md and AGENTS.md?**
Both are project instruction files loaded into the agent's context. `CLAUDE.md` is Claude Code's file; `AGENTS.md` is an open convention used by Codex CLI, OpenCode and many others. Many teams keep one source of truth and reference it from the other.

**Can I use these agents with local models?**
OpenCode supports many providers, including local ones. Results with local models vary a lot on long, multi-step tasks.

**How do I stop the agent from editing tests to make them pass?**
Say so explicitly in the prompt and the instruction file, deny edits to the tests directory for that task, and review diffs to test files with extra care.

**Should I use these in CI?**
Yes for read-only or low-risk tasks (reviews, summaries, lint fixes on a branch) with minimal permissions. Be careful with untrusted inputs such as pull requests from forks.

**How do I make the agent follow our code style?**
Automate it: formatter and linter commands in the instruction file, plus a hook or a finishing step that runs them.

**Why does the agent get worse in long sessions?**
Its context fills with stale information and failed attempts. Compact or start fresh, and keep durable notes in files.

---

## Where to Go Next

- Read each tool's own best-practice guide: [Claude Code best practices](https://code.claude.com/docs/en/best-practices), [Codex non-interactive mode](https://learn.chatgpt.com/docs/non-interactive-mode), [Gemini CLI docs](https://geminicli.com/docs/), [OpenCode docs](https://opencode.ai/docs).
- Write your team's `AGENTS.md` this week and measure how often you correct the agent before and after.
- Add one hook that runs your formatter or tests automatically.
- Try one headless task in CI (for example a first-pass review comment) with read-only permissions.
- Learn how agents work inside by building a tiny one: a model call, a loop and three tools.

---

## Contributing

Pull requests are welcome. Please keep entries accurate:

- Every command and flag must be checked against the tool's current official docs; mention the version if behavior changed recently.
- Keep this a one-page guide: prefer tightening existing sections over adding new ones.
- No affiliate links, no unverifiable claims about which tool is "best".

## License

This guide is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE). Product names belong to their owners; this guide is independent and not affiliated with any of the tools described.

If this helped you, a star helps others find it.

## More free resources
Part of the [Ralpberry Labs](https://github.com/Ralpberry-Labs) open-source collection. See also [Top 100 Open Source](https://github.com/Ralpberry-Labs/top-100-oss).
