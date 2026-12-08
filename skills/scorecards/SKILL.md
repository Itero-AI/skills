---
name: scorecards
description: Write and manage Itero scorecards, the categories, criteria and rubric wording Itero uses to score a conversation. Works with the Itero connector's tools when it is connected, and with the Itero public API and an API key otherwise. Use when someone asks to list scorecards, build a scorecard from a playbook, methodology or existing scorecard, add criteria, change scorecard settings, publish or unpublish a scorecard, or delete one. Triggers include "create a scorecard," "turn this playbook into a scorecard," "publish this scorecard," "add scoring criteria," "update the rubric," and "why won't this scorecard publish?"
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
  - references/scorecards.md
---

# Scorecards

## Pick the route first

- **Connector route (use this whenever you can).** If the Itero connector's tools are available in this session (for example `find_scorecards`, `create_scorecard` and `get_writing_guide`), do the work with them. The person signed in to Itero when they connected, so this route has no API key: never ask for one, and never tell the person to create or paste one.
- **API route.** If no Itero connector tool is available and `ITERO_API_KEY` is set, follow [API route](#api-route-no-connector) at the end of this file. This is the route for scripts and for assistants that cannot use the connector.
- **Neither.** Tell the person to connect Itero by signing in (in Claude Code: run `/mcp`, choose **itero**, and sign in to Itero in the browser). The connector works for Itero account Owners.

If a connector tool answers that sign-in is needed or has expired, ask the person to sign in again the same way. Do not fall back to an API key on your own.

## With the Itero connector

The tools carry the rules needed at the moment of each step: the writing guide, the draft checks and the publish rules. This skill adds the order of work and the judgment around them.

| Goal | Tool | Notes |
|---|---|---|
| List scorecards, or read one in full | `find_scorecards` | Give a name to read every category, criterion and rubric level. |
| Coaching agents, conversation types and groups | `list_itero_choices` | Use the names it returns. |
| Learn how to write one | `get_writing_guide` with job `scorecard` | Read it before drafting and follow it. |
| Create | `create_scorecard` | Creates the whole scorecard as a draft in one step. |
| Change settings or add a category | `change_scorecard` | One change per call. A published scorecard stays published. |
| Publish or return to draft | `publish_or_unpublish_scorecard` | Only when the person asks. |
| Delete | `delete_practice_content` | Previews the scenarios that use it. |

### Workflow

1. Find out what the scorecard is for: which kind of conversation, voice or chat, and what the source is (a playbook or methodology, an existing scorecard in another format, transcripts of strong and weak conversations, or a description).
2. Call `get_writing_guide` with job `scorecard` and follow it.
3. Show the person an outline before creating anything: the categories in conversation order, each one's kind (QA or Qualitative), and the criteria titles. Agree the outline first; rewording a saved criterion is harder than rewording an outline.
4. Create it with `create_scorecard`. When the draft checks name a problem, fix it and call again. Save despite a problem only when the person insists on the wording.
5. Show the saved draft and say that a draft scores nothing.
6. Publish with `publish_or_unpublish_scorecard` only when the person asks.
7. If the scorecard is for practice, offer to attach it to the scenarios it should score, with `change_practice_scenario`.

### Judgment the tools leave to you

- **Use the company's own words.** Name categories and criteria after the stages and frameworks in their playbook, not generic sales terms.
- **Fewest criteria that cover what matters.** A long scorecard reads as thorough and is a chore to act on. If two criteria would always get the same answer, merge them.
- **QA or Qualitative.** If it either happened or did not, it is QA. If two reasonable reviewers could disagree, it is Qualitative.
- **Write rubric levels only when the material says what good and poor look like.** Otherwise leave all five out and Itero writes them.
- **Changing or removing an existing category or criterion** is not offered by the connector. Tell the person to make that change in the Itero web app; do not delete and rebuild a published scorecard to work around it, because its past scores belong to it.
- **A new scorecard does not rescore old conversations.** If the person expects past conversations scored, use the `conversations` skill and score only the ones they name.

## API route (no connector)

Use this section only when no Itero connector tool is available. It needs an Itero API key in `ITERO_API_KEY`.

Before drafting, read [the writing guide](references/writing-guide.md) and follow it. It is the same guide the connector serves. The API runs no draft checks, so check the draft yourself against its rules before you send it.

> **Mandatory API confirmation:** Before every `POST`, `PUT`, `PATCH`, or `DELETE`, show the exact method, URL, and complete payload (`no body` when applicable), then wait for explicit confirmation. For a delete, also show the template, category, or criterion name and stable ID and require the user to confirm that target.

Use `https://iterogatewayapi.azurewebsites.net` and send `X-API-Key: $ITERO_API_KEY`. Read the key from the environment; never display, log, or paste its value. Load [the generated scorecards reference](references/scorecards.md) for exact schemas, enum subsets, and operation examples.

### Quick start: list scorecards

Project collection fields instead of loading full templates into context.

```bash
curl --fail-with-body --silent --show-error \
  --header "X-API-Key: $ITERO_API_KEY" \
  "https://iterogatewayapi.azurewebsites.net/api/public/v1/scorecard" \
  | jq '(.items? // .) | map({id, name, status, callTypes, interactionType})'
```

### Publish through the API

Publishing is a supported API operation. After every intended category and criterion has been created successfully, preview and confirm this request:

```http
PATCH /api/public/v1/scorecard/{id}/status
Content-Type: application/json

{"status": 1}
```

`status: 0` means Draft and `status: 1` means Published. The template DTO includes `status`. The API rejects an empty template with `ScorecardTemplateCannotPublishEmpty`; publishing requires at least one active criterion inside an active category.

### What do you need?

| Goal | Operation | Guidance |
|---|---|---|
| Create a complete draft | `POST /api/public/v2/scorecard` | One atomic request with categories and criteria. |
| List templates or agents | `GET /api/public/v1/scorecard`, `GET /api/public/v1/agent` | Project agent IDs, names, agentType and interactionType. IDs are tenant-specific. |
| Edit an existing template | `PUT /api/public/v1/scorecard` | Preserve the current fields and nested IDs. |
| Edit categories | `/api/public/v1/scorecard-category` operations | V1 per-entity editing; create parents before children. |
| Edit criteria or rubrics | `/api/public/v1/scorecard-criteria` operations | Match returned rubric IDs by rubrikScale for later customization. |
| Publish or return to draft | `PATCH /api/public/v1/scorecard/{id}/status` | Use 1 to publish or 0 for Draft after a separate confirmation. |
| Delete a draft | `DELETE /api/public/v1/scorecard/{id}` | Delete only the confirmed template ID. |

See [the endpoint map](references/scorecards.md#endpoint-map) for the v1 editing operations.

### Create a scorecard with v2

1. Pick agents from `GET /api/public/v1/agent` by `agentType` plus `interactionType`, never by name. Voice needs qualitative type 0 and QA type 3, both interactionType 0. Chat needs types 4 and 5, both interactionType 1. Never use types 1 or 2. If several coaching agents qualify, ask which one. No agent type is verified for ScreenRecording: add neither that category nor screenRecordingAgentId unless the user supplies the agent ID.
2. Draft a complete payload. Replace the placeholder IDs below with the selected tenant's voice agents. Omit weight for equal weights; an explicit qualitative weight should be 1–1000 (v2 documents 0–1000, but v1 rejected zero). Qualitative rubrics can be omitted for platform AI generation or supplied as all five scales 0–4. QA criteria have neither rubrics nor weight.

   ```json
   {
     "name": "Discovery Call",
     "interactionType": 0,
     "qualitiveAgentId": 123,
     "qaAgentId": 456,
     "categories": [
       {
         "name": "Compliance",
         "scorecardType": 1,
         "criteria": [
           {
             "title": "Disclosed recording",
             "criteria": "Did the rep state that the call is recorded?"
           }
         ]
       },
       {
         "name": "Discovery",
         "scorecardType": 0,
         "criteria": [
           {
             "title": "Identified pain points",
             "criteria": "How well did the rep uncover the prospect pain points?",
             "rubrics": [
               {
                 "rubrikScale": 0,
                 "description": "No pain points identified."
               },
               {
                 "rubrikScale": 1,
                 "description": "One pain point touched on but not explored."
               },
               {
                 "rubrikScale": 2,
                 "description": "Some pain points surfaced."
               },
               {
                 "rubrikScale": 3,
                 "description": "Most pain points surfaced and explored."
               },
               {
                 "rubrikScale": 4,
                 "description": "All key pain points clearly identified."
               }
             ]
           }
         ]
       }
     ]
   }
   ```

   Each category needs a criterion with title and criteria. Chat rejects min/max duration and ScreenRecording categories. interactionType must match both agents. Feedback language values are 0 (Same as transcript), 1 (English) and 2 (Spanish). Send callTags with id and name.
3. Show the exact method, URL and complete payload and wait for confirmation.
4. Send one `POST /api/public/v2/scorecard`. It creates a Draft atomically.
5. On a 400, nothing was saved and no cleanup is needed. Fix the payload, show the revised request, obtain confirmation and resend. For an ambiguous transport error or 500, stop and inspect the outcome before attempting another create.
6. Keep every returned template, category, criterion and rubric ID for later v1 edits.
7. Review the complete draft, then publish with a separately confirmed `PATCH /api/public/v1/scorecard/{id}/status` and `{"status":1}`. Remove an unwanted draft only with a confirmed DELETE of its stable template ID.

### Common Mistakes

| Mistake | Correct approach |
|---|---|
| Claiming a template cannot be published by API | Use `PATCH /scorecard/{id}/status` with `{"status": 1}`. |
| Publishing before review | Review the complete draft and confirm publication separately. |
| Publishing an empty template | Add an active criterion inside an active category first. |
| Correcting `qualitiveAgentId` spelling | Preserve that exact API field spelling. |
| Treating `rubrikScale` as a typo | Preserve the API spelling and match scales to returned rubric IDs. |
| Reusing an agent ID from another tenant | Resolve it from `GET /api/public/v1/agent`. |
| Choosing agents by name | Match agentType and interactionType; ask when several coaching agents qualify. |
| Sending partial, duplicate or NotApplicable rubrics | Omit qualitative rubrics or supply each rubrikScale 0–4 exactly once. |
| Sending rubrics or weight on QA | Both are qualitative only. |
| Sending duration or ScreenRecording on chat | Omit min/max duration and ScreenRecording categories. |
| Mismatching interactionType and agents | Match voice 0 or chat 1 on both agents. |
| Cleaning up after a failed v2 create with 400 | Nothing was saved; correct and confirm a new request. |
| Writing a long criterion (reference answers, lists of objections or script lines) | Keep each criterion to one short sentence naming the behavior. The script itself belongs in the scenario, not the criterion. |
| Confirming a category or criterion delete by listing again | Deletes are soft and the list endpoints keep returning deleted items. Confirm a specific delete in the Itero web app. |
| Listing a template's categories with one `GET /scorecard-category?scorecardTemplateId=N` | That call returns only qualitative (type 0) categories unless `type=1` is passed. List type 0 and type 1 separately (observed live 2026-11-05). |

### Error quick reference

| Response | What to do |
|---|---|
| `400 ScorecardTemplateCannotPublishEmpty` | Add and activate at least one category and criterion, then confirm a new publish request. |
| `400` | Compare required fields and per-operation enum values with the generated schema. |
| `401` | Confirm the key exists and is valid without printing it. |
| `403` | Explain that the key lacks permission; do not retry unchanged. |
| `404` | Re-list the relevant parent resource and verify ID threading. |
| `400 CallDurationNotAllowedForChat` | Remove min/max duration from chat scorecards. |
| `400 ScreenRecordingNotAllowedForChat` | Remove ScreenRecording categories from chat scorecards. |
| `400` for a partial rubric set | Omit qualitative rubrics or supply all five scales 0–4 exactly once. |
| `429` | The gateway's rate limit (about 50 writes in a burst). Wait the body's `retryAfterSeconds` (60 when observed), then resend the same request. |
| `500` or ambiguous transport error | Stop; preserve the response without secrets and verify whether a draft exists before another create. |
