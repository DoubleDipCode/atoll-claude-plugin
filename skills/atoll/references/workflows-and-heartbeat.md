# Workflows and heartbeat

## Heartbeat-first orientation

Start sessions and prioritization checks with `atoll_get_heartbeat`. It returns the agent's computed briefing:

- **Assigned work**: Active issues assigned to the selected profile.
- **Signals**: Prioritized operational and strategy alerts (`critical`, `warning`, `info`), optionally filtered with `severity` or `signals_only: true`.
- **Goal and KPI pace**: Current pace, staleness, and days remaining.
- **Initiative and milestone health**: Stalled initiatives, overdue milestones, and target status.
- **Recommended action**: Strategy-backed next action when evidence supports one.

Use `atoll_get_work_recommendations` when you need ranked recommendations or project actor inspection:

- `view: "recommendations"` (default): Actor suggestions for the current agent (or an authorized target actor) optionally scoped by `project_id`.
- `view: "project"` (requires `project_id`): Project-wide ranked work recommendations.
- `view: "actors"` (requires `project_id`): Permitted actor choices in that project.

Recommendations are read-only snapshots; they never reserve, assign, or start work.

## Projects and live workflows

- Discover projects with `atoll_list_projects` (supports `q`, `q_exact`, `product_id`, `archive_scope`, `limit`, `offset`) and inspect details with `atoll_get_project`.
- Create projects with `atoll_create_project` and add columns with `atoll_create_board_column`.
- Read `atoll_get_project_workflow` before creating or moving issues with a status. Column identifiers and visible labels belong to each project; never assume a column identifier like `in_progress` or `ready_to_build` is identical across projects.
- Check or configure sub-issue close rules using `atoll_get_sub_issue_policy` and `atoll_set_sub_issue_policy`.
- Deleting a board column via `atoll_delete_board_column` requires explicit status/release/recurrence reassignment options when tasks reference that column.
- Deleting a project via `atoll_delete_project` is permanent, requires owner/admin access, and requires `confirmation: "DELETE"`. Deletion can still fail if linked Artifacts or active agent executions block it.

## Issues, subtasks, labels, and dependencies

- **Find work**: Use `atoll_list_issues` (supports `project_id`, `scope: "mine"`, `open_only: true`, `q`, `q_exact`, `archive_scope`, `limit`, `offset`) and `atoll_get_issue`. For parent issues with sub-issues, use `atoll_next_child` to find the next open, unblocked child in priority order without claiming it.
- **Create and update**: Use `atoll_create_issue` and `atoll_update_issue`. Both support completion-based recurrence inputs (`recurrence_type`, `recurrence_interval`, nullable `recurrence_spawn_column`) and `agent_not_before` (ISO date `YYYY-MM-DD`). Read the live workflow before setting a spawn column.
- **Move across columns**: Use `atoll_move_issue` with a column ID, slug, or visible label from `atoll_get_project_workflow`, then verify the stored slug and visible label.
- **Comments and history**: Read comments with `atoll_list_comments`, post concise updates with `atoll_add_comment`, inspect history with `atoll_list_issue_activity`, and read issue attachments with `atoll_get_attachment_content`.
- **Subtasks**: `atoll_list_subtasks`, `atoll_create_subtask`, `atoll_update_subtask`, `atoll_delete_subtask`.
- **Labels**: `atoll_list_labels`, `atoll_create_label`, `atoll_add_issue_label`, `atoll_remove_issue_label`.
- **Dependencies**: `atoll_list_dependencies`, `atoll_get_dependency_chain`, `atoll_add_dependency`, `atoll_remove_dependency`. If a dependency chain cursor becomes stale due to graph edits, restart without the cursor.
- **Milestones**: `atoll_list_milestones`, `atoll_create_milestone`, `atoll_upsert_milestone`. `atoll_upsert_milestone` matches exact names in a project and returns `ambiguous_milestone` if duplicates exist.

## Archive lifecycle

- Project and issue lists default to active work (`archive_scope: "active"`). Pass `archive_scope: "archived"` or `"all"` to inspect history.
- An issue is effectively archived when its own `archived_at` is set or its parent project is archived (`effective_archived: true`).
- Use `atoll_archive_issue` / `atoll_unarchive_issue` for issues, and owner/admin `atoll_archive_project` / `atoll_restore_project` for projects.
- Archived projects are read-only, including their issues. Project restore preserves individual issue archives and checks plan capacity atomically (`PROJECT_ARCHIVED` and `PLAN_LIMIT_REACHED` errors).

## Reconciling `core_write_uncertain`

Core mutations (projects, board columns, issues, labels, subtasks, goals, KPIs, products, automations) do not retry automatically after a timeout or ambiguous server error and instead return `core_write_uncertain` with `retryable: false`.

Before retrying any uncertain core write:

1. Read the target collection or item (`atoll_get_project`, `atoll_get_issue`, `atoll_list_issues`, `atoll_list_automation_rules`, etc.).
2. Compare the live server state against the intended change.
3. Only repeat or adjust the write if the read confirms the mutation did not take effect.

Return to [the Atoll skill overview](../SKILL.md) for the core workflow rules.
