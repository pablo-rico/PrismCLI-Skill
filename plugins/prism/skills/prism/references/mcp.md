# Prism MCP server

`prism mcp serve` is a **local MCP server over stdio** that runs inside the prism CLI. The MCP client (Claude Code,
Codex, Claude Desktop, Cursor...) launches it as a subprocess.

- **Tools only.** It has no resources or prompts.
- **The protocol version is negotiated** with the client: from 2024-11-05 to 2026-07-28.
- **There is no remote MCP endpoint.** Prism cannot be added as a URL/HTTP connector (claude.ai web, ChatGPT);
  the CLI must be installed on the machine that runs the client.

## How the tools behave

- They call the production API as the user of the credentials. These are `PRISM_TOKEN` (a personal access token)
  if set, or the session stored by `prism auth login`.
- `project_id` and `workspace_id` are optional. Without them, the user's CLI context is used (`prism project use`,
  `PRISM_PROJECT`...). They accept a full ID, a 4+ character prefix or an exact name.
- Results are the raw API JSON.
- Errors come back as a result with `isError: true` and the text
  `{"error":{"code":"...","message":"...","hint":"...","exit_code":N}}`. The codes are the same as the CLI's
  ([troubleshooting.md](troubleshooting.md)).
- Annotations:
  - read tools have `readOnlyHint`;
  - delete tools have `destructiveHint`, and only exist when the server runs with `--allow-destructive`;
  - none is `openWorldHint`.

## Tools

Parameters marked * are required. Scope is the personal access token scope the tool needs.

### Context, projects and search (scope `read` unless noted)

| Tool | Parameters | Use |
|---|---|---|
| `whoami` | | Signed-in user and their client memberships |
| `list_workspaces` | limit | Workspaces the user can see |
| `list_projects` | workspace_id, limit | Projects of a workspace |
| `get_project` | project_id | One project |
| `list_templates` | workspace_id, limit | Built-in and saved project templates |
| `create_project` (`projects:write`) | workspace_id, name*, description, visibility, team_ids, template, customer_id | New project, optionally from a template, linked to a customer and in one or more teams (visibility `team` needs at least one) |
| `search` | q*, workspace_id, types, limit | Full text over tasks, projects, meetings, comments |

### Tasks (scope `read` / `tasks:write`)

| Tool | Parameters | Use |
|---|---|---|
| `list_statuses` | project_id, sprint | **Call first**: the project's columns with key, name, category and task_count |
| `list_tasks` | project_id, status, category, completed, priority, assignee, assignees, unassigned, created_by, tags, custom_fields, sprint, q, due_before, due_after, view, sort, limit | Filtered task list |
| `get_task` | task_id* | Task with assignees, reviewers and checklist; task_id accepts a key (`PRM-12`) |
| `create_task` | project_id, title*, description, status, priority, assignee_ids, reviewer_ids, sprint_id, due_date, story_points, parent_id, tags, checklist | Create; added to the active sprint unless sprint_id; parent_id makes a subtask |
| `update_task` | task_id*, title, description, status, priority, due_date, story_points, tags, reviewer_ids | Edit fields; reviewer_ids replaces the reviewers ([] removes them) |
| `list_tasks_to_review` | workspace_id, limit | Tasks in review columns the user may review |
| `list_reviewers` | project_id | Who may review the project's tasks (the only valid reviewer_ids) |
| `approve_review` | task_id*, status | Task in review to a done column (the first, or `status`); only a reviewer |
| `request_changes` | task_id*, comment* | Comment and send a task in review back to the column it came from |
| `move_task` | task_id*, status, column_id, sprint_id | Move to another column and/or sprint |
| `assign_task` | task_id*, user_ids*, remove | Assign, or unassign with remove=true |
| `bulk_update_tasks` | project_id, task_ids*, op*, status, priority, sprint_id, due_date, add_assignees, remove_assignees, add_tags, remove_tags | Up to 200 tasks in one transaction (update, archive, unarchive) |
| `list_views` / `create_view` | project_id / project_id, name*, shared, view_type, filters, sort | Saved task filters |
| `list_subtasks` | task_id* | Subtasks (one level) |
| `list_dependencies` | task_id* | blocked_by and blocking |
| `add_dependency` / `remove_dependency` | task_id*, blocked_by_task_id* / task_id*, dependency_id* | Cycles are rejected |
| `list_time_entries` / `log_time` | task_id* / task_id*, minutes or duration, log_date, note | Time tracking; actual hours = sum of entries |
| `time_report` | project_id, user, from, to | Totals per user and task |
| `set_recurrence` | task_id*, freq, interval, weekdays, ends_on, count, clear | Repeating task (completing it creates the next) |
| `list_comments` / `add_comment` | task_id* / task_id*, content*, mentions | Comments; mentions notify users |
| `checklist_list` / `checklist_add` / `checklist_set` | task_id* (+ title* / item_id*, completed*) | Checklist |
| `delete_task`, `delete_comment`, `bulk_delete_tasks` | task_id* / comment_id* / project_id, task_ids* | **Destructive**, only with `--allow-destructive` |

