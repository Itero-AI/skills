---
name: scenarios
description: Write and manage Itero practice scenarios, the situations reps practice against. Works with the Itero connector's tools when it is connected, and with the Itero public API and an API key otherwise. Use when someone asks to list, create, change, publish, unpublish or delete a practice scenario, build scenarios from a playbook, transcript or description, write a variation of a scenario, attach a scorecard, turn screen recording on or off, or needs conversation types or communication styles. Triggers include "create a scenario," "build a roleplay," "make an objection-handling drill," "make it harder," "copy this scenario," "publish the scenario," "put it back to draft," "attach this scorecard," "update the scenario," and "delete the scenario."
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
  - references/writing-guide.md
  - references/scenarios.md
---

# Scenarios

## Pick the route first

- **Connector route (use this whenever you can).** If the Itero connector's tools are available in this session (for example `find_practice_scenarios`, `create_practice_scenarios` and `get_writing_guide`), do the work with them. The person signed in to Itero when they connected, so this route has no API key: never ask for one, and never tell the person to create or paste one.
- **API route.** If no Itero connector tool is available and `ITERO_API_KEY` is set, follow [API route](#api-route-no-connector) at the end of this file. This is the route for scripts and for assistants that cannot use the connector.
- **Neither.** Tell the person to connect Itero by signing in (in Claude Code: run `/mcp`, choose **itero**, and sign in to Itero in the browser). The connector works for Itero account Owners.

If a connector tool answers that sign-in is needed or has expired, ask the person to sign in again the same way. Do not fall back to an API key on your own.

## With the Itero connector

The tools carry the rules needed at the moment of each step: the writing guide, the draft checks, the previews and the confirmations. This skill adds the order of work and the judgment around them. Do not restate the guide or build your own confirmation step; show the tool's preview and let the person decide.

| Goal | Tool | Notes |
|---|---|---|
| Find scenarios, or read one in full | `find_practice_scenarios` | Give `openScenario` to read one. Read a scenario that works before writing a variation of it. |
| Exact names for conversation types, communication styles and scorecards | `list_itero_choices` | Use the names it returns; never guess. |
| Learn how to write one | `get_writing_guide` with job `scenario` | Read it before every drafting session and follow it. |
| Create | `create_practice_scenarios` | Saves drafts, up to 20 per request. Several come back as a preview first. |
| Change | `change_practice_scenario` | Only the settings given change. A live scenario stays live. |
| Put live or take offline | `publish_or_unpublish_scenarios` | Only when the person asks. Taking one offline pauses its stage in learning paths. |
| Delete | `delete_practice_content` | Always previews what else the delete touches. |

### Workflow

1. Understand the source. A playbook, a transcript of a live conversation, an existing scenario, or a description. If it is only a description, ask what the rep should practice, who the prospect is, and where reps struggle.
2. Choose the persona with `find_personas`. Reuse one that fits. If none fits, use the `personas` skill first; a scenario needs a persona before it can go live.
3. Choose the scorecard. Open it with `find_scorecards` and read its criteria, so the scenario gives the prospect a fact for every question the scorecard expects the rep to ask.
4. Call `get_writing_guide` with job `scenario` and follow it.
5. Plan the set before writing it, and tell the person the plan in a few lines: each scenario's name, its kind, and what makes it easier or harder. Start every set with one smooth, cooperative scenario.
6. Create the drafts with `create_practice_scenarios`. When the draft checks name a problem, fix the text and call again. Save with a problem only when the person insists on the wording.
7. Say that the scenarios are drafts and nothing is live. Publish with `publish_or_unpublish_scenarios` only when the person asks.

### Judgment the tools leave to you

- **A variation is one change.** Read the working scenario with `openScenario`, keep its text, and change one thing: the objection, the stakes, or how guarded the prospect is. Rewriting from scratch loses what made it work.
- **"Harder" is never "ruder."** Add objections, raise the stakes in the context, or make the prospect more guarded. The guide explains how; the draft checks reject a hostile prospect.
- **A transcript of a live conversation** can become a Live Simulation (the prospect follows the transcript) or the source for a written scenario (you extract the situation and the objections). Ask which the person wants. Either way, replace every real name, number and contact detail with made-up ones before saving.
- **Details belong on the scenario, the buyer type on the persona.** If you are about to change a persona to fit one scenario, put the detail on the scenario instead.
- **Screen recording** records the rep's screen. Turn it on only when the person asks, and say so when you do.
- **Changing a live scenario** is safe with `change_practice_scenario`; read the answer and tell the person the final state it reports.

### Longer recipes

"Turn this playbook into a certification" runs across personas, a scorecard, scenarios and a learning path. The steps are in the `learning-paths` skill.

## API route (no connector)

Use this section only when no Itero connector tool is available. It needs an Itero API key in `ITERO_API_KEY`.

Before drafting, read [the writing guide](references/writing-guide.md) and follow it. It is the same guide the connector serves. The API runs no draft checks, so check the draft yourself against every rule the guide marks (checked) before you send it.

> **Mandatory API confirmation:** Before every `POST`, `PUT`, `PATCH`, or `DELETE`, show the exact method, URL, and complete payload (`no body` when applicable), then wait for explicit confirmation. For a delete, also show the scenario name and stable ID and require the user to confirm that target. This rule also applies when a non-GET operation appears harmless.

Use `https://iterogatewayapi.azurewebsites.net` and send `X-API-Key: $ITERO_API_KEY`. Read the key from the environment; never display, log, or paste its value. Load [the generated scenarios reference](references/scenarios.md) for exact schemas and enums.

### Quick start: list scenarios safely

Scenario lists can be extremely large. Project only selection fields or redirect the raw JSON to a file; never load the full list into the conversation.

```bash
curl --fail-with-body --silent --show-error \
  --header "X-API-Key: $ITERO_API_KEY" \
  "https://iterogatewayapi.azurewebsites.net/api/public/v1/practice-scenario" \
  | jq '(.items? // .) | map({id, practiceScenarioName, personaId, practiceScenarioType, scorecardTemplateId})'
```

### What do you need?

| Goal | Operation | Guidance |
|---|---|---|
| Find a scenario | `GET /api/public/v1/practice-scenario` | Project fields before selecting a record. |
| List call types | `GET /api/public/v1/practice-scenario/call-types` | Use the returned IDs rather than guessing. |
| List communication styles | `GET /api/public/v1/practice-scenario/communication-styles` | Use the returned IDs in payloads. |
| Create a scenario | `POST /api/public/v1/practice-scenario` | Resolve persona and related IDs first. |
| Update or attach a scorecard | `PUT /api/public/v1/practice-scenario` | Start from the complete current record. The scenario must be a draft. |
| Copy an existing scenario | `POST /api/public/v1/practice-scenario/duplicate` | Faster and safer than rebuilding by hand. The copy is a draft. |
| Publish or unpublish | `PATCH /api/public/v1/practice-scenario/{id}/status` | `status=0` publishes, `status=1` returns it to draft. |
| Delete a scenario | `DELETE /api/public/v1/practice-scenario/{id}` | Confirm the name and ID. |

### Workflow

1. List scenarios with a projection and identify the intended record or confirm a new one is needed.
2. Resolve the persona, call type, communication style, and scorecard IDs before drafting.
3. Read the exact operation in [the generated reference](references/scenarios.md).
4. Write `keyBehaviorsOpinions` from the simulated person's point of view, following the authoring rules in [the generated reference](references/scenarios.md): conversation-discipline template, fact-block design, and behavior-rule design.
5. Check the scenario's status before updating. A published scenario must be moved to draft first (`?status=1`), updated, then republished (`?status=0`) — three calls, and it is out of practice in between, so confirm that before starting.
6. Fetch the complete object for an update and change only what the user requested — but never trust the fetched persona overrides: GET can return synthesized `personaBotName`, `personaCompany`, and `personaTitle` values that were never stored. Set `personaBotName` to the intended value and null `personaCompany`/`personaTitle` unless a B2B override is genuinely wanted.
7. Show the exact request — including those three override fields — and wait for confirmation before sending it.
8. When building a variant of something that already works, duplicate it and edit the copy instead of writing a new scenario from scratch. Re-attach any files, which duplication does not copy.
9. Publish deliberately. State the outcome in words when confirming a status change, because `0` means published and `1` means draft — the reverse of scorecards. An update never republishes on its own; the scenario stays in draft until you publish it.

### Common Mistakes

| Mistake | Correct approach |
|---|---|
| Loading hundreds of full scenarios into context | Project IDs, names, and relationship IDs, or save the response to a file. |
| Putting stable personality traits on every scenario | Keep reusable traits on the persona and situation-specific facts on the scenario. |
| Writing behavior from the rep's point of view | Describe what the simulated customer knows, believes, and does. |
| Bundling several facts on one line | One fact per line under a "reveal each fact only when asked" header. |
| Giving the persona a chatty trait alongside reveal rules | Keep personality flat; conflicting instructions make the bot info-dump. |
| Numeric dates or ungrouped digit strings in facts | Write dates in words and long numbers in comma-separated spoken groups. |
| Judgment-based break conditions ("a genuine reason") | Use generous triggers: "when they make a reasonable attempt, let it go." |
| Round-tripping fetched persona overrides in a PUT | GET can synthesize `personaBotName`/`personaCompany`/`personaTitle`; set them deliberately, nulling company/title unless intended. |
| `PUT`-ing a published scenario | Only drafts can be updated. Unpublish, update, republish — and say that it goes dark in between. |
| Leaving a scenario in draft after a failed update | It was live before you started. Republish it rather than stranding it. |
| Assuming `status: 1` publishes a scenario | Scenario status is inverted: `0` is published, `1` is draft. |
| Expecting a duplicate to be live | Duplicates are always drafts, and their attached files are not copied. |
| Flipping `requiresScreenRecording` silently | Recording someone's screen is an explicit choice; name it in the confirmation. |
| Dropping `requiresScreenRecording` from a `PUT` | Carry it forward, or the update turns recording off. |
| Guessing related IDs or enum values | Read the list endpoints and generated schema first. |
| Sending a partial `PUT` | Carry forward all fields that should remain unchanged. |

### Error quick reference

| Response | What to do |
|---|---|
| `400` on an update | Most likely the scenario is published — only drafts can be updated. Check its status before rereading the payload. |
| `400` | Check required fields, enum values, and referenced persona or scorecard IDs. |
| `401` | Confirm the key is available and valid without printing it. |
| `403` | Explain that the key lacks permission; do not retry unchanged. |
| `404` | Refresh the projected scenario list and verify the ID. |
| `500` | Check the complete payload against the schema, then stop if the service still fails. |
