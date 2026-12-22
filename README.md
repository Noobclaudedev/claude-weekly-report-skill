# Weekly Report for Claude

Turn rough notes into a weekly report with an executive summary, completed work, blockers and next steps. The Skill asks Claude to preserve owners and deadlines, flag conflicting updates and avoid guessing at missing details.

[Download weekly-report.zip](https://github.com/babylemonader/claude-weekly-report-skill/releases/latest/download/weekly-report.zip) · [Review the instructions](weekly-report/SKILL.md)

## Install

1. Download the release asset named `weekly-report.zip`. GitHub’s source archive includes extra files.
2. Inspect the ZIP. It should contain only `weekly-report/SKILL.md`, with no scripts.
3. In Claude, choose **Plugins → Add → Upload plugin** and select the ZIP.
4. Look for **weekly-report** under **Your plugins**. If your sidebar shows Customize, follow [Claude’s Skills guide](https://support.claude.com/en/articles/12512180-use-skills-in-claude). Workspace settings can limit access.

## Try it

Paste the [sample notes](examples/messy-notes.md) into Claude and ask

> Turn these notes into my weekly report.

Compare the result with the [illustrative report](examples/sample-report.md). Check names, dates and status against your notes before sharing.

The ZIP structure has been checked. Live installation in Claude has not been tested.