### Boards, automations, meetings, notifications, activity

| Tool | Scope | Parameters | Use |
|---|---|---|---|
| `list_sprints` | read | project_id | Sprints, newest first (is_active marks the active one) |
| `get_board` | read | project_id, sprint_id | Kanban columns with their tasks |
| `list_automations` | read | project_id | Automations with trigger, conditions, actions, last run |
| `create_automation` | projects:write | project_id, automation* | The API body as a JSON object |
| `list_meetings` / `get_meeting` | read | workspace_id, limit / meeting_id* | Meetings with participants, notes, polls |
| `add_meeting_note` | meetings:write | meeting_id*, content* | |
| `create_poll` / `vote_poll` | meetings:write | meeting_id*, question*, options*, allow_multiple / meeting_id*, poll_id*, options* | A vote replaces earlier votes |
| `list_notifications` / `mark_notification_read` | read / notifications:write | unread, limit / notification_id or all | |
| `list_activity` | read | client_id, resource_type, action, since, limit | Audit log of a client |
| `activity_feed` | read | workspace_id, project_id, actor, resource_type, action, limit | Workspace feed the user can see |

### Roadmaps and GitHub Actions

| Tool | Scope | Parameters | Use |
|---|---|---|---|
| `list_roadmaps` / `get_roadmap` | read | workspace_id, limit / roadmap_id* | Roadmaps with components, linked tasks and dependencies |
| `link_roadmap_component` / `unlink_roadmap_component` | tasks:write | task_id*, component_id*, roadmap_id / task_id* | The task must be in its project's active sprint |
| `list_github_runs` | read | project_id, workspace_wide, status, limit | Latest Actions runs; status filters by status or conclusion |
| `get_github_run_jobs` / `get_github_job_log` | read | project_id, run_id* (+ job_id*) | Jobs and steps / last 200 log lines; run_id accepts `#128` |
| `github_run_action` | projects:write | project_id, run_id*, action* (rerun, rerun-failed, cancel) | Needs github.actions.run |
| `dispatch_github_workflow` | projects:write | project_id, workflow_id*, ref, inputs | Runs a workflow_dispatch workflow |
| `list_github_pulls` | read | project_id, state, limit | Pull requests with checks and linked task keys |
| `get_task_github` / `link_task_github` / `unlink_task_github` | read / tasks:write | task_id* (+ pull_request or branch, repository_id / link_id*) | A task's issue, PRs, branches and commits |

### Workflows (scope `read` / `workflows:write`)

`workflow_id` accepts an ID, prefix or exact name, looked up in `workspace_id` (default: the CLI context).

| Tool | Scope | Parameters | Use |
|---|---|---|---|
| `list_workflows` | read | workspace_id, project_id, status, trigger, q, limit | Workflows with status, trigger, projects, last run (no definitions) |
| `get_workflow` | read | workspace_id, workflow_id* | Workflow with its draft `definition` and published version |
| `create_workflow` | workflows:write | workspace_id, workflow* | Draft from the API body `{name, description, project_ids, definition: {trigger, steps}}` |
| `update_workflow` | workflows:write | workspace_id, workflow_id*, workflow* | Fields to change; `definition` replaces the whole draft |
| `publish_workflow` | workflows:write | workspace_id, workflow_id* | Draft to a new version; `INVALID_WORKFLOW` lists `details[]` (path, message) |
| `run_workflow` | workflows:write | workspace_id, workflow_id*, input | Queues a run of a published `manual` workflow; input is `trigger.input` |
| `list_workflow_runs` | read | workspace_id, workflow_id*, status, limit | Runs, newest first, without steps |
| `get_workflow_run` | read | run_id* | Run with the step trace (input, output, error), trigger_data, approval |

### Plans (scope `read` / `plans:write`)

