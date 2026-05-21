# AI Memory Repository + MCP Server Spec

## Goal

Implement a git-backed AI memory repository that allows LLM clients to create projects, append conversation logs, and update structured project memory through a formal MCP server interface.

The git repo is the source of truth. The MCP server holds a working clone of that repo, performs each operation against the clone, commits and pushes mutating calls, and buffers read-call log entries until the next durable sync. LLMs are transient clients - they never touch the filesystem directly.

The git host is intentionally not specified - any git remote works (GitHub, GitLab, Gitea, self-hosted, etc.). The MCP server only requires a git URL it can push to.

The MCP server is packaged as a Docker container, intended to run locally first and on a home server or VPS later. It requires git write access to the configured remote (typically via a token mounted as an env var, or via SSH keys). If it cannot reach or push to the repo, it fails closed (no degraded local-only mode).

---

## Tech Stack

Use:

- TypeScript
- Node.js
- npm
- MCP TypeScript SDK
- Docker (runtime packaging)
- Git (persistence layer; the remote repo is the source of truth - any git host works)
- Markdown files for human-readable project memory
- JSON for project index
- NDJSON for action log

## Architecture

```
LLM client (Claude Code, Claude Desktop, Codex CLI, ...)
    │
    │  MCP stdio
    ▼
MCP server (this codebase, running in a Docker container)
    │
    │  git fetch / reset before every call
    │  mutating calls: git add / commit / push data + drained logs
    │  read calls: buffer logs locally; no commit until next mutation/startup flush
    ▼
Git remote (source of truth - any provider: GitHub, GitLab, Gitea, self-hosted, ...)
```

- The MCP server is the only programmatic writer to the remote (the human user can also push manually; the MCP server fetches and resets before every call so remote manual edits are picked up).
- Every MCP tool call - read or write, success or failure - gets exactly one action-log entry. Mutating-call entries are pushed immediately when the remote is reachable. Read-only-call entries are first written to `.mcp-pending-logs.ndjson`, then flushed into `MCP_ACTION_LOG.ndjson` by the next mutating call or startup flush.
- Mutating calls produce one commit containing both the data changes and the log entry.
- Failed mutating calls produce a log-only commit when the remote is reachable.
- Read-only calls (`list_projects`, `get_project`) produce no commit on their own.
- The container holds the working clone at `AI_MEMORY_WORK_DIR` (default `/data/ai-memory`).
- The server fails closed: if it cannot reach or push to the remote at startup, it exits.

---

## Repository Layout

Implementation repository layout after this spec is implemented:

```text
ai-memory/
├── README.md
├── MANUAL_TESTS.md
├── PROJECTS.json
├── MCP_ACTION_LOG.ndjson
├── package.json
├── tsconfig.json
├── .gitignore
├── Dockerfile
├── .dockerignore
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
├── mcp-server/
│   └── src/
│       ├── index.ts
│       ├── tools.ts
│       ├── repo.ts
│       ├── schemas.ts
│       └── logger.ts
├── scripts/
│   └── delete-project.ts
└── projects/
```

No `PROJECTS.md`.

No per-project `LLM_GUIDE.md`.

## Runtime Path Roles

Keep these paths separate in the implementation:

- **Application root** - the directory containing the running server code (`process.cwd()` for local `npm run mcp:start`, `/app` inside Docker). The server reads packaged templates from `templates/project/` under this root.
- **Working clone** - the directory at `AI_MEMORY_WORK_DIR`. The server writes project memory, `PROJECTS.json`, `MCP_ACTION_LOG.ndjson`, and `.mcp-pending-logs.ndjson` here.

Runtime code must never write to the application root. `init_project` copies templates from the application root into the working clone, not from the working clone. This allows a brand-new memory remote that starts with only a README to be bootstrapped and used.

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

`project_id` must be a slug from 1 to 80 characters:

```regex
^[a-z0-9](?:[a-z0-9-]{0,78}[a-z0-9])?$
```

Valid:

```text
a
ai-memory-system
compiler
trading-bot-v2
```

Invalid:

```text
AI Memory
ai_memory
a-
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
    "description": "Local-first MCP-backed AI memory repository."
  }
]
```

There is no `archived` state. To stop using a project, run `npm run delete -- <project_id>` (see "Delete Script" below). Git history preserves what was there.

Rules:

- `PROJECTS.json` is authoritative.
- MCP tools must not create duplicate project IDs.
- MCP tools must not infer a new project if the requested one does not exist, except through `init_project`.
- Writes to project files must validate that the project exists in `PROJECTS.json`.
- On load, validate that `PROJECTS.json` is an array, each `project_id` is unique and matches the slug regex, and each `path` is exactly `projects/<project_id>`. Treat malformed data as a tool error and log it.
- Keep entries sorted by `project_id` when writing the file so diffs remain stable.

