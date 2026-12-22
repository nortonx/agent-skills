# agent-skills

Re-prompting code reviews, commit formats, security audits, and test rules in every session wastes time and drifts across projects. `agent-skills` packages those workflows as reusable **skills** (slash-command `SKILL.md` prompts following the open Agent Skills format) and **subagents** (specialized persona prompts for Claude Code). They run on Claude Code, GitHub Copilot CLI, Cursor, Gemini CLI, Antigravity, and other Agent Skills adopters.

18 skills, 10 agents, a dependency-light setup script. No npm install, no postinstall hooks, no settings rewriting.

## Install

Install all 18 skills globally without cloning using `skills` (the Agent Skills package CLI):

```bash
npx skills add nortonx/agent-skills -g
```

To install both skills and Claude Code subagents, clone the repository and run `./setup.sh` on macOS/Linux/WSL2 or `setup.cmd` on Windows.

## Standout Skills

Start with these three before browsing the full catalog:

| Skill | Command | What it does |
|---|---|---|
| `fanout-review` | `/fanout-review` | Runs 6 parallel review perspectives (security, breaking changes, performance, tests, DRY/SOLID, readability) and emits a PR-ready `BLOCK`, `NEEDS DISCUSSION`, or `CLEAR` merge gate. |
| `deslop` | `/deslop` | Diffs the branch against `main` and strips AI-generated code slop (redundant comments, unnecessary `try/catch` guards, `any` casts, inline Python imports) without changing behavior. |
| `fix-security-audit` | `/fix-security-audit` | Detects `npm`, `pnpm`, `yarn`, `bun`, or `deno`, backs up lockfiles to `.bak`, applies least-invasive fixes first, re-audits after each change, and rolls back if lint, format, or tests fail. |

## Example

Run `/fanout-review` on a feature branch before opening a PR. Six parallel review perspectives check security, breaking changes, performance, tests, DRY/SOLID, and readability, then emit a PR-ready verdict:

```markdown
## 🚫 Merge gate: BLOCK
> Missing test coverage for authentication changes and one critical security finding.

## Risk profile
- **Dispatched**: 6 of 6 returned (security ✓, performance ✓, breaking-change ✓, test ✓, readability ✓, dry-solid ✓)
- **Diff size**: `4 files`, `+142 / −18 LOC`
- **Deterministic blockers**:
  - 🚫 Non-test files changed with no test file in diff

## Findings
### 🔴 Critical
#### Security
- 🔴 _Critical_: **`src/auth/token.ts:42-58`**: JWT signature is decoded without verifying `iss` and `aud`
  - **Why it matters**: Tokens issued for other tenants or apps pass authentication.
  - **Suggested fix**: Pass expected `issuer` and `audience` options to `jwtVerify()`.
```

## Requirements

- One or more supported tools: Claude Code, GitHub Copilot CLI, Cursor, Gemini CLI / Antigravity, or other Agent Skills adopters.
- `git` (recommended)
- Keep the cloned repo where it is: skills are **symlinked**, not copied.

## Skills Catalog

This table is checked against `skills/` in CI.

| Skill | Command | Arguments | Description |
|---|---|---|---|
| `check-dry` | `/check-dry` | `[branch \| <path>]` | Detect DRY violations and recommend refactoring strategies. |
| `check-tests` | `/check-tests` | `[<file-or-module>]` | Check test coverage and missing test cases for changes on the current branch. |
| `create-commit-message` | `/create-commit-message` | None | Produce a single ready-to-paste conventional commit message from current git changes. |
| `create-unit-tests` | `/create-unit-tests` | `[<file-path \| directory \| module>]` | Write unit tests for branch changes or scoped target following best practices. |
| `deslop` | `/deslop` | None | Remove AI-generated code slop (extra comments, defensive checks, `any` casts) from the branch diff. |
| `deslop-prose` | `/deslop-prose` | `<file>` | Review a prose draft before delivery: strip AI slop, gloss jargon, convert parallel structure to tables. |
| `fanout-review` | `/fanout-review` | None | Multi-perspective code review with breaking-change detection, deterministic merge gate, and questions for the dev. |
| `fix-security-audit` | `/fix-security-audit` | `[<path-to-project>]` | Audit dependencies and fix vulnerabilities safely, least-invasive first, with automatic rollback backups. |
| `framework-upgrade-guide` | `/framework-upgrade-guide` | `[<path-to-repo-or-package.json>]` | Stepwise major-by-major upgrade guide for TypeScript/Node projects (Angular, React, Vue). |
| `generate-adr` | `/generate-adr` | `<decision title>` | Scaffold an Architecture Decision Record (Nygard format) in `docs/adr/` with auto-numbering and lifecycle tracking. |
| `learn` | `/learn` | `<concept>` | Learn and understand a concept in depth across multiple progressive depths. |
| `optimize` | `/optimize` | `[branch \| backend \| frontend \| <path>]` | Analyze code for performance bottlenecks and recommend optimizations. Supports Vue SFCs. |
| `pr-description` | `/pr-description` | `[<base-branch>]` | Generate pull request description from commits, diff, and inferred test steps. |
| `resolve-merge-conflicts` | `/resolve-merge-conflicts` | None | Resolve conflicts from a halted merge, rebase, or cherry-pick by reconciling the intent of both sides. |
| `security-check` | `/security-check` | `[<path>]` | Audit code against the OWASP Top 10 and report findings with severity, location, proof of concept, and fix. |
| `ship-it` | `/ship-it` | `[<branch-name-or-card>]` | Branch (if needed), commit, and push current changes to remote in one step. |
| `takeaways` | `/takeaways` | `<url \| text>` | Extract conclusions and key takeaways from video transcripts, articles, or posts with a direct final verdict. |
| `update-claude-md` | `/update-claude-md` | `[<path-to-CLAUDE.md>]` | Update the project CLAUDE.md with conventions and patterns discovered in recent changes. |

## Subagents (Claude Code)

| Agent | Invocation | Role / Focus |
|---|---|---|
| `communication-excellence-coach` | `@communication-excellence-coach` | Review communication drafts, email refinement, and difficult conversation prep. |
| `debugger` | `@debugger` | Deep debugging specialist for complex runtime errors and test failures. |
| `doc-writer` | `@doc-writer` | Documentation expert creating developer and architecture docs. |
| `mermaid-diagram-specialist` | `@mermaid-diagram-specialist` | Specialist for creating flowcharts, sequence diagrams, and architecture maps. |
| `performance-optimizer` | `@performance-optimizer` | Performance engineering expert eliminating algorithmic and memory bottlenecks. |
| `refactoring-expert` | `@refactoring-expert` | Refactoring specialist improving code quality without changing behavior. |
| `security-auditor` | `@security-auditor` | Security reviewer auditing against OWASP Top 10 and vulnerability patterns. |
| `system-architect` | `@system-architect` | System design expert for scalable architecture and modular boundaries. |
| `test-automator` | `@test-automator` | Testing specialist ensuring thorough critical path test coverage. |
| `ui-ux-designer` | `@ui-ux-designer` | UI/UX critic and advisor providing research-backed interface feedback. |

## Uninstall

The repository provides automated scripts to completely remove all installed skills and restore any backups.

- **macOS / Linux / WSL2**: Run `./uninstall.sh`
- **Windows**: Run `uninstall.cmd`

The uninstall scripts only remove skills currently in `skills/`. Skills dropped in later releases (`check-dx`, `generate-spec`, `plan-or-execute`, `smart-fix`) must be removed manually from `~/.claude/skills/` and `~/.agents/skills/`.

## License

[MIT](LICENSE)
