# Conductor Agents

A multi-agent orchestration pack for AI coding tools. Ten specialised agents coordinated by a Conductor through a disciplined **discovery → plan → implement → verify → review → commit** lifecycle. One pack, three harnesses.

## What This Is

Instead of one agent doing everything in a single chat session, you break work into specialised roles. Each sub-agent gets a fresh, small context window and runs on the cheapest model that does its job well. The Conductor manages the lifecycle and enforces mandatory gates — the plan must be approved before implementation starts, one verification gate (build, tests, lint, E2E) and one review gate run after all phases, and no code is committed by an agent.

## Agents at a Glance

| Agent | What it does | Tier | When it runs |
|---|---|---|---|
| **Conductor** | Orchestrates, asks clarifying questions, enforces the lifecycle | Sonnet | You invoke it at the start |
| **Scout** | Searches the codebase, finds relevant files and patterns | Haiku | Full pipeline only, during discovery |
| **Image Reader** | Reports visual facts from screenshots and exported designs (max 10 images per call) | Haiku | When a task needs image analysis |
| **Architect** | Produces a phased implementation plan (1–3 phases) | Opus | Full pipeline only, after discovery |
| **Implementer** | Writes code and tests, runs its own new tests once | Haiku | Every phase |
| **Verifier** | Runs lint, build, tests, and E2E for the affected projects | Haiku | Once at the end, plus targeted re-runs |
| **Reviewer** | Quality gate — reviews the full uncommitted diff | Sonnet | Once, after the verification gate is green |
| **Security Auditor** | Adversarial security review | Opus | Conditionally (auth, crypto, secrets, etc.) |
| **Debugger** | Root-cause analysis of test/runtime failures | Sonnet | On gate failure, or by direct invocation |
| **Scribe** | Changelogs, README updates, docstrings, task records | Haiku | When docs are needed, or by direct invocation |

The Conductor is the only agent you interact with directly. It invokes the others as needed and stops at mandatory gates for your approval.

## Choose Your Harness

| Harness | Agent directory | Requires |
|---|---|---|
| **GitHub Copilot** | `harnesses/copilot/` → `.github/agents/*.agent.md` | VS Code Insiders + Copilot subscription |
| **Claude Code** | `harnesses/claude-code/` → `.claude/agents/*.md` | Claude Code CLI + Anthropic account |
| **OpenCode** | `harnesses/opencode/` → `.opencode/agent/*.md` | OpenCode CLI + any provider |

## Installation

Pick your harness, copy its dot-directory into your project root. The `/.` form copies the contents, so it does not nest `.github/.github` when the target already exists:

**Copilot:**
```bash
cp -r harnesses/copilot/.github/. .github/
```
Then merge `harnesses/copilot/.vscode/settings.json` into your own `.vscode/settings.json` instead of overwriting it.

**Claude Code:**
```bash
cp -r harnesses/claude-code/.claude/. .claude/
```

**OpenCode:**
```bash
cp -r harnesses/opencode/.opencode/. .opencode/
cp harnesses/opencode/opencode.json opencode.json
```

Global installation (available across all projects) is also supported:

**Copilot** — copy `.github/agents/*.agent.md` to `~/.copilot/agents/` (VS Code) or `%USERPROFILE%\.github\agents\` (Visual Studio).

**Claude Code** — copy `.claude/agents/*.md` to `~/.claude/agents/` and `.claude/commands/*.md` to `~/.claude/commands/`.

**OpenCode** — copy `.opencode/agent/*.md` to `~/.config/opencode/agent/` and `opencode.json` to `~/.config/opencode/`.

## Quick Start

1. Open your project in your chosen harness.
2. Select **Conductor** as your agent.
3. Paste a task description.

**Good request:**
> Add rate limiting to the Express API. 100 requests per minute per IP, configurable via environment variable, with a 429 response when exceeded. Use the existing redis client in src/db/redis.ts. Write tests with Jest.

**Vague request (will be bounced back):**
> Add rate limiting.

The Conductor will restate the task, ask clarifying questions if anything is ambiguous and wait for answers, and otherwise proceed to discovery. You confirm scope at the plan approval gate.

The verification step needs your project's commands. Add a "Build & test commands" section to the target repo's `.github/copilot-instructions.md` or `AGENTS.md` (see the harness README for a template).

## The Workflow

```mermaid
flowchart TD
    U["User"] --> C["Conductor"]
    C --> T{"Tier?"}
    T -->|"Trivial"| IP["Inline plan"]
    T -->|"Fast path"| FP["Short plan file"]
    T -->|"Full"| S["Scout"]
    S --> A["Architect"]
    IP --> G
    FP --> G
    A --> G{"Plan approved?"}
    G -->|"No"| C
    G -->|"Yes"| I["Implementer (per phase)"]
    I --> V["Verifier gate"]
    V -->|"Failure"| D["Debugger"]
    D --> I
    V -->|"Green"| R["Reviewer"]
    R -->|"NEEDS_REVISION"| I
    R -->|"FAILED"| C
    R -->|"APPROVED"| E{"Security surface?"}
    E -->|"Yes"| SA["Security Auditor"]
    E -->|"No"| DONE["Summary + commit message"]
    SA --> DONE

    classDef opus fill:#f96,stroke:#333,color:#000
    classDef sonnet fill:#69f,stroke:#333,color:#fff
    classDef haiku fill:#9f9,stroke:#333,color:#000

    class A,SA opus
    class C,R,D sonnet
    class S,I,V haiku
```

### What happens at each step

1. **Intake** — Conductor restates your task. It asks clarifying questions only if something is ambiguous.
2. **Tier check and discovery** — Trivial tasks (one file, a few lines) get an inline plan. Small tasks (at most two files, no security surface) get a short plan file. Everything else goes through Scout, which returns relevant files, patterns, and test setup.
3. **Planning** — Architect produces a phased plan (1–3 phases, 1–3 files each). Conductor writes it to `plans/<slug>-plan.md`.
4. **Stop — you review and approve the plan.** No code is written until you say yes.
5. **For each phase:** Implementer writes the code, then the tests, runs only the tests it wrote, and lints the changed files. Conductor appends a progress note to the plan file.
6. **Verification gate** — Verifier runs lint, build, unit tests, and E2E (when relevant) for the affected projects only, stopping at the first failure. Failures go to the Debugger; up to 3 fix cycles.
7. **Review gate** — Reviewer checks the full diff against the plan and returns `APPROVED`, `NEEDS_REVISION` (with `file:line` feedback, max 2 retries), or `FAILED` (architectural problem). If the change touches auth, crypto, secrets, user input, or network boundaries, the Security Auditor runs.
8. **Completion** — Conductor presents one Conventional Commits message and a summary. You commit. Scribe runs only if changelog or documentation updates are needed.

### Review verdict flow

```mermaid
sequenceDiagram
    actor You
    participant C as Conductor
    participant I as Implementer
    participant V as Verifier
    participant R as Reviewer

    C->>I: Invoke each phase
    I->>C: Phase complete report
    C->>V: End-of-task gate
    V->>C: Gate report (green)
    C->>R: Review full diff against plan

    alt APPROVED
        R->>C: APPROVED
        C->>You: Commit message + summary
    else NEEDS_REVISION
        R->>C: NEEDS_REVISION (file:line feedback)
        C->>I: Fix these issues (max 2 retries)
        I->>C: Updated report
        C->>V: Lint + build on changed projects
        C->>R: Re-review delta only
    else FAILED
        R->>C: FAILED — architectural problem
        C->>You: Cannot proceed. Need your decision.
    end
```

### Task lifecycle states

```mermaid
stateDiagram-v2
    [*] --> Intake
    Intake --> Discovery
    Discovery --> Planning
    Planning --> AwaitingApproval
    AwaitingApproval --> Discovery: Plan rejected
    AwaitingApproval --> Implementing: Plan approved
    Implementing --> Verifying: All phases done
    Verifying --> Debugging: Gate failure
    Debugging --> Verifying: Fix proven
    Debugging --> Blocked: Architectural root cause
    Verifying --> Reviewing: Gate green
    Reviewing --> Implementing: NEEDS_REVISION
    Reviewing --> Blocked: FAILED
    Reviewing --> Complete: APPROVED
    Blocked --> AwaitingApproval: Replan
    Complete --> [*]
```

## Harness Capabilities

| Capability | Copilot | Claude Code | OpenCode |
|---|---|---|---|
| Per-agent model selection | ✅ | ✅ | ✅ |
| Tool scoping per agent | ✅ | ✅ | ✅ |
| *Enforced* read-only permissions | ❌ (prompt only) | ❌ (prompt only) | ✅ (system-level) |
| Sub-agent whitelist | ✅ (`agents:` field) | ❌ (prompt-based) | ❌ (prompt-based) |
| Handoffs with parameter templates | ✅ (supported, unused by this pack) | ❌ | ❌ |
| Temperature control per agent | ❌ | ❌ | ✅ |
| Slash commands | ❌ | ✅ | ❌ |
| Provider flexibility | ❌ (Copilot only) | ❌ (Anthropic only) | ✅ (any provider) |
| Model alias stability | ❌ (versioned strings) | ✅ (aliases) | ❌ (versioned strings) |

### Harness differences that matter

**Copilot** has the tightest orchestration control — the `agents:` field in the Conductor's frontmatter is a declarative whitelist of which sub-agents it can invoke. The `handoffs` field also exists for structured delegation with parameter templates, but this pack does not use it.

**Claude Code** has drift-free model selection — `opus`/`sonnet`/`haiku` aliases always resolve to the current model, no manual updates needed. Also includes slash commands: `/orchestrate` to kick off the Conductor lifecycle and `/audit` for standalone security audits.

**OpenCode** is the only harness where read-only agents are structurally prevented from writing. The `permission` block on Scout, Architect, Reviewer, and Security Auditor sets `edit: deny` and `bash: deny` — the prompt cannot override it. Also supports per-agent providers, so you can run Scout and Scribe on local or budget models while Architect remains on Opus.

## Model Selection

Each agent is assigned a model tier matched to its job. The tier table for each harness is in its own README (for Copilot, `harnesses/copilot/README.md`); change one agent's `model:` line to rebalance cost or capability.

The principle: **premium tokens on decisions, cheap tokens on execution.**

## Generated Artifacts

The Conductor writes a single file to `plans/` per task (not for trivial-tier tasks, which use an inline plan):
- `<slug>-plan.md` — the phased plan, with a `## Progress` section appended per phase and a `## Summary` section appended at completion

The Scribe may add changelog or documentation updates when invoked.

Commit these for an audit trail or gitignore them as local ephemera — your call.

## Tips

- **Keep phases to 1–3 files.** Larger phases cause context pollution and increase revision rates.
- **Read the plan before approving it.** The Architect makes good plans but can't read your mind on product decisions.
- **Prefer one phase.** Extra phases add orchestration overhead; the Architect splits only for real ordering dependencies or more than ~3 files.
- **Don't skip the stop points.** They prevent compounding errors and uncontrolled token spend.
- **Answer clarifying questions.** Ambiguity wastes tokens on downstream agents.
- **Use the Security Auditor directly** for audits of legacy code, not just new changes.

## License

MIT — see [LICENSE](LICENSE).