---

## Action Log

Use append-only NDJSON:

```text
MCP_ACTION_LOG.ndjson
```

Initial content is an empty file. If it is missing in an existing remote, startup bootstrap creates it and records the bootstrap action as its first line.

Each line:

```ts
type ActionLogEntry = {
  ts: string;
  client_name?: string;     // auto-captured from MCP initialize handshake (clientInfo.name)
  client_version?: string;  // auto-captured from MCP initialize handshake (clientInfo.version)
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
  "client_name": "claude-code",
  "client_version": "1.5.10",
  "project_id": "ai-memory-system",
  "tool": "save_decision",
  "status": "ok",
  "target": "projects/ai-memory-system/DECISIONS.md"
}
```

Rules:

- **Every** MCP call writes exactly one action-log entry, including failed calls and read-only calls.
- For mutating tools, the log entry is appended to `MCP_ACTION_LOG.ndjson` and committed together with the data changes (one commit per call).
- For failed mutating tools, append a `status: "error"` entry and push a log-only commit when the remote is reachable. If the initial fetch/reset fails because the remote is unreachable, buffer the error entry locally in `.mcp-pending-logs.ndjson` and return an error.
- For read-only tools (`list_projects`, `get_project`), the log entry is **not** committed immediately. It is buffered in a local-only file `.mcp-pending-logs.ndjson` (gitignored, lives inside the working clone but never tracked). On the **next mutating call**, the pending entries are drained: they are appended to `MCP_ACTION_LOG.ndjson` in original order, included in the mutating call's commit, and `.mcp-pending-logs.ndjson` is truncated. This avoids the per-read network round-trip while still preserving log order to the remote.
- If the server is shut down or crashes before a mutating call drains the buffer, the buffered read entries are persisted in `.mcp-pending-logs.ndjson` on disk. On next startup, the server flushes them into `MCP_ACTION_LOG.ndjson` as part of the startup sync (post-fetch, pre-accept-calls) so they aren't lost. The flush requires a commit + push at startup; if the buffer is empty, no commit is made.
- `client_name` and `client_version` are read from the MCP `initialize` handshake's `clientInfo` and reused for every call from that connection.
- `target` is always a repo-relative path when there is a specific file target. Use `"-"` or omit it for calls with no single target.
- `message` is reserved for concise error details or short extra context. Never include access tokens, authenticated remote URLs, or full stack traces in the action log.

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

## package.json

Use ESM. Use npm (not pnpm or yarn). Include scripts:

```json
{
  "name": "ai-memory",
  "private": true,
  "type": "module",
  "scripts": {
    "mcp:start": "tsx mcp-server/src/index.ts",
    "delete": "tsx scripts/delete-project.ts",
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

Install with `npm install`. Commit the resulting `package-lock.json`.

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
  "include": ["mcp-server/src/**/*.ts", "scripts/**/*.ts"]
}
```

## .gitignore

```text
node_modules/
*.log
.DS_Store
.env
.env.*
.mcp-pending-logs.ndjson
```

The last entry is the local-only buffer of pending read-call log entries (see "Action Log" rules). It must never be committed.

## Dockerfile

Provide at repo root:

```dockerfile
FROM node:22-alpine

RUN apk add --no-cache git openssh-client ca-certificates

WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci

COPY . .

ENV AI_MEMORY_WORK_DIR=/data/ai-memory

CMD ["npm", "run", "mcp:start"]
```

Run locally for stdio testing:

```bash
docker build -t ai-memory-mcp .

docker run --rm -i \
  -e AI_MEMORY_REPO_URL=https://github.com/<owner>/<name>.git \
  -e AI_MEMORY_GIT_TOKEN=<token> \
  -v ai-memory-data:/data/ai-memory \
  ai-memory-mcp
```

The `-i` flag is required for MCP stdio. The volume mount on `/data/ai-memory` makes the clone persist across container restarts (otherwise each restart re-clones from scratch, which is fine but slower).

## .dockerignore

```text
node_modules/
.git/
*.log
.DS_Store
.env
.env.*
PROJECTS.json
projects/
MCP_ACTION_LOG.ndjson
.mcp-pending-logs.ndjson
```

## Top-level README.md

Keep deliberately brief. Explain only what this repo is and where to look. Do not include the full folder tree or MCP tool descriptions; that detail belongs in the code and will rot in a top-level README.

