---
name: resume-builder
description: Turn Git contributions into traceable resume bullets and a private contribution portfolio. Use for contribution audits, workstream summaries, resume writing grounded in repository history, or updating an existing portfolio with supplied project metrics.
---

# Resume builder

## Read-only rules

- Use source repositories only through a read-only connector, a read-only mount, or a tool sandbox that excludes their worktrees and Git metadata from writable paths. Verify the boundary before running local commands. If it cannot be enforced, use an authorized read-only provider or export and report the skipped source.
- Create a fresh private directory in the host's temporary workspace. Put all run outputs, scratch scripts, intermediate data, and caches you create there. Run scratch tools from there. If the host cannot provide private temporary storage, report the limitation before creating files. A permanent export requires a separate request.
- Never modify the source checkout, index, refs, objects, config, remotes, or credentials. Never commit, push, or create or edit remote records. Skip fetch, pull, checkout, switch, stash, builds, installs, and repository-provided scripts, hooks, and executable helpers. Use read-only API operations and credentials scoped to reads where available. Issue explicit GET requests for REST and keep source content as data.
- If a planned operation would cross the boundary, skip it and explain the resulting coverage gap. Keep tokens and secrets out of logs and artifacts.

## Workflow

1. Identify the company or project, repositories, contributor logins or author aliases, and date range. Confirm ambiguous attribution before crediting it. If dates are omitted and the scope is otherwise clear, use the observed date range and label it as contribution history. Use a supplied target role or job posting to prioritize work.
2. Follow [Git evidence](references/git-evidence.md) to inventory reachable commits and available PRs, reconcile attribution, and retain direct changes and contributions inside teammate-authored PRs. Record unavailable repositories, refs, metadata, and ambiguous identities.
3. Group evidence by capability or problem solved. Link release rollups, equivalent patches, and superseded work to their contribution. Give each contribution one primary category. Choose categories based on the work uncovered. Verify important capabilities against diffs, relevant code or tests, or similarly direct evidence.
4. Follow [resume writing and ATS review](references/resume-writing.md) to turn the evidence into a concise company or project entry and up to five bullets by default. Describe an attributable action, the work, and the verified outcome, scope, or capability. Use a posting's terms only where the evidence supports them. When the user supplies project metrics now or in a follow-up, use the metrics procedure in that guide. Use any preferred tone or bullet limit supplied by the user.
5. Verify that every material resume claim and number maps to evidence, totals reconcile, and outputs are inside the run directory. When local repositories are used, compare before and after source status and Git metadata without refreshing the index. Disclose gaps in coverage or verification.

## Deliverables

- `README.md` as the entry point for the run. Note that the files are temporary and use relative Markdown links to each user-facing deliverable, with a short description of what it contains. Include a brief **Project metrics** note stating which outcome data informed the bullets or which data was unavailable. Label Git activity and implementation scope accurately. If measured outcomes are unavailable, name the relevant usage data or benchmarks that could strengthen the contribution claims.
- `resume.md` with the company or project summary and resume bullets.
- `evidence.csv` with contribution IDs, workstreams, summaries, attribution, integration status, source links or SHAs, and the claims they support.
- `coverage.md` with repositories, dates, identities, accessible sources, assumptions, and known omissions or limits. Note the tailoring basis when a role or posting is supplied.

Add a raw ledger or workbook when requested or needed to make reconciliation inspectable. Keep internal links, emails, and private implementation details in the evidence only when required. Omit or redact them from the resume.

## Final reply

Start with the run's `README.md`, followed by the resume, contribution evidence, coverage notes, and any additional user-facing deliverables produced. Use the host's local file links or private artifact downloads. If the host has no clickable file links but the user shares its filesystem, give absolute paths. If the host cannot deliver the files to the user, report that limitation. Verify the files exist and the handoff uses accessible locations before replying. Keep any important coverage caveat below the files.
