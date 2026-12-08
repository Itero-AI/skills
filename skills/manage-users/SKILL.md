---
name: manage-users
description: Manage the people and groups in an Itero account. Works with the Itero connector's tools when it is connected, and with the Itero public API and an API key otherwise. Use when someone asks to list or find people, add one or a few people, change a name, role, active status or group membership, deactivate or reactivate someone, delete someone, or create, rename or delete a group. Triggers include "add a user," "change their role," "move them to this group," "deactivate this rep," "offboard this user," "create a group," and "delete this user." Use upload-users for a CSV or a larger list.
user-invocable: true
license: MIT
metadata:
  author: itero
  version: "3.0.0"
  homepage: https://iteroapp.ai
  source: https://github.com/Itero-AI/skills
inputs:
  - name: ITERO_API_KEY
    description: Only for the API route, when the Itero connector is not connected. Itero public API key. A named tenant may use ITERO_API_KEY_<NAME>.
    required: false
references:
  - references/users.md
---

# Manage Users

## Pick the route first

- **Connector route (use this whenever you can).** If the Itero connector's tools are available in this session (for example `find_people`, `change_people` and `list_groups`), do the work with them. The person signed in to Itero when they connected, so this route has no API key: never ask for one, and never tell the person to create or paste one.
- **API route.** If no Itero connector tool is available and `ITERO_API_KEY` is set, follow [API route](#api-route-no-connector) at the end of this file. This is the route for scripts and for assistants that cannot use the connector.
- **Neither.** Tell the person to connect Itero by signing in (in Claude Code: run `/mcp`, choose **itero**, and sign in to Itero in the browser). The connector works for Itero account Owners.

If a connector tool answers that sign-in is needed or has expired, ask the person to sign in again the same way. Do not fall back to an API key on your own.

## With the Itero connector

The tools carry the rules needed at the moment of each step: who is skipped, who gets an invitation, and the previews and confirmations. This skill adds the order of work and the judgment around them.

| Goal | Tool | Notes |
|---|---|---|
| List or find people | `find_people` | Filter by role, group, active status, or part of a name or email. |
| Add people | `add_people` | Always previews. Itero emails each added person an invitation. |
| Change role, groups, active status or a name | `change_people` | Only what you give changes. |
| Delete people | `delete_people` | Permanent. Always previews. |
| List groups | `list_groups` | To see who is in one, use `find_people` with that group. |
| Create, rename or delete a group | `create_group`, `rename_group`, `delete_groups` | Deleting a group keeps its people. |
| Check who you are connected as | `get_connected_account` | Use it when it matters whose account a change lands in. |

### Workflow

1. Find the person or group first with `find_people` or `list_groups`. If a name matches more than one person, show the matches with their emails and ask which.
2. Make the change with the matching tool. For more than one person, show the tool's preview and wait for the person's answer.
3. Say what changed in a sentence. Do not list the whole account back.

For a spreadsheet or a long list of new people, use the `upload-users` skill.

### Judgment the tools leave to you

- **Offer deactivating before deleting.** Deactivating keeps the person's record, conversations and scores and can be undone. Delete only when the person asks for it in so many words.
- **Say that adding sends an invitation** before you confirm, so nobody is surprised by the email.
- **Create the group before adding people to it.** `add_people` puts people in existing groups only.
- **Groups have consequences.** They decide who gets a learning path and they limit scorecards and reports. Before deleting or emptying a group, say what it is used for if you know.
- **Roles.** Owner runs the account. Manager, Coach and Rep are the working roles. If the person asks for "an admin", they mean Owner; confirm before granting it.

## API route (no connector)

Use this section only when no Itero connector tool is available. It needs an Itero API key in `ITERO_API_KEY`.

> **Mandatory API confirmation:** Before every `POST`, `PUT`, `PATCH`, or `DELETE`, show the exact method, URL, and complete payload (`no body` when applicable), then wait for explicit confirmation. For a delete, also show the user's name, email, and stable ID and require the user to confirm that target. State that deletion is permanent and cannot be undone, and offer the reversible alternative: PUT the complete record with `isActive: false`. Creating a user can send an invitation email, so include that effect in the confirmation.

Use `https://iterogatewayapi.azurewebsites.net` and send `X-API-Key: $ITERO_API_KEY`. Read the key from the environment; never display, log, or paste its value. Use only the canonical `/api/public/v1/user` endpoint for user records. Load [the generated users reference](references/users.md) for exact schemas and verified role behavior.

For a CSV or roughly five or more users, use the `upload-users` skill instead.

### Quick start: list users

Filter on the server when possible and project only identification fields.

```bash
curl --fail-with-body --silent --show-error \
  --header "X-API-Key: $ITERO_API_KEY" \
  "https://iterogatewayapi.azurewebsites.net/api/public/v1/user?isActive=true" \
  | jq '(.items? // .) | map({id, tenantUserId, name, email, role, isActive})'
```

### What do you need?

| Goal | Operation | Guidance |
|---|---|---|
| List or filter users | `GET /api/public/v1/user` | Use `role` and `isActive`, then project fields. Roles are `Owner`, `Coach`, `Manager`, `Representative`. |
| List groups | `GET /api/public/v1/get-user-groups` | Copy exact group names. |
| Create a user | `POST /api/public/v1/user` | Check the email and explain the invitation first. |
| Update, deactivate, or reactivate | `PUT /api/public/v1/user` | Start from the complete current record and send tenantUserId as id. Deactivation preserves the record, role and groups; reactivation consumes a seat and can fail with NotEnoughSeats. |
| Delete a user | `DELETE /api/public/v1/user/{id}` | Send tenantUserId as {id}. Deletion is permanent and frees an active Representative or Manager seat immediately; offer reversible deactivation. |

### Workflow

1. List users through the canonical endpoint and show enough fields to disambiguate the person.
2. List user groups before changing membership; preserve the exact spelling and capitalization.
3. Read the selected operation in [the generated reference](references/users.md).
4. For updates, start from the current complete object and change only the requested fields.
5. Preview the exact request and its effects, then wait for confirmation.
6. Re-list or inspect the response to verify the result without dumping the full collection.

### Common Mistakes

| Mistake | Correct approach |
|---|---|
| Using a duplicate list route | Use only `GET /api/public/v1/user`. |
| Sending the global id to PUT or DELETE | Send tenantUserId as PUT id or DELETE {id}; these are spec-documented, not live-tested. |
| Sending a partial update | Carry forward fields that must not change. |
| Silently creating a user | Explain that successful creation sends an invitation email. |
| Deleting when deactivation meets the goal | Prefer the reversible update unless deletion is explicit. |
| Assuming roles are only `Manager` and `Representative` | There are four: `Owner`, `Coach`, `Manager`, `Representative`. Filtering on the old pair silently drops users. |
| Sending `Manager` to create an administrator | `Owner` is the administrative role; `Manager` is now a narrower front-line role. |
| Guessing why a write returned `403` | Read the verified role note in the generated reference. |

### Error quick reference

| Response | What to do |
|---|---|
| `400 NotEnoughSeats` | Do not retry; ask the user to free a seat or change the plan. |
| `400` | Check required fields, role values, group names, and identifier choice. |
| `401` | Confirm the key is available and valid without printing it. |
| `403` | Follow the verified role guidance in the generated reference. |
| `404` | Re-list users and verify the operation's required identifier. |