Required content (roughly):

```md
# ai-memory

Local-first, git-tracked AI memory repository. The repo is the source of truth; LLMs are transient clients that read and write through an MCP server.

What lives here:

- `projects/` - per-project memory (current state, architecture, decisions, todos, conversation logs, prompts)
- `mcp-server/` - the MCP server LLM clients talk to
- `templates/` - markdown templates used when creating new projects
- `scripts/` - manually-invoked utilities (e.g. delete a project)
- `PROJECTS.json` - authoritative project index
- `MCP_ACTION_LOG.ndjson` - append-only log of every MCP call

For implementation detail, read the files. For manual verification steps, see `MANUAL_TESTS.md`.
```

## MANUAL_TESTS.md

Provide a step-by-step manual verification doc the user can walk through to confirm each component works. Required sections:

1. **Git remote setup** - create a private repo on any git host (GitHub, GitLab, Gitea, self-hosted, etc.) and provision write access. For HTTPS auth, generate an access token with write permission and export `AI_MEMORY_REPO_URL`, `AI_MEMORY_GIT_TOKEN`, `AI_MEMORY_GIT_TOKEN_USER` (if your provider needs something other than the GitHub default), and `AI_MEMORY_WORK_DIR=/tmp/ai-memory-test`. For SSH, set `AI_MEMORY_REPO_URL` to the SSH URL and ensure your SSH key is available. Initialize the remote with at least a README so the branch exists before the first call.
2. **Install and typecheck** - `npm install`, `npm run typecheck`.
3. **Server startup smoke test** - run `npm run mcp:start` with no MCP client. Confirm it clones into `AI_MEMORY_WORK_DIR`, performs the push-access check, then waits on stdio. Confirm that removing the token and restarting produces a clean error message and exits non-zero.
4. **MCP inspector setup** - in a separate terminal with the same env vars exported, run the MCP inspector with command `npm` and args `--silent run mcp:start` (for example, `npx @modelcontextprotocol/inspector -- npm --silent run mcp:start`). This launches the server under the inspector and opens an interactive UI in the browser. MCP stdio servers cannot be hit with `curl` (curl speaks HTTP); the inspector is how you call tools manually.
5. **Walk through every tool via the inspector** - for each of the 9 tools (`list_projects`, `get_project`, `init_project`, `start_conversation`, `append_conversation_turn`, `save_decision`, `append_todo`, `update_current_state`, `log_prompt`), provide a copy-pasteable example payload and the expected effect on the filesystem and on the remote. Specifically check:
   - `init_project test-project "Test Project" "desc"` creates `projects/test-project/`, adds the entry to `PROJECTS.json`, produces one commit `init_project: test-project` on the remote.
   - Calling `init_project test-project ...` a second time fails cleanly. Because this is a mutating tool failure, it produces a log-only commit with a `status: "error"` action-log entry on the remote.
   - Read calls (`list_projects`, `get_project`) return data but produce **no** new commit. The action log entry for the read appears in `.mcp-pending-logs.ndjson` locally.
   - The next mutating call drains the pending buffer: its commit contains the pending read log entries plus its own mutating entry, in original order. `.mcp-pending-logs.ndjson` is empty after this commit.
