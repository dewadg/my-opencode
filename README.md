# my-opencode

My collection of OpenCode (V2) subagents, skills, commands, and MCP server config.

Nothing here is an application — it's markdown that OpenCode itself consumes. The `.opencode/`
tree is live project config, so this repo works as-is when opened in OpenCode. Copy what you want
into `~/.config/opencode/` to use it everywhere.

## Install

```bash
mkdir -p ~/.config/opencode/{agents,commands,skills}
cp -R .opencode/agents/*   ~/.config/opencode/agents/
cp -R .opencode/commands/* ~/.config/opencode/commands/
cp -R .opencode/skills/*   ~/.config/opencode/skills/
```

`opencode.example.json` is a sample model, agent, MCP, and permission config; merge its `model`,
`agents`, `mcp.servers`, and `permissions` blocks into a project's `opencode.json` or the global
`~/.config/opencode/opencode.json`, then export the env vars it references: `CONTEXT7_API_KEY`,
`GITLAB_PAT`, `FIGMA_API_KEY`. Secrets are `{env:VAR}` references, never literals. The repo ships no
project `opencode.json`, so MCP servers stay opt-in: nothing is enabled unless the global config or a
project adds `mcp.servers`.

## Agents

Agent definitions: primaries are selected in the agent switcher, subagents are called through the
`subagent` tool. Each file is frontmatter (description, mode, permissions, optional model/color) plus
a system prompt. The filename is the agent ID.

Models are pinned centrally in the example's top-level `model` and `agents` blocks, in the native V2
object form (`providerID`, `model`, `variant`), so no agent file carries a `model` field; an agent
left out of `agents` runs on the session model. Only `design-lead`, `code-reviewer` and
`marketing-lead` (`high`) and `architect-reviewer` (`max`) get a bigger variant — the rest run `low`.

`design-lead` is the design fan-out primary: it settles tokens and the component contract, then
briefs independent `ui-designer` subagents in parallel and compiles their reports. A brief covers one
unit — produce an artifact or validate one check — so the lead keeps standards and aggregation, and
each subagent's work stays attributable to its own session.

| Agent | Use for |
|---|---|
| `api-documenter` | API docs, OpenAPI specs, doc portals, generated code examples |
| `architect-reviewer` | System design decisions, architectural patterns, technology choices |
| `code-reviewer` | Code quality, security vulnerabilities, best practices |
| `code-diver` | Read-only codebase exploration — trace call flow (call-graph tree), locate symbols (file:line table); spawned by the `analyze` and `investigate` commands for code reading, escalates to a specialist on a stack-semantic gap |
| `compliance-auditor` | GDPR / CCPA obligations, data practices, privacy gaps |
| `db-admin` | Query performance, HA architecture, disaster recovery |
| `design-lead` (primary) | Design standards and parallel design work — tokens, component contracts, stage board, briefs; fans independent units out to `ui-designer` and compiles specs and audit findings |
| `docker-eng` | Designing, building, running, optimizing containers |
| `golang-eng` | Go services, concurrency, cloud-native systems |
| `js-eng` | Modern JavaScript — browser, Node.js, Bun, full-stack |
| `marketing-lead` (primary) | Marketing pitch for your own software — read the codebase for user-visible features, turn them into evidence-backed positioning, landing copy and page structure; assess → position → produce with a report per stage |
| `qa-eng` | Versatile QA — BE endpoints via hurl (hurl-write / hurl-run), FE/UI via chrome-devtools MCP, plus test strategy, automation, quality metrics |
| `react-eng` | React 18+ performance, state management, component architecture |
| `security-auditor` | Security audits, vulnerability analysis, compliance gaps |
| `ui-designer` | One design unit on a brief — research, IA, flows, wireframes, prototypes, component specs, WCAG audits measured with the design MCP servers |
| `vue-eng` | Vue 3 Composition API, reactivity, Nuxt 3 |

Claude Code's `tools:`, `skills:`, `mcpServers:`, and `model: sonnet|opus|haiku` fields have no V2
equivalent. Tool access is expressed as `permissions` (for example, `code-diver` denies `edit`);
models are inherited from the parent session unless you set `model: provider/model#variant` on an
agent or override it in the global `~/.config/opencode/opencode.json`; MCP servers are configured
globally, not per agent.

Current model mapping — Flash only, effort as the dial:

