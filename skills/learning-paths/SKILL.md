---
name: learning-paths
description: Build, change, assign and track Itero learning paths and certifications. Works with the Itero connector's tools when it is connected, and with the Itero public API and an API key otherwise. Use when someone asks to list or inspect learning paths, create a learning path or certification, turn a playbook into a certification, assign practice to people or groups, change a due date, restart someone's attempt, or see who has finished. Triggers include "assign this learning path," "list learning paths," "create a certification," "turn this playbook into a certification," "change the due date," "who has finished onboarding," and "assign it to everyone below 70."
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
  - references/learning-paths.md
---

# Learning Paths

## Pick the route first

- **Connector route (use this whenever you can).** If the Itero connector's tools are available in this session (for example `find_learning_paths`, `create_learning_path` and `assign_learning_path`), do the work with them. The person signed in to Itero when they connected, so this route has no API key: never ask for one, and never tell the person to create or paste one.
- **API route.** If no Itero connector tool is available and `ITERO_API_KEY` is set, follow [API route](#api-route-no-connector) at the end of this file. This is the route for scripts and for assistants that cannot use the connector.
- **Neither.** Tell the person to connect Itero by signing in (in Claude Code: run `/mcp`, choose **itero**, and sign in to Itero in the browser). The connector works for Itero account Owners.

If a connector tool answers that sign-in is needed or has expired, ask the person to sign in again the same way. Do not fall back to an API key on your own.

## With the Itero connector

The tools carry the rules needed at the moment of each step, including the preview of who is assigned and who gets Itero's email. This skill adds the order of work, the recipe below, and the judgment around them.

| Goal | Tool | Notes |
|---|---|---|
| List learning paths and certifications, or read one in full | `find_learning_paths` | A name returns its scenarios, passing scores and everyone assigned by status. |
| Create | `create_learning_path` | Takes published scenarios in order. Assigns nobody. |
| Change | `change_learning_path` | Only what you give changes; everyone assigned keeps their assignment. |
| Assign to people, groups, or by a score rule | `assign_learning_path` | Always previews first. |
| See how people are doing | `get_team_report` | Progress and scores for a person, a group or the whole account. |

### Assigning

1. Open the learning path with `find_learning_paths` so you know who is already assigned.
2. Call `assign_learning_path` and show its preview as it is: who is newly assigned and emailed, who is skipped and keeps their progress, and who starts again.
3. Let the person leave anyone out, then confirm.

- To restart someone who completed, failed or was cancelled, assign them again; the preview lists them separately. Someone in progress keeps their progress.
- A score rule ("everyone whose average on Discovery is below 70 since 1 October") needs a scorecard and a start date. People with no scores are listed and not assigned; say so, and offer to assign them by name.
- A due date is optional. Suggest one when the person gives a deadline in passing ("before the kickoff").

### Recipe: turn a playbook into a certification

This runs across four skills. Do the steps in order and stop at each point marked **ask**.

1. **Read the playbook and agree the plan.** List the stages or skills it teaches. Propose, in a few lines: three to six scenarios from easier to harder, one scorecard, the passing score, whether people can retry, and who should get it. **Ask** the person to agree or adjust the plan before you create anything.
2. **Persona.** Follow the `personas` skill: reuse a persona that fits, or create one. Tell the person that a new persona brings Itero's default scenarios with it.
3. **Scorecard.** Follow the `scorecards` skill to create the scorecard as a draft from the playbook's own stages. Show it. **Ask** before publishing; a scorecard must be published to score.
4. **Scenarios.** Follow the `scenarios` skill to create the scenarios as drafts with that scorecard attached. Make the first one cooperative. Check that every scenario gives the prospect a fact for each question the scorecard expects. Show them. **Ask** before publishing; a learning path takes published scenarios.
5. **Certification.** Call `create_learning_path` with the scenarios in order, the passing score or scores, and the retry setting. A certification needs at least one passing score.
6. **Assign.** Call `assign_learning_path`, show the preview, and **ask** before confirming. This is the step that sends Itero's email.
7. **Close the loop.** Tell the person what now exists, by name, and that `find_learning_paths` or `get_team_report` will show progress later.

If a step fails partway, say exactly what exists and what does not, and continue from there. Do not start over.

### Judgment the tools leave to you

- **Order is teaching.** Put the cooperative scenario first and the hardest last. Require the order only when later scenarios depend on earlier ones.
- **A passing score is a promise.** Changing it later applies to everyone still working through the certification. Agree it before assigning.
- **Removing a scenario** from a learning path people are working through also removes what they recorded on it. Show the tool's preview and suggest adding the replacement before removing the old one.
- **Deleting a learning path** is not offered by the connector. Tell the person to do it in the Itero web app.

## API route (no connector)

Use this section only when no Itero connector tool is available. It needs an Itero API key in `ITERO_API_KEY`.

> **Mandatory API confirmation:** Before every `POST`, `PUT`, `PATCH`, or `DELETE`, show the exact method, URL, and complete payload (`no body` when applicable), then wait for explicit confirmation. For a delete, also show the learning-path name and stable ID and require the user to confirm that target. For assignment and reassignment, name every affected learner in the preview.

Use `https://iterogatewayapi.azurewebsites.net` and send `X-API-Key: $ITERO_API_KEY`. Read the key from the environment; never display, log, or paste its value. Load [the generated learning-paths reference](references/learning-paths.md) for exact schemas and examples.

### Quick start: list learning paths

Project only the fields needed for selection.

```bash
curl --fail-with-body --silent --show-error \
  --header "X-API-Key: $ITERO_API_KEY" \
  "https://iterogatewayapi.azurewebsites.net/api/public/v1/learning-path" \
  | jq '(.items? // .) | map({id, title, type, isOrdered, stagesAmount})'
```

### What do you need?

| Goal | Operation | Guidance |
|---|---|---|
| Find a learning path | `GET /api/public/v1/learning-path` | Project IDs and names. |
| Inspect one path | `GET /api/public/v1/learning-path/{id}` | Read details before assigning. |
| Assign learners | `POST /api/public/v1/learning-path/{id}/assign` | Use each user's `tenantUserId`. |
| Start a fresh attempt | `POST /api/public/v1/learning-path/{id}/reassign` | Explain that progress does not continue. |
| Edit a path or certification | `PUT /api/public/v1/learning-path/{id}` | **Replace-semantics:** users omitted from `assignments` are unassigned, and omitting the field removes ALL active assignments. GET first, echo current `assignments` and `stages` back verbatim, and show how many assignments the payload preserves. |
| Work with other record operations | Relevant generated operation | Follow the exact schema; detailed CRUD guidance lives in the reference. |
| Delete a path | `DELETE /api/public/v1/learning-path/{id}` | Confirm name and ID. |

### Assignment workflow

1. List the learning paths with a projection and identify the intended path.
2. List users through `GET /api/public/v1/user`, showing name, `id`, and `tenantUserId` for selection.
3. Copy `tenantUserId`—not `id`—into every assignment or reassignment item. The wrong value can target another user or return `400`.
4. Choose assign to create or adjust an assignment while preserving progress. Choose reassign only when the user intends a fresh attempt.
5. Validate any due date as a future UTC date-time.
6. Preview the path, each learner, due date, and exact payload; then wait for confirmation.

### Common Mistakes

| Mistake | Correct approach |
|---|---|
| Sending the user record's `id` | Send `tenantUserId` for assignment and reassignment. |
| Renaming a path with a metadata-only PUT | `PUT` reconciles: omitted `assignments` unassigns everyone. Echo the current assignments and stages back in the payload. |
| Treating reassign as a due-date edit | Use it only when a fresh attempt is intended. |
| Guessing a path or person from a name | List and show stable identifiers before previewing the write. |
| Sending a local time or past due date | Convert to a future UTC date-time. |
| Loading complete collections into context | Project names and IDs or save raw JSON to a file. |

### Error quick reference

| Response | What to do |
|---|---|
| `400` | Check `tenantUserId`, path ID, due date, required fields, and enum values. |
| `401` | Confirm the key is available and valid without printing it. |
| `403` | Explain that the key lacks permission; do not retry unchanged. |
| `404` | Refresh the path and user lists and verify both identifiers. |
| `500` | Stop and preserve the response details without credentials. |
