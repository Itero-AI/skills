# Changelog

## 3.0.0 — 2026-12-08

The skills now work on top of the Itero connector.

- **One install adds the skills and the connector.** The Claude Code plugin now carries the Itero connector (`mcp.json`, referenced from `.claude-plugin/plugin.json`). You connect by signing in to Itero; no API key is created or pasted. The connector's address is written in `mcp.json` only.
- **Every Itero skill has two routes.** With the connector connected, a skill does its job through the connector's tools and adds the order of work and the judgment around them. Without it, the skill falls back to the public API route it had before, which still needs `ITERO_API_KEY`. `ITERO_API_KEY` is no longer required.
- `scenarios`, `personas`, `scorecards`: each now ships `references/writing-guide.md`, a copy of the writing guide the connector serves, so both routes give the same guidance. This restores the scorecard-writing rules and the mock customer record rules.
- `learning-paths`: added the recipe "turn a playbook into a certification", which runs across personas, a scorecard, scenarios and a learning path, with a stop before each publish and before assigning.
- `conversations`: evaluation-by-ID reads and deletes now use the gateway. The practice-host exception is gone; a gateway read was verified on 2026-12-08.
- `scorecards` (API route): documented soft deletes that stay listed, the category list returning one category kind per request, the gateway's write rate limit, and keeping each criterion to one short sentence.
- `upload-users`: with the connector, a CSV is added through the connector's preview and confirmation, with no script and no key. The bundled script stays for the API route.
- The two billing operations in `usage` (`current-usage` and `get-usage-history`) still use the tenant host on the API route, because the gateway does not route them yet.
- README and INSTALL rewritten around signing in.

## 2.3.0 — 2026-10-02

Covers the October 2026 Itero API release.

- Added six practice and evaluation activity reports on the gateway, requiring Owner. Documented unordered practice pages, the evaluation sentinel date, and TimeSpan strings rather than objects. Billing remains on the tenant host.
- Added atomic `POST /api/public/v2/scorecard` draft creation with nested categories, criteria and optional complete qualitative rubrics, followed by separately confirmed publication.
- Removed `build_scorecard.py` and its test and fixture; scorecards no longer needs uv. If you install by copying folders, delete the old `scorecards` folder before copying its replacement so the retired scripts do not remain.
- Documented ScreenRecording, `screenRecordingAgentId`, output feedback language, and agent-type labels, including the limits of field verification.
- Updated call-search guidance to agree with the corrected specification: zero-based pages, default page 0 and size 10.
- Documented permanent user deletion, reversible deactivation, seat effects, and `tenantUserId` for PUT and DELETE. These semantics are spec-documented and were not live-tested.
- Added `fetch-specs.py --check` and a weekly read-only live-spec drift workflow.
- Refreshed public practice and tenant snapshots and regenerated references; talk-track and billing snapshots remain unchanged.

## 2.2.0 — 2026-09-16

Covers the September 2026 Itero API release.

