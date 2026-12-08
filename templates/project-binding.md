# Project Binding Template

Copy this block into your coordinator bot's `MEMORY.md`, `SOUL.md`, or project instructions, and replace all `<...>` placeholders with your project's actual values.

```markdown
## Co-Work Project Binding (architect-claude-cowork)

- **Project Name**: `<project-name>`
- **Local Repo Path**: `<absolute-path-to-repo>` (e.g., `/Users/alice/Projects/my-app` or `C:/Projects/my-app`)
- **GitHub / GitLab Repo**: `<owner/repo>`
- **Orca Repo Selector**: `<orca-repo-name>`
- **Coordinator Role**: Architect + Project Leader (low-quota model; delegates heavy code & dual review to Claude Code).
- **Worker Pool (Claude Code)**:
  - Hard tasks (design, parsers, migrations, core state): `--agent claude --model claude-opus-5-5 --effort medium`
  - Standard tasks (features, code review, UX review): `--agent claude --model claude-sonnet-5-5 --effort high`
  - Escalation (only with explicit owner approval): `--agent claude --model claude-fable-5-2 --effort medium`
- **Build & Test Commands**:
  - Typecheck: `<e.g., npx tsc --noEmit>`
  - Test: `<e.g., npm test>`
  - Build: `<e.g., npm run build>`
- **Local App Start Command (for UX QA)**: `<e.g., <ISOLATION_ENV>=<temp-home> npm run start -- --no-open --port <port> <temp-data>>`
- **Real User Config File to Protect**: `<e.g., ~/.config/my-app/config.json>` (verify mtime/SHA-256 unchanged after every run)
- **Mock / Trial Mode**: `<how to run without real paid API calls>`
- **UX Surface**: `<web-desktop+mobile | web-desktop | cli | api-only>` (skip Gate B if `api-only`)
- **Primary Language for Owner Reports**: `<e.g., English / Traditional Chinese>`
- **Adaptation & Overrides (Optional — for specialized bots)**:
  - `<e.g., Role scope: QA-only / Reviewer-only / Infra-ops — skips Stage 1 & 2 feature delivery>`
  - `<e.g., Worker pool override: uses alternative agent/model flags per owner instruction>`
  - `<e.g., Team rules precedence: local team-rules doc overrides default merge/review flow>`
```