`plan_id` accepts a full UUID, or an ID prefix or title looked up in `project_id`. Writes take an optional
`base_revision` (default: the current one); a newer revision in Prism fails with `AGENT_PLAN_REVISION_CONFLICT`:
re-read the plan with `get_plan`. This plugin keeps these writes on even in `--read-only` (`--write-toolsets plans`).
There is no review tool: approving and requesting changes are for people.

| Tool | Scope | Parameters | Use |
|---|---|---|---|
| `list_plans` | read | project_id, status, task_id, agent, review_pending, q, limit | Plans with status, version and step progress, newest first |
| `get_plan` | read | plan_id*, project_id | Plan with body, steps (`n`, `text`, `done`), status, version, revision, last review and open comment threads |
| `create_plan` | plans:write | project_id, title, body, template, task_id, status, source_repo, source_branch | Version 1; title defaults to the body's first heading; status `draft`, `in_review` or `in_progress` |
| `update_plan` | plans:write | plan_id*, project_id, base_revision, title, body, task_id, status, source_repo, source_branch | A new body is a new version; `task_id: ""` unlinks |
| `set_plan_status` | plans:write | plan_id*, project_id, status*, base_revision | `draft`, `in_review` (asks for review), `in_progress` (may need an approved version), `done`, `abandoned` |
| `set_plan_step` | plans:write | plan_id*, project_id, n*, done*, base_revision | Checks or unchecks step `n` (1-based), no new version |
| `list_plan_threads` | read | plan_id*, project_id, status (`open`, `resolved`) | Line comment threads: `line` (0-based, null when outdated), `line_text`, `comments` |
| `reply_plan_thread` | plans:write | plan_id*, project_id, thread_id*, body*, mentions | Answers a reviewer's comment |
| `resolve_plan_thread` | plans:write | plan_id*, project_id, thread_id*, reopen | Resolves (or reopens) a thread once addressed |

### Customers (CRM) and noticeboard

`customer_id` accepts an ID, prefix, exact name or tax ID; `entry_id` an ID, prefix or exact title. Both are
looked up in `workspace_id` (default: the CLI context).

| Tool | Scope | Parameters | Use |
|---|---|---|---|
| `list_customers` | read | workspace_id, search, status, owner, limit | Customers with owner, primary contact and project count |
| `get_customer` | read | workspace_id, customer_id* | Customer with contacts and linked projects |
| `list_customer_notes` | read | workspace_id, customer_id*, limit | Dated notes history, newest first |
| `create_customer` | customers:write | workspace_id, name*, status, tax_id, email, phone, website, address, city, postal_code, country, notes, owner | Duplicate name or tax ID fails with `CUSTOMER_EXISTS` |
| `update_customer` | customers:write | workspace_id, customer_id*, name, the fields above, clear_owner | An empty string clears a field |
| `add_customer_contact` | customers:write | workspace_id, customer_id*, name*, email, phone, job_title, is_primary | |
| `add_customer_note` | customers:write | workspace_id, customer_id*, body* | |
| `list_noticeboard` | read | workspace_id, kind, status, highlights, limit | Entries (pinned first) and the user's permissions |
| `get_noticeboard_entry` | read | workspace_id, entry_id* | Body, and for incidents status, severity and task |
| `post_noticeboard_entry` | noticeboard:write | workspace_id, kind, title*, body, pinned, severity | Admins only; **notifies every member** |
| `resolve_incident` / `reopen_incident` | noticeboard:write | workspace_id, entry_id* | |
| `create_task_from_incident` | tasks:write | workspace_id, entry_id*, project_id, title, priority, assignee_ids | Returns {entry, task}; one live task per incident |

**Not available over MCP** (use the CLI): workspaces and members, column and sprint management, roadmap editing, attachments,
custom field definitions, CSV exports, customer imports and deletions, editing or deleting noticeboard entries,
saving a project as a template, pausing, testing, deleting, restoring or exporting workflows, retrying or cancelling
runs, workflow connections, tokens and sessions, and raw API calls.

## Typical flows

- **"What should I work on?"**: `whoami`, then `list_tasks` with `assignee: "me"`, `sprint: "active"` and
  `completed: false`.
- **Move a task to review**: `list_statuses` to find the column with category `review`, then `move_task` with its key.
- **Review a task**: `list_tasks_to_review`, `get_task`, then `approve_review` or `request_changes` with a comment
  (never `move_task` out of a review column: it fails with `REVIEW_REQUIRED` unless the user is a reviewer).
- **A red build**: `list_github_runs` with `status: "failure"`, `get_github_run_jobs`, `get_github_job_log`, then
  `github_run_action` with `rerun-failed` if the user asks.
