---
name: personas
description: Write and manage Itero personas, the reusable buyer types practice scenarios are built on. Works with the Itero connector's tools when it is connected, and with the Itero public API and an API key otherwise. Use when someone asks to list or inspect personas, create a buyer type, change a persona, choose a voice, or delete a persona. Triggers include "create a persona," "list personas," "what personas do we have," "update the persona," "delete a persona," "list voices," and "show available voices."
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
  - references/personas.md
---

# Personas

## Pick the route first

- **Connector route (use this whenever you can).** If the Itero connector's tools are available in this session (for example `find_personas`, `create_or_change_persona` and `get_writing_guide`), do the work with them. The person signed in to Itero when they connected, so this route has no API key: never ask for one, and never tell the person to create or paste one.
- **API route.** If no Itero connector tool is available and `ITERO_API_KEY` is set, follow [API route](#api-route-no-connector) at the end of this file. This is the route for scripts and for assistants that cannot use the connector.
- **Neither.** Tell the person to connect Itero by signing in (in Claude Code: run `/mcp`, choose **itero**, and sign in to Itero in the browser). The connector works for Itero account Owners.

If a connector tool answers that sign-in is needed or has expired, ask the person to sign in again the same way. Do not fall back to an API key on your own.

## With the Itero connector

The tools carry the rules needed at the moment of each step: the writing guide and the draft checks. This skill adds the order of work and the judgment around them.

| Goal | Tool | Notes |
|---|---|---|
| List personas, or read one in full | `find_personas` | Give `openPersona` to read one, including the scenarios that use it. |
| Voices and communication styles | `list_itero_choices` | Use the names it returns. |
| Learn how to write one | `get_writing_guide` with job `persona` | Read it before drafting and follow it. |
| Create or change | `create_or_change_persona` | A change sets only the details given. A persona with a draft-check problem is not saved. |
| Delete | `delete_practice_content` | Previews the scenarios the delete touches. |

### Workflow

1. Look first. Call `find_personas` and reuse a persona that fits. Most requests for "a new persona" are a new scenario on an existing buyer type.
2. If a new buyer type is needed, read the person's source material (playbook, ideal customer profile, discovery guide) and call `get_writing_guide` with job `persona`.
3. Before creating, tell the person that Itero adds its default practice scenarios for every new persona.
4. Create it with `create_or_change_persona`. Fix what the draft checks name and call again.
5. Report what was created or changed in a sentence or two.

### Judgment the tools leave to you

- **A persona is a kind of buyer, not one prospect and not a difficulty.** Ask: would this line still be true if the same persona appeared in a scenario with a different vendor, number or deadline? If not, it goes on the scenario.
- **A change reaches every scenario that uses the persona.** Open the persona first, tell the person how many scenarios use it, and confirm they want the change everywhere. If they want it for one scenario, change that scenario instead.
- **Ground it in their material.** Take processes and pains from what the person gave you. Do not invent a rich backstory to fill the fields.
- **Deleting a persona** also deletes its default scenarios and leaves the others without a persona. Show the tool's preview and suggest keeping the persona if any live scenario uses it.

## API route (no connector)

Use this section only when no Itero connector tool is available. It needs an Itero API key in `ITERO_API_KEY`.

Before drafting, read [the writing guide](references/writing-guide.md) and follow it. It is the same guide the connector serves. The API runs no draft checks, so check the draft yourself against every rule the guide marks (checked) before you send it.

> **Mandatory API confirmation:** Before every `POST`, `PUT`, `PATCH`, or `DELETE`, show the exact method, URL, and complete payload (`no body` when applicable), then wait for explicit confirmation. For a delete, also show the persona name and stable ID and require the user to confirm that target. This rule also applies when a non-GET operation appears harmless.

Use `https://iterogatewayapi.azurewebsites.net` and send `X-API-Key: $ITERO_API_KEY`. Read the key from the environment; never display, log, or paste its value. For complete schemas and examples, open [the generated personas reference](references/personas.md) only when needed.

### Quick start: list personas

Keep collection responses small. Project the fields needed for selection instead of loading the raw response into the conversation.

```bash
curl --fail-with-body --silent --show-error \
  --header "X-API-Key: $ITERO_API_KEY" \
  "https://iterogatewayapi.azurewebsites.net/api/public/v1/persona" \
  | jq '(.items? // .) | map({id, name, personaType, botName, voices})'
```

### What do you need?

| Goal | Operation | Guidance |
|---|---|---|
| Find or reuse an archetype | `GET /api/public/v1/persona` | Project IDs and names before choosing. |
| Choose a voice | `GET /api/public/v1/persona/voices` | Filter by `voiceName`, `gender`, or `age`, then write it as a `voices` entry. |
| Create a persona | `POST /api/public/v1/persona` | List existing personas and voices first. |
| Change a persona | `PUT /api/public/v1/persona` | Start from the current complete object. |
| Remove a persona | `DELETE /api/public/v1/persona/{id}` | List its scenarios first; deletion affects them too. See the workflow below. |

### Workflow

1. List existing personas and reuse one when its behavioral archetype fits.
2. Read the relevant operation in [the generated reference](references/personas.md) for exact fields, types, and enums.
3. Set the voice through the `voices` array in create and update payloads — one entry per provider, each pairing `provider` with that provider's `voiceId`, resolved from the voices endpoint. The bare `voiceId` and `elevenLabsVoiceId` fields are the deprecated older shape.
4. Keep the persona reusable. Put prospect-specific facts, immediate objections, and one-off circumstances on the scenario.
5. Show the exact request and wait for confirmation before sending a write.
6. Before a delete: fetch `GET /practice-scenario`, project `id`, `practiceScenarioName`, and `personaId`, and list every scenario referencing this persona in the confirmation along with the persona's name and ID. Warn that those scenarios will be deleted with it or orphaned — documentation and field testing disagree on which (see the reference). After a confirmed delete, re-list scenarios and offer to clean up leftovers.
6. Report the returned ID and summarize only the fields that changed.

### Common Mistakes

| Mistake | Correct approach |
|---|---|
| Writing the deprecated scalar `voiceId` or `elevenLabsVoiceId` | Write the `voices` array instead; at least one entry is required. |
| Reporting "no voice" from an empty `voiceId` | Read `voices` — a persona can have a working voice the scalar field cannot express. |
| Repeating a provider in `voices` | Each provider may appear only once. |
| Creating a persona for one named prospect | Create a reusable archetype and place instance details on the scenario. |
| Inventing rich context | Ground behavior in the user's playbook or source material. |
| A chatty or talkative trait in `generalCharacteristics` | Keep it flat and warm; talkative traits conflict with scenario reveal rules and cause info-dumping. |
| Sending a partial update | Fetch the current object and carry forward fields that must remain. |
| Reading a full list into context | Project the few fields needed or save raw JSON to a file. |

### Error quick reference

| Response | What to do |
|---|---|
| `400` | Compare the payload with the generated request schema, especially enum and required fields. |
| `401` | Confirm the environment variable exists and the key is valid without printing it. |
| `403` | Explain that the key lacks permission; do not retry unchanged. |
| `404` | Re-list personas and verify the stable ID. |
| `500` | Stop, preserve the response details without secrets, and retry only after checking the payload. |
