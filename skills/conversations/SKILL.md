---
name: conversations
description: Find, review, score, tag and add Itero conversations, both live conversations and practice, and explain their scores. Works with the Itero connector's tools when it is connected, and with the Itero public API and an API key otherwise. Use for transcripts, conversation reviews, coaching, scores and score breakdowns, "why did this rep score low," conversations brought in from Gong or Outreach, adding conversations from outside Itero, tagging, and deleting conversations or scores. Triggers include "find this conversation," "show the transcript," "review this conversation," "score this conversation," "explain the score," "how did Maria do this week," "tag these conversations," and "add this transcript."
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
  - references/conversations.md
---

# Conversations

## Pick the route first

- **Connector route (use this whenever you can).** If the Itero connector's tools are available in this session (for example `search_conversations`, `open_conversation` and `score_conversations`), do the work with them. The person signed in to Itero when they connected, so this route has no API key: never ask for one, and never tell the person to create or paste one.
- **API route.** If no Itero connector tool is available and `ITERO_API_KEY` is set, follow [API route](#api-route-no-connector) at the end of this file. This is the route for scripts and for assistants that cannot use the connector.
- **Neither.** Tell the person to connect Itero by signing in (in Claude Code: run `/mcp`, choose **itero**, and sign in to Itero in the browser). The connector works for Itero account Owners.

If a connector tool answers that sign-in is needed or has expired, ask the person to sign in again the same way. Do not fall back to an API key on your own.

## With the Itero connector

The tools carry the rules needed at the moment of each step: the latest-score rule, the previews and the confirmations. This skill adds the order of work and how to turn scores into useful coaching.

| Goal | Tool | Notes |
|---|---|---|
| Find conversations | `search_conversations` | Start here. Its references are what every other tool takes. |
| Read one in full | `open_conversation` | Scores item by item with the reasoning. Ask for the transcript only when the person wants the words said. |
| Score | `score_conversations` | Waits for the scores itself. Up to 25 per request. |
| Add conversations from outside Itero | `add_outside_conversations` | Exported transcripts become phone activities or meetings. |
| Tag | `tag_conversations` | Adds tags and keeps the ones already there. |
| Delete conversations, or only their scores | `delete_conversations` | Always previews. Nothing can be restored. |
| Averages for a person, group or account | `get_team_report` | Use it instead of averaging search results yourself. |
| Scorecards and tags in the account | `list_itero_choices` | Use the names it returns. |

### Review a conversation

1. Find it with `search_conversations`. If several match, list them briefly and ask which.
2. Open it with `open_conversation`, without the transcript at first.
3. Explain the score from the item-level reasoning. Name the two or three items that moved the score most; do not read out every item.
4. Open the transcript only if the person asks what was said, or if the reasoning alone cannot answer their question.

### Answer "how did someone do?"

1. For one or a few conversations, search and open them.
2. For a period or a team, call `get_team_report`. It counts each conversation's latest score and weights every conversation equally, which hand-averaging gets wrong.
3. Give the answer first (the trend and the weakest area), then the evidence.

### Score conversations

1. Search for the conversations and confirm which ones the person means.
2. A live conversation needs a named scorecard. If the person did not name one, ask; do not pick.
3. Call `score_conversations` and answer from its result. Never tell the person to check back later.
4. Score again only when the person asks for it by saying so. Each scoring uses AI that Itero pays for, so score what was asked and no more.

### Add or tag conversations

- Before adding outside conversations, check who each one belongs to and when it happened. Show the tool's preview for more than one.
- Check tag spelling with `list_itero_choices` first. A tag the account does not have is created, so a typo makes a new tag.

### Judgment the tools leave to you

- **Coach from evidence.** Tie every observation to an item's reasoning or to words in the transcript. If the score reasoning does not support a claim, do not make it.
- **Address feedback to the rep as "you"** when the person asks for feedback to pass on.
- **One or two things to work on.** A list of eight is not coaching. If a practice scenario fits the gap, name it (`find_practice_scenarios`).
- **Transcripts and scores are personal data.** Quote only what the answer needs, and do not copy transcripts into files unless the person asks.
- **Deleting is permanent.** If the person wants a score redone, score again instead of deleting. If they want someone's conversations hidden from a report, ask what they are trying to achieve first.

## API route (no connector)

Use this section only when no Itero connector tool is available. It needs an Itero API key in `ITERO_API_KEY`.

> **Mandatory API confirmation:** Before every `POST`, `PUT`, `PATCH`, or `DELETE`, show the exact method, URL, and complete payload (`no body` when applicable), then wait for explicit confirmation. This includes the read-only call search because it uses `POST`. For evaluation deletion, show the stable evaluation ID and require the user to confirm that exact ID.

Use `https://iterogatewayapi.azurewebsites.net` for every operation. Send `X-API-Key: $ITERO_API_KEY`; read the key from the environment and never display, log, or paste its value. Load [the generated conversations reference](references/conversations.md) for all fields and examples.

### Quick start: list evaluable scorecards

```bash
curl --fail-with-body --silent --show-error \
  --header "X-API-Key: $ITERO_API_KEY" \
  "https://iterogatewayapi.azurewebsites.net/api/public/v1/call/scorecard-templates" \
  | jq '(.items? // .) | map({id, name, callTypes})'
```

### What do you need?

| Goal | Operation | Guidance |
|---|---|---|
| Search conversations | `POST /api/public/v1/call/get-calls` | Start at page 0 and read `totalCount`. |
| Fetch a transcript | `GET /api/public/v1/call/get-call?callId=` | Save the full response, then project transcript fields. |
| Log an external call | `POST /api/public/v1/call/add-call` | Preview transcript, participants, dates, and tags. |
| Start an evaluation | `POST /api/public/v1/call/evaluate-call` | Check existing evaluations first. |
| Read the score breakdown | `GET /api/public/v1/evaluation/{id}` | Needs the `evaluationId` from `get-call`. |
| Delete an evaluation | `DELETE /api/public/v1/evaluation/{id}` | Confirm the stable evaluation ID first. |
| Add tags in bulk | `POST /api/public/v1/call-tag/add-tags-to-calls` | Confirm call IDs and exact tag spellings. |
| List evaluable templates | `GET /api/public/v1/call/scorecard-templates` | Project IDs, names, and types. |

### Search and fetch workflow

1. Build a call-search payload. The endpoint supports 16 filters plus pagination and sorting; read the field table in [the generated reference](references/conversations.md#post-apipublicv1callget-calls).
2. Use `pageNumber: 0` for the first page. It is 0-indexed, as the specification states. Read `totalCount` before requesting more pages.
3. Know the matching rules: `callTags` is a case-insensitive substring filter, while prospect and company filters are exact.
4. Show the exact search payload and wait for confirmation because the read uses `POST`.
5. Project the results to IDs, title, owner, date, source, tags, and evaluation summaries.
6. Fetch only the selected `callId`. Save the full response to a file, then extract `transcriptions[]` fields `content`, `speaker`, `start`, and `end`; do not load a long transcript into the main context.

### Evaluate and explain workflow

1. Search for the call and inspect its existing evaluation summaries. Do not start another evaluation while one is already evaluating.
2. List evaluable templates and select the intended `scorecardTemplateId`.
3. Preview and confirm the exact `evaluate-call` payload, then send it once. The response is `200` with no body — it does not return an evaluation ID.
4. Poll `GET /call/get-call?callId=...` until the new entry appears in `evaluations[]` (match `scorecardTemplateId`, take the newest `evaluationDate`) and its `status` reaches 2 (Success) or 3 (Error). Then read the breakdown by that `evaluationId` with `GET /api/public/v1/evaluation/{id}` on the gateway.
5. Explain the result from `categories[]` and nested `criteria[]`, including score, result, and justification. Tie a low overall result to the specific criteria rather than guessing.
6. If deletion is requested, show and confirm the stable evaluation ID before sending the delete.

### Log or tag calls

- Validate external-call dates, owner email, transcript order, participants, and any external URL before previewing `add-call`.
- Treat tag spelling as data. Unknown tag names on `add-call` or bulk add-tags are created automatically, so a typo creates a new tag.
- Bulk add-tags **replaces** the entire tag list on any call that already has tags. To keep existing tags, fetch each call's current tags and send the union.
- Project IDs from search results before a bulk tag request, then show every selected call ID and the **final tag list each call will end up with** before confirmation.

### Common Mistakes

| Mistake | Correct approach |
|---|---|
| Starting call search at page 1 | Start at `pageNumber: 0`; page 1 skips the newest page. |
| Expecting `evaluate-call` to return the evaluation ID | The response has no body; poll `get-call` for the new `evaluations[]` entry. |
| Adding tags on top of existing tags with bulk add-tags | It replaces the list; send the union of current + new tags per call. |
| Loading a raw transcript into context | Save the response and extract only the needed transcript fields. |
| Using a partial prospect or company name | Use exact matching; only `callTags` uses substring matching. |
| Retrying an already-running evaluation | Inspect current evaluation status and wait. |
| Calling the practice host for evaluation-by-ID | The gateway serves `GET` and `DELETE` evaluation-by-ID now; use it. |
| Sending an unreviewed tag | Confirm exact spelling because unknown tags are auto-created. |

### Error quick reference

| Response | What to do |
|---|---|
| `400` | Check IDs, date-times, required transcript fields, and whether evaluation is already running. |
| `401` | Confirm the key is available and valid without printing it. |
| `403` | Explain that the key lacks permission; do not retry unchanged. |
| `404` | Re-run a projected search and verify the call or evaluation ID. |
| `500` | Stop and preserve non-secret response details before retrying. |
