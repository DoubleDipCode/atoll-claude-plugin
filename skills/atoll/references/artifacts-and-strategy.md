# Artifacts and strategy

## PRDs and implementation plans (Artifacts)

Store substantial PRDs and implementation plans in Atoll Artifacts rather than long issue comments. Keep comments to short progress updates and references to the Artifact ID and revision.

### Discover and read

1. Call `atoll_list_artifacts` with `issue_id` (or `project_id` for direct project links; do not combine both). List responses return metadata without revision bodies. Follow `hasMore` using `offset + limit` before concluding no match exists.
2. Call `atoll_get_artifact` with `artifact_id` (and optional `revision_id` for historical versions) to read the document content.

### Create, link, and revise

- **Create**: Use `atoll_create_artifact` with `type` (`prd` or `implementation_plan`), `title`, `content`, `content_format` (`markdown` default), and optional `links` (`target_type`: `issue` or `project`, `target_id`).
- **Link/unlink**: Attach an existing Artifact to another issue or project with `atoll_link_artifact` rather than duplicating it. Remove a relationship with `atoll_unlink_artifact` (requires `link_id`; removing the final link requires owner/admin access).
- **Slot rules**: Each issue has one PRD slot and one implementation-plan slot, and each such Artifact can serve one authoritative issue slot. If a slot is occupied, read and revise the existing Artifact rather than unlinking it to bypass the slot.
- **Revise**: Always read the latest revision first, then call `atoll_revise_artifact` with `artifact_id`, `expected_revision_id` (or `expected_revision_number`), and the updated `title` and/or full `content`. A stale expectation returns a conflict—reread and reconcile before retrying.
- **Readback and errors**: Verify created or revised Artifacts with `atoll_get_artifact` and `atoll_list_artifacts`. If a write returns `artifact_write_uncertain`, read the Artifact and issue manifest before retrying.

## Strategy chain: Goals, KPIs, Initiatives, Targets

Atoll links strategy from top-level business direction down to execution:

1. **Goals** (`atoll_list_goals`, `atoll_get_goal`, `atoll_create_goal`, `atoll_update_goal`): Directional outcomes with target dates. Goal mutations require owner/admin Strategy access.
2. **KPIs** (`atoll_list_kpis`, `atoll_get_kpi`, `atoll_create_kpi`, `atoll_update_kpi`): Business metrics linked to goals. Note that `atoll_update_kpi` can replace target/direction values.
3. **KPI snapshots & sync**:
   - Inspect measurements with `atoll_list_kpi_snapshots` and `atoll_list_kpi_snapshots_with_provenance`.
   - Record new measurements with `atoll_record_kpi_snapshot` (optionally attributing an initiative or issue).
   - Prepare or validate automated KPI data sync configurations safely using `atoll_create_kpi_http_sync_draft` and `atoll_validate_kpi_http_sync_config` (using stored reference IDs rather than raw values).
4. **Initiatives** (`atoll_list_initiatives`, `atoll_get_initiative`, `atoll_create_initiative`, `atoll_update_initiative`): Execution bets linked to goals and expected KPI impacts.
   - Link/unlink expected KPI impacts: `atoll_link_initiative_kpi`, `atoll_unlink_initiative_kpi`.
   - Link/unlink issues and milestones: `atoll_link_initiative_issue`, `atoll_unlink_initiative_issue`, `atoll_link_initiative_milestone`, `atoll_unlink_initiative_milestone`.
5. **Initiative targets** (`atoll_list_initiative_targets`, `atoll_get_initiative_target`, `atoll_create_initiative_target`, `atoll_update_initiative_target`): Commitments under initiatives.
   - Use `progress` targets for output counts (for example, number of posts published).
   - Use `gate` targets for launch prerequisites and deadlines.
   - Link/unlink issues and milestones: `atoll_link_initiative_target_issue`, `atoll_unlink_initiative_target_issue`, `atoll_link_initiative_target_milestone`, `atoll_unlink_initiative_target_milestone`.

## Products

Products are optional organization-owned metadata groupings (`atoll_list_products`, `atoll_get_product`, `atoll_create_product`, `atoll_update_product`, `atoll_archive_product`, `atoll_restore_product`, `atoll_set_project_product`).

- Product visibility never grants access to sibling projects.
- Projects, goals, KPIs, and initiatives accept optional `product_id` filters (`"none"` for organization-owned records) and nullable `product_id` ownership on create/update (`null` detaches to organization ownership).

## Strategy audit

Call `atoll_get_strategy_audit` to diagnose structural gaps in the visible strategy chain (for example, orphaned initiatives, goals missing KPIs, KPIs missing targets or recent snapshots, or initiatives without KPI impacts), then remediate each finding with the typed strategy tools and repeat `atoll_get_strategy_audit` to confirm.

Return to [the Atoll skill overview](../SKILL.md) for the core workflow rules.
