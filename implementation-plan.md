Below is a concrete implementation spec you can give to an agent.

````md
# AI Memory Repository + MCP Server Spec

## Goal

Implement a git-backed AI memory repository that allows LLM clients to create projects, append conversation logs, and update structured project memory through a formal MCP server interface.

The git repo is the source of truth. The MCP server holds a working clone of that repo, performs each operation against the clone, commits, and pushes. LLMs are transient clients - they never touch the filesystem directly.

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
    │  git fetch / reset on every call
    │  git add / commit / push on every call (data + log, or log-only for reads)
    ▼
Git remote (source of truth - any provider: GitHub, GitLab, Gitea, self-hosted, ...)
```

- The MCP server is the only programmatic writer to the remote (the human user can also push manually; the MCP rebases on every call so manual edits are not clobbered).
- Every MCP tool call - read or write - is recorded in `MCP_ACTION_LOG.ndjson` and pushed to the remote.
- Mutating calls produce one commit containing both the data changes and the log entry.
- Read-only calls (`list_projects`, `get_project`) produce a commit containing only the log entry (no data changes).
- The container holds the working clone at `AI_MEMORY_WORK_DIR` (default `/data/ai-memory`).
- The server fails closed: if it cannot reach or push to the remote at startup, it exits.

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

- **Every** MCP call writes one action-log entry, including failed calls and read-only calls.
- For mutating tools, the log entry is appended to `MCP_ACTION_LOG.ndjson` and committed together with the data changes (one commit per call).
- For read-only tools (`list_projects`, `get_project`), the log entry is **not** committed immediately. It is buffered in a local-only file `.mcp-pending-logs.ndjson` (gitignored, lives inside the working clone but never tracked). On the **next mutating call**, the pending entries are drained: they are appended to `MCP_ACTION_LOG.ndjson` in original order, included in the mutating call's commit, and `.mcp-pending-logs.ndjson` is truncated. This avoids the per-read network round-trip while still preserving log order to the remote.
- If the server is shut down or crashes before a mutating call drains the buffer, the buffered read entries are persisted in `.mcp-pending-logs.ndjson` on disk. On next startup, the server flushes them into `MCP_ACTION_LOG.ndjson` as part of the startup sync (post-fetch, pre-accept-calls) so they aren't lost. The flush requires a commit + push at startup; if the buffer is empty, no commit is made.
- `client_name` and `client_version` are read from the MCP `initialize` handshake's `clientInfo` and reused for every call from that connection.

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
npm run project:init -- <project_id> <display_name> [description]
```

Example:

```bash
npm run project:init -- ai-memory-system "AI Memory System" "Local-first AI memory repo."
```

Behavior:

1. Resolve the working clone via the same env vars as the MCP server (`AI_MEMORY_REPO_URL`, `AI_MEMORY_GIT_TOKEN`, `AI_MEMORY_WORK_DIR`, etc). Fail if env vars are missing or the clone cannot be reached.
2. `git fetch origin $BRANCH && git reset --hard origin/$BRANCH`.
3. Validate `project_id`.
4. Load `PROJECTS.json`.
5. Fail if project ID already exists (append an `error` line to `MCP_ACTION_LOG.ndjson`, push it, then exit non-zero).
6. Create `projects/<project_id>/`.
7. Copy template files.
8. Replace placeholders:
   - `{{project_id}}`
   - `{{display_name}}`
   - `{{description}}` (if not provided, render the placeholder as the empty string, leaving no description paragraph)

9. Add entry to `PROJECTS.json` (`created_at` = `updated_at` = now; omit `description` key if not provided).
10. Append action log entry with tool name `script:init_project`.
11. `git add` the new files + `PROJECTS.json` + `MCP_ACTION_LOG.ndjson`, `git commit -m "script:init_project: <project_id>"`, `git push origin $BRANCH`.

---

## package.json