- **Triage**: `list_tasks` with `unassigned: true` and `category: ["todo"]`, then `bulk_update_tasks` with
  `op: "update"`, `priority` and `add_assignees`.
- **Sprint status**: `get_board`, or `list_statuses` for the counts per column.
- **Log work**: `log_time` with `duration: "1h30m"` and a note, then `add_comment` if the user wants a summary.
- **Customer follow-up**: `get_customer` (by name or tax ID), then `add_customer_note` with what was agreed.
- **A failing workflow**: `list_workflows` with `status`, then `list_workflow_runs` with `status: "failed"` and
  `get_workflow_run` to read the failed step's error.
- **Incident to task**: `list_noticeboard` with `kind: "incident"`, `status: "open"`, then
  `create_task_from_incident` in the project the user names.

## Server flags

| Flag | Effect |
|---|---|
| (none) | Read and write tools of every toolset, without the delete tools |
| `--read-only` | Read tools only. This plugin registers the server this way, plus `--write-toolsets plans` |
| `--write-toolsets a,b` | With `--read-only`, keep the write (not delete) tools of these toolsets, e.g. `plans` |
| `--toolsets a,b` | Only these groups: `context`, `projects`, `tasks`, `automations`, `workflows`, `sprints`, `meetings`, `notifications`, `search`, `activity`, `customers`, `noticeboard`, `roadmaps`, `github`, `plans` |
| `--allow-destructive` | Also the delete tools. Not compatible with `--read-only` |

`prism mcp tools [same flags]` lists what the server would register, with the kind and scope of each tool.

## Register the server in a client

This plugin already registers `prism mcp serve --read-only --write-toolsets plans` in Claude Code and Codex
(it needs a prism CLI with plans; older ones refuse the flag). To enable writes, register
another server, or replace it, with the flags you want.

```bash
# Claude Code
claude mcp add prism-write -- prism mcp serve --toolsets tasks,sprints,search
claude mcp add prism -e PRISM_TOKEN=prism_pat_... -- prism mcp serve --read-only   # with a token

# Codex
codex mcp add prism-write -- prism mcp serve --toolsets tasks,sprints,search
codex mcp add prism --env PRISM_TOKEN=prism_pat_... -- prism mcp serve --read-only
```

Codex `~/.codex/config.toml`:

```toml
[mcp_servers.prism]
command = "prism"
args = ["mcp", "serve", "--read-only"]
env = { PRISM_TOKEN = "prism_pat_..." }
```

Claude Desktop (`claude_desktop_config.json`) and Cursor (`~/.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "prism": {
      "command": "/opt/homebrew/bin/prism",
      "args": ["mcp", "serve", "--read-only"],
      "env": { "PRISM_TOKEN": "prism_pat_..." }
    }
  }
}
```

- **Desktop apps** don't inherit the shell `PATH`, so give the absolute path from `which prism`.
- **With Node.js**, `"command": "npx", "args": ["-y", "@misoncotech/prism", "mcp", "serve", "--read-only"]` works
  without installing prism.
- **On Windows**, write it as `"command": "cmd", "args": ["/c", "npx", ...]`.

## Tokens for MCP

A personal access token is safer than the user's session: it has scopes, expires and can be revoked without
signing the user out. The user creates it from a signed-in CLI:

```bash
prism auth tokens create --name claude-read  --scope read --expires 30d -q
prism auth tokens create --name claude-tasks --scope read --scope tasks:write --expires 30d -q
prism auth tokens create --name claude-all   --scope read --scope write --expires 30d -q   # every tool
```

| Toolsets | Read | Write |
|---|---|---|
| context, sprints, search, activity | `read` | (read only) |
| tasks | `read` | `tasks:write` |
| projects, automations | `read` | `projects:write` |
| meetings | `read` | `meetings:write` |
| notifications | `read` | `notifications:write` |
| customers | `read` | `customers:write` |
| noticeboard | `read` | `noticeboard:write` (`create_task_from_incident`: `tasks:write`) |
| workflows | `read` | `workflows:write` |
| roadmaps | `read` | `tasks:write` |
| github | `read` | `projects:write` (`link_task_github`, `unlink_task_github`: `tasks:write`) |

`write` expands to every `*:write` scope when the token is created, so a `write` token created before customers,
the noticeboard or workflows existed lacks `customers:write`, `noticeboard:write` or `workflows:write`: create a new
one.

Never write a token into a file that is committed (for example a project `.mcp.json`).