6. **Docker run** - `docker build -t ai-memory-mcp .` then `docker run --rm -i -e AI_MEMORY_REPO_URL=... -e AI_MEMORY_GIT_TOKEN=... -v ai-memory-data:/data/ai-memory ai-memory-mcp`. Confirm the container clones the repo, the inspector connects, calls succeed, and commits land on the remote from inside the container.
7. **Action log verification** - after each mutating test, show the user which lines they should see appended to `MCP_ACTION_LOG.ndjson`, including `client_name` and `client_version` populated from the MCP inspector's handshake.
8. **Failure cases** - calling `get_project` on a nonexistent project, `append_conversation_turn` with a bad `conversation_id`, `init_project` with an invalid slug, running with a token that lacks write permission. Confirm each failure is reported clearly. For tool-input failures on mutating tools, confirm a `status: "error"` entry is appended to `MCP_ACTION_LOG.ndjson` and pushed to the remote. For read failures, the error entry goes into the pending buffer. For startup failures (bad token, unreachable repo), confirm the server exits cleanly without accepting any MCP calls.
9. **Bootstrap repository metadata** - point `AI_MEMORY_REPO_URL` at a brand-new repo containing only a README (no `PROJECTS.json`, action log, or `.gitignore`). Start the server. Confirm it auto-creates `PROJECTS.json: []`, creates `MCP_ACTION_LOG.ndjson`, ensures `.gitignore` excludes `.mcp-pending-logs.ndjson`, commits `internal:bootstrap_repository`, pushes, then waits on stdio. Restarting the server after this should not produce another bootstrap commit.
10. **Manual edit picks up automatically** - open `projects/test-project/DECISIONS.md` in your editor, append a sentence, commit, push. Then have the MCP server call `get_project test-project` and confirm the new sentence is in the returned content (the server's `git fetch + reset --hard` picked it up).
11. **Delete script** - with `test-project` already created and manually edited, run `npm run delete -- test-project` on the same working clone (or any clone of the same remote). Confirm: `projects/test-project/` is gone, the entry is removed from `PROJECTS.json`, a `script:delete_project: test-project` commit lands on the remote, and `MCP_ACTION_LOG.ndjson` has a corresponding line. Re-run `npm run delete -- test-project` and confirm it fails cleanly with an error log entry pushed.

---

# MCP Server

## Transport

Implement stdio transport first.

The server should run with:

```bash
npm run mcp:start
```

## MCP Client Identity

The server captures the calling client's identity from the MCP `initialize` handshake. The handshake includes a `clientInfo: { name: string; version: string }` object, which the MCP TypeScript SDK exposes to the server.

On `initialize`, the server stores `clientInfo.name` and `clientInfo.version` for the lifetime of the connection and includes them on every subsequent action log entry as `client_name` and `client_version`. This lets the log distinguish:

- `claude-code` (Claude Code CLI)
- `claude-desktop` (Claude Desktop app)
- `codex-cli` (OpenAI Codex CLI)
- `codex-vscode` (OpenAI Codex VS Code extension)
- any other future MCP-aware client

This is **automatic** - clients do not have to opt in. There is no caller-supplied identity field; `client_name`/`client_version` from the handshake are the sole source of identity. If a client omits either field, omit that optional field from the action log rather than inventing a value.

### Out of scope for this MCP server

Web-only LLM interfaces (chatgpt.com, gemini.google.com, claude.ai web) do not currently support calling local MCP servers from the browser. They cannot be wired up directly to this MCP server. If you want those clients to read/write memory, you would need to build a separate web bridge (HTTP API in front of the MCP server, plus a browser extension or copy-paste UX). Not implemented here.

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

## Source File Responsibilities

- `index.ts` - load config, run startup sync/bootstrap, create the MCP server, capture client identity on initialize, register tools, and connect stdio transport.
- `schemas.ts` - define TypeScript types and strict Zod schemas for config, `PROJECTS.json`, action-log entries, and every tool input/output.
- `repo.ts` - own working-clone resolution, git command execution, startup bootstrap, fetch/reset, commit/push retry loops, path helpers, JSON read/write, and the read/mutate wrapper functions.
- `logger.ts` - create action-log entries, append compact NDJSON, read/drain/truncate `.mcp-pending-logs.ndjson`, and redact secrets from messages.
- `tools.ts` - implement tool bodies using validated inputs and repo helpers. Tool bodies should be mostly filesystem/data transformations; git sync and logging stay in `repo.ts`/`logger.ts`.

## Common Tool Validation

Apply these rules before any tool body runs:

- Use strict schemas: reject unknown input fields and wrong types.
- Do not rely on SDK-level pre-validation in a way that bypasses action logging. The registered handler must catch validation errors, create the tool's `status: "error"` action-log entry through the normal read/mutate wrapper, and then return the MCP error.
- Trim `project_id`, `display_name`, `title`, and short text fields before validation. `content`, `rationale`, and other Markdown body fields keep their internal whitespace but must not be empty after trimming.
- Reject newlines in `display_name` and `title`; they are used in Markdown headings and front matter.
- Validate `project_id` with the project slug regex and then resolve paths from `PROJECTS.json`, not from caller-provided path fragments.
- Validate `conversation_id` with this regex before using it in a path:

```regex
^\d{4}-\d{2}-\d{2}T\d{2}-\d{2}-\d{2}Z--[a-z0-9-]+(?:-\d+)?$
```

- When `source_conversation_id` is provided, validate it with the same regex and require the corresponding file to exist under the same project's `conversations/` directory.
- Return repo-relative paths in tool outputs, never absolute host/container paths.
- For front matter scalar values, either JSON-escape the string value or otherwise emit valid YAML-safe quoted strings. Do not allow raw newlines in front matter values.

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
}
```

Behavior:

1. Validate `project_id` against the slug regex.
2. Load `PROJECTS.json`. Fail if `project_id` already exists.
3. Create `projects/<project_id>/`.
4. Copy the contents of `templates/project/` into the new directory.
5. Replace placeholders in the copied files:
   - `{{project_id}}`
   - `{{display_name}}`
   - `{{description}}` (if not provided, render as empty string)

6. Add an entry to `PROJECTS.json` with `created_at` = `updated_at` = now. Omit the `description` key if not provided.

Output:

```ts
{
  project: ProjectIndexEntry;
}
```

The git fetch/commit/push, action log entry, and pending-read flush are handled by the Git Sync Layer wrapper; the tool body itself only performs the steps above.

---

## Tool: start_conversation

Input:

```ts
{
  project_id: string;
  title: string;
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
client_name: <client_name>
client_version: <client_version>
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
}
```

Behavior:

1. Validate project exists.
2. Validate `conversation_id` against the common regex.
3. Validate conversation file exists.
4. Append:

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
}
```

