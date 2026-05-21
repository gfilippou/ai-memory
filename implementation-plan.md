Below is a concrete implementation spec you can give to an agent.

````md
# AI Memory Repository + MCP Server Spec

## Goal

Implement a local-first, git-tracked AI memory repository that allows LLM clients to create projects, append conversation logs, and update structured project memory through a formal MCP server interface.

The repository is the source of truth. LLMs are transient clients.

---

## Tech Stack

Use:

- TypeScript
- Node.js
- pnpm
- MCP TypeScript SDK
- Markdown files for human-readable project memory
- JSON for project index
- NDJSON for action log

---

## Repository Layout

Final layout:

```text
ai-memory/
├── README.md
├── MANUAL_TESTS.md
├── PROJECTS.json
├── MCP_ACTION_LOG.ndjson
├── package.json
├── tsconfig.json
├── .gitignore
├── templates/
│   └── project/
│       ├── README.md
│       ├── CURRENT_STATE.md
│       ├── ARCHITECTURE.md
│       ├── DECISIONS.md
│       ├── TODO.md
│       ├── conversations/
│       │   └── .gitkeep
│       └── prompts/
│           └── .gitkeep
├── scripts/
│   └── init-project.ts
├── mcp-server/
│   └── src/
│       ├── index.ts
│       ├── tools.ts
│       ├── repo.ts
│       ├── schemas.ts
│       └── logger.ts
└── projects/
```
````

No `PROJECTS.md`.

No per-project `LLM_GUIDE.md`.

---

## Project Structure

Each project must have:

```text
projects/<project_id>/
├── README.md
├── CURRENT_STATE.md
├── ARCHITECTURE.md
├── DECISIONS.md
├── TODO.md
├── conversations/
└── prompts/
```

`project_id` must be a slug:

```regex
^[a-z0-9][a-z0-9-]*[a-z0-9]$
```

Valid:

```text
ai-memory-system
compiler
trading-bot-v2
```

Invalid:

```text
AI Memory
ai_memory
../foo
foo/
```

---

## PROJECTS.json

`PROJECTS.json` is the only project index.

Initial content:

```json
[]
```

Schema:

```ts
type ProjectIndexEntry = {
  project_id: string;
  display_name: string;
  path: string;
  created_at: string;
  updated_at: string;
  status: "active" | "archived";
  description?: string;
};
```

Example:

```json
[
  {
    "project_id": "ai-memory-system",
    "display_name": "AI Memory System",
    "path": "projects/ai-memory-system",
    "created_at": "2026-05-21T12:00:00.000Z",
    "updated_at": "2026-05-21T12:00:00.000Z",
    "status": "active",
    "description": "Local-first MCP-backed AI memory repository."
  }
]
```

Rules:

- `PROJECTS.json` is authoritative.
- MCP tools must not create duplicate project IDs.
- MCP tools must not infer a new project if the requested one does not exist, except through `init_project`.
- Writes to project files must validate that the project exists in `PROJECTS.json`.

---

## Action Log

Use append-only NDJSON:

```text
MCP_ACTION_LOG.ndjson
```

Each line:

```ts
type ActionLogEntry = {
  ts: string;
  llm_id?: string;
  project_id?: string;
  conversation_id?: string;
  tool: string;
  status: "ok" | "error";
  target?: string;
  message?: string;
};
```

Example:

```json
{
  "ts": "2026-05-21T12:03:44.120Z",
  "llm_id": "claude-code",
  "project_id": "ai-memory-system",
  "tool": "save_decision",
  "status": "ok",
  "target": "projects/ai-memory-system/DECISIONS.md"
}
```

Every MCP call must write one action-log entry, including failed calls.

---

## Template Files

Create `templates/project/README.md`:

```md
# {{display_name}}

Project ID: `{{project_id}}`

{{description}}
```

Create `templates/project/CURRENT_STATE.md`:

```md
# Current State

## Summary

TBD

## Working

TBD

## Broken / Blocked

TBD

## Recent Changes

TBD

## Next Focus

TBD
```

Create `templates/project/ARCHITECTURE.md`:

```md
# Architecture

## Overview

TBD

## Components

TBD

## Data Flow

TBD

## Important Constraints

TBD
```

Create `templates/project/DECISIONS.md`:

```md
# Decisions

Architectural and implementation decisions are appended here.
```

Create `templates/project/TODO.md`:

```md
# TODO

## Now

- [ ] TBD

## Later

- [ ] TBD
```

Create empty:

```text
templates/project/conversations/.gitkeep
templates/project/prompts/.gitkeep
```

---

## CLI Script: init-project

Implement:

```text
scripts/init-project.ts
```

Command:

```bash
pnpm project:init <project_id> <display_name> [description]
```

Example:

```bash
pnpm project:init ai-memory-system "AI Memory System" "Local-first AI memory repo."
```

Behavior:

1. Validate `project_id`.
2. Load `PROJECTS.json`.
3. Fail if project ID already exists.
4. Create `projects/<project_id>/`.
5. Copy template files.
6. Replace placeholders:
   - `{{project_id}}`
   - `{{display_name}}`
   - `{{description}}`

7. Add entry to `PROJECTS.json`.
8. Append action log entry with tool name `script:init_project`.

---

## package.json

Use ESM. Include scripts:

```json
{
  "name": "ai-memory",
  "private": true,
  "type": "module",
  "scripts": {
    "project:init": "tsx scripts/init-project.ts",
    "mcp:start": "tsx mcp-server/src/index.ts",
    "typecheck": "tsc --noEmit"
  },
  "dependencies": {
    "@modelcontextprotocol/sdk": "^1.29.0",
    "zod": "^3.23.0"
  },
  "devDependencies": {
    "tsx": "^4.19.0",
    "typescript": "^5.6.0",
    "@types/node": "^22.0.0"
  }
}
```

## tsconfig.json

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true,
    "noEmit": true,
    "isolatedModules": true
  },
  "include": ["scripts/**/*.ts", "mcp-server/src/**/*.ts"]
}
```

## .gitignore

```text
node_modules/
*.log
.DS_Store
.env
.env.*
```

## Top-level README.md

Keep deliberately brief (~10 lines). Explain only what this repo is and where to look. Do not list current folder structure, file names, or tool descriptions. That detail belongs in the code and will rot in a top-level README.

Required content (roughly):

```md
# ai-memory

Local-first, git-tracked AI memory repository. The repo is the source of truth; LLMs are transient clients that read and write through an MCP server.

What lives here:

- `projects/` - per-project memory (current state, architecture, decisions, todos, conversation logs, prompts)
- `mcp-server/` - the MCP server LLM clients talk to
- `templates/` - markdown templates used when creating new projects
- `scripts/` - CLI utilities (e.g. project init)
- `PROJECTS.json` - authoritative project index
- `MCP_ACTION_LOG.ndjson` - append-only log of every MCP call

For implementation detail, read the files. For manual verification steps, see `MANUAL_TESTS.md`.
```

## MANUAL_TESTS.md

Provide a step-by-step manual verification doc the user can walk through to confirm each component works. Required sections:

1. **Install and typecheck** - `pnpm install`, `pnpm typecheck`.
2. **CLI init** - `pnpm project:init test-project "Test Project" "desc"`, then re-run to confirm it fails cleanly; verify `projects/test-project/` contents, `PROJECTS.json` entry, and the corresponding `MCP_ACTION_LOG.ndjson` line.
3. **MCP server smoke test** - how to start the server (`pnpm mcp:start`) and how to send each MCP tool call by hand. MCP stdio servers cannot be hit with `curl` (curl is for HTTP). For manual stdio testing, document one of these:
   - Use the official `@modelcontextprotocol/inspector` CLI (`npx @modelcontextprotocol/inspector pnpm mcp:start`) which provides an interactive UI to call tools and inspect responses.
   - Or pipe JSON-RPC messages directly to stdin and read stdout. Provide a copy-pasteable example payload for each of the 9 tools (`list_projects`, `get_project`, `init_project`, `start_conversation`, `append_conversation_turn`, `save_decision`, `append_todo`, `update_current_state`, `log_prompt`) and the expected effect on the filesystem.
4. **Action log verification** - after each test, show the user which line they should expect to see appended to `MCP_ACTION_LOG.ndjson`.
5. **Failure cases** - calling `get_project` on a nonexistent project, `append_conversation_turn` with a bad `conversation_id`, `init_project` with an invalid slug. Confirm the failure is reported clearly and a `status: "error"` entry is appended to the action log.

---

# MCP Server

## Transport

Implement stdio transport first.

The server should run with:

```bash
pnpm mcp:start
```

---

## MCP Tools

Expose these tools:

```text
list_projects
get_project
init_project
start_conversation
append_conversation_turn
save_decision
append_todo
update_current_state
log_prompt
```

---

## Tool: list_projects

Input:

```ts
{
}
```

Output:

```ts
{
  projects: ProjectIndexEntry[];
}
```

No mutation.

---

## Tool: get_project

Input:

```ts
{
  project_id: string;
}
```

Output:

```ts
{
  project: ProjectIndexEntry;
  files: {
    readme: string;
    current_state: string;
    architecture: string;
    decisions: string;
    todo: string;
  }
}
```

Should read current file contents.

---

## Tool: init_project

Input:

```ts
{
  project_id: string;
  display_name: string;
  description?: string;
  llm_id?: string;
}
```

Behavior same as CLI script.

Output:

```ts
{
  project: ProjectIndexEntry;
}
```

---

## Tool: start_conversation

Input:

```ts
{
  project_id: string;
  title: string;
  llm_id?: string;
}
```

Behavior:

1. Validate project exists.
2. Create conversation file in:

```text
projects/<project_id>/conversations/
```

Filename format:

```text
YYYY-MM-DDTHH-mm-ssZ--<slugified-title>.md
```

3. The conversation ID is the filename without `.md`.

File header:

```md
---
conversation_id: <conversation_id>
project_id: <project_id>
title: <title>
llm_id: <llm_id>
created_at: <iso_timestamp>
---

