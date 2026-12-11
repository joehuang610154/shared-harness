# shared-harness

A [Claude Code](https://code.claude.com) **plugin marketplace** holding harness
content — skills, agents, and hooks — shared across my software projects.

A project opts in once. From then on it tracks `main` here: no plugin sets a
`version`, so Claude Code treats every new commit on `main` as a new release.

## Plugins

| Plugin | Description |
| --- | --- |
| `core` | Baseline harness shared across projects. `design` writes what the user says about the project into a Lean design, so Lean checks it holds together. `do` implements one system of that design with TDD. `commit` makes one prefixed commit per cycle step. `update-harness` pulls the latest plugins. `reference` holds the canons every skill reads first. |
| `language` | Language learning: `tutor <language>` corrects your most important mistake whenever you write in that language. |

Skills are invoked as `/<plugin>:<skill>`, for example `/core:commit`. Each
skill carries its own description, which `/help` lists in a project that has
the plugin installed.

## Use it in a project

### From your shell

One command registers the marketplace and installs the plugin:

```bash
claude plugin install core@shared-harness --marketplace joehuang610154/shared-harness --scope project
```

Or as two steps, which is what the one-liner does for you:

```bash
claude plugin marketplace add joehuang610154/shared-harness --scope project
```

```bash
claude plugin install core@shared-harness --scope project
```

Both commands take `--scope`:

| Scope | Written to | Who gets it |
| --- | --- | --- |
| `user` (default) | `~/.claude/settings.json` | You, in every project |
| `project` | `.claude/settings.json` | Committed; everyone on the repo |
| `local` | `.claude/settings.local.json` | You, this repo only |

Use `--scope user` to have the harness in every project on this machine
without touching any repo.

### From inside Claude Code

```
/plugin marketplace add joehuang610154/shared-harness
```

```
/plugin install core@shared-harness
```

`/plugin install` asks for the scope. `/plugin` on its own opens the full
manager: Discover, Installed, Marketplaces, Errors.

### What gets written

The install is what enables the plugin — nothing is hand-edited. At `project`
scope, `.claude/settings.json` ends up with:

```json
{
  "extraKnownMarketplaces": {
    "shared-harness": {
      "source": { "source": "github", "repo": "joehuang610154/shared-harness" }
    }
  },
  "enabledPlugins": { "core@shared-harness": true }
}
```

At `user` scope only `enabledPlugins` lands in `~/.claude/settings.json`; the
marketplace itself is registered on the machine, and `claude plugin marketplace
list` shows it. The keys merge with whatever else the settings file holds.

The first time Claude Code opens a project whose committed settings declare a
marketplace, it shows the workspace-trust dialog. Nothing from those settings
takes effect until the folder is trusted.

### For collaborators

Committing `.claude/settings.json` enables the plugin for everyone, but it does
**not** install it. Claude Code fetches a plugin only when the person's own
settings ask for it, so each clone needs one command:

```bash
claude plugin install core@shared-harness --scope project
```

Claude Code says so at startup when a project-enabled plugin is missing and
prints the command. Until then the plugin does not load.

## Updates

**Updates are not automatic by default.** Auto-update is on for Anthropic's
official marketplace and off for every other one, this one included. Turn it on
per machine under `/plugin` → **Marketplaces** → `shared-harness` →
**Enable auto-update**. With it on, Claude Code refreshes the marketplace and
updates its installed plugins shortly after the first message of a session.

To pull an update by hand, refresh the marketplace, then update the plugin:

```bash
claude plugin marketplace update shared-harness
```

```bash
claude plugin update core@shared-harness
```

Refreshing the marketplace alone updates nothing that is installed. `update`
finds the scope the plugin is installed at on its own. The new version loads at
the next start, or right away after `/reload-plugins` inside a session.

With `core` installed, `/core:update-harness` does the same for every
marketplace and every installed plugin, and reports before/after versions.

Versions are commit SHAs: `claude plugin list` shows `Version: 0fd4818ed69e`,
the short hash of the `main` commit the plugin was installed from.

## What this marketplace does *not* ship

A shared `CLAUDE.md`. Plugins carry skills, agents, commands, hooks, MCP and LSP
servers, monitors, and executables, but a `CLAUDE.md` inside a plugin is never
loaded as context — `claude plugin validate` warns about one. Each project
writes its own `CLAUDE.md`; a rule that should travel with the harness goes in a
skill.

## Adding a plugin

1. Create `plugins/<name>/.claude-plugin/plugin.json`:

   ```json
   {
     "name": "<name>",
     "description": "...",
     "author": { "name": "joehuang610154" }
   }
   ```

2. Add component directories at the **plugin root** — `skills/<skill>/SKILL.md`,
   `agents/`, `hooks/hooks.json`. Never inside `.claude-plugin/`; only
   `plugin.json` goes there, and misplaced components fail silently. Prefer
   `skills/` over the older `commands/`.

3. Register it in `.claude-plugin/marketplace.json`:

   ```json
   { "name": "<name>", "source": "./plugins/<name>", "description": "..." }
   ```

   The source is relative to the repo root and starts with `./`.

4. Omit `version`, `ref`, and `sha` everywhere. A version pins consuming
   projects until it is bumped; without one they follow `main`.

5. Validate and test:

   ```bash
   claude plugin validate .
   ```

   ```bash
   claude --plugin-dir ./plugins/<name>
   ```

   `validate` passes with two warnings, one per plugin, about the missing
   `version`. That is deliberate, so CI runs it without `--strict`.
   `--plugin-dir` loads the plugin for one session without installing it;
   `/reload-plugins` picks up edits.