Behavior:

Append to `TODO.md`.

For `priority: "now"`, append under `## Now`.

For `priority: "later"` or absent, append under `## Later`.

If the target heading is missing because of a manual edit, append the missing heading at the end of the file and then append the item under it.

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
client_name: <client_name>
client_version: <client_version>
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

# Delete Script

Implement `scripts/delete-project.ts`. Run manually:

```bash
npm run delete -- <project_id>
```

The script is intentionally **not** an MCP tool. Deletion requires human intent, not LLM convenience. There is no archive state - delete is the only removal operation, and git history is the audit trail.

## Behavior

1. Parse `<project_id>` from argv. Validate against the slug regex; exit with a clear error if invalid.
2. Resolve the working clone the same way the MCP server does (same env vars: `AI_MEMORY_REPO_URL`, `AI_MEMORY_GIT_TOKEN`, `AI_MEMORY_WORK_DIR`, `AI_MEMORY_BRANCH`). If they're missing, exit.
3. `git fetch origin $BRANCH && git reset --hard origin/$BRANCH`. If this fails, append a `script:delete_project` error entry to `.mcp-pending-logs.ndjson` best-effort and exit non-zero.
4. Load `PROJECTS.json`. If `<project_id>` is not present, read pending logs, append the pending lines plus a `script:delete_project` log entry with `status: "error"` to `MCP_ACTION_LOG.ndjson`, commit + push `script:delete_project: error: <project_id>`, truncate pending logs only after successful push, then exit with a clear error.
5. Read `.mcp-pending-logs.ndjson` into memory (do not truncate yet).
6. Remove the entry for `<project_id>` from `PROJECTS.json`.
7. Recursively remove `projects/<project_id>/` from disk.
8. Append the buffered pending lines (if any) plus a `script:delete_project` log entry to `MCP_ACTION_LOG.ndjson`.
9. `git add -A -- PROJECTS.json MCP_ACTION_LOG.ndjson projects/<project_id>` (captures the directory removal and the JSON/log changes without risking local-only files).
10. `git commit -m "script:delete_project: <project_id>"`.
11. `git push origin $BRANCH`, with the same retry-on-rejection logic as the MCP server's mutating-tool flow (up to 3 retries).
12. On successful push, truncate `.mcp-pending-logs.ndjson`.

The script does **not** require the MCP server to be stopped, but running both against the same working clone concurrently can race on filesystem state. Running them against the same remote concurrently is fine; the push-retry logic handles it.

## Caveats

- If your working clone is on a different machine than the MCP server's clone, concurrent push rejections can occur. Push-retry handles them.
- The MCP server's next call will `git fetch + reset --hard`, picking up the deletion automatically.

---

# Editing or Removing Existing Content

The MCP server is **append-only by design**. The tools can:

- Create new projects, conversations, prompts.
- Append turns, decisions, todos.
- Overwrite `CURRENT_STATE.md` (its only content slot is a snapshot, so overwrite is the correct semantic).

The tools **cannot**:

- Edit an existing decision.
- Mark a TODO done or remove one.
- Edit a conversation turn that was already written.
- Delete or amend any past entry.

## How to edit existing content

Open the file in your editor (VSCodium, vim, whatever), make the change, commit, push. The MCP server's `git fetch + reset --hard` on its next call automatically picks up your manual edit.

## Why this design

- **Destructive operations should require human intent**, not LLM convenience. An LLM that can rewrite history can also rewrite history *wrong*.
- **Git history is the audit trail**. Every change - LLM-driven or manual - is a commit. You can `git log -p` any file, `git blame`, or `git revert` if needed.
- **Append-only keeps the tools simple**. No "find the right line and replace it" tools, no offset-based addressing that's brittle when the file changes.
- **Corrections happen by appending a correction**. If a decision was wrong, the LLM can `save_decision` a new entry that supersedes the old one. The history of "we thought X, then changed to Y" is itself useful context.