# <title>
```

Output:

```ts
{
  conversation_id: string;
  path: string;
}
```

---

## Tool: append_conversation_turn

Input:

```ts
{
  project_id: string;
  conversation_id: string;
  role: "user" | "assistant" | "system" | "tool" | "other";
  content: string;
  llm_id?: string;
}
```

Behavior:

1. Validate project exists.
2. Validate conversation file exists.
3. Append:

```md
---

## <ISO timestamp> — <role>

<content>
```

Output:

```ts
{
  path: string;
}
```

---

## Tool: save_decision

Input:

```ts
{
  project_id: string;
  title: string;
  rationale: string;
  alternatives?: string[];
  source_conversation_id?: string;
  llm_id?: string;
}
```

Append to `DECISIONS.md`:

```md
---

## <YYYY-MM-DD> — <title>

### Rationale

<rationale>

### Alternatives Considered

- <alternative>

### Source

Conversation: `<source_conversation_id>`
```

If no alternatives, omit alternatives section.

If no source, omit source section.

---

## Tool: append_todo

Input:

```ts
{
  project_id: string;
  text: string;
  priority?: "now" | "later";
  source_conversation_id?: string;
  llm_id?: string;
}
```

Behavior:

Append to `TODO.md`.

For `priority: "now"`, append under `## Now`.

For `priority: "later"` or absent, append under `## Later`.

Format:

```md
- [ ] <text>
```

If `source_conversation_id` exists:

```md
- [ ] <text> _(source: `<source_conversation_id>`)_
```

---

## Tool: update_current_state

Input:

```ts
{
  project_id: string;
  summary: string;
  working?: string;
  blocked?: string;
  recent_changes?: string;
  next_focus?: string;
  source_conversation_id?: string;
  llm_id?: string;
}
```

Behavior:

Overwrite `CURRENT_STATE.md` with canonical structure:

```md
# Current State

Last updated: <ISO timestamp>

## Summary

<summary>

## Working

<working or TBD>

## Broken / Blocked

<blocked or TBD>

## Recent Changes

<recent_changes or TBD>

## Next Focus

<next_focus or TBD>

## Source

Conversation: `<source_conversation_id>`
```

Omit source if absent.

---

## Tool: log_prompt

Input:

```ts
{
  project_id: string;
  title: string;
  content: string;
  llm_id?: string;
}
```

Behavior:

Create file in:

```text
projects/<project_id>/prompts/
```

Filename:

```text
YYYY-MM-DDTHH-mm-ssZ--<slugified-title>.md
```

Content:

```md
---
project_id: <project_id>
title: <title>
llm_id: <llm_id>
created_at: <iso_timestamp>
---

# <title>

<content>
```

Output:

```ts
{
  path: string;
}
```

---

# Implementation Requirements

## Repo Root Resolution

The MCP server must locate the repository root deterministically. Resolution order:

1. If `AI_MEMORY_ROOT` env var is set, use it. The path must exist and contain `PROJECTS.json`; otherwise fail.
2. Else, walk upward from `process.cwd()` looking for `PROJECTS.json`. First match wins.
3. Else, exit with a clear error pointing the user at setting `AI_MEMORY_ROOT`.

The CLI script (`scripts/init-project.ts`) uses the same resolution.

## Title Slug Algorithm

Used for conversation and prompt filenames. Algorithm:

1. Lowercase the input.
2. Replace any run of characters that are not `[a-z0-9]` with a single `-`.
3. Strip leading and trailing `-`.
4. Truncate to 60 characters; if truncation lands mid-run, strip a trailing `-` again.
5. If the result is empty, use `untitled`.

Only `[a-z0-9-]` may appear in the final slug. No underscores, no dots, no unicode.

## Filename Collision Handling

For `start_conversation` and `log_prompt`, the base filename is:

```text
YYYY-MM-DDTHH-mm-ssZ--<slugified-title>.md
```

If that file already exists, append `-2`, `-3`, ... before `.md` and try again until a free name is found:

```text
2026-05-21T12-00-00Z--my-title.md
2026-05-21T12-00-00Z--my-title-2.md
2026-05-21T12-00-00Z--my-title-3.md
```

The conversation ID is the resolved filename without `.md`.

## PROJECTS.json updated_at Policy

`updated_at` on a project entry must be bumped (to the current ISO timestamp) on every successful MCP tool call that mutates files inside that project's directory. This covers `init_project` (sets created_at = updated_at), `start_conversation`, `append_conversation_turn`, `save_decision`, `append_todo`, `update_current_state`, `log_prompt`.

Manual edits the user makes directly to project files cannot be detected by the MCP server, so `updated_at` reflects "last MCP-driven write" and that's expected.

Read-only tools (`list_projects`, `get_project`) must not bump `updated_at`.

## Action Log Tool Naming

The `tool` field in `MCP_ACTION_LOG.ndjson` distinguishes call source:

- CLI script `init-project.ts` writes `"tool": "script:init_project"`.
- The MCP `init_project` tool writes `"tool": "init_project"` (no prefix).
- All other MCP tools use their bare name as `tool`.

This lets the log be filtered by origin (CLI vs LLM-via-MCP).

## PROJECTS.json Optional Fields

If `description` is not supplied to `init_project`, omit the key from the JSON entry entirely. Do not store an empty string. (Matches the optional `description?: string` field type.)

## Filesystem Safety

All writes must be constrained to repository root.

Reject paths containing:

```text
..
/
\
~
```

inside `project_id` or generated IDs.

Only use internally generated paths after validation.

---

## Atomicity

For JSON writes:

1. Write to temp file.
2. Rename temp file over original.

For append-only Markdown/NDJSON writes, simple append is acceptable for v1.

---

## Formatting

Use UTF-8.

Use LF line endings.

Markdown files should end with newline.

JSON should be pretty-printed with 2 spaces.

NDJSON should be one compact JSON object per line.

---

## Error Handling

MCP tools should return clear errors for:

- invalid project ID
- duplicate project
- missing project
- missing conversation
- malformed `PROJECTS.json`
- filesystem write failure

Failed calls must still append to `MCP_ACTION_LOG.ndjson`.

---

# Acceptance Criteria

The implementation is complete when:

1. `pnpm install` succeeds.
2. `pnpm typecheck` succeeds.
3. `pnpm project:init test-project "Test Project"` creates:

```text
projects/test-project/
├── README.md
├── CURRENT_STATE.md
├── ARCHITECTURE.md
├── DECISIONS.md
├── TODO.md
├── conversations/
└── prompts/
```

4. `PROJECTS.json` contains exactly one entry for `test-project`.
5. Running the same init command again fails cleanly.
6. `MCP_ACTION_LOG.ndjson` records both successful and failed operations.
7. MCP `list_projects` returns `test-project`.
8. MCP `start_conversation` creates a Markdown conversation file.
9. MCP `append_conversation_turn` appends a role-stamped message.
10. MCP `save_decision` appends to `DECISIONS.md`.
11. MCP `append_todo` appends to `TODO.md`.
12. MCP `update_current_state` overwrites `CURRENT_STATE.md` in canonical structure.
13. MCP `log_prompt` creates a prompt Markdown file.
14. All generated files are git-trackable plain text.

```

```