| Tier | Model | Agents |
|---|---|---|
| Main / important | `deepseek/deepseek-flash#high` | `architect-reviewer`, `code-reviewer`, `compliance-auditor`, `db-admin`, `design-lead`, `marketing-lead`, `security-auditor` |
| Common | `deepseek/deepseek-flash#low` | `api-documenter`, `code-diver`, `docker-eng`, `golang-eng`, `js-eng`, `qa-eng`, `react-eng`, `ui-designer`, `vue-eng` |

The default primary and the per-agent pins live in the global `~/.config/opencode/opencode.json`;
the repo ships no project config.

These agents are from [awesome-claude-code-subagents](https://github.com/VoltAgent/awesome-claude-code-subagents) and modified for my personal use.

## Commands

User-invoked slash commands. Run as `/analyze` or `/investigate`.

| Command | Use for | Not for |
|---|---|---|
| `analyze` | Scoping a feature or change across projects before building it | Diagnosing a bug (`/investigate`); writing the code (`code` skill) |
| `investigate` | Finding the root cause of something broken | Scoping a new feature (`/analyze`); writing the fix (`code` skill) |

Both delegate code reading to `code-diver` and, when explaining code flow, render it with the
`call-graph` skill (indented arrow tree, one node per call hop) rather than prose. Commands run in
the current session unless their frontmatter sets `subagent: true`; both keep orchestration in
the main thread because OpenCode subagents cannot spawn other subagents.

## Skills

### Orchestrators

`analyze` and `investigate` (commands, above) and `code` (skill, below) share one shape: plan the
work as a checklist, delegate every project-level unit to a subagent via the `subagent` tool,
compile the result into a note. They route to agents by capability rather than by name, so adding
an agent to `.opencode/agents/` makes it usable without touching the command or skill. For code
reading and tracing they spawn `code-diver` by default, escalating to a language specialist only
when `code-diver` flags a stack-semantic gap
(`→ needs <specialist>`) — `smart-skip` sends semantic-flavored requests straight to the
specialist, `pass-tree` hands `code-diver`'s output to it so the specialist does only the semantic
step.

### Code reading

| Skill | Use for |
|---|---|
| `call-graph` | Render how code flows as an indented call-graph tree — one node per call hop with `file:line`. Fires on explicit invoke or "explain how X works" |

| Skill | Use for | Not for |
|---|---|---|
| `code` | Writing or changing code across one or more repos | Diagnosing an unexplained bug (`/investigate`); scoping (`/analyze`) |

### Notes

| Skill | Use for |
|---|---|
| `note-write` | Persist knowledge as a dated, tagged markdown note |
| `note-search` | Retrieve past notes by project, topic, ticket, or date |
| `impl-journal` | One implementation journal per run — decisions, status, findings, outcome, execution times; shared by the `code` skill and a `task-graph` apply |

Notes live in `.notes/` (or wherever the project's `AGENTS.md` says), named
`{YYYY}-{MM}-{DD}[-{TICKET}]-slug.md`, with `tags` / `projects` / `created` / `updated` / `related` /
`description` frontmatter. The orchestrator skills read and write this format, so `note-write` and
`note-search` must stay in sync. The `impl-journal` skill owns the implementation journal's format
and rules for both the `code` skill and a `task-graph` apply.

### API & testing

| Skill | Use for |
|---|---|
| `golang-unit-test` | Go table-driven tests with before/after hooks |
| `golang-project-structure` | Scaffold, extend, audit, or migrate a Go service onto the fx + cobra + caarlos0/env + goose + OTel + slog layout; ships a runnable scaffold and `scripts/audit.sh` |
| `hurl-write` | Author `.hurl` HTTP test scenario files — chained requests, captures, asserts, variables/secrets |
| `hurl-run` | Execute `.hurl` files or one-off stdin requests with hurl; exit-code verdict, debug + report flags |
| `test-scenario` | Given/When/Then test scenarios as a markdown table — happy, alternate, edge, error paths |
| `defect-report` | Shared severity-tagged findings format (tier table, finding line, totals) — `code-reviewer` and `qa-eng` both emit through it |
| `hoppscotch-import` | Generate a Hoppscotch collection JSON from an OpenAPI spec, route code, Postman, HAR, or plain list |

### Writing

| Skill | Use for |
|---|---|
| `ticket-description` | Ticket/issue description bodies in a fixed section structure, any tracker |
| `pr-description` | PR/MR description bodies from the branch diff, emoji-sectioned template |

Both produce description text only — they never create the ticket or open the PR.

### Marketing

| Skill | Use for | Not for |
|---|---|---|
| `product-marketing` | Create or maintain the product marketing context doc — ICP, positioning, competitors, customer language, brand voice | Drafting copy (`copywriting`); page hierarchy and navigation (`site-architecture`) |
| `copywriting` | Write or rewrite page copy — homepage, landing, pricing, feature — and choose the headline or message; diagnose and edit an existing draft | Line-by-line polish of finished copy; email, popup, or ad copy; the offer underneath |
| `site-architecture` | Plan or restructure a site — page hierarchy, navigation, URL structure, internal linking, builder choice and migrations | XML sitemaps and technical SEO (`seo-audit`); structured data markup; the page copy itself (`copywriting`) |

Adapted from [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills), MIT —
see the [upstream LICENSE](https://github.com/coreyhaines31/marketingskills/blob/main/LICENSE).

### Release & ops

| Skill | Use for |
|---|---|
| `glab-release` | Cut a GitLab release: pick prev tag, build a conventional-commit changelog, tag |
| `gitlab-security-scan` | Add Free-tier security scans to GitLab CI: per-package Semgrep SAST, osv-scanner dependency scan, JUnit scan report in the Tests tab, Renovate MRs |
| `breakdown` | Turn a requirements block into prioritized, human-sized tickets (orchestrates the planning skills above) |
| `business-impact` | Frame the business value of a feature, requirement, or backlog item |
| `telegram-notify` | Ping me on Telegram when a long-running job or watch condition resolves |

### Security

| Skill | Use for | Not for |
|---|---|---|
| `security-audit` | Source-only security audit — recon, coverage ledger, hunting waves, independent verification, and a report note; also threat models and focused vulnerability review | Adding CI scans (`gitlab-security-scan`); reviewing a diff (`code-reviewer`); compliance/controls assessment (`compliance-auditor`); writing the fix (`code` skill); formatting findings as a table (`defect-report`) |

Adapted from Cloudflare's [`security-audit-skill`](https://github.com/cloudflare/security-audit-skill)
(MIT, [license](.opencode/skills/security-audit/LICENSE)); rewritten source-only for OpenCode, with
the upstream `report-schema.json` and validators kept verbatim.

## MCP servers

`opencode.example.json` wires up:

- **context7** — up-to-date library/framework docs
- **gitlab** — issues, merge requests, pipelines
- **goland** — IDE integration (local, `127.0.0.1:64422`); main conversation only
- **chrome-devtools** — browser driving for UI testing
- **figma** — Figma design metadata (figma-context-mcp) for design-vs-implementation checks
- **mobile-device** — Android/iOS app driving for mobile QA

MCP servers are global to a project; OpenCode has no per-agent `mcpServers` list. Restrict access
with `permissions` using the normalized `<server>_<tool>` action when an agent should not reach a
server. Tool names here must match the keys under `mcp.servers`.

## Permissions

`opencode.example.json` also carries the native V2 `permissions` array: ordered `{ action, resource,
effect }` rules where the last match wins. `permission`, `bash`, and `agent` are the deprecated V1
spellings — V1 objects still load, but new config uses `permissions`, `shell`, and `agents` with the
variant joined to the model (`provider/model#variant`). The sample allows shell generally, then
denies the commands that reach outside the workstation:

| Denied                                                                 | Why                                                                         |
|------------------------------------------------------------------------|-----------------------------------------------------------------------------|
| `glab variable *`, `glab var *`, `glab api *variables*`                | CI/CD variables carry secrets; the alias and the raw API path reach them too |
| `docker context use/rm/create *`, `docker --context *`, `docker -H *`, `DOCKER_HOST=*` | a context, host flag, or env var points the client at another daemon |
| `psql *`, `docker exec/run/compose * psql*`                            | no direct database sessions, including one opened inside a container        |
| `ssh *`, `scp *`, `sftp *`, `rsync -e *`, `rsync *--rsh*`              | no remote shells or shell-backed file transfer                              |

Shell rules match the scanner-produced command string, one per extracted subcommand, so a compound
command is checked piece by piece. A pattern ending in ` *` also matches the bare command: `psql`
alone hits `psql *`. The container and env-prefix patterns are best effort — a shell started inside
a container is opaque to the scanner, so `docker run -it postgres` can still reach `psql`.

## License

MIT — see [LICENSE](LICENSE).