- New skill: `usage` — current plan usage, remaining limits, overage, and invoiced billing history. These two endpoints are **not** served by the gateway; they are a verified host exception on `https://iterotenantapi.azurewebsites.net`, and they require an Owner-role key.
- `scenarios`: added `POST /practice-scenario/duplicate` (copies persona fields, agents, internal systems, and activity histories — but not attached files; the copy is always a draft) and `PATCH /practice-scenario/{id}/status` for publish and return-to-draft.
- **Breaking, and new in this release: only draft scenarios can be updated.** `PUT /practice-scenario` now returns `400` for a published scenario — the previous specification carried no such restriction, so an existing fetch-modify-PUT breaks on any live scenario. Updating one is now unpublish, update, republish, and it is out of practice in between.
- Corrected the create default: a `POST` that omits `status` creates a **draft**. Publishing at create time needs an explicit `status: 0`, which validates every field and provisions voice agents; draft requires only `practiceScenarioName`. `PUT` has no `status` field and never changes the publish state.
- `scenarios`: documented `requiresScreenRecording`, the Scenario Studio screen-recording toggle, on create, update, and read — including that a `PUT` omitting it turns recording off.
- **Scenario publish status is inverted relative to scorecards**: a scenario is published at `0` and draft at `1`, while a scorecard template is draft at `0` and published at `1`. Sending the scorecard convention to a scenario silently does the opposite of what was intended.
- `manage-users` / `upload-users`: documented the `role` enum, which the specification types as a bare string. The four values are `Owner`, `Coach`, `Manager`, and `Representative`. `Owner` is what the old `Manager` role was renamed to, `Coach` is new, and `Manager` is now a narrower front-line role — code assuming the old two-value set silently drops Owners and Coaches.
- `personas`: documented the new `voices` array, which pairs a `provider` (`0` Retell, `1` ElevenLabs, `2` Itero) with that provider's voice ID. The scalar `voiceId` and `elevenLabsVoiceId` fields are now deprecated; at least one `voices` entry is required on a write.
- Recorded verified usage behavior: an empty history array means no invoiced periods, not a missing contract and not zero usage — a tenant with an active contract and live consumption returned `[]`. History rows are one per invoice rather than one per month, so a single month can appear twice.
- Added canonical enum tables for `ProductType`, `PlanType`, `InvoiceStatus`, `VoiceProvider`, and `PracticeScenarioStatus`.
- `tools/fetch-specs.py`: added the tenant-API usage source, narrowed to the usage paths and the schemas they reach, and added `--only` to refresh a subset of snapshots when one upstream document is unavailable.
- Fixed: worked examples for a state-changing operation with no request body now include its query parameters. The scenario status example previously rendered without `?status=`, which would have done nothing if copied.

## 2.1.0 — 2026-08-27

- `scenarios`: added field-tested authoring guidance for `keyBehaviorsOpinions` — a reusable conversation-discipline template for voice scenarios, fact-block design rules (one fact per line revealed only when asked, absolute dates, dates in words, digit-grouped numbers, synthetic-only identity and payment values, facts covering the scorecard's probing questions, internal records mirroring the call type), and behavior-rule design rules (no conflicting instructions, trigger-based break conditions, deflections are not exits, difficulty through vagueness, quoted negative examples).
- `personas`: documented keeping persona personality flat and non-conflicting so scenario reveal rules are not overridden by talkative traits.
- Restored the observed ~4,000-character `keyBehaviorsOpinions` limit note (unverified against the current API).

## 2.0.0 — 2026-08-12

- Added `conversations` for searching calls, reading transcripts and evaluations, tagging calls, and starting evaluations.
- Moved all Itero API skills to the unified gateway, with the documented practice-host exception for individual evaluation reads and deletes.
- Generated API references from committed OpenAPI snapshots and verified notes so endpoint, schema, enum, and known-behavior documentation stays in sync.
- Consolidated the scorecard builder and HTTP client into one journaled, dry-run-first script, and removed duplicated HTTP clients from knowledge-only skills.
- Updated the user-upload client to use the unified gateway and retained local scripts only where they provide meaningful workflow logic.

## 1.4.0 — 2026-06-11

- New skill: `learning-paths` — list learning paths/certifications, assign and reassign to users.
- New skill: `manage-users` — create, update, activate/deactivate, delete individual users.
- All four Itero API skills now ship an in-skill API reference (`references/` folder).
- Folded in field-tested guidance: internalSystems merge semantics and CRM defaults, keyBehaviorsOpinions calibration rules and 4,000-char limit, scorecard draft→publish lifecycle, fresh-tenant agent-ID bootstrap.
- Fixed: install docs (marketplace name, step naming, broken anchors), script paths under manual/non-Claude installs.

## 1.3.0 — 2026-05-05

- Added doc-prep skills (doc-optimizer, doc-consolidator); switched all skills to uv.
