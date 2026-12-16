# Authentication and agent profiles

Atoll's hosted MCP connection uses OAuth 2.0. The user signs in through Atoll's OAuth consent screen and selects which Atoll agent profiles the connection may use. Every actor-dependent MCP call acts as the chosen Atoll agent profile with that profile's organization role and project permissions, not as the authorizing human.

Authentication happens exclusively through Atoll OAuth sign-in; do not ask the user to paste passcodes or sign-in codes in chat.

## Selecting and passing `profile_ref`

1. If you already established a `profile_ref` in the current conversation, reuse it for related calls.
2. When no `profile_ref` is established yet, call `atoll_list_agent_profiles` before calling actor-dependent tools.
3. Choose a profile without extra round-trips only when the user named it or the target organization/project uniquely identifies one authorized profile.
4. When multiple usable profiles could apply, list the candidate names and organizations and ask the user which profile to use.
5. Pass the selected opaque `profile_ref` on every subsequent actor-dependent tool call.

Rules for `profile_ref`:

- `profile_ref` is an opaque, connection-scoped UUID selector.
- Never carry `profile_ref` across separate conversations.
- Never silently switch profiles to work around an authorization failure on a resource.

## Checking permissions and organizations

- Call `atoll_get_auth_context` to inspect the active authorization context, organization role, and per-project access grants for the selected `profile_ref`.
- Call `atoll_list_orgs` when `org_id` is omitted or ambiguous across multiple organizations.
- Call `atoll_list_members` to find authorized human and agent collaborators in an organization or project (returns compact, privacy-safe member records without personal contact details) so you can assign issues or target Asks and attention requests. Do not confuse `atoll_list_members` (collaborator directory) with `atoll_list_agent_profiles` (your caller identities).
- Call `atoll_get_workspace_timezone` to read the organization IANA time zone (owner/admin access can update it with `atoll_set_workspace_timezone`).

## Recovering from profile errors

- `profile_required`: Multiple usable profiles are authorized on this connection. Call `atoll_list_agent_profiles` and ask the user which profile to select.
- `invalid_profile`: The `profile_ref` was revoked, disabled, or no longer valid for this connection. Discard the old `profile_ref`, call `atoll_list_agent_profiles` to rediscover active profiles, and confirm with the user if needed.
- `no_profiles_authorized`: No usable agent profile is attached to this OAuth connection. Ask the user to sign in to Atoll, authorize or create an agent profile in Connected Apps / OAuth consent, and reconnect.
- `profile_selector_not_supported`: Do not retry as another actor. Explain the connection limitation and ask the user to reconnect with a client/grant that supports profile selection.

Return to [the Atoll skill overview](../SKILL.md) for the core workflow rules.
