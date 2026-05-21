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
├── PROJECTS.json
├── MCP_ACTION_LOG.ndjson
├── package.json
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

Include scripts:

```json
{
  "scripts": {
    "project:init": "tsx scripts/init-project.ts",
    "mcp:start": "tsx mcp-server/src/index.ts",
    "typecheck": "tsc --noEmit"
  },
  "dependencies": {
    "@modelcontextprotocol/sdk": "latest",
    "zod": "latest"
  },
  "devDependencies": {
    "tsx": "latest",
    "typescript": "latest",
    "@types/node": "latest"
  }
}
```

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
