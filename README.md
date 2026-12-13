# Resume Builder

`resume-builder` is a portable agent skill that turns Git history into resume bullets backed by a private contribution portfolio. It reviews commits and pull requests across repositories, reconciles contributor identities, and groups related changes by what they accomplished. By default, it drafts a project or experience entry with up to five bullets.

## Install the skill

### With the skills CLI

Run this from the project where you want to use the skill.

```sh
npx skills add louispawaon/resume-builder
```

To install from a local checkout, use its path.

```sh
npx skills add /path/to/resume-builder --skill resume-builder
```

Add `--global` to install for your user account. Add `--list` to preview the skills at a source without installing. [Skills CLI commands](https://github.com/vercel-labs/skills/blob/main/docs/commands.md)

### Updates and releases

Update the installed skill in the same scope where you installed it.

```sh
npx skills update resume-builder
```

Use `--global` for a user-wide install. The repository's default branch, `main`, is the stable channel for installs and updates from the unpinned GitHub command above. Version tags mark release snapshots. To install a specific snapshot, pin its tag, for example `npx skills add 'louispawaon/resume-builder#v0.1.0'`. [Skills CLI update reference](https://github.com/vercel-labs/skills/blob/main/docs/commands.md#skills-update)

### Manual installation

Copy or import the `resume-builder` folder using your host's skill discovery mechanism. Keep `SKILL.md` and `references/` together. The same folder follows the [Agent Skills specification](https://agentskills.io/specification).

| Host | Example personal skill folder |
| --- | --- |
| Codex | `~/.agents/skills/resume-builder/` ([Codex skill locations](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)) |
| Claude Code | `~/.claude/skills/resume-builder/` ([Claude Code skills](https://code.claude.com/docs/en/skills#choose-where-skills-load)) |
| GitHub Copilot | `~/.copilot/skills/resume-builder/` ([Copilot skill setup](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/add-skills)) |

For an agent with file tools and no skill discovery, give it `SKILL.md` and its references and ask it to follow them. The workflow needs an authorized read-only Git source or export and a private temporary workspace that can deliver files to you.

## Use the skill

Select or name `resume-builder` using your host's skill picker or command. Give it the company or project, repository paths or URLs, and the contributor's Git account names or known aliases. Add the dates you want covered and, if available, a target role or job posting.

> Use the resume-builder skill to summarize my full-stack work on ./my-project from May through November 2026. My GitHub login is example-user. Give me up to five resume bullets.

The skill inspects repositories through read-only access. It creates no commits or pushes and leaves source files and Git metadata untouched. If a source is inaccessible, the coverage notes explain the gap.

## Find your outputs

Every run creates a private temporary folder. The final reply starts with the run's README, followed by links or attachments for the deliverables. Agents with a shared filesystem can provide full paths when clickable file links are unavailable.

| File | Contents |
| --- | --- |
| `README.md` | Output index and a note about which project metrics were available |
| `resume.md` | Paste-ready project or experience summary and resume bullets |
| `evidence.csv` | Contributions, attribution, and source links for the claims |
| `coverage.md` | Repositories, identities, dates, and gaps in the review |

A detailed ledger or workbook can be included when requested.

## Add project metrics later

Git history can establish what was implemented and sometimes its scope. Measured outcomes such as adoption, conversion, and latency need analytics, a benchmark, or other supporting data. The run README records which of those measurements were available.

For a follow-up, give the skill the prior run's README plus an analytics export, benchmark, or confirmed figures. Include the metric, units, measurement period, and a baseline if you want to claim a change. The skill can reuse existing contribution evidence and write the revised files to a new temporary folder.

## Skill files

- [SKILL.md](SKILL.md) defines the workflow and read-only rules.
- [Git evidence](references/git-evidence.md) explains how to collect and reconcile contributions.
- [Resume writing and ATS review](references/resume-writing.md) covers evidence-backed writing, verified metrics, and tailoring to a job posting.
