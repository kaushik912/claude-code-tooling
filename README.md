# claude-code-tooling

Tools and utilities built around [Claude Code](https://claude.com/claude-code) —
CLI helpers, orchestration scripts, and hooks. Each subdirectory is
self-contained; clone this repo and `cd` into the one you need.

## Projects

| Project | What it does |
|---|---|
| [batch-utils](batch-utils/) | Batch source files into one markdown document and back |
| [claude_orchestrator](claude_orchestrator/) | Headless batch runner for `claude` CLI prompts and workflows |
| [my-claude-hooks](my-claude-hooks/) | Example lifecycle hooks: audit log, Slack session summary |
| [mcp-init](mcp-init/) | Picks and installs MCP servers into a project from a registry |
| [linux_utils](linux_utils/) | Scripts for local git repos, Maven builds and dev tasks |
| [agent-testing](agent-testing/) | Spring Boot sandbox for testing agent workflows |
| [tmux-claude](tmux-claude/) | Parallel bug fixing with git worktrees and tmux |
| [herdr_demo](herdr_demo/) | Learning the Herdr terminal multiplexer on a small full-stack app |
| [debugging-ideas](debugging-ideas/) | Notes on DebugMCP setup |
| [prod-grade-skills-demo](prod-grade-skills-demo/) | Spec-driven skills demo: promo codes at checkout |
| [topCLISkills](topCLISkills/) | CLI-backed skills for Jira and MySQL queries |
| [topClaudePlugins](topClaudePlugins/) | Claude Code plugins in use and how to install them |
| [topMcps](topMcps/) | Getting started with useful MCP servers |
| [caveman-testing](caveman-testing/) | Small sandbox for trying the caveman response style |

## Usage

### [batch-utils](batch-utils/)
Python scripts to batch source files into a single markdown document (for
sharing code where attachments are limited, or feeding code to an AI) and
unbatch them back to their original file structure.

```bash
cd claude-code-tooling/batch-utils
python3 batch_files.py <src-dir>
python3 unbatch_files.py <batched-file>
```

No install step — copy the two scripts into any repo, or run them from here.
See [batch-utils/README.md](batch-utils/README.md).

### [claude_orchestrator](claude_orchestrator/)
Headless runner that batches prompts through the `claude` CLI (`claude -p ...`) —
feed it a prompt file, a directory of prompts, or a JSON workflow spec. Used for
automated doc-generation via cron.

```bash
cd claude-code-tooling/claude_orchestrator
python3 -m venv .venv
.venv/bin/pip install anyio claude-code-sdk
.venv/bin/python pipeline/ai_workflow_runner.py --dir docprompts --timeout 300
```

See [claude_orchestrator/README.md](claude_orchestrator/README.md) for
architecture and the cron setup.

### [my-claude-hooks](my-claude-hooks/)
Example Claude Code lifecycle hooks: `PreToolUse` audit logging to a local
JSONL file, and a `Stop`-event Slack session summary.

```bash
cd claude-code-tooling/my-claude-hooks
python3 -m venv .venv   # scripts are pure stdlib, no dependencies to install
```

Then point a project's `.claude/settings.json` at the hook scripts here — see
[my-claude-hooks/README.md](my-claude-hooks/README.md) for the full config and
how to keep secrets (Slack webhook URL, etc.) out of version control.
