# Itero Skills

Work with your [Itero](https://iteroapp.ai) account from your AI assistant. Ask it to build practice scenarios and personas, write and publish scorecards, turn a playbook into a certification, assign learning paths, review and score conversations, manage people and groups, or check how much of your plan is left.

This repository holds two things that work together:

- **The Itero connector** gives your assistant the tools to read and change your Itero account. You connect it by signing in to Itero. There is no API key to create or paste.
- **The Itero skills** give your assistant the know-how: how to write a scenario that works in practice, how to build a scorecard from your playbook, and the steps for longer jobs.

In Claude Code, one install adds both. MIT-licensed.

## Contents

- [Skills](#skills)
- [Install in Claude Code](#install-in-claude-code)
- [Install in other assistants](#install-in-other-assistants)
- [Scripts and your own systems](#scripts-and-your-own-systems)
- [Upgrade from an earlier version](#upgrade-from-an-earlier-version)
- [Sanity check](#sanity-check)
- [Plugin manifests](#plugin-manifests)

## Skills

| Skill | What it does |
|---|---|
| `personas` | Create and manage the buyer types your scenarios are built on. |
| `scenarios` | Write practice scenarios from playbooks, transcripts or descriptions, and publish them. |
| `scorecards` | Build, review and publish scorecards. |
| `learning-paths` | Create learning paths and certifications, assign them, and see who has finished. |
| `manage-users` | Add, change, deactivate and delete people, and manage groups. |
| `upload-users` | Add a list of people from a CSV. |
| `conversations` | Find conversations, read transcripts, explain scores, score, tag, and add conversations from outside Itero. |
| `usage` | See plan usage, what is left, past invoices, and practice and scoring activity. |
| `doc-optimizer` | Turn one PDF, DOCX or TXT file into chunk-independent Markdown for RAG. |
| `doc-consolidator` | Collapse related documents into fewer topic-grouped Markdown files for RAG. |

Each Itero skill uses the connector's tools when the connector is connected. Before anything is changed for more than one item, deleted, or emailed to your team, your assistant shows you a preview and waits for your answer. The two document skills run on your computer and do not touch your Itero account.

## Install in Claude Code

You need to be an Owner of your Itero account.

1. Open Claude Code and type these two lines, pressing Enter after each:

   ```text
   /plugin marketplace add Itero-AI/skills
   /plugin install itero@itero-plugins
   ```

2. Type `/mcp`, choose **itero**, and sign in to Itero in the browser window that opens.
3. Ask: *list my scorecards*.

That is the whole install. The plugin adds the ten skills and the Itero connector together, and it keeps both up to date. You never create or paste an API key.

Using Claude on the web or in the desktop app? Add Itero under **Settings → Connectors → Add custom connector**, using the connector address in [`mcp.json`](mcp.json), and sign in to Itero when asked.

## Install in other assistants

Cursor, OpenAI Codex and Google Antigravity can use the skills today. Where your assistant supports connectors that sign in through the browser, add the Itero connector with the address in [`mcp.json`](mcp.json) and sign in to Itero; the skills then use it. Otherwise the skills use an Itero API key, described in [Scripts and your own systems](#scripts-and-your-own-systems).

Choose one of the three ways below to copy the skills. If you already installed an earlier version, delete the old folders first; see [Upgrade from an earlier version](#upgrade-from-an-earlier-version).

### Automatic — paste a prompt into your agent

Copy the block below into your AI assistant.

````text
Please install the Itero skills for me. Follow these steps in order and ask me before anything needs my input:

1. Identify which assistant you are (Claude Code, Cursor, OpenAI Codex, or Google Antigravity) and whether this is Mac or Windows. Confirm that with me.
2. Download https://github.com/Itero-AI/skills/archive/refs/heads/main.zip and unzip it in a temporary location.
3. Copy all ten folders from the downloaded `skills/` directory into the correct global skills directory, creating it if needed:
   - Claude Code: `~/.claude/skills/` on Mac or `%USERPROFILE%\.claude\skills\` on Windows
   - Cursor or Codex: `~/.agents/skills/` on Mac or `%USERPROFILE%\.agents\skills\` on Windows
   - Antigravity: `~/.gemini/antigravity/skills/` on Mac or `%USERPROFILE%\.gemini\antigravity\skills\` on Windows
4. Check `uv --version` only if I plan to use `upload-users`, `doc-optimizer`, or `doc-consolidator`. If uv is missing, help me install it from https://docs.astral.sh/uv/getting-started/installation/ and verify the installation.
5. Ask me whether I will connect Itero by signing in through the Itero connector. If yes, skip this step. If no, and `.env` does not already exist in my current working directory, create it with this line, leaving the value blank. Never ask me to paste the key into chat:

   ```text
   ITERO_API_KEY=
   ```

   Tell me the full path and ask me to paste my Itero API key after the equals sign in my editor, save the file, and confirm when that is done.
6. Verify that the destination contains these ten folders: `personas`, `scenarios`, `scorecards`, `learning-paths`, `manage-users`, `upload-users`, `conversations`, `usage`, `doc-optimizer`, and `doc-consolidator`. Then ask me to restart the assistant and try: list my scorecards.
````

### Manual — drag folders

Follow the beginner-friendly [manual installation guide](INSTALL.md) for Mac and Windows. It covers all four supported assistants without requiring terminal experience.

### Developer — Bash shell commands

Run this in Bash on macOS or Linux. On Windows, use Git Bash or choose the automatic or manual path above. Set the destination to the global skills directory for your assistant, then run:

```bash
git clone https://github.com/Itero-AI/skills.git /tmp/itero-skills
ITERO_SKILLS_SOURCE="/tmp/itero-skills"
ITERO_SKILLS_DEST="/absolute/path/to/your/agent/skills"
mkdir -p "$ITERO_SKILLS_DEST"
cp -R "$ITERO_SKILLS_SOURCE/skills/." "$ITERO_SKILLS_DEST/"
test -e .env || printf 'ITERO_API_KEY=\n' > .env
```

Use `~/.claude/skills`, `~/.agents/skills`, or `~/.gemini/antigravity/skills` as the destination on macOS, Linux, or Git Bash. Git Bash accepts paths beneath `/c/Users/<your-name>/`; PowerShell and Command Prompt do not run this block.

Install [uv](https://docs.astral.sh/uv/getting-started/installation/) only if you use `upload-users`, `doc-optimizer`, or `doc-consolidator`. Their scripts declare dependencies inline and uv resolves them on first run.

## Scripts and your own systems

The Itero public API stays available for scripts, for your own systems, and for assistants that cannot use the connector. Each skill's `references/` folder documents it, and every skill falls back to it when the connector is not connected.

This route needs an API key. Get one from **Settings → API Keys** in [Itero](https://app.iteroapp.ai), then save it as `ITERO_API_KEY` in the `.env` file for the project where you use your agent. The skills send it in the `X-API-Key` header and never print it. If you use the connector, skip this section.

Role note: Manager keys can use most platform workflows; user create, update, and delete operations have been observed to require an Owner key.

The `doc-optimizer` and `doc-consolidator` skills do not use an Itero API key.

## Upgrade from an earlier version

If you installed through the Claude Code plugin, run `/plugin update itero@itero-plugins`, then `/mcp` to sign in to Itero. Nothing else is needed.

If you copied folders by hand, delete your old Itero skill folders, then install fresh. The folders contain nothing of yours — they are copies of this repo — so there is nothing to back up. Your `.env` file with the API key is separate and stays put.

Delete these folders from your skills directory (`~/.claude/skills/`, `~/.agents/skills/`, or `~/.gemini/antigravity/skills/`):

`personas`, `scenarios`, `scorecards`, `learning-paths`, `manage-users`, `upload-users`, `conversations`, `usage`, `doc-optimizer`, `doc-consolidator`

Then follow [Install](#install). Do not copy the new folders over the old ones without deleting first; a folder merge leaves old scripts behind.

## Sanity check

Restart your AI assistant and ask:

> *list my scorecards*

If you see your scorecards, or a message saying there are none yet, installation is complete.

## Plugin manifests

Claude Code installs this repository as a plugin that carries the skills and the connector. Cursor and Codex manifests are included for their plugin systems; manual installation of the skills works everywhere.

- Claude Code uses `.claude-plugin/marketplace.json` and `.claude-plugin/plugin.json`. The plugin manifest points at `mcp.json` for the connector.
- `mcp.json` at the repository root is the one place the connector's address is written.
- Cursor uses `.cursor-plugin/marketplace.json` and `.cursor-plugin/plugin.json`.
- OpenAI Codex uses `.codex-plugin/plugin.json`.
- Google Antigravity uses the manual or developer path.

All plugin sources point at the repository root. Skills live at `skills/<name>/SKILL.md`.

## License

MIT — see [LICENSE](LICENSE).