---

# Implementation Requirements

## Working Clone Resolution

The MCP server operates against a local working clone of the git-backed memory repo. Required env vars:

- `AI_MEMORY_REPO_URL` - URL of the git repo (any provider). HTTPS (e.g. `https://github.com/<owner>/<name>.git`, `https://gitlab.com/<owner>/<name>.git`, `https://git.example.com/<owner>/<name>.git`) or SSH (`git@github.com:<owner>/<name>.git`). **Required.**
- `AI_MEMORY_GIT_TOKEN` - Access token used for HTTPS auth. Optional. If set, the server injects it into the URL at clone time. Ignored for SSH URLs (use mounted SSH keys instead).
- `AI_MEMORY_GIT_TOKEN_USER` - Username paired with the token for HTTPS auth. Optional, defaults to `x-access-token` (works for GitHub). Set to `oauth2` for GitLab, or per your provider's docs.
- `AI_MEMORY_WORK_DIR` - Absolute path to the working clone on disk. **Required outside Docker.** Defaults to `/data/ai-memory` in the Docker image.
- `AI_MEMORY_BRANCH` - Branch to read/write. Optional, defaults to `main`.
- `AI_MEMORY_COMMIT_AUTHOR_NAME` - Git author name. Optional, defaults to `ai-memory-mcp`.
- `AI_MEMORY_COMMIT_AUTHOR_EMAIL` - Git author email. Optional, defaults to `ai-memory-mcp@localhost`.

Auth resolution at clone time:

- If URL scheme is HTTPS and `AI_MEMORY_GIT_TOKEN` is set: URL-encode the username and token, rewrite URL to `https://<AI_MEMORY_GIT_TOKEN_USER>:<AI_MEMORY_GIT_TOKEN>@<host>/<path>` for the clone, then `git remote set-url origin <authenticated-url>` so subsequent pushes auth correctly. (Note: this stores the token in the clone's `.git/config` inside the container, which is acceptable for a container-local clone but never push the clone itself to another remote.)
- If URL scheme is HTTPS and `AI_MEMORY_GIT_TOKEN` is not set: use URL as-is. User is responsible for embedding auth in the URL or the clone will fail on private repos.
- If URL scheme is SSH: ignore `AI_MEMORY_GIT_TOKEN`. The container must have an SSH key mounted at `/root/.ssh/id_*` or `~/.ssh/id_*` and any required known_hosts entry.
- Never print the authenticated remote URL. Redact tokens from all stderr messages and action-log `message` fields.

Startup behavior (executed once before the server accepts any MCP calls):

1. Verify required env vars are set (`AI_MEMORY_REPO_URL`, `AI_MEMORY_WORK_DIR`). If not, exit with a clear error.
2. If `AI_MEMORY_WORK_DIR` does not exist or is empty: `git clone --branch $BRANCH <resolved-url> $WORK_DIR`.
3. If `AI_MEMORY_WORK_DIR` exists, is non-empty, and is not a clone of the configured repo/branch, exit with a clear error instead of deleting or overwriting it. Compare remotes after stripping credentials so authenticated HTTPS URLs match their unauthenticated form.
4. If `AI_MEMORY_WORK_DIR` already contains a clone of the correct repo: `git fetch origin $BRANCH && git reset --hard origin/$BRANCH`.
5. Verify push access by performing `git push --dry-run origin $BRANCH`. If verification fails, exit.
6. **Bootstrap repository metadata**: ensure `PROJECTS.json` exists with `[]`, ensure `MCP_ACTION_LOG.ndjson` exists, ensure `.gitignore` contains `.mcp-pending-logs.ndjson`, and create the local `projects/` directory if missing. If any tracked file changed, append a log entry `{ tool: "internal:bootstrap_repository", status: "ok" }` to `MCP_ACTION_LOG.ndjson`, `git add PROJECTS.json MCP_ACTION_LOG.ndjson .gitignore`, `git commit -m "internal:bootstrap_repository"`, and `git push`. If push fails, exit.
7. **Flush pending read logs**: if `.mcp-pending-logs.ndjson` exists and is non-empty (left over from a previous crash or shutdown), append its lines to `MCP_ACTION_LOG.ndjson`, commit `internal:flush_pending_logs`, push, and truncate the pending file. If push fails, exit.
8. Only after these checks pass, open the MCP stdio transport.

If any step fails, the server prints a clear, single-line error containing which env var or which git operation failed, then exits with non-zero status.

## Git Sync Layer

All MCP tool calls operate against the working clone, then sync to the configured git remote.

### Concurrency

A single in-process mutex serializes all tool calls. Pulls and pushes are not interleaved.

### Mutating-tool flow

For every mutating tool call (`init_project`, `start_conversation`, `append_conversation_turn`, `save_decision`, `append_todo`, `update_current_state`, `log_prompt`):

1. Acquire mutex.
2. `git fetch origin $BRANCH && git reset --hard origin/$BRANCH` (sync working clone to remote; does not touch the gitignored `.mcp-pending-logs.ndjson`).
3. Read `.mcp-pending-logs.ndjson` into memory (the buffered read-call log lines). Do **not** truncate the file yet.
4. Perform the file write(s) and `PROJECTS.json` update.
5. Append the buffered pending lines (in order) followed by this call's own log entry (`status: "ok"`) to `MCP_ACTION_LOG.ndjson`.
6. `git add` the changed files + `PROJECTS.json` + `MCP_ACTION_LOG.ndjson`.
7. `git commit -m "<tool>: <project_id_or_summary>"` with the configured author.
8. `git push origin $BRANCH`. If push is rejected (concurrent push), goto step 2 and retry up to 3 times.
9. **Only after a successful push**: truncate `.mcp-pending-logs.ndjson`.
10. Release mutex.

Note on traceability: the action log entry does not carry the commit SHA - recording it would require an amend + force-push. Use `git log --grep="<tool>: <project_id>"` to find the commit for a given log entry.

### Failure handling for mutating calls

If step 2 fails before the tool body runs (for example, the remote is unreachable), do not use stale local data. Append a `status: "error"` entry for this call to `.mcp-pending-logs.ndjson` best-effort, release the mutex, and return an error. The entry will be flushed by a later successful startup or mutating call.

If any of steps 3-8 fail:

1. `git reset --hard origin/$BRANCH` to discard partial data changes.
2. Re-read the (still-intact) `.mcp-pending-logs.ndjson` into memory.
3. Append the buffered pending lines + a `status: "error"` entry for this call to `MCP_ACTION_LOG.ndjson`.
4. `git add MCP_ACTION_LOG.ndjson`, `git commit -m "<tool>: error: <project_id_or_-->"`, `git push` (with the same retry policy as the success path).
5. On successful push: truncate `.mcp-pending-logs.ndjson`. On failed push: append this call's `status: "error"` entry to `.mcp-pending-logs.ndjson` if it is not already there, leave existing pending lines intact, log to stderr, and continue.
6. Release mutex.
7. Return error to the MCP caller.

If the error-logging commit itself is rejected because another writer pushed first, retry the error-log flow from the fresh remote state up to 3 times. Do not duplicate pending log lines across retries.

### Read-only-tool flow

For `list_projects` and `get_project`:

1. Acquire mutex.
2. `git fetch origin $BRANCH && git reset --hard origin/$BRANCH`.
3. Read the requested files.
4. Append the action log entry (with `status: "ok"` or `"error"`) to the local-only buffer file `.mcp-pending-logs.ndjson` inside the working clone. Do **not** commit and do **not** push.
5. Release mutex.
6. Return data to the caller.

Reads never bump `updated_at` and never produce a commit on their own. The buffered entries are flushed and committed by the next mutating call (see step 3 of the mutating-tool flow above), or by the startup-flush handler if a mutating call doesn't arrive before the server is restarted.

If steps 2-3 fail (e.g. the remote is unreachable), still append a `status: "error"` entry to the pending buffer (so the failure shows up in the log eventually), then return an error to the caller. Buffering is best-effort: if even the buffer-file write fails, just log to stderr and return the error.

### Commit message format

```
<tool>: <project_id_or_summary>

target: <relative path or "-">
client: <client_name>@<client_version or "-">
```

Set author and committer per commit using the configured env vars (`AI_MEMORY_COMMIT_AUTHOR_NAME`, `AI_MEMORY_COMMIT_AUTHOR_EMAIL`) via git `-c user.name=... -c user.email=...` or `GIT_AUTHOR_*`/`GIT_COMMITTER_*` environment variables. Do not mutate global git config.

### Authentication

See "Working Clone Resolution" above for the full env-var-driven auth resolution. Token is injected into the HTTPS remote URL at startup; for SSH, the user mounts a key into the container. The server itself is provider-agnostic and never assumes GitHub.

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

`updated_at` on a project entry must be bumped (to the current ISO timestamp) on every successful **mutating** MCP tool call that touches that project's directory. This covers `init_project` (sets created_at = updated_at), `start_conversation`, `append_conversation_turn`, `save_decision`, `append_todo`, `update_current_state`, `log_prompt`.

Manual edits the user makes directly to project files cannot be detected by the MCP server, so `updated_at` reflects "last MCP-driven write" and that's expected.

Read-only tools (`list_projects`, `get_project`) must not bump `updated_at` (even though they do write to the action log).

## Action Log Tool Naming

The `tool` field in `MCP_ACTION_LOG.ndjson` distinguishes call origin:

- MCP tools use their bare name: `init_project`, `start_conversation`, `save_decision`, etc.
- Manually-invoked scripts use the `script:` prefix: `script:delete_project`.
- Internal server actions use the `internal:` prefix: `internal:bootstrap_repository`, `internal:flush_pending_logs`.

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

Failed calls must still create an action-log entry. Mutating failures are pushed to `MCP_ACTION_LOG.ndjson` when the remote is reachable; read failures and remote-unreachable failures may be buffered first in `.mcp-pending-logs.ndjson`.

---

# Acceptance Criteria

Run the acceptance checks against a throwaway private repo on any git host, with `AI_MEMORY_REPO_URL` (and `AI_MEMORY_GIT_TOKEN` for HTTPS auth) and `AI_MEMORY_WORK_DIR` set.

The implementation is complete when:

1. `npm install` succeeds.
2. `npm run typecheck` succeeds.
3. Starting the MCP server with missing required env vars (`AI_MEMORY_REPO_URL`, `AI_MEMORY_WORK_DIR`), or with credentials that fail the push-access check, exits non-zero with a clear single-line error.
4. Starting the MCP server with valid env vars clones the repo into `AI_MEMORY_WORK_DIR`, passes the push-access check, and waits on stdio.
5. MCP `init_project { project_id: "test-project", display_name: "Test Project" }` creates:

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

6. `PROJECTS.json` contains exactly one entry for `test-project`.
7. The `init_project` call produces exactly one new commit on the configured branch in the remote, with message `init_project: test-project`.
8. Calling `init_project` again with the same `project_id` fails cleanly and produces a log-only remote commit with a `status: "error"` entry.
9. `MCP_ACTION_LOG.ndjson` eventually records **every** MCP call (read and write, success and failure). Each call corresponds to exactly one line; read-only calls may sit in `.mcp-pending-logs.ndjson` until the next mutation or startup flush.
10. Successful mutating MCP tool calls, and mutating input failures when the remote is reachable, produce exactly one commit and one push each. Read-only calls produce no commit on their own; their log lines are buffered in `.mcp-pending-logs.ndjson` and flushed into the next mutating call's commit.
11. After a mutating call follows a sequence of reads, the resulting commit contains the buffered read log lines (in original order) plus the mutating call's own log line, and `.mcp-pending-logs.ndjson` is truncated.
12. Action log entries include `client_name` and `client_version` from the MCP `initialize` handshake.
13. MCP `list_projects` returns `test-project`.
14. MCP `start_conversation` creates a Markdown conversation file and pushes it.
15. MCP `append_conversation_turn` appends a role-stamped message.
16. MCP `save_decision` appends to `DECISIONS.md`.
17. MCP `append_todo` appends to `TODO.md`.
18. MCP `update_current_state` overwrites `CURRENT_STATE.md` in canonical structure.
19. MCP `log_prompt` creates a prompt Markdown file.
20. All generated files are git-trackable plain text.
21. `.mcp-pending-logs.ndjson` is never committed (verify with `git status` after reads).
22. Starting the server against a brand-new repo (no `PROJECTS.json`, action log, or pending-log gitignore entry present) auto-creates the metadata and commits `internal:bootstrap_repository`. Restarting against the now-bootstrapped repo does not produce a second bootstrap commit.
23. Before deleting `test-project`, a manual edit to any project file (e.g. appending a line to `DECISIONS.md` from your editor, then `git push`) is picked up by the next MCP read of that file.
24. `npm run delete -- test-project` removes `projects/test-project/`, removes the entry from `PROJECTS.json`, produces a `script:delete_project: test-project` commit on the remote, and appends a log entry. Re-running for the same `project_id` fails cleanly with a pushed error log entry.
25. `docker build -t ai-memory-mcp .` succeeds and `docker run --rm -i -e AI_MEMORY_REPO_URL=... -e AI_MEMORY_GIT_TOKEN=... -v ai-memory-data:/data/ai-memory ai-memory-mcp` performs the same end-to-end flow as the local Node run.
