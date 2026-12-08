---
name: upload-users
description: Add a list of people to an Itero account from a CSV or spreadsheet export, with validation, group review, duplicate detection, a preview and explicit confirmation. Works with the Itero connector's tools when it is connected, and with the bundled script and an API key otherwise. Use when someone asks to upload users, import a CSV or spreadsheet of people, bulk-add users, onboard a list of reps or managers, or run `/upload-users <path>`. Use manage-users for one or a few people.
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
  - references/upload-users.md
---

# Upload Users

## Pick the route first

- **Connector route (use this whenever you can).** If the Itero connector's tools are available in this session (for example `add_people`, `find_people` and `create_group`), do the work with them. The person signed in to Itero when they connected, so this route has no API key: never ask for one, and never tell the person to create or paste one.
- **API route.** If no Itero connector tool is available and `ITERO_API_KEY` is set, follow [API route](#api-route-no-connector) at the end of this file. This is the route for scripts and for assistants that cannot use the connector.
- **Neither.** Tell the person to connect Itero by signing in (in Claude Code: run `/mcp`, choose **itero**, and sign in to Itero in the browser). The connector works for Itero account Owners.

If a connector tool answers that sign-in is needed or has expired, ask the person to sign in again the same way. Do not fall back to an API key on your own.

## With the Itero connector

`add_people` does the checking that matters at the moment of the import: it skips people already in the account, lists conflicting rows, and previews everyone who will be added and invited. This skill adds the preparation around it. No script and no API key are needed on this route.

| Goal | Tool | Notes |
|---|---|---|
| See the account's groups | `list_groups` | Compare the file's group names with these. |
| Create a group the file needs | `create_group` | Only after the person agrees to each new group. |
| Check who is already in the account | `find_people` | Optional; `add_people` also reports them. |
| Add the people | `add_people` | Always previews first. Itero emails each added person an invitation. |

### Workflow

1. **Read the file.** Accept a CSV. If the person has a spreadsheet, ask them to export it as CSV. Never change their file.
2. **Check every row** before calling any tool: a name, a valid email, and a role of Owner, Manager, Coach or Rep. Treat "Representative" as Rep. List the rows with problems and ask the person how to fix each; do not guess a role.
3. **Review groups.** Call `list_groups` and compare. For each group name in the file that the account does not have, ask whether to create it or whether it is a misspelling of an existing one. Create agreed groups with `create_group`.
4. **Preview.** Call `add_people` with the cleaned list and show its preview: who will be added and invited, who is skipped because they are already in the account, and which rows conflict.
5. **Resolve conflicts.** Two rows with the same email and different details are not added. Ask the person which is right, then preview again.
6. **Confirm.** Only when the person agrees to the preview, call `add_people` again with exactly the same list and the confirmation.
7. **Report** how many people were added, how many were skipped, and any groups created.

### Judgment the tools leave to you

- **People already in the account are skipped, not updated.** If the file is meant to change existing people (a new role, a new group), say so and use the `manage-users` skill for those rows.
- **Say that every added person gets an invitation email** before the final confirmation. If the person wants to add people quietly ahead of a launch, tell them the invitation cannot be held back.
- **A long list.** If the tool says the list is too long, split it and run the same steps for each part.

## API route (no connector)

Use this section only when no Itero connector tool is available. It needs an Itero API key in `ITERO_API_KEY`.

> **Mandatory upload confirmation:** Before the multipart `POST`, show the exact method and gateway URL, the `file` field and filename, the final row and group summaries, and the first five CSV lines from `preview`. Explain that successful creation sends invitation emails, then wait for an explicit `yes`. Never infer approval from earlier cleanup or group decisions.

Use the bundled script to validate and import a CSV through the unified gateway. It is dry-run by default; add `--live` only after the final confirmation. Read [the generated upload reference](references/upload-users.md) for the multipart schema, limits, and verified role guidance.

`<skill-dir>` means the directory containing this file. Run commands with `uv run`; dependencies come from the script's inline declaration.

### Quick start: inspect the CSV

```bash
uv run "<skill-dir>/scripts/upload_users.py" inspect path/to/users.csv
```

Add `--tenant NAME` to use `ITERO_API_KEY_<NAME>`. Never print the resolved key.

### What do you need?

| Goal | Command | Result |
|---|---|---|
| Validate a CSV | `inspect <csv>` | Reports issues and writes `.tmp/users-import-plan.json`. |
| Review existing groups | `list-groups` | Reads `/api/public/v1/get-user-groups`. |
| Review current users | `list-users` | Reads canonical `/api/public/v1/user`. |
| Suggest and classify groups | `suggest-groups` | Marks each planned group as existing or new. |
| Check duplicate emails | `check-duplicates` | Stops before an all-or-nothing import can fail. |
| Check seats | `check-seats` | Compares active representatives with the configured seat cap. |
| Review exact upload | `preview` | Shows counts and the first five CSV lines to confirm. |
| Import | `import --live` | Uploads multipart field `file` after confirmation. |

### Required workflow

#### 1. Inspect without changing the source

- Accept only `.csv`; ask the user to export a spreadsheet as CSV when needed.
- Reject files over 1 MB.
- Run `inspect`; never modify the original CSV.
- Resolve missing columns or values, malformed email addresses, unsupported roles, invalid active flags, and values over 100 characters in the generated plan. The four valid roles are `Owner`, `Coach`, `Manager`, and `Representative`; `Owner` is the administrative one.

#### 2. Review user groups

Explain that user groups control learning-path and certification assignment. Then run:

```bash
uv run "<skill-dir>/scripts/upload_users.py" list-groups [--tenant NAME]
uv run "<skill-dir>/scripts/upload_users.py" suggest-groups [--tenant NAME]
```

Group names are case-sensitive. Ask for an explicit `yes` for each new group because the import auto-creates unknown names.

#### 3. Stop for duplicates

```bash
uv run "<skill-dir>/scripts/upload_users.py" check-duplicates [--tenant NAME]
```

If duplicates exist, stop. Ask whether the user will fix the source and restart, or wants those rows removed from the plan. Run `drop-duplicates` only after that choice. Do not imply that duplicate users will be updated.

#### 4. Stop for seat overflow

```bash
uv run "<skill-dir>/scripts/upload_users.py" check-seats [--tenant NAME]
```

If the configured seat cap would be exceeded, stop and let the user choose which planned representatives become inactive or whether to abort. Re-run the check after edits. If no seat-cap environment variable exists, state that the local check was skipped; do not claim capacity is available.

#### 5. Preview and confirm

```bash
uv run "<skill-dir>/scripts/upload_users.py" preview
```

Show the role, status, and group counts plus the first five CSV lines printed by the script. State that the request is `POST https://iterogatewayapi.azurewebsites.net/api/public/v1/user/import-csv`, multipart field `file`, and that invitations are sent for created users. Wait for explicit `yes`.

#### 6. Import once

```bash
uv run "<skill-dir>/scripts/upload_users.py" import [--tenant NAME] --live
```

Report the imported row count and auto-created groups. On a server error, report the response without credentials and return to the relevant validation step instead of retrying blindly.

### Common Mistakes

| Mistake | Correct approach |
|---|---|
| Uploading `.xlsx` | Export it as CSV first. |
| Editing the source during cleanup | Edit only `.tmp/users-import-plan.json`. |
| Skipping group review | Confirm every new, case-sensitive group name. |
| Continuing with duplicate emails | Stop and remove or resolve them first. |
| Assuming an unknown seat cap means room exists | State that the local capacity check was skipped. |
| Running `--live` after a general approval | Require a final `yes` for the exact CSV upload. |

### Error quick reference

| Error | What to do |
|---|---|
| Missing `ITERO_API_KEY` | Add the environment variable without exposing its value. |
| File is not CSV or exceeds 1 MB | Export or split the source and inspect again. |
| `400 CSVFileValidation` | Return to `inspect`; the content or shape is invalid. |
| `400 NotEnoughSeats` | Re-run the seat check because tenant state may have changed. |
| `401` | Confirm the key is present and valid without printing it. |
| `403` | Follow the verified role guidance in the generated reference. |
