*Last Edited: 2026-12-08 12:00*

# Conversation and Evaluation Notes

<!-- gotchas -->
## Conversation gotchas

<!-- fact:pagination-zero-indexed -->
### Call-search pages start at zero

`pageNumber` on `POST /api/public/v1/call/get-calls` is 0-indexed. The specification now agrees. Pages 0, 1, and 2 returned disjoint results in live verification; starting at `pageNumber: 1` silently skips the newest page. Use `pageNumber: 0` for the first page and read `totalCount` to plan later pages. Omitting the defaults returned page 0 and size 10 (verified 2026-09-29).

<!-- fact:evaluation-host-exception -->
### Read and delete evaluations through the gateway

`GET /api/public/v1/evaluation/{id}` and `DELETE /api/public/v1/evaluation/{id}` run on the gateway like every other conversation operation. Until late 2026 the gateway returned `503` for these two and they had to be called on the practice host; a gateway `GET` answered in under a second on 2026-12-08. If you have a script that still calls the practice host for them, point it at the gateway.

<!-- fact:tags-autocreate -->
### Check new tag names before writing

Unknown tag names sent to add-call or add-tags are created automatically. Show the final tag names before the write so a spelling or capitalization mistake does not create an unwanted tag.

<!-- fact:add-tags-replaces -->
### Bulk tagging replaces the whole tag list

`POST /api/public/v1/call-tag/add-tags-to-calls` overwrites: on any call that already has tags, the provided list fully replaces the existing tags. Sending `["follow-up"]` to a call tagged `vip` leaves it tagged only `follow-up`.

To append instead of replace, fetch each selected call's current tags first and send the union of current + new tags per call. Always show the final tag list each call will end up with — not just the tags being added — in the confirmation.

<!-- fact:evaluate-call-no-body -->
### `evaluate-call` returns no body — poll for the new evaluation ID

`POST /api/public/v1/call/evaluate-call` returns `200` with an empty response. There is no evaluation ID in the reply. To find the new evaluation, poll `GET /api/public/v1/call/get-call?callId=...` until a new entry appears in `evaluations[]` (match on `scorecardTemplateId` and the newest `evaluationDate`), and check its `status` (0=NotStarted, 1=InProgress, 2=Success, 3=Error) before reading the breakdown. Evaluation runs asynchronously — allow for a wait, and stop polling on status 2 or 3.

<!-- fact:calltags-substring-match -->
### Know which call-search filters are fuzzy

The `callTags` filter uses case-insensitive substring matching. Prospect and company filters use exact matching. Use a precise tag fragment when broad matches would be surprising, and do not expect partial prospect or company names to match.

### Read tag fields in their context

Call records list tags by name only. The CallTagDto on scorecard `callTags` also carries `color` (optional nullable hex string) and `order` (tenant display position assigned at creation; no public endpoint changes it).

### Keep transcripts out of the main context

`GET /api/public/v1/call/get-call?callId=...` can return a large record. Save the response to a file, then project only the needed `transcriptions[]` fields such as content, speaker, start, and end.
<!-- /gotchas -->

<!-- lifecycle -->
## Conversation and evaluation lifecycle

Search calls first, select a stable `callId`, and fetch the transcript only when needed. Logging an external call, adding tags, and starting an evaluation are writes, so preview the exact payload and wait for explicit confirmation.

Starting an evaluation returns no identifier — poll the call record until the new evaluation summary appears, then use that `evaluationId` to read the category and criterion breakdown. If an evaluation is already running, do not submit a duplicate request. Before deleting an evaluation, show its stable ID and require the user to confirm that exact ID.
<!-- /lifecycle -->
