<!--
  AGENTS.template.md — Portable, tool-agnostic multi-agent guide.

  HOW TO USE
  1. Copy this file into your repository root.
  2. Rename it to  AGENTS.md  (the standard filename that agents auto-read).
  3. Find & replace every {{PLACEHOLDER}} with your project's real values.
  4. Delete the roles/sections you don't need. Keep it under ~500 lines.
  5. (Claude Code only) Also mirror section 4 into .claude/agents/*.md so the
     read-only roles get HARD tool restriction — see section 10.

  WHY AGENTS.md: it is the cross-tool standard (stewarded by the Linux
  Foundation's Agentic AI Foundation) read natively by OpenAI Codex, GitHub
  Copilot, Cursor, Windsurf, Gemini CLI, Google Jules, Aider, Zed and 30+ more.
  Plain Markdown — headings are parsed as context, not executed.
-->

# AGENTS.md — {{PROJECT_NAME}}

> Portable agent operating manual. Any AI coding agent (Copilot, Codex/OpenAI,
> Cursor, Claude, Antigravity, …) should read this file before doing work in
> this repo and follow the roles, workflow, and boundaries below.

## 1. Project overview

{{One short paragraph: what this project is, who uses it, what it must never get wrong.}}

**Repos in this workspace** (delete if single-repo):

| Repo | Purpose | Agent prefix |
|------|---------|--------------|
| `{{repo-a}}` | {{backend / provider}} | `{{a}}` |
| `{{repo-b}}` | {{frontend / consumer}} | `{{b}}` |

## 2. Stack & commands

- **Stack:** {{language + framework + db, e.g. Node/Express + React + Postgres}}
- **Install:** `{{npm install}}`
- **Dev server:** `{{npm run dev}}`
- **Test:** `{{npm test}}`
- **Typecheck / lint:** `{{npm run lint}}`
- **Build:** `{{npm run build}}`

> Always run typecheck/test/lint on touched files **before** claiming a task is done (see section 8).

## 3. Core principles (do not skip)

1. **One agent per responsibility, not per task.** Each role has a narrow, fixed job and a matching permission level. Don't let one agent do everything.
2. **Read-only roles cannot write.** Locator, reviewer, architecture, and design roles only read — never `Edit`/`Write`/state-changing commands. (Enforce structurally where the tool allows — see section 10.)
3. **Mandatory review loop, not a suggestion.** The reviewer returns exactly `APPROVED` or `CHANGES_REQUESTED`. Any bug/blocker/major ⇒ `CHANGES_REQUESTED`. The dev role loops fix → re-review until `APPROVED`. Never "good enough for now."
4. **Knowledge gate before any work.** Every role reads the fixed doc set in section 7 first, so agents stay grounded in current conventions instead of inventing new ones.
5. **Per-repo scope lock.** Make a repo's changes **inside that repo only**. Never edit across sibling repos in a single pass.
6. **Contract-first for cross-repo features.** If a UI needs new/changed API data, land or explicitly confirm the API contract first, then wire the consumer.

## 4. Agent roles

Adopt only the rows you need. "Writes?" = whether the role may modify files.

| Role | Level | Writes? | Responsibility |
|------|-------|---------|----------------|
| `{{prefix}}-locator` | fast | ❌ read-only | Explore structure; report exact `file:line` targets + reference patterns. Never implements. |
| `{{prefix}}-uxui` *(UI only)* | strong | ❌ read-only | Design plan: flows, states, screen/component breakdown, mapped to existing tokens/components. Calls locator first. |
| `{{prefix}}-dev` | mid | ✅ code | Plans (files + order + patterns to reuse), then implements minimal diffs matching existing style. Always hands off to reviewer. |
| `{{prefix}}-backend` *(data-heavy)* | mid | ✅ code | Endpoints/services/business logic. On any logic change, hands off to tester **before** reviewer. Runs migrations right after schema changes. |
| `{{prefix}}-db-architecture` *(data-heavy)* | strong | ❌ read-only | Schema, migrations, indexes, relations, query performance — advisory only. |
| `{{prefix}}-tester` *(data-heavy)* | mid | ✅ tests only | Writes/runs tests for logic changes. **Cannot edit source** — reports `file:line` + reason back to dev/backend instead. |
| `{{prefix}}-reviewer` | strong | ❌ read-only (+ diff) | Checklist review: correctness, types, conventions, regressions, security. Ends with `APPROVED` or `CHANGES_REQUESTED`. |
| `orchestrator` *(multi-repo)* | strong | ❌ docs only | Classifies request → routes to the right repo's roles → sequences contract-first work. Never edits source/config. |

## 5. Workflow chains

| Task type | Chain |
|-----------|-------|
| New UI / redesign | `{{prefix}}-uxui` → `{{prefix}}-dev` → `{{prefix}}-reviewer` |
| Feature / bug fix (frontend) | `{{prefix}}-locator` → `{{prefix}}-dev` → `{{prefix}}-reviewer` |
| Feature / bug fix (backend) | `{{prefix}}-locator` → `{{prefix}}-backend` → **`{{prefix}}-tester` (if logic changed)** → `{{prefix}}-reviewer` |
| Schema change | `{{prefix}}-db-architecture` → `{{prefix}}-backend` → `{{prefix}}-tester` → `{{prefix}}-reviewer` |
| Cross-repo feature | `orchestrator` → backend contract first → then frontend consumer |
| Explore only | `{{prefix}}-locator` |
| Review only | `{{prefix}}-reviewer` |

## 6. Review loop rules

- Reviewer verdict is **exactly one of**: `APPROVED` | `CHANGES_REQUESTED`.
- **Any bug / blocker / major issue ⇒ `CHANGES_REQUESTED`.** Never approve known-broken work.
- On `CHANGES_REQUESTED`: dev fixes only what's listed → re-runs tester if logic was touched again → re-review. Repeat until `APPROVED`.
- If genuinely blocked, say so explicitly — never claim done.

## 7. Knowledge gate (read before working)

Every role reads these first and lists what it consulted in its output:

1. {{always-read overview, e.g. this AGENTS.md + README}}
2. {{spec / architecture docs, e.g. docs/spec-*.md}}
3. {{stack conventions, e.g. STACK.md / design-system notes}}
4. {{role-specific docs}}

## 8. Boundaries — never do

- ❌ Edit files across sibling repos in a single pass (scope lock).
- ❌ Let a read-only role Write/Edit or run state-changing commands.
- ❌ Let the tester edit source; let the orchestrator edit source/config.
- ❌ Merge/claim "done" with failing tests, type errors, or lint errors.
- ❌ Commit secrets or hardcode credentials.
- ❌ {{domain rule, e.g. use floats for money / skip idempotency on payments}}.

## 9. Verification (definition of done)

Before a task is "done", the acting agent must:

1. Run `{{typecheck}}` and `{{test}}` and `{{lint}}` on touched files — all pass.
2. Confirm the change matches the plan and existing conventions.
3. Hand to reviewer; reach `APPROVED`.

## 10. How each tool consumes this file

| Tool | What it reads | Multi-agent support |
|------|---------------|---------------------|
| **Claude Code** | this `AGENTS.md` **+** `.claude/agents/*.md` | Native subagents with **hard `tools:` restriction** — mirror section 4 here to get read-only enforced structurally, not just by prompt. |
| **Cursor** | `AGENTS.md` + `.cursor/rules/*.mdc` | Custom modes/rules — roles become prompt-level guidance (no hard tool gate). |
| **GitHub Copilot** | `AGENTS.md` + `.github/copilot-instructions.md` / chat modes | Chat modes per role; restriction is prompt-level. |
| **OpenAI Codex** | `AGENTS.md` (native, originated here) | Single agent loop; encode roles as instructions. |
| **Antigravity / Gemini CLI / Windsurf / Jules** | `AGENTS.md` (native) | Own agent manager; roles as instructions. |

> Portable across all tools: the **principles, roles, workflow, review loop, boundaries**.
> Claude-Code-only: the **structural tool restriction** (read-only agents that *cannot* edit). Everywhere else it's a prompt-level rule — keep the boundaries in section 8 explicit so it still holds.

## 11. Output formats (paste into role prompts)

**Locator**

```
## Summary — [what was asked, what was found]
## Files to edit — `path` — [why]
## Reference files — `path` — [pattern to copy]
## Dependencies / routing / data shapes
## Watch out for — [conventions, gotchas]
```

**Reviewer**

```
## Verdict: APPROVED | CHANGES_REQUESTED
### Critical (must fix)   <- only on CHANGES_REQUESTED
- `path:line` — [issue] → [fix]
### Warning / Suggestion (optional)
### Verified              <- only on APPROVED — what was checked & passed
```

## 12. Adaptation checklist

- [ ] Renamed to `AGENTS.md` at repo root.
- [ ] Filled every `{{PLACEHOLDER}}`.
- [ ] Picked repo shape: single-repo (drop orchestrator + repo table) vs multi-repo.
- [ ] Chose a short unique prefix per repo so role names don't collide.
- [ ] Kept read-only roles genuinely restricted (structural on Claude Code; explicit boundaries elsewhere).
- [ ] Wired the knowledge gate to docs that already exist — didn't invent a new doc system.
- [ ] File is under ~500 lines; sub-directory `AGENTS.md` files added for scoped areas if needed.
