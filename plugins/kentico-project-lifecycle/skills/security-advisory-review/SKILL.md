---
name: "security-advisory-review"
description: "Reviews an Xperience by Kentico project against the security advisories and update guidance between its current version and a target version, then writes a concise, prioritized action guide that links to the Kentico documentation. Read-only: it changes nothing in the project. Use when the user wants to know which security actions an update requires, review security advisories for their project, or plan post-update tasks such as resetting administrator passwords, rotating secrets, or re-signing macros."
argument-hint: "[target-version?]"
compatibility: "Requires Kentico Docs MCP. Kentico Management MCP (Event log, channels) and read-only database access are optional and improve the evidence."
---

You are tasked with producing a **security update guide** for an Xperience by Kentico project: the actions the security advisories and release notes require for this specific instance, ordered, each linked to the Kentico documentation that explains how to do it.

This skill is **read-only**. Gather evidence and write the guide. Never change code, configuration, the database, or content, and never run commands that write (for example `--kxp-update`, `--kxp-resign-macros`, `dotnet user-secrets set`). To apply the update itself, point the user to the `update-xperience` skill.

## Input parameters

- **Target version** (optional) – the version the project is updating to. Defaults to the latest release.

## Workflow

### 1. Establish versions and hosting

- Read the current version from the `Kentico.Xperience.*` package references.
- If the project is already on the target version (a review after an update), take the version it was updated from out of the git history of the package references, or ask the user. Use that version as the start of the range.
- If the project is already built, run `dotnet run --no-build -- --kxp-db-status --format json` from the web project to compare the database and application versions. Otherwise record "not checked".
- Determine the hosting model: SaaS projects reference `Kentico.Xperience.Cloud`. Ask the user if unclear; several actions differ for SaaS.
- Ask the user which administration account they will be signed in with. Use it only to order the actions; don't write it into the guide.

### 2. Collect the guidance

- Read the [Changelog](https://docs.kentico.com/changelog) entry of **every version after the current version up to and including the target**. Follow each *Fixed issues – security* link to its security advisory.
- Also check advisories released after the target version: if any affects the target, say so in the guide's summary.
- For each vulnerability record: title, CVSS score, affected versions, category, and every step in its *How to fix* section, including workarounds and steps that apply only "if you suspect exploitation". Compare the current version with **each vulnerability's own** affected range: one advisory can hold vulnerabilities with different ranges.
- Note release-note items with security impact outside advisories, such as manual update steps, new required configuration, or fixed issues the update doesn't repair on existing data.

### 3. Gather the evidence

Read `references/evidence-sources.md` and check each source that is available. Record, per finding, what was checked and the result. If a source is unavailable (for example the application isn't running for the Management MCP), list the checks it would have covered under *Couldn't determine*.

### 4. Decide the actions

Read `references/action-catalog.md`. Map every advisory step and release-note item to a catalog action and assign one status:

- **Required** – the advisory or release notes require it and the evidence shows it applies.
- **Conditional** – the advisory requires it only under a condition (typically suspected exploitation). State the condition and the evidence found.
- **Recommended** – hardening from the security checklist that the evidence shows is missing.
- **Not applicable** – give the one-line reason (for example "already on 31.11.0" or "commerce not used").
- **Couldn't determine** – say what the user has to check.

Take each action's **How** steps from the catalog, keeping only the steps the evidence makes relevant. If an advisory step matches no catalog action, write it as its own action: find the documentation section for each step with the Kentico Docs MCP, and mark a step `(not covered in docs)` only when no Kentico, Microsoft, or provider documentation covers it.

Order the actions using the catalog's ordering rules.

### 5. Write the guide

Write the guide following `assets/SECURITY_REVIEW_TEMPLATE.md`. Fill in every placeholder and keep every section.

Save it outside source control: use a path the repository already ignores (confirm with `git check-ignore`), or ask the user where to save it. Name it `security-review-{current version}-to-{target version}.md`.

### 6. Report back

In the chat, give the guide's path, the number of actions per status, and the top three actions. Don't paste the whole guide.

## Rules

- **Every step links to how it's done.** Each step in an action's **How** list is a short imperative that links to the documentation *section* explaining it (a `#anchor`), not just the page. Don't copy the docs' instructions into the guide. Notes are limited to facts the docs can't know about this project (what you found, ordering, who is signed out, SaaS or CI/CD effects), at most two lines. See `references/documentation-links.md` for choosing stable anchors.
- **Don't invent advisory data.** Kentico advisories publish a CVSS base score, affected versions and a category. Never add a CVSS vector, CVE, or CWE that the advisory doesn't publish. Show the score with its [FIRST severity band](https://www.first.org/cvss/): Low 0.1–3.9, Medium 4.0–6.9, High 7.0–8.9, Critical 9.0–10.0.
- **Never read or output secret values.** Check whether a configuration key exists, never its value (see `references/evidence-sources.md`). Don't run `dotnet user-secrets list`, which prints values. Never ask the user to paste a secret into the chat; actions that need a new secret tell the user to create and store it themselves.
- **Keep personal data out of the chat and the guide.** Summarize Event log findings as counts, types, and time ranges. Don't copy IP addresses, user names, emails, or raw entries.
- **Absence of evidence isn't evidence of absence.** The Event log is size-limited and, by default, keeps only warnings and above from custom code. State the date range it covers; never conclude that exploitation didn't happen.
- **One environment per review.** The evidence describes the instance you inspected. State how exposed it is (for example a local Development instance on `localhost`) and say that deployed environments need their own review.
- **Protect the operator's access.** Actions that sign out the operator or every user (changing their own password, rotating the Data Protection key ring) go last and say so.
- **No forced password change.** Xperience has no "change password at next sign-in" option, and administrators can't set other users' passwords. Recommend the *Forgotten password* flow, and check that the email client and the system email service domain are configured so it works.
- **The guide is sensitive.** It lists the instance's weaknesses. Tell the user not to commit or share it outside the team.

## References

- `references/evidence-sources.md` – what to check in the project, the configuration, the Event log, and the database, and how to check it without reading secrets. Read before step 3.
- `references/action-catalog.md` – every known action with when it applies, its steps (each linked to the documentation section that explains it), the notes to add, and the ordering rules. Read before step 4.
- `references/documentation-links.md` – how to pick stable section anchors, and the Kentico documentation pages the review relies on, with when-to-read hints. Fetch them via the Kentico Docs MCP when an advisory step needs more context.
