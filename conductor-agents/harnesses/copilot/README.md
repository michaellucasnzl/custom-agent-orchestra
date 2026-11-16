# Copilot harness

Ten custom agents for GitHub Copilot in VS Code and Visual Studio, coordinated by the Conductor.
The lifecycle matches the OpenCode harness exactly: discovery → plan → **mandatory plan-approval
gate** → implementation phases → one end-of-task verification gate → one end-of-task review gate
→ conditional security audit → summary.

## Install

Workspace (run from the target repo root; the `/.` form avoids nesting `.github/.github` when the directory already exists):

```bash
cp -r harnesses/copilot/.github/. .github/
```

Then merge `harnesses/copilot/.vscode/settings.json` into your own `.vscode/settings.json` rather than overwriting it.

User scope (all projects): copy `.github/agents/*.agent.md` to `~/.copilot/agents/`
(VS Code) or `%USERPROFILE%\.github\agents\` (Visual Studio).

Reload the window, then pick **Conductor** in the agent picker. Every other agent is
subagent-only except Debugger, Security Auditor, and Scribe, which stay user-invocable.

## Default agent

`.vscode/settings.json` sets `"chat.newSession.defaultMode": "conductor"` so new VS Code chat
sessions start in the orchestrator. Visual Studio has no equivalent setting — select
Conductor once from the agent picker; the choice is remembered per workspace.

## Project commands

The agents carry no project-specific commands. Add a section like this to the target repo's
`.github/copilot-instructions.md` (or `AGENTS.md`); the Verifier reads it:

```markdown
## Build & test commands
- Lint: `npm run lint`
- Build: `npm run build`
- Unit tests: `npm test`; single file: `npm test -- <path>`
- E2E (only when UI, routes, or an API contract change): `npm run e2e -- --reporter=line`
```

Set `CI=true` as an environment variable. Agents do not prefix commands with it, which keeps
commands portable to PowerShell and matchable by terminal auto-approve rules.

## Fewer permission prompts

Prompts come from terminal commands, file access outside approved scopes, and web fetches.
Options, in order of increasing autonomy:

1. **Terminal rules.** Put these in **User** settings; workspace terminal rules are not copied
   to Copilot harness sessions. A `false` rule only forces a prompt, it does not block, and
   Allow all skips it.

   ```jsonc
   {
     "chat.tools.terminal.autoApprove": {
       "/^git (status|diff|log|show)\\b/": true,
       "/^npm (run )?(lint|build|test|e2e)\\b/": true,
       "/^dotnet (build|test|format)\\b/": true
     },
     "chat.tools.edits.autoApprove": { "**/.env*": false, "**/*.pem": false }
   }
   ```

2. **Assisted permissions** (permissions picker). An LLM judge approves routine calls and asks
   only about risky ones.
3. **Allow all** (permissions picker, or `/yolo` for one session). No prompts. Pair it with the
   sandbox:

   ```jsonc
   {
     "chat.agent.sandbox.enabled": "on",
     "chat.agent.sandbox.allowUnsandboxedCommands": false
   }
   ```

   The sandbox gives terminal commands read/write access to the working directory and confines
   everything else. It does not cover built-in file tools, which are limited to the workspace.
   Windows sandboxing is experimental and needs Windows 11 25H2 build 26200.9550+ (KB5124010)
   or 26H1 build 28000.3086+ (KB5124006). Run `/sandbox policy` in a session to see what is
   actually enforced. For stronger isolation use a worktree session (Agents window), a Dev
   Container, or a cloud session.

The agents' "never commit" and "read-only" rules are prompt text only, not enforced. Under Allow
all, nothing technically stops an agent from committing; review the diff before you commit.

## Models

Each agent pins a Copilot model in its frontmatter, mapped to the tier its OpenCode
counterpart used (OpenAI/Anthropic only, so no Gemini, Kimi, Grok, or BYOK providers):

| Tier | OpenCode model it replaces | Copilot model | Agents |
|---|---|---|---|
| High-cost | `kimi-k3.1-pro` | `Claude Opus 5.5 (copilot)` | Architect, Security Auditor |
| Mid-tier | `glm-5.2`, `glm-5.3` | `Claude Sonnet 5.5 (copilot)` | Conductor, Reviewer, Debugger |
| Fast/cheap | `deepseek-v4.1-flash*`, `glm-5.3-flash` | `Claude Haiku 5.5 (copilot)` | Scout, Image Reader, Implementer, Verifier, Scribe |

Model names are in the `Display Name (vendor)` form Copilot uses for agent frontmatter.
Nothing else needs configuring — these ship with Copilot, so no BYOK setup is required.

Two notes:

- These are the newest GA Claude models at the time of writing. Copilot retires models on a
  rolling basis (Claude Opus 5, Claude Opus 4.8, and GPT-5.6 Terra are deprecated from
  16 November 2026), so if a model disappears from your picker, update the `model:` line in
  the affected files.
- `Claude Haiku 5.5` is used for the Image Reader because it accepts image input. If you swap
  that agent to a text-only model, image reads will fail — the agent reports this rather than
  guessing from filenames.

To rebalance cost, change a single agent's `model:` line, or delete it so the agent inherits
whatever model is selected in the picker. OpenAI equivalents by tier are
`GPT-6.1 Sol` (high), `GPT-6 Sol` (mid), and `GPT-5.6 Luna` (fast).

## Behaviour notes specific to this harness

- **No background subagents.** Copilot returns sub-agent results inside the same turn.
  The Conductor therefore batches independent invocations in a single turn (up to 3) instead
  of `background: true`, and never batches dependent work.
- **Plan approval is a real stop.** The Conductor waits for an explicit approval message
  before any implementation phase runs.
- **Tool boundaries come from `tools:`** in each agent file: Scout/Architect are read-only
  (Scout has no web access), Implementer/Debugger can edit and run terminals, Verifier is
  execute-only, Reviewer and Security Auditor are read-only with terminal inspection, Scribe
  can edit documentation.
- **Three tiers.** Trivial (one file, inline plan, one approval), fast path (at most two files,
  short plan file), and the full Scout/Architect pipeline. The Conductor picks the lightest
  tier that applies.
- **Implementer runs only its own new tests.** The full build, suite, and E2E run once in the
  Verifier's end-of-task gate.
- **Model tiers are per-file**, not global: change one agent's `model:` line to move it to a
  stronger or cheaper Copilot model without touching the others.