Use ESM. Use npm (not pnpm or yarn). Include scripts:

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
projects/
MCP_ACTION_LOG.ndjson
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

1. **Git remote setup** - create a private repo on any git host (GitHub, GitLab, Gitea, self-hosted, etc.) and provision write access. For HTTPS auth, generate an access token with write permission and export `AI_MEMORY_REPO_URL`, `AI_MEMORY_GIT_TOKEN`, `AI_MEMORY_GIT_TOKEN_USER` (if your provider needs something other than the GitHub default), and `AI_MEMORY_WORK_DIR=/tmp/ai-memory-test`. For SSH, set `AI_MEMORY_REPO_URL` to the SSH URL and ensure your SSH key is available. Initialize the remote with at least a README so the branch exists before the first call.
2. **Install and typecheck** - `npm install`, `npm run typecheck`.
3. **Server startup smoke test** - run `npm run mcp:start` with no MCP client. Confirm it clones into `AI_MEMORY_WORK_DIR`, performs the push-access check, then waits on stdio. Confirm that removing the token and restarting produces a clean error message and exits non-zero.
4. **CLI init** - `npm run project:init test-project "Test Project" "desc"`. Verify `projects/test-project/` was created locally, that `PROJECTS.json` has the entry, that `MCP_ACTION_LOG.ndjson` has a `script:init_project` line, and that `git log` on the working clone shows a corresponding commit pushed to GitHub. Re-run the same command and confirm it fails cleanly (no second commit, action log gets a `status: "error"` line).
5. **MCP server manual call** - how to send each MCP tool call by hand. MCP stdio servers cannot be hit with `curl` (curl speaks HTTP). For manual stdio testing, document one of these:
   - Use the official `@modelcontextprotocol/inspector` CLI (`npx @modelcontextprotocol/inspector npm run mcp:start --silent`) which provides an interactive UI to call tools and inspect responses. **Recommended.**
   - Or pipe JSON-RPC messages directly to stdin and read stdout. Provide a copy-pasteable example payload for each of the 9 tools (`list_projects`, `get_project`, `init_project`, `start_conversation`, `append_conversation_turn`, `save_decision`, `append_todo`, `update_current_state`, `log_prompt`) and the expected effect on the filesystem **and** on the remote (one new commit per call - mutating calls commit data + log; read-only calls commit log only).
6. **Docker run** - `docker build -t ai-memory-mcp .` then `docker run --rm -i -e AI_MEMORY_REPO_URL=... -e AI_MEMORY_GIT_TOKEN=... -v ai-memory-data:/data/ai-memory ai-memory-mcp`. Confirm the container clones the repo, the inspector connects, calls succeed, and commits land on the remote from inside the container.
7. **Action log verification** - after each test (read or write), show the user which line they should see appended to `MCP_ACTION_LOG.ndjson`, including `client_name` and `client_version` populated from the MCP inspector's handshake.
8. **Failure cases** - calling `get_project` on a nonexistent project, `append_conversation_turn` with a bad `conversation_id`, `init_project` with an invalid slug, running with a token that lacks write permission. Confirm each failure is reported clearly. For tool-input failures, confirm a `status: "error"` entry is appended and pushed to the repo. For startup failures (bad token, unreachable repo), confirm the server exits cleanly without accepting any MCP calls.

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

This is **automatic** - clients do not have to opt in. There is no caller-supplied identity field; `client_name`/`client_version` from the handshake are the sole source of identity.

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

# Implementation Requirements

## Working Clone Resolution

The MCP server operates against a local working clone of the git-backed memory repo. Required env vars:

- `AI_MEMORY_REPO_URL` - URL of the git repo (any provider). HTTPS (e.g. `https://github.com/<owner>/<name>.git`, `https://gitlab.com/<owner>/<name>.git`, `https://git.example.com/<owner>/<name>.git`) or SSH (`git@github.com:<owner>/<name>.git`). **Required.**
- `AI_MEMORY_GIT_TOKEN` - Access token used for HTTPS auth. Optional. If set, the server injects it into the URL at clone time. Ignored for SSH URLs (use mounted SSH keys instead).
- `AI_MEMORY_GIT_TOKEN_USER` - Username paired with the token for HTTPS auth. Optional, defaults to `x-access-token` (works for GitHub). Set to `oauth2` for GitLab, or per your provider's docs.
- `AI_MEMORY_WORK_DIR` - Absolute path to the working clone on disk. **Required.** Defaults to `/data/ai-memory` in the Docker image.
- `AI_MEMORY_BRANCH` - Branch to read/write. Optional, defaults to `main`.
- `AI_MEMORY_COMMIT_AUTHOR_NAME` - Git author name. Optional, defaults to `ai-memory-mcp`.
- `AI_MEMORY_COMMIT_AUTHOR_EMAIL` - Git author email. Optional, defaults to `ai-memory-mcp@localhost`.

Auth resolution at clone time:

- If URL scheme is HTTPS and `AI_MEMORY_GIT_TOKEN` is set: rewrite URL to `https://<AI_MEMORY_GIT_TOKEN_USER>:<AI_MEMORY_GIT_TOKEN>@<host>/<path>` for the clone, then `git remote set-url origin <authenticated-url>` so subsequent pushes auth correctly. (Note: this stores the token in the clone's `.git/config` inside the container, which is acceptable for a container-local clone but never push the clone itself to another remote.)
- If URL scheme is HTTPS and `AI_MEMORY_GIT_TOKEN` is not set: use URL as-is. User is responsible for embedding auth in the URL or the clone will fail on private repos.
- If URL scheme is SSH: ignore `AI_MEMORY_GIT_TOKEN`. The container must have an SSH key mounted at `/root/.ssh/id_*` or `~/.ssh/id_*` and any required known_hosts entry.

Startup behavior (executed once before the server accepts any MCP calls):

1. Verify required env vars are set (`AI_MEMORY_REPO_URL`, `AI_MEMORY_WORK_DIR`). If not, exit with a clear error.
2. If `AI_MEMORY_WORK_DIR` does not exist or is empty: `git clone --branch $BRANCH <resolved-url> $WORK_DIR`.
3. If `AI_MEMORY_WORK_DIR` already contains a clone of the correct repo: `git fetch origin $BRANCH && git reset --hard origin/$BRANCH`.
4. Verify push access by performing `git push --dry-run origin $BRANCH`. If verification fails, exit.
5. Only after these checks pass, open the MCP stdio transport.

If any step fails, the server prints a clear, single-line error containing which env var or which git operation failed, then exits with non-zero status.

The CLI script (`scripts/init-project.ts`) uses the same env vars and operates on the same working clone. The CLI also commits and pushes its changes.

## Git Sync Layer

All MCP tool calls and CLI script invocations operate against the working clone, then sync to the configured git remote.

### Concurrency

A single in-process mutex serializes all tool calls. Pulls and pushes are not interleaved.

### Mutating-tool flow

For every successful mutating tool call (`init_project`, `start_conversation`, `append_conversation_turn`, `save_decision`, `append_todo`, `update_current_state`, `log_prompt`):

1. Acquire mutex.
2. `git fetch origin $BRANCH && git reset --hard origin/$BRANCH` (sync the working clone to remote).
3. Perform the file write(s) and `PROJECTS.json` update.
4. Append the action log entry to `MCP_ACTION_LOG.ndjson` (status `ok` for now; will be rewritten as `error` on failure paths).
5. `git add` the changed files + `PROJECTS.json` + `MCP_ACTION_LOG.ndjson`.
6. `git commit -m "<tool>: <project_id_or_summary>"` with the configured author.
7. `git push origin $BRANCH`. If push is rejected (because someone pushed concurrently), goto step 2 and retry. Max 3 retries; if still failing, treat as an error.
8. Release mutex.

Note on traceability: the action log entry does not carry the commit SHA - recording it would require an amend + force-push. Instead, use `git log --grep="<tool>: <project_id>"` to find the commit for a given log entry.

### Failure handling for mutating calls

If steps 3-7 fail at any point:

1. `git reset --hard origin/$BRANCH` to discard partial changes in the working clone.
2. Append a `status: "error"` entry to `MCP_ACTION_LOG.ndjson` with the error message.
3. Commit and push just the action log entry (so the failure is recorded in the source of truth). If even that push fails, log to stderr and return the error to the MCP caller; the log entry remains in the local clone and will sync on the next successful mutating call.
4. Release mutex.
5. Return error to the MCP caller.

### Read-only-tool flow

For `list_projects` and `get_project`:

1. Acquire mutex.
2. `git fetch origin $BRANCH && git reset --hard origin/$BRANCH`.
3. Read the requested files (cache them in memory so the return value is stable across the rest of this flow).
4. Append the action log entry to `MCP_ACTION_LOG.ndjson` with `status: "ok"`.
5. `git add MCP_ACTION_LOG.ndjson`.
6. `git commit -m "<tool>: <project_id_or_-->"`.
7. `git push origin $BRANCH`. Retry on rejection (up to 3 times) as in the mutating flow.
8. Release mutex.
9. Return the cached data to the caller.

Reads do not bump `updated_at`. They produce a log-only commit (no data change). If any of steps 2-7 fail, append a `status: "error"` log entry, attempt to commit + push it (best-effort), and return an error to the caller.

### Commit message format

```
<tool>: <project_id_or_summary>

target: <relative path or "-">
client: <client_name>@<client_version or "-">
```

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

Run the acceptance checks against a throwaway private repo on any git host, with `AI_MEMORY_REPO_URL` (and `AI_MEMORY_GIT_TOKEN` for HTTPS auth) and `AI_MEMORY_WORK_DIR` set.

The implementation is complete when:

1. `npm install` succeeds.
2. `npm run typecheck` succeeds.
3. Starting the MCP server with missing required env vars (`AI_MEMORY_REPO_URL`, `AI_MEMORY_WORK_DIR`), or with credentials that fail the push-access check, exits non-zero with a clear single-line error.
4. Starting the MCP server with valid env vars clones the repo into `AI_MEMORY_WORK_DIR`, passes the push-access check, and waits on stdio.
5. `npm run project:init test-project "Test Project"` creates:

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
7. The `npm run project:init` run produces exactly one new commit on the configured branch in the remote, with message `script:init_project: test-project`.
8. Running the same init command again fails cleanly. The action log entry for the failure is pushed to the remote as its own commit.
9. `MCP_ACTION_LOG.ndjson` records **every** MCP call (read and write, success and failure). Each tool call corresponds to exactly one line.
10. Every MCP tool call (mutating or read-only) produces exactly one commit and one push.
11. Action log entries include `client_name` and `client_version` from the MCP `initialize` handshake.
12. MCP `list_projects` returns `test-project`.
13. MCP `start_conversation` creates a Markdown conversation file and pushes it.
14. MCP `append_conversation_turn` appends a role-stamped message.
15. MCP `save_decision` appends to `DECISIONS.md`.
16. MCP `append_todo` appends to `TODO.md`.
17. MCP `update_current_state` overwrites `CURRENT_STATE.md` in canonical structure.
18. MCP `log_prompt` creates a prompt Markdown file.
19. All generated files are git-trackable plain text.
20. `docker build -t ai-memory-mcp .` succeeds and `docker run --rm -i -e AI_MEMORY_REPO_URL=... -e AI_MEMORY_GIT_TOKEN=... -v ai-memory-data:/data/ai-memory ai-memory-mcp` performs the same end-to-end flow as the local Node run.

```

```
